# Domain model, events, event sourcing and CQRS

## Contents
1. Entities and aggregates
2. Domain events and the dispatcher
3. Moving side effects out of command handlers
4. Rich events: payloads, metadata, functional options
5. Event sourcing
6. Aggregate repositories, stores and the type registry
7. Store middleware (publish after save)
8. CQRS read models and projections
9. Snapshots
10. Versioning rules

---

## 1. Entities and aggregates

Build aggregates by **composition**: embed a shared base so that ID and event handling are not re-implemented on every aggregate.

```go
// internal/ddd
type IDer interface{ ID() string }

type Entity struct{ id, name string }
func NewEntity(id, name string) Entity { return Entity{id: id, name: name} }
func (e Entity) ID() string            { return e.id }
func (e Entity) EntityName() string    { return e.name }
func (e Entity) Equals(other IDer) bool { return e.id == other.ID() }

type Aggregate struct {
    Entity
    events []AggregateEvent
}
func NewAggregate(id, name string) Aggregate { return Aggregate{Entity: NewEntity(id, name)} }
func (a Aggregate) AggregateName() string     { return a.name }
func (a Aggregate) Events() []AggregateEvent  { return a.events }
func (a *Aggregate) ClearEvents()             { a.events = []AggregateEvent{} }
```

```go
// stores/internal/domain/store.go
const StoreAggregate = "stores.Store"

type Store struct {
    es.Aggregate          // or ddd.Aggregate if not event sourced
    Name          string
    Location      string
    Participating bool
}

func NewStore(id string) *Store {
    return &Store{Aggregate: es.NewAggregate(id, StoreAggregate)}
}
```

- **Always construct through `NewXxx(id)`**, so that the embedded base is never left as a zero value.
- **Exported fields vs getters.** The book uses exported fields on aggregates as a pragmatic trade-off. Go has no automatic getters, so encapsulation costs boilerplate. A stricter option is unexported fields plus getters, or factories and builders. Pick one and use it consistently in the module.
- **Domain methods enforce invariants and return errors.** Define domain errors as package-level variables so callers can use `errors.Is` on them.
- `Entity` exists so that generic code can reach the ID without knowing the concrete type.

## 2. Domain events and the dispatcher

Domain events are **synchronous, in-process, and never leave the bounded context**. Because they are never serialized, they need no versioning.

```go
type EventHandler[T Event] interface {
    HandleEvent(ctx context.Context, event T) error
}

type EventHandlerFunc[T Event] func(ctx context.Context, event T) error
func (f EventHandlerFunc[T]) HandleEvent(ctx context.Context, event T) error { return f(ctx, event) }

type EventSubscriber[T Event] interface {
    Subscribe(handler EventHandler[T], events ...string)
}
type EventPublisher[T Event] interface {
    Publish(ctx context.Context, events ...T) error
}

type EventDispatcher[T Event] struct {
    handlers map[string][]EventHandler[T]
    mu       sync.Mutex
}

var _ interface {
    EventSubscriber[Event]
    EventPublisher[Event]
} = (*EventDispatcher[Event])(nil)

func NewEventDispatcher[T Event]() *EventDispatcher[T] {
    return &EventDispatcher[T]{handlers: make(map[string][]EventHandler[T])}
}

func (d *EventDispatcher[T]) Subscribe(handler EventHandler[T], events ...string) {
    d.mu.Lock()
    defer d.mu.Unlock()
    for _, name := range events {
        d.handlers[name] = append(d.handlers[name], handler)
    }
}

func (d *EventDispatcher[T]) Publish(ctx context.Context, events ...T) error {
    for _, event := range events {
        for _, handler := range d.handlers[event.EventName()] {
            if err := handler.HandleEvent(ctx, event); err != nil {
                return err
            }
        }
    }
    return nil
}
```

- Generics give type safety without writing a dispatcher per event type and without casting.
- **One handler type per concern**, with a single `HandleEvent` that switches on the event name and delegates to unexported methods:

