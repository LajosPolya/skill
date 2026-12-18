---
name: go-large-codebase
description: Rules and patterns for writing well-structured, maintainable Go in large codebases (modular monoliths and microservices). Covers module/package layout, hexagonal (ports & adapters) architecture, DDD, composition roots and dependency injection, interfaces, domain and integration events, CQRS, event sourcing, async messaging, sagas, transactional outbox/inbox, and a layered testing strategy. Use when designing, writing, reviewing or refactoring Go services or modules, adding a module, aggregate, event, command or message handler, wiring dependencies, or writing Go tests in a multi-module Go codebase.
---

# Writing Go in a large codebase

Distilled from *Event-Driven Architecture in Golang* (Michael Stack, Packt). The running example is the "MallBots" modular monolith, with modules `baskets`, `stores`, `ordering`, `depot`, `customers`, `payments`, `notifications`, `search` and `cosec`.
Treat these as strong defaults. Domain-centric architecture is **"a rulebook, not a guidebook"**: follow the dependency rules strictly, and adapt everything else to the situation. Always follow the existing conventions of the repo you are working in when they conflict with this skill.

## How to use this skill

1. Apply the **Core rules** below to every Go change.
2. Load only the reference file that matches the task:

| Task | Read |
|---|---|
| New module, package layout, ports/adapters, composition root, DI, bounded contexts | [references/architecture.md](references/architecture.md) |
| Aggregates, entities, domain events, event sourcing, CQRS read models, snapshots | [references/domain-and-events.md](references/domain-and-events.md) |
| Cross-module communication, integration events, brokers, caches, sagas, outbox/inbox, transactions | [references/messaging.md](references/messaging.md) |
| Unit, integration, contract or end-to-end tests | [references/testing.md](references/testing.md) |
| Planning features, EventStorming, BDD specs, ADRs, API docs | [references/design-process.md](references/design-process.md) |

## Core rules

### Architecture
1. **Default to a modular monolith.**
   - Make one module per bounded context and extract modules into microservices only when you outgrow the monolith.
   - Modules talk to each other the same way they talk to any external system: through an interface plus an adapter.
2. **Screaming architecture.**
   - Top-level directories are named after business modules (`/baskets`, `/stores`), not technical layers (`/models`, `/controllers`, `/config`).
   - The other allowed root directories are `/cmd` (one subdirectory per binary), `/internal` (shared, non-public code), `/docs` and `/docker`.
3. **Dependency rule.** Source dependencies point inward only: adapters → application → domain.
   - The domain imports nothing from the application or adapters.
   - The application imports only the domain.
   - Interfaces (ports) are declared in the inner layer and implemented by the outer layer.
4. **Module privacy.**
   - Everything in a module lives under `<module>/internal/...` except its public API package `<module>/<module>pb` (protobuf messages, gRPC services, integration events, commands, name constants and `Registrations()`).
   - Other modules may import **only** `<module>pb`.
   - The compiler enforces `internal`, so rely on it.
5. **The monolith owns infrastructure.**
   - `cmd/<app>` creates the DB, the broker connection, the gRPC/HTTP servers, config and the logger, and hands them to modules through a small `Monolith` interface.
   - Modules never open their own infrastructure connections.
6. **Not every module needs DDD.** Use tactical DDD (aggregates, events, event sourcing) only in core, complex contexts. Simple or supporting modules can be plain CRUD. Re-evaluate once a module grows in complexity, not before.
7. **Each module owns its data.** Use a separate DB schema per module (`baskets.*`, `stores.*`). Never read or write another module's tables.

### Go idioms
- **Accept interfaces, return structs.**
  - Constructors return concrete pointers (`func NewX(...) *X`).
  - Consumers declare small interfaces where they use them.
  - Exception: hexagonal **ports** are larger contract interfaces, declared up front in `domain` or `application`.
