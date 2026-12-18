# Cross-module communication, messaging and reliability

## Contents
1. Synchronous integration between modules
2. Messages, event kinds and payload styles
3. Delivery guarantees, idempotency and ordering
4. Broker-agnostic messaging packages (`am` + broker adapter)
5. Integration events: the public contract
6. Event-carried state transfer and local caches
7. Distributed transactions and sagas
8. Commands and replies
9. Transactional boundaries (request-scoped DI)
10. Inbox and outbox
11. Documenting async APIs

---

## 1. Synchronous integration between modules

Modules integrate either because they need another context's data or because they need another context to do something.

- **Avoid sharing a database between modules.** The owning module's invariants may not be enforced everywhere the data is written.
- **Getting data:**
  - *Pull* is the default for sync: call the owner's gRPC API, and add retries and circuit breakers.
  - *Push* to a list of interested parties becomes a maintenance nightmare as the list grows.
  - Caching pulled data brings invalidation problems. Event-carried state transfer (§6) is the better way to keep a local copy.
- **Commanding another module:** push a command to its API endpoint. Polling for work is wasteful.
- **Watch for deep synchronous chains.** One checkout call that touches seven modules fails if any one of them fails. Converting side effects to events (§5, §6) and workflows to sagas (§7) removes that temporal coupling.

## 2. Messages, event kinds and payload styles

A **message** is a payload plus key/value metadata. Payloads are integration events, commands, queries or replies. Every event is a message, but not every message is an event.

**Notification events** carry minimal state (an ID).
- Use them for large data (media), high-volume streams, or large resources (send only what changed).
- Downsides:
  - The consumer must call back, which keeps both API coupling and temporal coupling.
  - The producer has to scale for the callbacks.
  - Rapid changes trigger redundant callbacks, so debounce them.

**Event-carried state transfer (ECST)** carries the data consumers need, so they keep local copies and stay up when the producer is down.
- Content can be just the change, the full new state, old plus new, or a delta.
- Traps:
  - Don't include data you guess some particular consumer wants.
  - Never forward data your module received from another domain.
  - Don't publish every domain event (a firehose).

**Eventual consistency** is the price of async.
- It is usually harmless, but watch for read-after-write anomalies.
- Mitigations:
  - read your own writes from the primary;
  - use a faster cache;
  - have the UI show what the user just submitted instead of re-fetching it.

## 3. Delivery guarantees, idempotency and ordering

| Guarantee | Behavior | Use for |
|---|---|---|
| At-most-once | No acks, so messages may be lost | Logs, IoT telemetry |
| **At-least-once** | Acks plus redelivery, so duplicates happen | **Default.** Requires idempotent consumers. |
| Exactly-once delivery | Practically unattainable | Aim for exactly-once **processing** instead |

**Exactly-once processing = at-least-once delivery + deduplication:**
1. Begin the DB transaction and insert the message ID into an inbox or dedupe table.
2. On a unique conflict, the message is a duplicate: ack and skip it.
3. Process the message in the same transaction. On error, roll back, which also removes the ID, so the redelivery is processed.
4. **Commit, then ack** the broker.

**Ordering:**
- A single consumer keeps order but may not keep up. Competing consumers scale but reorder related messages (for example `ProductRemoved` handled before `ProductAdded`).
- Use **partitioned queues keyed by entity or aggregate ID**, so related messages go to one consumer. Choose partition keys carefully.
- Spawning goroutines per message, or allowing many in-flight messages, brings back the reordering problem.
- Requeueing forever can deadlock a queue. Use a **dead-letter queue**.
- Design events to be **commutative** where possible (delta events).

## 4. Broker-agnostic messaging packages

Keep broker specifics out of the application:
- **`internal/am`** holds generic async-messaging interfaces plus serialization.
- **`internal/jetstream`** (or `kafka`, `rabbitmq`) implements only the raw stream.

Swapping brokers is then "not a heavy lift", and broker quirks don't leak into the design.

```go
type Message interface {
    ddd.IDer
    MessageName() string
    Ack() error
    NAck() error
    Extend() error
    Kill() error
}

type MessageHandler[T Message] interface {
    HandleMessage(ctx context.Context, msg T) error
}
type MessageHandlerFunc[T Message] func(ctx context.Context, msg T) error

type MessagePublisher[T any] interface {
    Publish(ctx context.Context, topicName string, v T) error
}
type MessageSubscriber[T Message] interface {
    Subscribe(topicName string, handler MessageHandler[T], options ...SubscriberOption) error
}
type MessageStream[I any, O Message] interface {
    MessagePublisher[I]
    MessageSubscriber[O]
}

type RawMessage interface { Message; Data() []byte }     // wire-format boundary
type EventStream = MessageStream[ddd.Event, EventMessage]
```