```go
type MallHandlers[T ddd.AggregateEvent] struct{ mall domain.MallRepository }

var _ ddd.EventHandler[ddd.AggregateEvent] = (*MallHandlers[ddd.AggregateEvent])(nil)

func NewMallHandlers(mall domain.MallRepository) *MallHandlers[ddd.AggregateEvent] {
    return &MallHandlers[ddd.AggregateEvent]{mall: mall}
}

func (h MallHandlers[T]) HandleEvent(ctx context.Context, event T) error {
    switch event.EventName() {
    case domain.StoreCreatedEvent:
        return h.onStoreCreated(ctx, event)
    case domain.StoreRebrandedEvent:
        return h.onStoreRebranded(ctx, event)
    }
    return nil
}

func (h MallHandlers[T]) onStoreCreated(ctx context.Context, event ddd.AggregateEvent) error {
    payload := event.Payload().(*domain.StoreCreated)
    return h.mall.AddStore(ctx, event.AggregateID(), payload.Name, payload.Location)
}

// driver adapter: internal/handlers/mall.go
func RegisterMallHandlers(h ddd.EventHandler[ddd.AggregateEvent], sub ddd.EventSubscriber[ddd.AggregateEvent]) {
    sub.Subscribe(h, domain.StoreCreatedEvent, domain.StoreRebrandedEvent)
}
```

- In handlers that serve **many events**, switch on the **event name**, because a payload type can be shared by several events. In `ApplyEvent` on an aggregate, switch on the **payload type**.
- The earlier design had one interface method per event (`OnOrderCreated`, ...). If you keep that design, embed a no-op `ignoreUnimplementedDomainEvents` struct that has its own interface check, so the compiler flags drift.

## 3. Moving side effects out of command handlers

**Bad:** the command handler grows with every new requirement.
```go
if err := h.orders.Save(ctx, order); err != nil { return err }
if err := h.notifications.NotifyOrderCreated(ctx, order.ID, order.CustomerID); err != nil { return err }
// ... invoicing, rewards, ...
```

**Good:** the aggregate raises an event, the handler persists and publishes, and separate handlers react.
```go
func (h CreateOrderHandler) CreateOrder(ctx context.Context, cmd CreateOrder) error {
    order, err := h.orders.Load(ctx, cmd.ID)
    if err != nil { return err }
    event, err := order.CreateOrder(cmd.ID, cmd.CustomerID, cmd.PaymentID, cmd.Items)
    if err != nil { return err }
    if err := h.orders.Save(ctx, order); err != nil { return err }
    return h.publisher.Publish(ctx, event)
}
```

The command handler knows nothing about side effects, and adding one is a new handler plus one `Subscribe` line in the composition root.

## 4. Rich events: payloads, metadata, functional options

```go
type EventPayload any

type Event interface {
    IDer
    EventName() string
    Payload() EventPayload
    Metadata() Metadata
    OccurredAt() time.Time
}

type AggregateEvent interface {
    Event
    AggregateName() string
    AggregateID() string
    AggregateVersion() int
}

type EventOption interface{ configureEvent(*event) }

type Metadata map[string]any
func (m Metadata) configureEvent(e *event) { for k, v := range m { e.metadata[k] = v } }

type event struct {           // unexported: only options can configure it
    Entity
    payload    EventPayload
    metadata   Metadata
    occurredAt time.Time
}

func newEvent(name string, payload EventPayload, options ...EventOption) event {
    evt := event{
        Entity:     NewEntity(uuid.New().String(), name),
        payload:    payload,
        metadata:   make(Metadata),
        occurredAt: time.Now(),
    }
    for _, option := range options { option.configureEvent(&evt) }
    return evt
}
```

```go
func (a *Aggregate) AddEvent(name string, payload EventPayload, options ...EventOption) {
    options = append(options, Metadata{
        AggregateNameKey: a.name,
        AggregateIDKey:   a.id,
    })
    a.events = append(a.events, aggregateEvent{event: newEvent(name, payload, options...)})
}
```

