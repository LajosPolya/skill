# Architecture, layout and wiring

## Contents
1. Choosing an application architecture
2. Repository and module layout
3. Hexagonal architecture (ports and adapters) in Go
4. Interfaces: idiomatic Go vs ports
5. The monolith and the `Monolith` interface
6. The module composition root
7. Decorators
8. Strategic DDD: bounded contexts, ubiquitous language, subdomains
9. When not to use all of this

---

## 1. Choosing an application architecture

| | Monolith | **Modular monolith (default)** | Microservices |
|---|---|---|---|
| Deploy/operate | Simplest | Simple: one binary | Complex |
| Team scaling | Conflicts as it grows | Modules own their code and data | Independent teams |
| Coupling | Easy to tangle | Enforced by `internal` and interfaces | Enforced by the network |
| Consistency | Strong | Strong in a module, eventual across modules if async | Eventual |

- **Start greenfield projects of reasonable complexity as a modular monolith.** Extract modules into services when needed.
- A well-made modular monolith gives most of the benefits of microservices, and loose coupling is **not** an advantage microservices have over it.
- Messy code is a design problem, not a monolith problem.
- Treat inter-module communication like any other external concern: an interface plus a concrete adapter. That gives an enforceable contract, and moving a module out of process later only means changing the adapter.

## 2. Repository and module layout

Use a **screaming architecture**: the repository should say "shopping app", not "generic web app".

```
/cmd/mallbots/          # main.go + monolith.go: creates ALL infrastructure, starts modules
/internal/              # shared, compiler-protected packages
    ddd/                #   Entity, Aggregate, Event, Command, Reply, dispatcher
    es/                 #   event-sourced Aggregate, AggregateRepository, store middleware
    am/                 #   async messaging abstractions (streams, messages, middleware)
    jetstream/          #   broker-specific implementation of am.RawMessageStream
    registry/ serdes/   #   type registry + JSON/proto serializers
    sec/                #   saga execution coordinator
    tm/                 #   transactional messaging (inbox/outbox)
    di/                 #   small DI container (singleton + scoped)
    postgres/           #   DB interface (*sql.DB | *sql.Tx), event/snapshot/saga stores
    monolith/           #   Monolith interface handed to modules
    errors/ logger/ config/ ...
/docs/                  # ADRs, AsyncAPI, diagrams
/docker/                # local dev scripts, DB init SQL
/testing/e2e/           # end-to-end feature files and steps
/stores/                # one directory per module (bounded context)
    module.go           #   composition root: func (Module) Startup(ctx, mono) error
    generate.go         #   //go:generate (buf, mockery, swagger client)
    storespb/           #   PUBLIC API: *.proto + generated code, events.proto,
                        #   commands, name/channel constants, Registrations()
    internal/
        domain/         #   aggregates, entities, value objects, domain events,
                        #   repository interfaces (ports)
        application/    #   App interface, commands/, queries/, event handlers
        grpc/           #   driver: gRPC server; driven: gRPC clients of other modules
        rest/           #   grpc-gateway, swagger json
        postgres/       #   driven: repositories / read models / caches
        handlers/       #   driver: register handlers on dispatcher / streams
        logging/        #   decorators for app and handlers
    features/           #   Gherkin specs for this module (optional)
/baskets/ /ordering/ /depot/ /customers/ /payments/ /notifications/ /search/ /cosec/
```

Rules:
- **`internal` visibility.** `/a/internal` can be imported by `/a/...` only. `/stores/internal` is invisible to `/baskets`. Everything that is not the public API goes under `internal`.
- **Public API package name: `<module>pb`.**
  - The directory name is compiled into the proto package, so `basketspb.Item` and `orderingpb.Item` don't clash.
  - Many services can then share one gRPC server.
- **Use `buf`** (config files plus linting) rather than calling `protoc` directly, so the API style is enforced.
- **Root directories are minimal.** Don't add generic `models/`, `utils/` or `controllers/` directories.
- **Tables are schema-qualified per module** (`stores.stores`, `stores.events`, `baskets.products_cache`). The table names are passed into adapter constructors from the composition root.

## 3. Hexagonal architecture (ports and adapters) in Go

```
        driver (primary) adapters              driven (secondary) adapters
  gRPC server, REST gateway, event/     ┌──────────────┐   Postgres repos, gRPC clients,
  command consumers, tests  ──calls──▶  │ Application  │──▶ event publishers, loggers
                                        │  ┌────────┐  │
                                        │  │ Domain │  │
                                        │  └────────┘  │
                                        └──────────────┘
```