- The typed streams (`eventStream`, `commandStream`, `replyStream`) serialize payloads through the **registry** into a protobuf envelope (`EventMessageData{payload, occurred_at, metadata}`) and hand a `RawMessage` to the broker stream.
- On receipt, they reverse the process and call the typed handler.
- Keep **one concrete stream per message kind** and don't DRY them prematurely, because commands and replies later need extra behavior. Keep serialization separate from the broker integration.
- The broker adapter: `Publish` maps a `RawMessage` to a broker message, and `Subscribe` uses durable or queue-group subscriptions (competing consumers) with options such as `am.GroupName("...")` and `am.MessageFilter{...}`.
- Broker stream setup belongs in the monolith. JetStream's `AddStream` is idempotent but fails if the settings change, so use `UpdateStream` for that. Drain the connection on shutdown.

## 5. Integration events: the public contract

- **Never publish domain or event-sourced events.**
  - Integration events must be the most stable kind, because you don't know who consumes them.
  - Define them in protobuf, in `<module>pb/events.proto`, separate from the gRPC request and response messages.
- **Rules:**
  - Each event is standalone. Don't embed gRPC messages.
  - It always carries the entity `id` plus every field consumers need.
  - It exposes no internal types.
  - Publish only what other modules care about.
- Names may match the domain events, since only the producer sees both.

```proto
message StoreCreated { string id = 1; string name = 2; string location = 3; }
message StoreParticipationToggled { string id = 1; bool participating = 2; }
```

```go
// stores/storespb/events.go
const (
    StoreAggregateChannel = "mallbots.stores.events.Store"

    StoreCreatedEvent              = "storesapi.StoreCreated"
    StoreParticipatingToggledEvent = "storesapi.StoreParticipatingToggled"
)

func (*StoreCreated) Key() string              { return StoreCreatedEvent }
func (*StoreParticipationToggled) Key() string { return StoreParticipatingToggledEvent }

func Registrations(reg registry.Registry) error {
    serde := serdes.NewProtoSerde(reg)
    if err := serde.Register(&StoreCreated{}); err != nil { return err }
    if err := serde.Register(&StoreParticipationToggled{}); err != nil { return err }
    return nil
}
```