- Event names are constants with an `Event` suffix: `StoreCreatedEvent = "stores.StoreCreated"`. This leaves the payload type `StoreCreated` free.
- **Payloads carry only what changed.** The aggregate ID lives in metadata. Empty structs are fine, e.g. `type StoreParticipationEnabled struct{}`.
- Handlers type-assert the **payload**: `payload := event.Payload().(*domain.StoreCreated)`.
- Events are immutable facts, named in the past tense, and compared by ID.

## 5. Event sourcing

- Every change to an aggregate is appended to its stream, and state is rebuilt by applying the events in order (a left fold).
- This keeps the history and the intent that CRUD overwrites.
- Event sourcing is a **per-aggregate persistence detail inside one context**. It is not the same thing as event streaming between contexts.

**Costs:** you lose ad-hoc queries and ORMs, and you need read models (CQRS) for anything other than lookup by ID. It is no silver bullet, so use it for core aggregates that benefit from history or audit.

```go
// internal/es
type Aggregate struct {
    ddd.Aggregate
    version int
}

func NewAggregate(id, name string) Aggregate {
    return Aggregate{Aggregate: ddd.NewAggregate(id, name), version: 0}
}

func (a *Aggregate) AddEvent(name string, payload ddd.EventPayload, options ...ddd.EventOption) {
    options = append(options, ddd.Metadata{ddd.AggregateVersionKey: a.PendingVersion() + 1})
    a.Aggregate.AddEvent(name, payload, options...)
}

func (a Aggregate) Version() int        { return a.version }
func (a Aggregate) PendingVersion() int { return a.version + len(a.Events()) }
func (a *Aggregate) CommitEvents()      { a.version += len(a.Events()); a.ClearEvents() }
```

**The rule that matters most: domain methods emit events, and only `ApplyEvent` mutates state.**

```go
func CreateStore(id, name, location string) (*Store, error) {
    if name == "" { return nil, ErrStoreNameIsBlank }
    if location == "" { return nil, ErrStoreLocationIsBlank }
    store := NewStore(id)
    // no direct assignments: store.Name = name would be wrong here
    store.AddEvent(StoreCreatedEvent, &StoreCreated{Name: name, Location: location})
    return store, nil
}

func (s *Store) ApplyEvent(event ddd.Event) error {
    switch payload := event.Payload().(type) {
    case *StoreCreated:
        s.Name = payload.Name
        s.Location = payload.Location
    case *StoreParticipationEnabled:
        s.Participating = true
    case *StoreParticipationDisabled:
        s.Participating = false
    default:
        return errors.ErrInternal.Msgf("%T received the event %s with unexpected payload %T",
            s, event.EventName(), payload)
    }
    return nil
}
```

- An event-sourced aggregate satisfies a composite interface:
  `EventSourcedAggregate = IDer + AggregateName() + Eventer + Versioner + EventApplier + EventCommitter`.
- "Deleting" means appending an event such as `ProductRemovedEvent` and calling `Save`. There is no DELETE.
- Loading a stream that doesn't exist returns an **empty aggregate and no error**. Validate this in commands that expect the aggregate to exist.

## 6. Aggregate repositories, stores and the type registry

**Split the responsibilities:**
- `AggregateRepository[T]` is generic. It is written once and does the housekeeping: build the instance, fold events into state, and commit events after a successful save.
- `AggregateStore` is the infrastructure-specific part: load and save the raw events.