- **Compile-time interface checks** go next to every implementation of a contract: `var _ domain.StoreRepository = (*StoreRepository)(nil)`.
- **Constructors for anything with embedded state.** Always use `NewStore(id)`. Never use a zero-value aggregate or event.
- **`context.Context` is the first parameter** of every port, handler and repository method. Port methods return `error` as the last result.
- **Functional options** (`...Option` as the last variadic parameter) instead of several constructor variants.
- **`XxxFunc` adapter types**, like `http.HandlerFunc`, so plain functions satisfy single-method interfaces.
- **Decorators** for cross-cutting concerns such as logging, e.g. `logging.LogApplicationAccess(app, logger)`. Don't put these concerns inline in business code.
- **Middleware chains** (Chain of Responsibility) to add behavior to stores and streams, e.g. publish-after-save, snapshots, outbox or inbox. Use them instead of adding optional dependencies and nil checks.
- **Generics only where they remove per-type duplication.** Good uses are event dispatchers, aggregate repositories, message streams and sagas. Don't build generic abstractions speculatively, and **don't DRY prematurely**.
- **Keep unexported what callers must not mutate**, e.g. event fields behind a private struct with option setters. Go scopes are per package, not per type.
- **Names come from the ubiquitous language** of the bounded context.
  - Commands are task-based and say what the user intends (`ChangeMailingAddress`, `RebrandStore`), not CRUD (`UpdateUser`).
  - Events are past-tense facts (`StoreCreated`, `ProductPriceIncreased`).
- **String identifiers are typed constants**, never inline literals. This applies to event, command and reply names (`StoreCreatedEvent = "stores.StoreCreated"`), aggregate names, and channels (`mallbots.stores.events.Store`, `mallbots.customers.commands`).
- **Errors:**
  - Wrap errors with context (`errors.Wrap(err, "scanning store")` or `fmt.Errorf("scanning store: %w", err)`).
  - Handle expected errors explicitly with `errors.Is`/`errors.As`, e.g. `sql.ErrNoRows` or a Postgres unique violation.
  - In an aggregate's `ApplyEvent` and `ApplySnapshot`, the type `switch` needs a `default` that returns an error, because silently ignoring an unknown payload corrupts state. Event handlers that switch on the event name may ignore events they don't handle (`return nil`).

### Composition root (`<module>/module.go`)
Wire every module in the same "simple, predictable, boring" order:
1. **Driven adapters:** registry, repositories, stores, streams, gRPC clients, dispatchers.
2. **Application:** inject the driven adapters and wrap it with decorators.
3. **Handlers:** domain, integration and command handlers, wrapped with decorators.
4. **Driver adapters:** the gRPC server, the REST gateway, and handler registrations with dispatchers and streams.

Inject concrete values through constructors. Bring in a DI container (or Wire or Dig) only when the graph is too large to keep straight by hand, or when you need request-scoped transactions (see messaging.md).

### Application layer (CQRS-style)
- An operation either **changes state (a command) or returns data (a query)**. Never both.
- Use a separate handler type per command and per query, exposed via an `App` interface that is made up of `Commands` and `Queries`.
- Every command handler has the same shape: **Load the aggregate → call a domain method → Save → publish its events.**
- Side effects such as notifications, invoicing or integration events are **not** coded into command handlers. The aggregate raises a domain event and separate handlers react. A handler named like `CreateOrderAndNotifyAndReward` is the smell to avoid.
- Read-heavy or complex queries are answered from **read models** (projections fed by events), not by bending the domain model.

### Events
| Kind | Scope | Handling | Versioning |
|---|---|---|---|
| Domain event | Inside one bounded context | Synchronous, in-process | Not persisted, so none needed |
| Event-sourced event | One aggregate's stream in the module DB | Synchronous | **Required**. Never change an existing event. |
| Integration event | Public, cross-module | Asynchronous via a broker | **Required**. It is a public contract. |

- **Never publish domain events or event-sourced events to other modules.**
  - Translate them into integration events defined in `<module>pb` (protobuf).
  - An integration event is standalone, carries the entity ID and all the data consumers need, and leaks no internals.
- Publish only the integration events other modules actually care about. Don't firehose every domain event.
- Never include data the module received from another domain in its own events.

