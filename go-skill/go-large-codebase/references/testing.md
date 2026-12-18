# Testing strategy for a large Go codebase

## Contents
1. Strategy and the test pyramid
2. Unit tests: table-driven, AAA, test doubles
3. Mocks with mockery + testify
4. Integration tests with Testcontainers and testify suites
5. Grouping and selecting tests
6. Contract tests (Pact)
7. End-to-end tests (godog)

---

## 1. Strategy and the test pyramid

```
            Manual / exploratory
               End-to-end            slow, fragile, high confidence
               Contract              fast, isolated, per API/message
               Component (optional)
               Integration           real dependency, critical paths
               Unit                  most tests, fast, no I/O
```

- The strategy has four core layers: **unit, integration, contract and E2E**. Component, load and manual tests are optional extras.
- The system under test (SUT) grows as you go up: a function, then a component plus one real dependency, then one API or message, then the whole application.
- Event-driven applications are no harder to test if you have a strategy and clear seams (ports).

## 2. Unit tests: table-driven, AAA, test doubles

- Unit tests are the bulk of the suite. They have **no I/O**, test one function or method, and **each case covers one path**.
- **Table-driven tests** (popularised in Go by Dave Cheney). Use a map keyed by case name. If you use a slice, add a `name` field.
- **Arrange, Act, Assert** (Given/When/Then). A test that does more than one thing becomes obvious.

**Test doubles:**

| Double | Behavior | Use when |
|---|---|---|
| Fake | A working lightweight implementation (in-memory repo) | The interaction doesn't matter |
| Stub | Returns canned responses | The interaction doesn't matter |
| Spy | Records the calls it receives | You need to inspect what was called |
| Mock | Pre-programmed expectations, verified automatically | Inputs and outputs of the interaction matter |

## 3. Mocks with mockery + testify

Generate mocks next to the interfaces, one `generate.go` per module:

```go
// baskets/generate.go
package baskets

//go:generate mockery --all --inpackage --case underscore
```

This produces, for example, `internal/domain/mock_basket_repository.go` containing `MockBasketRepository` and `NewMockBasketRepository(t)`. Keep doubles next to their interfaces with a predictable prefix or suffix.

```go
// baskets/internal/application/application_test.go
func TestApplication_AddItem(t *testing.T) {
    product := &domain.Product{ID: "product-id", StoreID: "store-id", Name: "product-name", Price: 10.00}
    store := &domain.Store{ID: "store-id", Name: "store-name"}

    type mocks struct {
        baskets   *domain.MockBasketRepository
        stores    *domain.MockStoreRepository
        products  *domain.MockProductRepository
        publisher *ddd.MockEventPublisher[ddd.Event]
    }
    type args struct {
        ctx context.Context
        add AddItem
    }
    tests := map[string]struct {
        args    args
        on      func(f mocks)
        wantErr bool
    }{
        "NoBasket": {
            args: args{ctx: context.Background(), add: AddItem{ID: "basket-id", ProductID: "product-id", Quantity: 1}},
            on: func(f mocks) {
                f.baskets.On("Load", context.Background(), "basket-id").Return(nil, fmt.Errorf("no basket"))
            },
            wantErr: true,
        },
        "Success": {
            args: args{ctx: context.Background(), add: AddItem{ID: "basket-id", ProductID: "product-id", Quantity: 1}},
            on: func(f mocks) {
                f.baskets.On("Load", context.Background(), "basket-id").Return(domain.NewBasket("basket-id"), nil)
                f.products.On("Find", context.Background(), "product-id").Return(product, nil)
                f.stores.On("Find", context.Background(), "store-id").Return(store, nil)
                f.baskets.On("Save", context.Background(), mock.AnythingOfType("*domain.Basket")).Return(nil)
            },
        },
        // "NoProduct", "NoStore", "SaveFailed", ...
    }
    for name, tc := range tests {
        t.Run(name, func(t *testing.T) {
            // Arrange
            m := mocks{
                baskets:   domain.NewMockBasketRepository(t),
                stores:    domain.NewMockStoreRepository(t),
                products:  domain.NewMockProductRepository(t),
                publisher: ddd.NewMockEventPublisher[ddd.Event](t),
            }
            if tc.on != nil { tc.on(m) }
            a := New(m.baskets, m.stores, m.products, m.publisher)

            // Act
            err := a.AddItem(tc.args.ctx, tc.args.add)

            // Assert
            if (err != nil) != tc.wantErr {
                t.Errorf("AddItem() error = %v, wantErr %v", err, tc.wantErr)
            }
        })
    }
}
```