- **Domain** (center): the model, invariants and domain services. It has **no** dependencies on the application, adapters or infrastructure.
- **Application:** use cases (commands and queries). It depends only on the domain and **defines the interfaces** used to interact with it, both its own `App` and the ports it needs.
- **Driver adapters** call into the application. **Driven adapters** implement ports the application declares. More than one adapter can serve the same port (for example Postgres plus an in-memory test double).
- **Dependency Inversion:** the interface lives in the inner layer and the concrete implementation in the outer layer. No source dependency points outward.
- Data crosses the boundary through ports, using request and response DTOs or protobuf messages, **not** DB rows.

```go
// internal/domain/person_repository.go  (port)
type PeopleRepository interface {
    Find(ctx context.Context, id PersonID) (*Person, error)
    Save(ctx context.Context, p *Person) error
    Update(ctx context.Context, p *Person) error
    Delete(ctx context.Context, id PersonID) error
}

// internal/redis/people_repository.go  (driven adapter)
type RedisPeopleRepository struct{ client *redis.Client }

var _ domain.PeopleRepository = (*RedisPeopleRepository)(nil)

// test double, same port
type TestPeopleRepository struct{ items map[domain.PersonID]*domain.Person }
```

**Benefits:** business logic doesn't leak into the UI, tests don't depend on the UI or a DB, and infrastructure can be swapped without vendor lock-in.
**Costs:** upfront effort, boilerplate, and it is harder for juniors. Don't follow it rigidly. For small services that will never change their DB or cloud it may not pay off.

## 4. Interfaces: idiomatic Go vs ports

**Accept interfaces, return structs.** The consumer defines the small interface it needs, close to where it is used. The implementer may not even know the interface exists.

```go
// db/products.go
type ProductRepository struct{ db *sql.DB }
func NewProductRepository(db *sql.DB) *ProductRepository { return &ProductRepository{db: db} }

// services.go
type ProductFinder interface {
    Find(ctx context.Context, id string) (*Product, error)
}
func NewService(finder ProductFinder) *Service { return &Service{finder: finder} }
```

**Ports are the exception.** They are larger contract interfaces, defined up front in `domain` or `application`, and the adapters are written afterwards to satisfy them. Both approaches give testable code, so choose deliberately.

**Always add a compile-time interface check** next to a contract implementation. Otherwise a broken contract only shows up at runtime, or when some distant line fails to compile.

```go
var _ application.App = (*Application)(nil)
var _ ddd.EventHandler[ddd.AggregateEvent] = (*MallHandlers[ddd.AggregateEvent])(nil)
```

**Narrow parameters to what is used.** A function that only subscribes takes `ddd.EventSubscriber`, not the whole dispatcher.

## 5. The monolith and the `Monolith` interface

`cmd/mallbots` creates or connects to all infrastructure and gives modules a narrow interface:

```go
// internal/monolith/monolith.go
type Monolith interface {
    Config() config.AppConfig
    DB() *sql.DB
    JS() nats.JetStreamContext
    Logger() zerolog.Logger
    Mux() *chi.Mux
    RPC() *grpc.Server
    Waiter() waiter.Waiter
}

type Module interface {
    Startup(ctx context.Context, mono Monolith) error
}
```

- Config lives in a typed struct with tags, e.g. ``NatsConfig struct { URL string `required:"true"`; Stream string `default:"mallbots"` }``.
- Only composition roots touch infrastructure accessors such as `mono.JS()` or `mono.DB()`. Business code never does.
- **Graceful shutdown:** run the servers in an `errgroup` and drain the broker connection when the context is cancelled (`nc.Drain()`, then wait for the closed handler) so in-flight messages finish.

## 6. The module composition root

Every module wires itself in the same order, so the code is "simple, predictable, and boring":