### Reliability (distributed and async code)
- **Avoid dual writes.** One request writes to **one** transactional boundary.
  - Outgoing messages go into an **outbox** table in the same DB transaction.
  - A background processor then publishes them.
- **Assume at-least-once delivery.** Make consumers idempotent with an **inbox** table (dedupe on message ID inside the handler's transaction). Commit before you ack.
- **Ordering:** partition by entity ID. Prefer commutative delta events (`PriceIncreased` and `PriceDecreased` rather than `PriceSet`).
- **Multi-module workflows use sagas.**
  - Use choreography for a few simple steps.
  - Use an orchestrator (saga execution coordinator) for many steps or many compensations.
  - 2PC gives full ACID but holds prepared transactions open and scales poorly. Sagas drop isolation but can be long-lived and work without prepared transactions.

### Testing
- Use the pyramid: many fast **unit** tests, fewer **integration** tests, **contract** tests between modules and UIs, and a few **E2E** tests of critical business flows.
- Write unit tests as **table-driven** tests (a map keyed by case name plus `t.Run`) with **Arrange-Act-Assert**. Create mocks per case with mockery and testify.
- Integration tests start their own dependencies with **Testcontainers** and run behind a build tag, `//go:build integration`.

## Checklists

### Adding a module
- [ ] Create a top-level `/<module>` directory with `module.go` (composition root) and `generate.go` (`//go:generate` directives).
- [ ] Create `<module>pb/` for the public proto API (gRPC service, `events.proto`, commands and replies), name constants and `Registrations(reg)`.
- [ ] Create `internal/domain`, `internal/application`, and adapter packages (`internal/grpc`, `internal/rest`, `internal/postgres`, `internal/handlers`, `internal/logging`).
- [ ] Give the module its own DB schema, with schema-qualified table names passed in from the composition root.
- [ ] Register the module with the monolith. Infrastructure comes only from the `Monolith` interface.
- [ ] Write an ADR if this is a significant decision.

### Adding an aggregate behavior or domain event
- [ ] Create the aggregate via its constructor, which embeds the base aggregate (`ddd.Aggregate` or `es.Aggregate`).
- [ ] Add an event name constant `XxxEvent` and a payload struct that holds only the changed data, with no aggregate ID (that goes in metadata).
- [ ] The domain method validates invariants and then calls `AddEvent(...)`. With event sourcing, it **does not assign state**: `ApplyEvent` does.
- [ ] Add a `case` to `ApplyEvent`, keeping the `default` that returns an error. Register the payload type in the registry.
- [ ] Subscribe the handlers that need it (projections, integration-event publisher, notifications) in the composition root.

### Adding an integration event or command
- [ ] Add the proto message, the name constant, a `Key()` method, and an entry in `Registrations()`.
- [ ] On the producer, translate the domain event into the integration event in an integration-event handler (or the command handler) and publish it to the aggregate channel.
- [ ] On the consumer, register the producer's `Registrations(reg)`, add a handler that uses the payload's getters, and subscribe on the **stream** (with a group name for competing consumers).
- [ ] Commands go to one command channel per module. Handlers return `(ddd.Reply, error)`, where `nil, nil` means a generic success.
- [ ] Wrap the consumer in inbox middleware. On the producer, publish through the outbox stream.
- [ ] Document the event or command, e.g. in AsyncAPI or EventCatalog.

### Review checklist
- [ ] No import of another module's `internal`. No adapter types in `domain` or `application`.
- [ ] Interface checks exist for contract implementations. Constructors return structs.
- [ ] The command handler follows Load → domain → Save → publish and has no inline side effects.
- [ ] No query mutates state, and no command returns read data (other than IDs or replies).
- [ ] Existing persisted events, snapshot structs and integration events are unchanged. New versions were added instead.
- [ ] Errors are wrapped, expected errors handled explicitly, and `ApplyEvent`/`ApplySnapshot` switches have an erroring `default`.
- [ ] Message consumers are idempotent, and publishing goes through the outbox or the same transaction.
- [ ] The tests are table-driven, use fresh mocks per case, and tag slow tests.