- **Create mocks fresh for each case.** Constructors that take `t` assert expectations automatically on cleanup, and any unexpected call fails the test.
- Put **concrete mock types** in the `mocks` struct, not interfaces, so `.On(...)` is available.
- Use an `on func(f mocks)` field per case to configure only what that path needs.

## 4. Integration tests with Testcontainers and testify suites

- **Don't assume anything about the developer's machine.** The test brings its own dependencies.
- A `test.docker-compose.yml` works, but it has to be started by hand, is fragile and is slow to reset.
- **Prefer Testcontainers-Go.** Containers start and stop from test code, and every run is pristine.

```go
//go:build integration

package postgres

type productCacheSuite struct {
    suite.Suite
    container testcontainers.Container
    db        *sql.DB
    mock      *domain.MockProductRepository
    repo      ProductCacheRepository
}

func TestProductCacheRepository(t *testing.T) {
    suite.Run(t, &productCacheSuite{})
}

func (s *productCacheSuite) SetupSuite() {
    // credentials are masked in the book; use your local test values
    const dbUrl = "postgres://<user>:<pass>@localhost:%s/mallbots"
    var err error
    s.container, err = testcontainers.GenericContainer(ctx, testcontainers.GenericContainerRequest{
        ContainerRequest: testcontainers.ContainerRequest{
            Image:        "postgres:12-alpine",
            ExposedPorts: []string{"5432/tcp"},
            Env:          map[string]string{"POSTGRES_PASSWORD": "<pass>"},
            Mounts: []testcontainers.ContainerMount{
                testcontainers.BindMount(initDir, "/docker-entrypoint-initdb.d"), // DB init scripts
            },
            WaitingFor: wait.ForSQL("5432/tcp", "pgx", func(port nat.Port) string {
                return fmt.Sprintf(dbUrl, port.Port())
            }).Timeout(5 * time.Second),
        },
        Started: true,
    })
    if err != nil { s.T().Fatal(err) }
    // ... then open s.db against the container (not shown in the book)
}

func (s *productCacheSuite) SetupTest() {               // fresh doubles per test
    s.mock = domain.NewMockProductRepository(s.T())
    s.repo = NewProductCacheRepository("baskets.products_cache", s.db, s.mock)
}

func (s *productCacheSuite) TearDownTest() {            // order-independent tests
    _, err := s.db.ExecContext(context.Background(), "TRUNCATE baskets.products_cache")
    if err != nil { s.T().Fatal(err) }
}

func (s *productCacheSuite) TearDownSuite() {           // reverse order of setup
    if err := s.db.Close(); err != nil { s.T().Fatal(err) }
    if err := s.container.Terminate(context.Background()); err != nil { s.T().Fatal(err) }
}

func (s *productCacheSuite) TestPCR_Rebrand() {
    // Arrange
    _, err := s.db.Exec("INSERT ...") // seed a product row
    s.NoError(err)
    // Act
    s.NoError(s.repo.Rebrand(context.Background(), "product-id", "new-name"))
    // Assert
    row := s.db.QueryRow("SELECT name FROM baskets.products_cache WHERE id = 'product-id'")
    var name string
    s.NoError(row.Scan(&name))
    s.Equal("new-name", name)
}
```

- Test one component against a **real** dependency, mocking the others. Covering only the critical paths is acceptable.

## 5. Grouping and selecting tests

| Technique | How | Notes |
|---|---|---|
| Path / `-run` | `go test ./baskets/internal/application -run "RemoveItem/NoProduct$"` | Ad hoc |
| **Build tags** | First line `//go:build integration`, then a blank line. Run `go test -tags integration ./...` | No space after `//`. Untagged runs silently skip the file. Combine with `//go:build integration \|\| database`. Keep the expressions simple. |
| `-short` | `if testing.Short() { t.Skip(...) }` | Only two groups, and long tests run by default |