```go
func (Module) Startup(ctx context.Context, mono monolith.Monolith) error {
    // 1. setup Driven adapters
    reg := registry.New()
    if err := registrations(reg); err != nil { return err }
    if err := storespb.Registrations(reg); err != nil { return err }
    eventStream := am.NewEventStream(reg, jetstream.NewStream(mono.Config().Nats.Stream, mono.JS()))
    domainDispatcher := ddd.NewEventDispatcher[ddd.AggregateEvent]()
    aggregateStore := es.AggregateStoreWithMiddleware(
        pg.NewEventStore("stores.events", mono.DB(), reg),
        es.NewEventPublisher(domainDispatcher),
        pg.NewSnapshotStore("stores.snapshots", mono.DB(), reg),
    )
    stores := es.NewAggregateRepository[*domain.Store](domain.StoreAggregate, reg, aggregateStore)
    mall := postgres.NewMallRepository("stores.stores", mono.DB())

    // 2. setup application (decorated)
    var app application.App
    app = application.New(stores, mall, domainDispatcher)
    app = logging.LogApplicationAccess(app, mono.Logger())

    // 3. setup handlers (decorated)
    mallHandlers := logging.LogEventHandlerAccess[ddd.AggregateEvent](
        application.NewMallHandlers(mall), "Mall", mono.Logger())
    integrationEventHandlers := logging.LogEventHandlerAccess[ddd.AggregateEvent](
        application.NewIntegrationEventHandlers(eventStream), "IntegrationEvents", mono.Logger())

    // 4. setup Driver adapters
    if err := grpc.RegisterServer(ctx, app, mono.RPC()); err != nil { return err }
    if err := rest.RegisterGateway(ctx, mono.Mux(), mono.Config().Rpc.Address()); err != nil { return err }
    handlers.RegisterMallHandlers(mallHandlers, domainDispatcher)
    handlers.RegisterIntegrationEventHandlers(integrationEventHandlers, domainDispatcher)
    return nil
}
```

- Prefer **concrete values** at this level. This is the one place that knows about every implementation.
- **Mutual module dependencies** (for example Ordering ↔ Payments over gRPC) cause no compile-time cycle, because each module depends only on the other's `pb` package and receives a client adapter through its composition root.
- **DI tooling:** Google Wire (codegen) or Uber Dig (reflection). Adopt one only when manual wiring becomes unmanageable. A request-scoped container is needed for per-request transactions; see messaging.md §9.

## 7. Decorators

Add logging, metrics or tracing by wrapping interfaces, not by editing business code:

```go
type Application struct {
    application.App
    logger zerolog.Logger
}

var _ application.App = (*Application)(nil)

func LogApplicationAccess(app application.App, logger zerolog.Logger) Application {
    return Application{App: app, logger: logger}
}

func (a Application) RebrandStore(ctx context.Context, cmd commands.RebrandStore) (err error) {
    a.logger.Info().Msg("--> Stores.RebrandStore")
    defer func() { a.logger.Info().Err(err).Msg("<-- Stores.RebrandStore") }()
    return a.App.RebrandStore(ctx, cmd)
}
```

Use named results plus `defer` to log the outcome. Embedding the interface means you only override the methods you decorate.

## 8. Strategic DDD

DDD is mostly **not** code patterns. Most of it happens before any code is written, in collaboration with domain experts. Over-applying the tactical patterns is what makes DDD look over-engineered.

- **Ubiquitous language (UL).**
  - Every term has exactly one meaning inside a bounded context. Use the experts' words in type, function, variable and package names, tasks and bug reports.
  - If people start talking past each other about a term, the model is evolving, so meet again.
- **Bounded contexts.**
  - Draw them around business capabilities (order processing, store management, depot, payments).
  - Each context has its own model of shared nouns. "Product" means something different in store inventory, in order line items and in depot fulfillment, so **don't share one `Product` struct across modules**.
  - A context usually maps to a module or a service. Drawing boundaries is an art, not a science.
- **Subdomain types.**
  - *Core* (competitive advantage): give it the best people and the tactical DDD patterns.
  - *Supporting:* simple CRUD or off-the-shelf.
  - *Generic* (email, payments, reporting): buy or integrate.
  - Types can change over time.
- **Context map relationships:**
  - Open host service and event publisher are upstream.
  - Shared kernel, published language, partnership and separate ways sit in between.
  - Customer/supplier, conformist and **anticorruption layer** are downstream.
  - The map describes team and context relations. It does not dictate the implementation.
- **Model only what the problem needs.** Don't model "reality". Keep technical concerns (DB, IPC) out of the model.
- **Integration events are the published language** of a context. Internal domain events are private.

## 9. When not to use all of this

- Small, simple services that will never swap infrastructure: skip the full hexagon.
- Supporting or CRUD modules: no aggregates or event sourcing. Plain application services with repositories.
- Event-driven architecture is not the first tool to reach for. Apply the supporting patterns where they pay off, in moderation. You can build a big ball of mud with events just as easily as without them.