```go
type AggregateStore interface {
    Load(ctx context.Context, aggregate EventSourcedAggregate) error
    Save(ctx context.Context, aggregate EventSourcedAggregate) error
}

type AggregateRepository[T EventSourcedAggregate] struct {
    aggregateName string
    registry      registry.Registry
    store         AggregateStore
}

func NewAggregateRepository[T EventSourcedAggregate](name string, reg registry.Registry, store AggregateStore) AggregateRepository[T] {
    return AggregateRepository[T]{aggregateName: name, registry: reg, store: store}
}

func (r AggregateRepository[T]) Load(ctx context.Context, id string) (agg T, err error) {
    var v any
    if v, err = r.registry.Build(r.aggregateName, ddd.SetID(id), ddd.SetName(r.aggregateName)); err != nil {
        return agg, err
    }
    var ok bool
    if agg, ok = v.(T); !ok {
        return agg, fmt.Errorf("%T is not the expected type %T", v, agg)
    }
    if err = r.store.Load(ctx, agg); err != nil { return agg, err }
    return agg, nil
}

func (r AggregateRepository[T]) Save(ctx context.Context, agg T) error {
    for _, event := range agg.Events() {
        if err := agg.ApplyEvent(event); err != nil { return err }
    }
    if err := r.store.Save(ctx, agg); err != nil { return err }
    agg.CommitEvents()
    return nil
}
```

- In the domain, the repository port for an event-sourced aggregate is just `Load` and `Save`. Erasing or altering events (GDPR) needs a separate, specialized implementation.
- **The type registry** maps a string key to a concrete type plus a serde (JSON or protobuf). Callers get real types back instead of `map[string]any`.

```go
reg := registry.New()
if err := registrations(reg); err != nil { return err }

func registrations(reg registry.Registry) error {
    serde := serdes.NewJsonSerde(reg)
    // the book's listing omits error checks; each Register call returns an error
    if err := serde.Register(domain.Store{}); err != nil { return err }
    if err := serde.Register(domain.StoreCreated{}); err != nil { return err }
    // ... every aggregate, event payload and snapshot type
    return nil
}

// Serde: Register(v Registrable, ...BuildOption), RegisterKey(key, v, ...BuildOption),
//        RegisterFactory(key, func() any, ...BuildOption); Registrable = Key() string
```

  - Register **zero values**.
  - To set private fields, use `BuildOption` helpers that live in the owning package (`ddd.SetID`, `ddd.SetName`).

- **Events table:** the composite primary key provides optimistic concurrency. When two writers append the same version, the second one fails.

```sql
CREATE TABLE stores.events (
  stream_id      text        NOT NULL,
  stream_name    text        NOT NULL,
  stream_version int         NOT NULL,
  event_id       text        NOT NULL,
  event_name     text        NOT NULL,
  event_data     bytea       NOT NULL,
  occurred_at    timestamptz NOT NULL DEFAULT NOW(),
  PRIMARY KEY (stream_id, stream_name, stream_version)
);
```

## 7. Store middleware (publish after save)

**Problem:** `Save` commits and clears the events, so publishing after `Save` sends nothing.

**Rejected fixes:**
- Publishing before `Save` relies on every developer getting the order right, and on `Save` never failing.
- Injecting a publisher into the repository couples them and forces nil checks.

**Fix:** use a Chain of Responsibility around `AggregateStore`. No existing interface has to change.

```go
type AggregateStoreMiddleware func(store AggregateStore) AggregateStore

func AggregateStoreWithMiddleware(store AggregateStore, mws ...AggregateStoreMiddleware) AggregateStore {
    s := store
    for i := len(mws) - 1; i >= 0; i-- { // first middleware is outermost: A(B(C(store)))
        s = mws[i](s)
    }
    return s
}

type EventPublisher struct {
    AggregateStore                    // embedded: Load passes through untouched
    publisher ddd.EventPublisher[ddd.AggregateEvent]
}

func NewEventPublisher(publisher ddd.EventPublisher[ddd.AggregateEvent]) AggregateStoreMiddleware {
    eventPublisher := EventPublisher{publisher: publisher}
    return func(store AggregateStore) AggregateStore {
        eventPublisher.AggregateStore = store
        return eventPublisher
    }
}

func (p EventPublisher) Save(ctx context.Context, aggregate EventSourcedAggregate) error {
    if err := p.AggregateStore.Save(ctx, aggregate); err != nil { return err }
    return p.publisher.Publish(ctx, aggregate.Events()...)
}
```

Domain events are now published **only after a successful persist**, and command handlers no longer need a publisher. Put cross-cutting middleware such as panic recovery first in the chain.

