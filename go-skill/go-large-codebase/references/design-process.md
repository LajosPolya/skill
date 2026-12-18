# Design process: from domain discovery to decisions

Use this when planning a new feature, module or service, before writing Go code. The flow is: **EventStorming** (find bounded contexts and the ubiquitous language), then **executable specifications** (BDD), then **architecture decisions** recorded as ADRs.

## 1. EventStorming

### Big Picture (the *what*, with no technology choices)
1. **Kick-off:** set the goal and the scope.
2. **Chaotic exploration:** everyone writes domain events (orange, **past tense**) on their own, for 1–2 hours at most. Throw nothing away.
3. **Enforce the timeline:** order the events into flows, happy path first and then unhappy branches. Use pivotal events, swim lanes, temporal milestones and chapter sorting.
4. **People and systems:** add actors and external systems.
5. **Explicit walk-through:** tell the story end to end, then narrate it in reverse to find gaps.
6. **Problems and opportunities:** mark hotspots and opportunity stickies.

**Sticky legend:**

| Element | Color | Meaning |
|---|---|---|
| Domain event | Orange | Something that happened (past tense) |
| Command | Blue | An intent or request |
| Policy | Lilac | "Whenever X, then Y" |
| Aggregate | Tan | A cluster of entities changed as a unit |
| External system | Pink | Third-party or other system |
| Data / read model | Green | Information needed for a decision |
| Actor | Yellow | Person or role |
| UI | White | Screen or interaction |

- Write **definitions** on stickies as you go (Store, Cart, Order, Shopping list ...). They become the ubiquitous language and therefore the names of Go types, functions and packages.
- Expect the model to change. In the MallBots workshop a "cart saved" event was removed, card pre-authorization was added, bots were given whole shopping lists, and the order process (not the depot) was made to decide when an order is complete.

### Finding bounded contexts
- Group the flows by business capability (Payments, Store Management, Kiosk Ordering, Order Processing, Depot, Notifications).
- Don't draw boundaries based on how much the storyteller happened to narrate.
- Classify each context as **core**, **supporting** or **generic**. Apply tactical DDD and design-level EventStorming **only to core contexts**. Supporting contexts get CRUD, and generic ones get third-party services.

### Design-level EventStorming (one core context)
Model the full chain **actor → command → aggregate → event → policy (→ command ...)**. A practical mapping onto code (this skill's suggestion, not spelled out in the book):
- commands become application command handlers;
- aggregates become domain types;
- events become domain or integration events;
- policies become event handlers or saga steps;
- read models become CQRS projections.

## 2. Executable specifications (BDD)

- Write scenarios that state **what** happens in domain language, not **how** (no UI clicks).
- Use Gherkin feature files run by **godog**. They serve as living documentation that non-developers can read and as acceptance tests in CI.

```gherkin
# /stores/features/create_store.feature
Feature: Creating Stores
  As a store owner
  I should be able to create new stores

  Scenario: Creating a store called "Waldorf Books"
    Given a valid store owner is logged in
    And no store called "Waldorf Books" exists
    When I create the store called "Waldorf Books"
    Then a store called "Waldorf Books" exists
```

```go
// /stores/stores_test.go
func InitializeScenario(ctx *godog.ScenarioContext) {
    ctx.Step(`^a valid store owner is logged in$`, aValidStoreOwner)
    ctx.Step(`^no store called "([^"]*)" exists$`, noStoreExists)
    ctx.Step(`^I create the store called "([^"]*)"$`, iCreateTheStore)
    ctx.Step(`^a store called "([^"]*)" exists$`, aStoreExists)
}
```

Keep the feature files in the repo and add the step implementations as development proceeds, so each spec validates that the feature was built as specified.

## 3. Architecture Decision Records (ADRs)

Keep an **immutable, numbered log** in the code repository using Michael Nygard's template (where exactly is up to you, e.g. under `/docs`):

```markdown
# {RecordNum}. {Title}

## Context
What is the issue that we're seeing that is motivating this decision or change?

## Decision
What is the change that we're proposing and/or doing?

## Status
Proposed, Accepted, Rejected, Superseded, Deprecated

## Consequences
What becomes easier or more difficult to do because of this change?
```

- Record every **significant** decision: language, cloud or infrastructure, architecture style (for example "use a modular monolith"), adopting DDD, event sourcing or a broker, and any non-standard solution.
- **Never edit the content of an accepted ADR.** Write a new one and only change the old record's status to *Superseded*.
- Typical first two ADRs: "Keep an architecture decision log" and "Use a modular monolith architecture".

## 4. Documenting the result

- Use AsyncAPI or EventCatalog for messages, and OpenAPI/Swagger (generated from gRPC through grpc-gateway) for synchronous APIs. See messaging.md §11.
- Keep the docs next to the code, in `/docs` or per module, so they evolve with it.