These can be combined. A typical CI setup is unit tests on every push, `-tags integration` in a separate job, and contract and E2E tests in a pipeline stage.

## 6. Contract tests (Pact)

**Why:** integration tests across modules pull in too much (real dependencies, other teams, other release schedules). Contract tests check only the API or message shape, in isolation, and run at unit-test speed.

**Consumer-driven contract testing (CDCT):**
1. **Consumer tests** send real requests to a Pact mock provider and generate a contract file (for example `baskets-ui-baskets-api.json`).
   - Assert **only the fields the consumer uses**, using matchers like `like` rather than exact values.
2. **Provider verification** replays the contract against the real provider, which uses test doubles for its own dependencies, and compares the responses.
3. A **Pact Broker** (self-hosted or pactflow.io) shares contracts and verification results. CI can block deploys on a broken contract. Teams still need to talk.

**REST provider verification** (`/baskets/internal/rest/gateway_contract_test.go`):

```go
verifier := provider.NewVerifier()
err := verifier.VerifyProvider(t, provider.VerifyRequest{
    Provider:                   "baskets-api",
    ProviderBaseURL:            "http://127.0.0.1:9090",
    ProviderVersion:            "1.0.0",
    BrokerURL:                  "http://127.0.0.1:9292",
    PublishVerificationResults: true,
    StateHandlers: map[string]models.StateHandler{
        "a basket exists": func(setup bool, s models.ProviderState) (models.ProviderStateResponse, error) {
            // populate the fakes from s.Parameters ("id", "custid", "status")
            return nil, nil
        },
    },
})
```

Document the provider states you support (`given('a basket exists', {id})`), because a missing state fails verification.

**Message contracts.** Pact matchers require JSON, so serialize payloads as JSON in these tests.
- Consumer side (`/baskets/internal/handlers/integration_event_contract_test.go`): use `AddAsynchronousMessage().GivenWithParameter(...).ExpectsToReceive("a StoreCreated message").WithMetadata(...).WithJSONContent(...).AsType(&rawEvent{}).ConsumedBy(fn).Verify(t)`. The consumer function deserializes through a registry built with a JSON serde and calls the real handlers, which are wired with mocks.
- Provider side (`/stores/internal/handlers/domain_events_contract_test.go`): no port is needed. For each expected message description, run the **real application command** with fakes and a fake message publisher, take `publisher.Last()`, and return it with its `subject` metadata. This proves that real flows emit the right messages on the right channels.

## 7. End-to-end tests (godog)

- E2E tests cover the whole running application with **no test doubles**. They are slow and fragile, but they give stakeholders confidence.
- Put the feature files and other E2E files under `/testing/e2e`, and run them from a `TestEndToEnd` function with **godog** (the official Cucumber library for Go). Install the tools with `make install-tools`.
- Generate REST clients from the swagger specs in each module's `generate.go`:
  ```go
  //go:generate swagger generate client -q -f ./internal/rest/api.swagger.json -c storesclient -m storesclient/models --with-flatten=remove-unused
  ```

```gherkin
Feature: Register Customer
  Scenario: Registering a new customer
    Given no customer named "John Smith" exists
    When I register a new customer as "John Smith"
    Then I expect the request to succeed
    And expect a customer named "John Smith" to exist
```

```go
func iRegisterANewCustomerAs(name string) error { /* call the generated REST client */ }

// ctx is a *godog.ScenarioContext
ctx.Step(`^I register a new customer as "([^"]*)"$`, iRegisterANewCustomerAs)
```

- Steps are regexes, and each capture group becomes a function parameter. Steps can be methods on a struct that holds scenario state. Docstrings and tables are supported.
- **What to cover:** the critical business flows first, with several scenarios per flow. Don't try to cover everything, and leave flows that are hard to automate to manual testers.
- Write scenarios in domain language: *what* happens, not *how* (no "click the button").