**Publishing.** Either a domain-event handler translates and publishes (the book's choice, shown below), or the command handler publishes directly, which gives access to data a domain event lacks. Both are valid; be consistent.

```go
type IntegrationEventHandlers[T ddd.AggregateEvent] struct {
    publisher am.MessagePublisher[ddd.Event]
}

func (h IntegrationEventHandlers[T]) onStoreCreated(ctx context.Context, event ddd.AggregateEvent) error {
    payload := event.Payload().(*domain.StoreCreated)
    return h.publisher.Publish(ctx, storespb.StoreAggregateChannel,
        ddd.NewEvent(storespb.StoreCreatedEvent, &storespb.StoreCreated{
            Id:       event.AggregateID(), // the store's ID; the book's listing prints event.ID()
            Name:     payload.Name,
            Location: payload.Location,
        }),
    )
}
```

**Consuming.** Register the producer's types, then subscribe on the **stream**, not the domain dispatcher:

```go
// composition root
if err := storespb.Registrations(reg); err != nil { return err }

// internal/handlers/stores.go
func RegisterStoreHandlers(storeHandlers ddd.EventHandler[ddd.Event], stream am.EventSubscriber) error {
    evtMsgHandler := am.MessageHandlerFunc[am.EventMessage](func(ctx context.Context, msg am.EventMessage) error {
        return storeHandlers.HandleEvent(ctx, msg)
    })
    return stream.Subscribe(storespb.StoreAggregateChannel, evtMsgHandler)
}

// application handler
func (h StoreHandlers[T]) onStoreCreated(ctx context.Context, event ddd.Event) error {
    payload := event.Payload().(*storespb.StoreCreated)
    return h.cache.Add(ctx, payload.GetId(), payload.GetName())
}
```

**Naming conventions:**
- Event channels are per aggregate: `mallbots.<module>.events.<Aggregate>`.
- Command channels are per module: `mallbots.<module>.commands`.
- Integration event keys look like `<module>api.<EventName>`.

Async processing means log order across modules is non-deterministic. A consumer can handle the event before the producer's request has returned.

## 6. Event-carried state transfer and local caches

Instead of blocking gRPC calls, consumers keep **local copies of only the fields they need**. This lowers coupling, makes modules extractable, and lets new consumers appear without coordinating with the producer team.

- Name these repositories **`XxxCacheRepository`**, to show that ownership stays with the producer.
- The receiving handlers form an **anti-corruption layer**. When the producer changes, only those handlers change.
- Each module stores its own projection. Baskets caches the product price, and Depot doesn't need it but stores the store location.
- **Transfer state, not responsibility.** Authentication and authorization still go to the owning module.

**Cache with a synchronous fallback** for data that hasn't arrived yet:

```go
type ProductCacheRepository struct {
    tableName string
    db        postgres.DB
    fallback  domain.ProductRepository // gRPC client adapter to the owner
}

func (r ProductCacheRepository) Find(ctx context.Context, productID string) (*domain.Product, error) {
    product := &domain.Product{ID: productID}
    err := r.db.QueryRowContext(ctx, r.table(findQuery), productID).
        Scan(&product.StoreID, &product.Name, &product.Price)
    if err != nil {
        if !errors.Is(err, sql.ErrNoRows) {
            return nil, errors.Wrap(err, "scanning product")
        }
        product, err = r.fallback.Find(ctx, productID)
        if err != nil { return nil, errors.Wrap(err, "product fallback failed") }
        // the event may arrive concurrently; Add ignores duplicates
        return product, r.Add(ctx, product.ID, product.StoreID, product.Name, product.Price)
    }
    return product, nil
}

func (r ProductCacheRepository) Add(ctx context.Context, productID, storeID, name string, price float64) error {
    _, err := r.db.ExecContext(ctx, r.table(addQuery), productID, storeID, name, price)
    if err != nil {
        var pgErr *pgconn.PgError
        if errors.As(err, &pgErr) && pgErr.Code == pgerrcode.UniqueViolation {
            return nil
        }
    }
    return err
}
```

Wiring: `postgres.NewProductCacheRepository("baskets.products_cache", mono.DB(), grpc.NewProductRepository(conn))`. The cache satisfies the same port as before, so the application doesn't change.

- **Replace side-effect calls with events.** Instead of Ordering calling Notifications and Payments, Ordering publishes `OrderReadied` and they react. The producer then no longer depends on them. Survey API users before deprecating old endpoints.
- **Read models from many sources** (for example order search) go into a **new module**, not an existing one.
  - The new module subscribes to `orderingpb`, `customerspb` and `storespb`, keeps cache tables, and builds a denormalized model when the pivotal event (`OrderCreated`) arrives.
  - Keep search-only metadata, such as `product_ids` and `store_ids` arrays, inside the Postgres adapter rather than the domain struct.
  - Use lenient column types (`text`) for data owned by others.

## 7. Distributed transactions and sagas

| Approach | Notes |
|---|---|
| 2PC (`PREPARE TRANSACTION` / `COMMIT PREPARED`) | Full ACID, but prepared transactions hold resources until Commit arrives (or forever if it never does), a participant can still fail to commit, and it scales poorly for larger distributed transactions. Needs a DB that supports prepared transactions. |
| **Choreographed saga** | Each participant reacts to events and publishes the next. No coordinator. Easy to forget a compensation listener. Use it for **few participants and simple flows**. |
| **Orchestrated saga** | A Saga Execution Coordinator sends commands and handles replies, so the logic is centralized. Use it for **many steps or many compensations**. |

Sagas are ACD: there is no isolation, so intermediate state is visible. Each step has an **action** and optionally a **compensation**. Compensations must be designed to succeed.

```go
type StepActionFunc[T any] func(ctx context.Context, data T) am.Command
type StepReplyHandlerFunc[T any] func(ctx context.Context, data T, reply ddd.Reply) error

const (
    CreateOrderSagaName     = "cosec.CreateOrder"
    CreateOrderReplyChannel = "mallbots.cosec.replies"
)

type createOrderSaga struct{ sec.Saga[*models.CreateOrderData] } // pointer: steps mutate data

func NewCreateOrderSaga() sec.Saga[*models.CreateOrderData] {
    saga := createOrderSaga{Saga: sec.NewSaga[*models.CreateOrderData](CreateOrderSagaName, CreateOrderReplyChannel)}

    saga.AddStep().Compensation(saga.rejectOrder)                      // 0
    saga.AddStep().Action(saga.authorizeCustomer)                      // 1
    saga.AddStep().Action(saga.createShoppingList).                    // 2
        OnActionReply(depotpb.CreatedShoppingListReply, saga.onCreatedShoppingListReply).
        Compensation(saga.cancelShoppingList)
    saga.AddStep().Action(saga.confirmPayment)                         // 3
    saga.AddStep().Action(saga.initiateShopping)                       // 4
    saga.AddStep().Action(saga.approveOrder)                           // 5
    return saga
}

func (s createOrderSaga) confirmPayment(ctx context.Context, data *models.CreateOrderData) am.Command {
    return am.NewCommand(paymentspb.ConfirmPaymentCommand, paymentspb.CommandChannel,
        &paymentspb.ConfirmPayment{Id: data.PaymentID, Amount: data.Total})
}

func (s createOrderSaga) onCreatedShoppingListReply(ctx context.Context, data *models.CreateOrderData, reply ddd.Reply) error {
    payload := reply.Payload().(*depotpb.CreatedShoppingList)
    data.ShoppingID = payload.GetId()
    return nil
}
```

- The orchestrator (`sec.Orchestrator[T]` with `Start`, `ReplyTopic` and `HandleReply`) is **reactive and stateless in memory**. After every interaction it persists a `SagaContext[T]{ID, Data, Step, Done, Compensating}` through a `SagaRepository[T]` backed by an infrastructure-specific `SagaStore`, table `(id, name)` primary key.
- Start it from an integration-event handler (`orchestrator.Start(ctx, event.ID(), data)`). Register the orchestrator directly as the reply handler.
- **Commands belong to the participant**, defined in its `pb` package. The orchestrator only uses them. Participants know nothing about the saga.
- The originating command handler becomes local only: Load, domain call, Save, publish. It is resilient because the saga continues once failed services recover.

## 8. Commands and replies

- `ddd.Command` and `ddd.Reply` mirror `ddd.Event`. A command handler returns a reply:
  `type CommandHandler[T Command] interface { HandleCommand(ctx context.Context, cmd T) (Reply, error) }`
- The command stream publishes the reply automatically:
  - an error produces a **Failure** reply;
  - `nil, nil` produces a generic **Success** reply;
  - a returned reply is sent as-is.
- Correlation headers (prefixed with `CommandHdrPrefix`) are copied onto the reply so the saga can match it.

**Checklist for adding command handling to a module:**
1. Proto messages for the command and reply, carrying **only what the participant needs**. Commands are tailored, not copies of events.
2. Name constants (`AuthorizeCustomerCommand`) and **one `CommandChannel` per module**.
3. `Key()` methods and entries in `Registrations()`.
4. Application commands if they're missing (exposed via `application.Commands`, so gRPC and messages share them).
5. A command handler that switches on `cmd.CommandName()` and calls the app. Return a specific reply when there is data: `ddd.NewReply(depotpb.CreatedShoppingListReply, &depotpb.CreatedShoppingList{Id: id})`.
6. In the composition root: the command stream, the decorated handlers, and `RegisterCommandHandlers(stream, handlers)` with `am.MessageFilter` and `am.GroupName`.

## 9. Transactional boundaries (request-scoped DI)

To kill dual writes, **every request runs in one DB transaction**, and every repository, store and stream it touches uses that transaction.

**Rejected approaches:**
- A global transaction variable: untestable.
- A `tx` parameter on every method: leaks the database into the application and violates clean architecture.
- Repositories that fish the transaction out of `ctx`: requires changes everywhere and breaks third-party code.

**Chosen approach:**
- A small DI container with **singleton** and **scoped** lifetimes. The scope is created per request.
- Changes land only in composition roots and entry points. Repositories depend on an interface that both `*sql.DB` and `*sql.Tx` satisfy.

```go
// internal/postgres
type DB interface {
    PrepareContext(ctx context.Context, query string) (*sql.Stmt, error)
    ExecContext(ctx context.Context, query string, args ...any) (sql.Result, error)
    QueryContext(ctx context.Context, query string, args ...any) (*sql.Rows, error)
    QueryRowContext(ctx context.Context, query string, args ...any) *sql.Row
}
```

```go
container := di.New()
container.AddSingleton("registry", func(c di.Container) (any, error) {
    reg := registry.New()
    if err := registrations(reg); err != nil { return nil, err }
    return reg, nil
})
container.AddSingleton("db", func(c di.Container) (any, error) { return mono.DB(), nil })
container.AddScoped("tx", func(c di.Container) (any, error) {
    return c.Get("db").(*sql.DB).Begin()       // ONE tx per scope, shared by all repos
})
container.AddScoped("aggregateStore", func(c di.Container) (any, error) {
    tx := c.Get("tx").(*sql.Tx)
    reg := c.Get("registry").(registry.Registry)
    return es.AggregateStoreWithMiddleware(
        pg.NewEventStore("ordering.events", tx, reg),
        pg.NewSnapshotStore("ordering.snapshots", tx, reg),
    ), nil
})
```

- `Get` **panics** on an unknown key. This is acceptable for wiring code that must not run in an invalid state, and tests catch it quickly.
- Don't call `db.Begin()` inside each repository factory. That gives each repository its own transaction.
- Singletons: the registry, `*sql.DB`, the raw broker stream, the domain dispatcher and the outbox processor. Scoped: the transaction, repositories, the application, handlers, and the transactional streams.
- **Entry points open the scope and close the transaction.** Wrap the gRPC server in a proxy that does this for every method; integration-event and command subscribers do the same. Domain-event handlers do **not** open a new scope; they resolve from the scope already in `ctx`.

```go
func (s serverTx) CreateShoppingList(ctx context.Context, req *depotpb.CreateShoppingListRequest) (resp *depotpb.CreateShoppingListResponse, err error) {
    ctx = s.c.Scoped(ctx)
    defer func(tx *sql.Tx) { err = s.closeTx(tx, err) }(di.Get(ctx, "tx").(*sql.Tx))
    next := server{app: di.Get(ctx, "app").(application.App)}
    return next.CreateShoppingList(ctx, req)
}

func (s serverTx) closeTx(tx *sql.Tx, err error) error {
    if p := recover(); p != nil {
        _ = tx.Rollback()
        panic(p)
    } else if err != nil {
        _ = tx.Rollback()
        return err
    }
    return tx.Commit()
}
```

## 10. Inbox and outbox

**Inbox** (idempotent consumers): raw-message middleware inserts the message into `<schema>.inbox` (primary key `id`) inside the request transaction. On a duplicate it skips processing and acks.

```sql
CREATE TABLE depot.inbox (
  id text NOT NULL, name text NOT NULL, subject text NOT NULL,
  data bytea NOT NULL, received_at timestamptz NOT NULL,
  PRIMARY KEY (id)
);
```

```go
evtHandlers := am.RawMessageHandlerWithMiddleware(
    am.NewEventMessageHandler(di.Get(ctx, "registry").(registry.Registry),
        di.Get(ctx, "integrationEventHandlers").(ddd.EventHandler[ddd.Event])),
    di.Get(ctx, "inboxMiddleware").(am.RawMessageHandlerMiddleware),
)
return evtHandlers.HandleMessage(ctx, msg)
```

**Outbox** (reliable publishing): stream middleware **saves** outgoing messages to `<schema>.outbox` in the request transaction instead of publishing them. A separate processor publishes and marks them.

```sql
CREATE TABLE depot.outbox (
  id text NOT NULL, name text NOT NULL, subject text NOT NULL,
  data bytea NOT NULL, published_at timestamptz,
  PRIMARY KEY (id)
);
CREATE INDEX depot_unpublished_idx ON depot.outbox (published_at) WHERE published_at IS NULL;
```

```go
type OutboxStore interface {
    Save(ctx context.Context, msg am.RawMessage) error
    FindUnpublished(ctx context.Context, limit int) ([]am.RawMessage, error)
    MarkPublished(ctx context.Context, ids ...string) error
}

container.AddScoped("txStream", func(c di.Container) (any, error) {
    tx := c.Get("tx").(*sql.Tx)
    outboxStore := pg.NewOutboxStore("depot.outbox", tx)
    return am.RawMessageStreamWithMiddleware(
        c.Get("stream").(am.RawMessageStream),
        tm.NewOutboxStreamMiddleware(outboxStore),
    ), nil
})
container.AddScoped("eventStream", func(c di.Container) (any, error) {
    return am.NewEventStream(c.Get("registry").(registry.Registry), c.Get("txStream").(am.RawMessageStream)), nil
})
```

- **Outbox processor:** a singleton using `*sql.DB` (not a transaction) and the raw stream, started in a goroutine. It repeats: fetch up to 50 unpublished messages, publish them, mark them published. It waits half a second between empty polls.
  - Make the batch size and interval configurable.
  - Tailing the Postgres WAL (CDC) is more efficient than polling.
- The processor itself can double-publish after a crash, but the inbox deduplicates, so the system stays correct.
- Processors can run anywhere, including as separately scaled services with partitioning.

## 11. Documenting async APIs

- Document async APIs as rigorously as REST and gRPC, or consumers will have to read your source. "Bad documentation is often no better than no documentation", so avoid ad-hoc wikis.
- **AsyncAPI** (channels and messages, OpenAPI-like) can use extensions such as `x-name-constant: storespb.StoreCreatedEvent` and `x-payload-type: "*storespb.StoreCreated"` to link to Go identifiers. **EventCatalog** is a Markdown-driven catalog of events, services and domains.
- For every module, list the events it publishes and consumes, and the commands and replies it handles.