## 8. CQRS read models and projections

- **Command vs query:** a command mutates and returns at most an error (or an ID or reply). A query returns data and never mutates.
- **Where to cut**, from least to most separation:
  1. Separate command and query objects in the application layer.
  2. A separate read store fed by events (projections).
  3. Separate read and write services.
- **Consider CQRS when:**
  - reads far outnumber writes;
  - read and write need different security;
  - you use event sourcing (then it is effectively required);
  - complex read patterns would bloat the domain model;
  - reads must survive write-side outages.
- **Task-based commands** (`ChangeMailingAddress`) make intent explicit. CRUD `UpdateUser` hides it.

**Implementation pattern:**
1. Keep `domain.StoreRepository{Load, Save}` for the aggregate.
2. Add read-model ports with projection mutators plus queries:
   ```go
   type MallRepository interface {
       AddStore(ctx context.Context, storeID, name, location string) error
       SetStoreParticipation(ctx context.Context, storeID string, participating bool) error
       RenameStore(ctx context.Context, storeID, name string) error
       Find(ctx context.Context, storeID string) (*MallStore, error)
       All(ctx context.Context) ([]*MallStore, error)
       AllParticipating(ctx context.Context) ([]*MallStore, error)
   }
   ```
3. Write the Postgres adapter, using purpose-built tables when possible.
4. Query handlers depend only on the read model: `GetStoresHandler{mall domain.MallRepository}`.
5. Projection handlers (see §2) are subscribed to domain events in the composition root.

- **Commutative delta events** (`ProductPriceIncreased` and `ProductPriceDecreased` carrying a delta) keep projections correct even when events arrive out of order.
- **Search and reporting read models** that combine data from several modules belong in their own module. See messaging.md §6.

## 9. Snapshots

- A snapshot is **only an optimization** for long-lived streams with many events, such as Store or Customer. Short-lived aggregates like Order or Basket rarely need one. Anything else is premature optimization.
- It is a cache, so it can be stale and it duplicates data. It has the same privacy and legal constraints as the events.
- **Never serialize the aggregate type itself.** Use versioned snapshot structs so the aggregate can evolve freely.

```go
type Snapshot interface{ SnapshotName() string }
type Snapshotter interface {
    ApplySnapshot(snapshot Snapshot) error
    ToSnapshot() Snapshot
}

type ProductV1 struct {
    StoreID, Name, Description, SKU string
    Price                           float64
}
func (ProductV1) SnapshotName() string { return "stores.ProductV1" }

func (p *Product) ToSnapshot() es.Snapshot {
    return ProductV1{StoreID: p.StoreID, Name: p.Name, Description: p.Description, SKU: p.SKU, Price: p.Price}
}

func (p *Product) ApplySnapshot(snapshot es.Snapshot) error {
    switch ss := snapshot.(type) {
    case *ProductV1:
        p.StoreID, p.Name, p.Description, p.SKU, p.Price = ss.StoreID, ss.Name, ss.Description, ss.SKU, ss.Price
    default:
        return errors.ErrInternal.Msgf("%T received the unexpected snapshot %T", p, snapshot)
    }
    return nil
}
```

- **Adding a field:** create `ProductV2` with every field. `ToSnapshot` returns V2, and `ApplySnapshot` handles both V1 and V2. Old snapshots stay valid until they are replaced.
- **Strategy:** every N events, every time period, or on pivotal events (such as a rebrand). Choose based on business needs.
- **Implementation:** a `SnapshotStore` middleware in the `AggregateStoreWithMiddleware` chain. On load it applies the snapshot and then only the events with a version above the snapshot's. Primary key `(stream_id, stream_name)` keeps only the latest snapshot.

## 10. Versioning rules

- **Never modify a persisted event or snapshot type.** Add a new event or payload (or `V2` struct) and keep handling the old one in `ApplyEvent` and `ApplySnapshot` forever, because history can't be rewritten.
- Integration events are a public contract and follow the same rule (see messaging.md).
- Domain events that are never persisted or shared can change freely.
