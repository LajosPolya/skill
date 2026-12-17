# Clean Code heuristics — reference

**Source.** Robert C. Martin, *Clean Code* (Prentice Hall, 2008).
- **Part 1** is chapter 17's coded catalog.
- **Part 2** covers what chapters 2–12 add to it.
- Concurrency (chapter 13 and Appendix A) is in [concurrency.md](concurrency.md).

Several chapters have guest authors: Tim Ottinger (ch. 2), Michael Feathers (7), James Grenning (8), Jeff Langr (co-author of 10; 12), Kevin Dean Wampler (11), and Brett L. Schuchert (13, Appendix A).

**Adaptation.** Everything is paraphrased and adapted to this repo: Kotlin + Spring WebFlux + R2DBC in `api/`, React 19 + TypeScript + MUI in `ui/`, and Flyway SQL in `api/database/sql/`. Page numbers such as 45A refer to the book.

**Format.** Each entry gives the rule, then **Look for** (signals in this stack), **Fix**, and **Don't flag** (where it doesn't apply). Cite Part 1 items by code (`G5`) and Part 2 items by chapter and section (`Ch7 Don't return null`).

# Part 1 — Chapter 17, "Smells and Heuristics"

## Comments

**C1 Inappropriate information** — Comments are for technical notes about the code. Change logs, dates, informal bylines, and ticket history belong in git and the issue tracker.
- Look for: `// changed by …`, dated change notes, "added by" bylines, ticket numbers with no technical content.
- Fix: delete; the commit message or the issue is the right home.
- Don't flag: a short copyright or license header required by policy, provided it points to `LICENSE` rather than pasting the terms (Ch4, 55A).

**C2 Obsolete comment** — A comment that no longer matches the code actively misleads. Some comments are wrong from the day they're written: an imprecise claim about behavior misleads just as much (Ch4, 63A).
- Look for:
  - comments naming parameters, fields, or behavior that no longer exist;
  - KDoc/TSDoc that contradicts the signature;
  - claims about behavior the code doesn't honor ("returns as soon as …");
  - "for now, until X" notes where X has already happened.
- Fix: correct it or delete it now.

**C3 Redundant comment** — It says nothing the code doesn't already say.
- Look for: `// get bills` above `getBills()`; `@param id the id`; `{/* Submit button */}` above `<Button type="submit">`; doc comments on every field or function because a rule demands them (Ch4, 63A).
- Fix: delete.
- Don't flag the comments the book defends (Ch4, 55A–59A, 65A, 74A):
  - the intent behind a decision;
  - a warning of non-obvious consequences;
  - amplification of something that looks trivial but isn't;
  - a note on a regex or data format;
  - the reason an error is deliberately swallowed (`onErrorResume { Mono.empty() }`, an empty `catch`);
  - an overview of an algorithm, or the rationale for it;
  - public-API docs that add units, invariants, or edge cases.

**C4 Poorly written comment** — A comment worth keeping is worth writing well: short, precise, grammatical, not stating the obvious. If you have to read another module to understand it, it has failed (Ch4, 60A).
- Fix: tighten it, or replace it with a better name (N1) and delete it.

**C5 Commented-out code** — It rots at once, and nobody dares delete it.
- Look for: commented-out Kotlin statements, `{/* <OldComponent /> */}` in JSX, disabled blocks in scripts.
- Fix: delete; git remembers.
- Don't flag: applied Flyway migrations (they can't be edited) or examples inside real documentation. Both exceptions are this repo's; the book allows none.

## Environment

**E1 Build requires more than one step** — After checkout, building should take one obvious command.
- Look for: README sequences of manual commands, scripts that rely on undocumented local state, artifacts you have to fetch by hand.
- Fix: wrap the sequence in one script or Gradle/npm task and document that single command.

**E2 Tests require more than one step** — Running every test should take one command.
- Look for: tests that need manual DB setup or undocumented env vars; a UI suite that only runs in watch mode.
- Fix: one command per suite (`./gradlew test`; `CI=true npm test`). Needing Docker for Testcontainers is fine as long as it is documented.

## Functions

**F1 Too many arguments** — Zero arguments is best, then one, then two. Avoid three where possible; more than three needs a very special justification, and should be avoided even then (Ch3, 40A).
- Look for:
  - four or more parameters, or three where a parameter object would name a concept;
  - several parameters of the same type, which are easy to transpose (`vote(citizenId: Long, billId: Long, selectionId: Long)`);
  - components with long lists of unrelated props.
- Fix (Ch3, 42A–43A):
  - a parameter object (data class, props type) that names the concept;
  - a method or extension function on one of the arguments;
  - a class that takes some of the arguments in its constructor.
  
  Named arguments or `@JvmInline value class` ids remove the transposition risk.
- Don't flag:
  - a natural pair that forms one value, such as a range's start and end (Ch3, 42A);
  - data class, DTO, and entity constructors (they are records, not behavior);
  - Spring handler parameters bound from the request, though four or more `@RequestParam`s often want a request object.
- Never shorten a signature by moving arguments into fields of a singleton bean: those fields are shared by concurrent requests (concurrency.md, CON2).

**F2 Output arguments** — Readers expect arguments to be inputs. If something must change, it should be the receiver (Ch3, 45A).
- Look for: functions that fill a passed-in `MutableList`, `MutableMap`, or entity; React code that mutates a state array or object and then calls the setter.
- Fix: return the result (`copy()` for data classes, new arrays/objects in TS). Mutate only the receiver.

**F3 Flag arguments** — A boolean parameter announces that the function does two things.
- Look for: `fun find(includeDeleted: Boolean)`; boolean props that swap whole UI branches (`<PolicyForm isEdit />`).
- Fix: two well-named functions or components that share private helpers. Kotlin named arguments make call sites readable, but the function still does two things.
- Don't flag: booleans that are data (`isVerified` on a DTO) or simple presentational toggles (`disabled`, `fullWidth`). In fix mode, a flag that many callers already pass can stay when removing it would widen the refactor beyond its scope; the book does the same (Ch3, 41A).

**F4 Dead function** — Functions nobody calls should go.
- Look for: private or internal functions with no callers; exported TS functions that nothing imports.
- Fix: delete after a repo-wide usage search. Endpoints are called from the UI by URL string, and Spring, Jackson, and MapStruct find code reflectively.

## General

**G1 Multiple languages in one source file** — Minimize how many languages a file mixes, and how much of each.
- Look for: long SQL assembled by string concatenation in Kotlin; JSON or HTML blobs in strings; large inline `sx={{…}}` style objects in TSX.
- Fix: one SQL string per query with bound parameters (`DatabaseClient.sql(…).bind(…)`); move large style objects into `styled` components or named constants.
- Don't flag: Spring Data `@Query` annotations (the framework's standard place for SQL); small `sx` props.

**G2 Obvious behavior is unimplemented** — A function or class should do what its name leads a reader to expect (the principle of least surprise).
- Look for: a lookup that unexpectedly cares about case or whitespace; a delete that silently ignores unknown ids where callers expect a 404; a parser that rejects obvious variants of its input.
- Fix: implement the expected behavior, or rename so the name stops promising it. If that changes behavior, report it as a possible bug.

**G3 Incorrect behavior at the boundaries** — Intuition is not proof. Find every boundary and corner case and test it.
- Look for: pagination at page 0, the last page, and size 0; empty lists; absent values (`Mono.empty()`, `null`, `undefined`); time-zone and day boundaries; a deadline exactly equal to now.
- Fix: boundary tests (T5). Behavior fixes go under "Possible bugs".

**G4 Overridden safeties** — Switching off a safety mechanism to get past an inconvenience trades a small delay for a large risk.
- Look for, Kotlin: `!!`, unchecked `as` casts, `@Suppress` (including `ktlint:` rule suppressions), `lateinit` used to dodge initialization order, `@Disabled` tests.
- Look for, TS: `as any`, `: any`, `@ts-ignore` or `@ts-expect-error` without a reason, `// eslint-disable-next-line react-hooks/exhaustive-deps`, `it.skip`/`xit`.
- Look for, process: `--no-verify` to skip hooks; Flyway `repair` or `validateOnMigrate=false` to get past a checksum error.
- Fix: address the cause. For `exhaustive-deps`, move the function into the effect or wrap it in `useCallback` — but check that this doesn't change when the effect runs.
- Check the receiver type before anything else: `!!` on a type that is already non-null does nothing. That is G12 clutter, not the idiom below.
- Don't flag one by one:
  - `entity.id!!` on persisted R2DBC entities is a known idiom (`@Id val id: Long? = null` is null only before insert). Report it once as a pattern, and propose a named accessor only if it clarifies.
  - Where `catch (err: any)` is the established pattern, it falls under G24: mention it once at most.
  - In test doubles a cast is sometimes the least-bad option, though `jest.spyOn(global, 'fetch')` usually beats `(global as any).fetch = …`.

**G5 Duplication** — One of the book's most important rules. Chapter 12 calls duplication the chief enemy of good design, and ranks removing it second only to passing tests (172A–173A).
- Look for:
  - copy-pasted blocks across services, controllers, or components;
  - the same `when`/`switch` on one enum in several places;
  - parallel algorithms that differ only in details;
  - fetch → loading → error boilerplate repeated across React components;
  - identical test setup copied between files;
  - duplicated implementation: a value stored or computed twice when one copy could be derived from the other, such as a field kept in sync with a computation, or React state that mirrors props or other state through a `useEffect` (Ch12, 173A).
- Fix:
  - Extract a function, extension function, custom hook, or component. Make near-duplicates identical first, then extract. Extract even a few lines, then ask whether the helper belongs in another class (Ch12, 173A–174A).
  - Derive rather than store twice: a computed `val`, or compute during render.
  - Move repeated `when`s into the enum or a sealed type (G23).
  - For parallel algorithms, the book uses Template Method or Strategy. In Kotlin a function parameter, an injected strategy, or a sealed type is usually lighter. In React use composition (props, children, hooks), never component inheritance.
- Don't flag: coincidental similarity — code that looks alike today but encodes different knowledge and changes for different reasons (ch. 10's single-reason-to-change test, 138A). Merging it couples the two. This carve-out is the skill's judgment; the book itself pushes toward removing even small repeats.

**G6 Code at the wrong level of abstraction** — Keep high-level concepts and low-level details in separate containers (base vs. derived types, layers, modules, files), and make the separation complete.
- Look for: an interface exposing something only some implementations can honor; controllers doing persistence or business logic; services building HTTP-specific responses; page components full of low-level parsing and formatting helpers.
- Fix: move the detail down, into a sub-interface, service, repository, utility module, or hook. A placeholder implementation ("just return 0") doesn't fix a misplaced abstraction; it hides it.

**G7 Base classes depending on their derivatives** — A base type shouldn't know its subtypes.
- Look for: an abstract class or interface that references or switches on its implementations.
- Don't flag: Kotlin `sealed` hierarchies — closed by design, shipped together, and exhaustively checked by `when`.

**G8 Too much information** — Keep interfaces small and tight. Hide data, helpers, constants, and temporaries.
- Look for:
  - classes with many public functions or mutable public properties;
  - public `var`s or exposed mutable collections on classes that also have behavior — the Kotlin form of reflexive getters and setters (Ch6, 93A–95A);
  - services exposing internal helpers;
  - modules that export everything;
  - components with very wide prop lists.
- Fix: make it `private`/`internal`, stop exporting it, narrow the interface. Widen visibility for a test only as a last resort (Ch10, 136A); in Kotlin the nearest tool is `internal`.

**G9 Dead code** — Code that can't run: impossible `if` branches, `catch` blocks for exceptions that can't be thrown, `else` arms for states that can't occur, unused utilities.
- Fix: delete, after the usage search.

**G10 Vertical separation** — Define things close to where they're used.
- Look for: locals declared far above their first use; private functions far from their first caller; a constant at the top of a long component file that is used once at the bottom.
- Fix: declare locals just before use; put private functions just below their first caller. In React:
  - hooks must be called unconditionally at the component's top level, before any early return (rules of hooks);
  - helpers used by one component sit next to it. Check which side the codebase uses before flagging (G24).

**G11 Inconsistency** — Do similar things the same way everywhere.
- Look for: one concept with several names across files; controllers that handle errors in different styles; some services signalling "not found" with `ResourceNotFoundException` and others with an empty result.
- Fix: adopt the dominant existing convention.

**G12 Clutter** — Anything that adds nothing: empty constructors, unused variables or parameters, no-op overrides, comments with no information.
- Fix: delete. (Unused imports belong to ktlint and organize-imports.)

**G13 Artificial coupling** — Don't put general-purpose things inside specific modules just because it was convenient at the time.
- Look for: general enums or utilities nested in one feature's class; shared helpers exported from a page component file.
- Fix: move them to the package or module where they belong.

**G14 Feature envy** — A method that mostly manipulates another object's data wants to live in that object.
- Look for: service code that pulls several fields out of a value type or domain object to compute something about it.
- Fix: move the computation onto that type, or into a Kotlin extension function beside it.
- Don't flag:
  - mappers and display code — MapStruct mappers and formatters are supposed to read other objects, and pushing presentation into entities would be worse;
  - business rules kept off persistence entities. Entities mirror tables and are data structures, so rules such as voting windows or permissions belong in services or in an extension function beside the entity. A small derived read-only property is fine (Ch6 Active Record, 101A).

**G15 Selector arguments** — Any argument (boolean, enum, int) that selects behavior merges several functions into one.
- Look for: `calculate(type: CalcType)` with a `when` inside choosing entirely different logic.
- Fix: separate functions, or polymorphism.

**G16 Obscured intent** — Dense expressions, abbreviations, Hungarian notation, and magic numbers hide meaning.
- Fix: explaining variables (G19), named constants (G25), extracted functions.

**G17 Misplaced responsibility** — Put code where a reader would look for it.
- Look for: business rules in controllers or React components; a function whose name gives no hint of work it does (a `save` that also recomputes totals).
- Fix: move it, or rename it to reveal the work (`saveAndRecomputeTotals`).

**G18 Inappropriate static** — Prefer instance methods; the book's default is "when in doubt, make the function nonstatic". Keep a function static only if there is no chance you'll want it to behave polymorphically. In this stack, wanting injection or a test double counts too.
- Look for: logic in Kotlin `object`s or `companion object`s that depends on configuration, I/O, or the clock and is called directly instead of through an injected bean.
- Fix: make it a Spring bean (or a plain class) and inject it.
- Don't flag: pure top-level functions of their arguments — formatting, math, parsing.

**G19 Use explanatory variables** — Break calculations into named intermediate values. It is hard to overdo this.
- Look for: long chained expressions; regex group indexes; nested ternaries; `Mono.zip` results read as `it.t1`, `it.t2`.
- Fix: name the intermediate values; destructure tuples (`.map { (bill, votes) -> … }`).

**G20 Function names should say what they do** — If you have to read the body to know what a call does, rename it.
- Look for: `process()`, `handle()`, an `update(x)` that also creates, a `get…` that writes.
- Fix: name the exact effect (`createOrUpdateVote`, `daysUntilClose`).

**G21 Understand the algorithm** — Passing the tests is not the same as knowing the code is correct. A tangle of special-case `if`s and flags usually means it was poked at until it "worked".
- Fix: refactor until the algorithm is obvious. If it still isn't clear, flag it rather than guess.

**G22 Make logical dependencies physical** — If a module relies on an assumption about another module, it should ask that module explicitly.
- Look for: UI code that assumes the API's default page size instead of sending `size` or reading it from `PageDto`; a TS union that silently mirrors a Kotlin enum; hard-coded lengths that must match DB column sizes.
- Fix: pass the value explicitly or read it from its source. Where a mirror is unavoidable (TS ↔ Kotlin enums), keep both copies in obvious places and cross-reference them.

**G23 Prefer polymorphism to if/else or switch/case** — The "one switch" rule: at most one switch for a given kind of selection, and it should create polymorphic objects that everything else uses.
- Look for: the same `when (status)` or `switch (role)` repeated across files.
- Fix: put the behavior on the enum (properties or per-entry functions) or on a `sealed interface` hierarchy; in TS, a `Record<Status, …>` lookup.
- Don't flag:
  - a single exhaustive `when` over a sealed type or enum in one place (a mapper, factory, or converter);
  - code where new operations are more likely than new variants. There, functions over data are the better design (Ch6 Data/Object anti-symmetry, 95A–97A).
  
  Kotlin's exhaustive `when` over sealed types and enums, and TS unions with a `never` check, make adding a variant compiler-guided. That removes much of the cost the book assumes.

**G24 Follow standard conventions** — Every team should follow a coding standard based on common industry norms. The team's code itself should provide the examples, so no separate document is needed; here that means the existing code is the standard.
- In this repo:
  - ktlint for Kotlin style (no wildcard imports);
  - Prettier with organize-imports for TS/TSX;
  - Spring Data naming (`*RepositoryCustom` / `*RepositoryCustomImpl`);
  - Flyway naming (`V<n>__<description>.sql`);
  - a `*.test.tsx` next to each component.
- Members go in one predictable place (Ch5, 81A; Ch10, 136A). Kotlin's convention is properties and `init` blocks, then secondary constructors, then functions, with the companion object last. In React components, state and refs come before the handlers that use them.
- Fix: conform. Don't relitigate a convention inside a review.

**G25 Replace magic numbers with named constants** — This covers any token whose meaning isn't self-evident, strings included.
- Look for: page sizes, limits, timeouts; role and status strings (`"ADMIN"`, `"PASSED"`); route paths and API URLs repeated across components; unexplained ids and names in test assertions.
- Fix: named constants in the owning module; enums or union types; one routes/API-paths module in `ui/`.
- Don't flag: self-explanatory literals in obvious formulas (`* 100` for a percentage, `0` as a start index, `+ 1` for "next").

**G26 Be precise** — Make each decision deliberately, know why, and handle its exceptions.
- Look for:
  - `first()` where several rows could match, or `firstOrNull()` where exactly one must exist;
  - floating point for money or tallies;
  - check-then-act races ("has this citizen voted?" then insert) without a unique constraint and duplicate-key handling;
  - an unhandled `Mono.empty()`;
  - `.subscribe()` inside a request handler (errors vanish) or `.block()` in WebFlux;
  - unhandled promise rejections;
  - `useEffect` fetches without cancellation that can set stale state;
  - over-specific types (`MutableList` or `ArrayList` where `List` will do).
- Fix: make the decision explicit. Anything that changes behavior goes under "Possible bugs". concurrency.md covers races and blocking in depth.

**G27 Structure over convention** — Enforce design decisions with types, not with naming habits.
- Fix: sealed types, abstract members, exhaustive `when`, TS discriminated unions with a `never` check — instead of "remember to handle every case".

**G28 Encapsulate conditionals** — Give compound boolean logic a name.
- Look for: `if (policy.isPublished && !policy.isExpired && citizen.role != Role.ADMIN)`.
- Fix: `if (canComment(policy, citizen))`, via a function or a well-named `val`/`const`.

**G29 Avoid negative conditionals** — Positive conditions are easier to read.
- Look for: `!isNotX`, `shouldNotX` names, an `if (!x) … else …` whose `else` is the main path.
- Fix: invert the name or swap the branches.

**G30 Functions should do one thing** — A function with sections (loop, filter, act) does several things. Test: if you can extract a function whose name is more than a restatement of its code, the original was doing more than one thing. Stop once extractions would only restate the code (Ch3, 36A).
- Look for, Kotlin: service functions that validate, load, transform, persist, and map to a DTO in one body.
- Look for, React: components that fetch data, manage form state, transform data, and render several sections.
- Look for, both: branch bodies longer than a line or two, and control flow nested deeper than two levels (Ch3, 35A). Count `if`/`when`/loops and nested `flatMap` lambdas, not JSX depth.
- Fix: extract named steps. In React, extract a custom hook for data and state, and subcomponents for render sections.
- Don't flag:
  - a short Reactor pipeline whose operators each do one obvious thing — the pipeline is the one thing;
  - early returns and guard clauses (`?: return`, `if (loading) return <Spinner />`). In small functions an extra `return`, `break`, or `continue` is fine (Ch3, 48A–49A). In React, every hook call must still come before the first early return.

**G31 Hidden temporal couplings** — If calls must happen in a particular order, make the order unavoidable.
- Look for: an `init()` or `load()` that must run before other methods; Reactor `doOnNext` side effects that later operators silently depend on; React effects that rely on another effect having run first.
- Fix: a "bucket brigade" — each step returns what the next one needs (thread the value through `flatMap` instead of stashing it in a field).

**G32 Don't be arbitrary** — Have a reason for the structure, and let the structure communicate it.
- Look for: public classes nested inside unrelated classes; files in a package they don't belong to.
- Fix: move them to where the convention says (top level, the right package).

**G33 Encapsulate boundary conditions** — Keep `+1`/`-1` adjustments and edge handling in one named place.
- Look for: `page + 1`, `size - 1`, `index + 1 < list.size` repeated on several lines.
- Fix: `val nextPage = page + 1`, or a helper such as `isLastPage(page)`.

**G34 Functions should descend only one level of abstraction** — Every statement in a function should sit one level below the operation its name describes. Arguably the hardest heuristic to apply.
- Look for: a handler mixing domain decisions with string formatting, header manipulation, or SQL; a component mixing page layout with date math or URL building.
- Fix: extract the lower level into well-named helpers or modules. Separating one level often uncovers another; iterate.

**G35 Keep configurable data at high levels** — Defaults and configuration belong at the top of the system and are passed down, not buried in low-level code.
- Look for: URLs, page sizes, limits, timeouts, and feature flags hard-coded in services, repositories, or components.
- Fix: `application.yml` with `@ConfigurationProperties` or `@Value` in `api/`; `REACT_APP_*` env vars or one config module in `ui/`.

**G36 Avoid transitive navigation** — The Law of Demeter: a method should call methods only on its own object, objects it creates, its arguments, and its fields — not on objects those calls return. It governs objects with behavior; plain data structures are exempt (Ch6, 97A–98A).
- Look for: chains through behavior-bearing collaborators (`policyService.repository.findById(id)`, `api.client.http.get(…)`); callers that know the system's navigation map.
- Fix: tell, don't ask. Work out why the caller wanted the inner object, and move that work into the immediate collaborator (Ch6, 99A–100A) instead of adding pass-through getters.
- Don't flag: property paths through data classes, DTOs, and JSON objects — that is field access, not a Demeter breach (Ch6, 98A). Still flag the `!!`s along such a path (G4), and the same deep path repeated in many places (G5, G22). Reactor operator chains, Kotlin collection pipelines, builders, and DSLs aren't train wrecks either.

## Language-specific (Java in the book; adapted)

**J1 Avoid long import lists by using wildcards** — *Overridden here.* ktlint forbids wildcard imports and organize-imports manages TS imports, and G24 wins. Don't report import lists. A very long one does hint that the file has too many responsibilities (G30, Ch10).

**J2 Don't inherit constants** — Don't implement or extend a type just to reach its constants.
- Kotlin: `const val` at top level or in a `companion object`, imported where needed. TS: export named constants from the module that owns them.

**J3 Constants versus enums** — Use enums, and let them carry behavior.
- Kotlin: `enum class` with properties and functions, or per-entry overrides; a `sealed interface` when variants carry different data. The repo already maps enums to columns with converters in `entity/attributeConverter/`.
- TS: string-literal unions or `as const` objects instead of bare strings and numbers.

## Names

**N1 Choose descriptive names** — Names are most of what makes code readable. Take time choosing them, and revisit them as meanings drift. A name that needs a comment has failed. Measured quantities carry their units (`elapsedTimeInDays`) (Ch2, 18A).
- Look for: `data`, `info`, `item`, `obj`, `res`, `temp`, single letters outside tiny scopes, `handleClick2`, and names that stopped being true after a change.

**N2 Choose names at the appropriate level of abstraction** — Name what a thing means, not how it is implemented.
- Look for: `billArrayList`, `fetchFromMySql()`, auth-provider details (`auth0…`) leaking into domain code that shouldn't care which provider is used.

**N3 Use standard nomenclature where possible** — Use pattern names (`Factory`, `Adapter`, `Decorator`), language conventions, and the project's ubiquitous language. Technical concepts take solution-domain names (pattern, algorithm, and computer-science terms); domain concepts take the domain's names (Ch2, 27A).
- This repo's domain terms: citizen, politician, policy, bill, poll, opinion, political party, level of politics, chamber, province/territory, municipality, federal electoral district, postal code, feed. Use them consistently; don't invent synonyms.

**N4 Unambiguous names** — A name should distinguish a function from its neighbors.
- Look for: `doX()` wrapping `x()`; `handleSubmit` and `onSubmit` in one component doing different things; names that differ only by a word buried in the middle (Ch2, 20A).
- Fix: longer, precise names — a long name with a single call site costs little. Don't over-correct, though: a shorter name is better when it is just as clear (Ch2, 30A).

**N5 Use long names for long scopes** — Name length should grow with scope.
- `i`, `it`, or `e` in a three-line lambda is fine (never `l`, which reads as `1`). A short name that lives across a 100-line function or a whole module isn't. Nested lambdas using implicit `it` → name the parameter.

**N6 Avoid encodings** — No type or scope prefixes (`m_`, `str`/`b` prefixes, `I`-prefixed TS interfaces such as `IBillProps`, leading underscores on non-private members), and no project or module prefixes (Ch2, 29A).
- Don't flag: framework-mandated or project-vocabulary suffixes such as Spring Data's `*RepositoryCustomImpl` or `*Dto` (N3, G24). The book itself prefers marking the implementation over prefixing the interface (Ch2, 24A).

**N7 Names should describe side effects** — If it creates, caches, mutates, or calls the network, the name should say so.
- Look for: a `get…` that creates on a miss; a `validate…` that also saves; a `use…` hook that also POSTs.
- Fix: `findOrCreateCitizen`, `validateAndSave`, or split the function.

## Tests

- **T1 Insufficient tests** — Test everything that could break; "it seems like enough" is not a measure.
- **T2 Use a coverage tool** — Let coverage show the gaps. `ui/`: `CI=true npx react-scripts test --coverage --watchAll=false`. `api/`: IntelliJ's coverage runner (no JaCoCo plugin is configured).
- **T3 Don't skip trivial tests** — They are cheap to write and valuable as documentation.
- **T4 An ignored test is a question about an ambiguity** — When the requirements are unclear, express the question as a test. The book allows two forms: a commented-out test if the ambiguity wouldn't compile, or an ignored test (`@Disabled`, `it.skip`) if it would. The skill adds a rule the book doesn't state: a skipped test must name the question it is waiting on, and a skip with no reason is G4. JUnit's `@Disabled("…")` takes the reason as an argument. Jest's `it.skip` doesn't, so put the reason in a comment.
- **T5 Test boundary conditions** — The middle of an algorithm is usually right; the edges are where it fails. Test empty, one, and many; first and last page; absent values; date and time edges.
- **T6 Exhaustively test near bugs** — Bugs cluster. When you find one, test that function thoroughly.
- **T7 Patterns of failure are revealing** — Complete test cases, arranged sensibly, make the pattern of failures point at the cause.
- **T8 Test coverage patterns can be revealing** — Which code the failing cases do and don't execute hints at why they fail.
- **T9 Tests should be fast** — Slow tests stop being run. `api/` tests are Testcontainers integration tests and inherently slow, so keep pure logic (calculation, validation, mapping) in units that can be tested without the Spring context or a database.

# Part 2 — Chapters 2–12

Only what chapter 17 doesn't already say. Where a point is already in Part 1, the arrow (→) gives its code.

## Ch2 Meaningful Names (Tim Ottinger)

- **Avoid disinformation** (19A–20A) — Don't use a word whose established meaning differs from yours.
  - This stack has many such words: `use…` (React and its lint rules treat the prefix as a hook), `Mono`, `Flux`, `Page`, `List`, `ref`, `props`, `state`, `key`.
  - Avoid names that differ only by a word buried in the middle.
  - Spell a concept the same way everywhere, so related names group together in completion. → N4.
- **Make meaningful distinctions** (20A–21A) — If two names differ, their meanings must differ. Noise words (`Info`, `Data`, `Object`, `the`) and number series (`a1`, `a2`) distinguish nothing: next to `getActiveAccount`, what does `getActiveAccountInfo` return? → N1, N4.
- **Use pronounceable names** (21A–22A) — Code gets discussed aloud, and squeezed abbreviations (`genymdhms`) can't be said. Standard acronyms (`id`, `dto`, `url`, `jwt`) are fine.
- **Class and method names** (25A) — Types are nouns (`AddressParser`); keep vague words like `Manager`, `Processor`, `Data`, and `Info` out of class names. Functions are verbs.
  - In Kotlin, a no-argument, side-effect-free `getX()` usually wants to be a `val`, and booleans read `is`/`has`/`can`.
  - Default and named arguments replace most overloaded constructors, so a named factory with a private constructor is only worth it when construction needs a name.
  - React conventions (PascalCase components, `useX` hooks, `handleX`/`onX`) and Spring stereotypes (`*Service`, `*Controller`) take precedence (G24).
- **Don't be cute** (26A) — Plain words over jokes, slang, and in-references.
- **One word per concept; don't pun** (26A–27A) — Use one verb per abstract operation across the codebase: not `fetch`, `retrieve`, and `get` for the same thing. Never use one word for two ideas either. If `add` combines two values elsewhere, a method that puts one item into a collection should be `insert` or `append`.
  - Keep each verb's meaning consistent, including what happens when nothing is found (G11).
  - Spring Data's derived-query prefixes (`findBy`, `existsBy`, `deleteBy`) have fixed meanings; follow them.
- **Add meaningful context** (27A–29A) — Give loose names context by putting them in a well-named function, class, or type: extract an `Address` rather than prefixing `addrState`. Return it as an immutable value (a data class, an object literal). The book's version keeps the context in mutable fields, which must never happen in a singleton bean.
- **Don't add gratuitous context** (29A–30A) — No module prefixes and no over-qualified members (`billTitle` inside `Bill`); add only the context a name needs. Foreign-key column names (`citizen_id`) and `*Dto` are conventions (N3). → N4, N6.
- **Renaming is cheap with an IDE** (30A) — except for names visible outside their file (REST paths, DTO/JSON fields, schema, exported types). Those need approval (SKILL.md, section 5).

## Ch3 Functions

- **Small!** (34A–35A) — Functions should rarely approach 20 lines, and ideally run to a handful; the author bases this on experience, not research.
  - The body of an `if`, `else`, or loop should be about one line, usually a call.
  - Nesting should stay at one or two levels.
  - Count logic, not JSX markup. → G30.
- **Do one thing; one level of abstraction; the stepdown rule** (35A–37A) → G30 (with its extraction test), G34, G10.
- **Switch statements** (37A–39A) — Put an unavoidable switch in one low-level place that creates polymorphic objects, and use it only there. → G23.
- **Argument shapes** (41A–43A) — A one-argument function should do one of three things:
  - ask a question about its argument (`fileExists(path)`);
  - transform it and return the result;
  - be an event: input only, changes state, named as an event.
  
  Transforming through an output argument confuses readers. A function and its argument should read as verb and noun (`writeField(name)`). With named arguments, the book's trick of encoding argument roles in the name (`assertExpectedEqualsActual`) is rarely needed. → F1, F2.
- **Command–query separation** (45A–46A) — A function either changes state or answers a question, not both. `if (set("username", "bob"))` is ambiguous, and renaming it doesn't help: split it into a query and a command.
  - A Reactor command still returns a publisher, but a `Mono<Boolean>` that can only ever emit `true` carries no information. Changing it to `Mono<Void>` changes the HTTP response, so report that rather than fix it.
  - Don't flag platform conventions: Spring Data's `save` returning the entity, `MutableSet.add(): Boolean`, React's `[value, setter]`.
- **Prefer exceptions to error codes** (46A) — Returned error codes push commands into `if` conditions and force immediate, nested handling. In TS, an HTTP status is an error code: turn it into an exception (or a typed result) once, in a shared fetch wrapper, not in every component.
- **Extract try/catch; error handling is one thing** (46A–47A) — Move the bodies of `try` and `catch` into named functions. A function that handles errors does nothing else: `try` comes first, and nothing follows `catch`/`finally`.
  - In Reactor, errors are signals, so a `try` around pipeline assembly catches nothing. Handle errors at the end of the chain (`onErrorMap`, `onErrorResume`) or centrally in `@ControllerAdvice`.
  - Kotlin's `try` is an expression, so `val x = try { … } catch …` fits.
  - A `finally { setLoading(false) }` is fine.
- **The error-code dependency magnet** (47A–48A) — A shared error enum gets reused for unrelated failures because adding to it is costly. Distinct failures deserve distinct exceptions — but see Ch7 on how many.
- **Structured programming** (48A–49A) — Single entry and single exit only pay off in large functions. In small ones an occasional early `return`, `break`, or `continue` is fine. → G30 Don't flag.
- **Write, then refine** (49A) — Nobody writes clean functions on the first try. Draft with tests, then split, rename, and remove duplication while keeping them green (also Ch10, 139A, 146A; Ch12, 172A).

## Ch4 Comments

- **Why so few** (53A–55A) — Treat a comment as a sign that the code failed to say something, and try saying it in code first, with an extracted function or an explaining variable (67A). Comments drift as code changes: the older a comment is and the farther it sits from its code, the less it can be trusted, and a wrong comment is worse than none. Don't comment confusing code; clean it up.
- **Comments worth keeping** (55A–59A, 74A) — listed under C3's Don't flag. Two kinds need care:
  - A clarification of a value you can't change is easy to get wrong, so verify it (57A).
  - A TODO must say why the code is the way it is and what should replace it. It is never an excuse for leaving bad code, and TODOs should be pruned regularly; check whether its condition has already been met (58A–59A).
- **Public versus internal docs** (59A, 63A, 71A) — Public APIs deserve good docs; here that means the REST contract, documented with springdoc annotations.
  - Formal `@param`/`@return` KDoc or TSDoc on internal services, hooks, and components is mostly cruft, and rules that demand docs everywhere breed noise. In fix mode, don't add such boilerplate.
  - A one-line doc stating a unit, an invariant, or a side effect earns its place; IDEs show it on hover.
- **Nonlocal information** (69A–70A) — A comment should describe the code beside it, not facts that live elsewhere (a default set in `application.yml`, another component's props), because nothing keeps the two in sync. Delete it, move it next to the code it describes, or make the dependency explicit in code (G22).
- **Too much information; inobvious connections** (70A) — Leave out history and trivia; a reference such as an RFC number is enough. The link between a comment and its code must be obvious. A comment that itself needs explaining has failed.
- **Position markers and closing-brace comments** (67A–68A) — Banner lines, `// region`, labels on closing braces, and `{/* end … */}` after a closing tag are symptoms of a function or file that's too long. Extract (G30) rather than just deleting the marker.

## Ch5 Formatting

ktlint and Prettier own the mechanics: line width, spacing, indentation, braces, alignment. Review only what no formatter decides:

- **File size** (76A–77A) — The book cites substantial systems built mostly from files under 200 lines, with about 500 as the upper bound. That was measured on Java, where a file is a class. Treat ~200/~500 lines as a prompt to look for several responsibilities (G30, Ch10), not as a limit. A file's name should tell you what's in it.
- **Grouping and density** (78A–80A) — Blank lines separate thoughts; tightly related lines stay together. If a Reactor chain or JSX tree needs blank lines or label comments to be readable, extract functions or components instead.
- **Vertical distance** (80A) — Don't split closely related concepts across files without a reason, and avoid `protected` mutable state in `open` or `abstract` classes. This is the counterweight to file size: don't move a single-use helper into a file of its own for nothing. The repo's one-component-per-file convention still applies (G24).
- **Conceptual affinity** (84A) — Keep families of functions together even when they don't call each other: overloads, `toDto`/`toEntity` pairs, sibling handlers.
- **Vertical ordering** (84A–85A) — Callers above callees, important concepts first, details last (≈ G10). Check which direction the codebase already uses before flagging. In Reactor services, order private step functions the way the pipeline calls them.
- **Long declaration lists** (87A) — A long run of fields, `useState` calls, or injected repositories suggests the class or component should be split (Ch10).

## Ch6 Objects and Data Structures

- **Data abstraction** (93A–95A) — Hiding data means exposing operations in terms of what the data means (fuel as a percentage, not gallons), not wrapping every field in a getter and setter. → G8.
- **Data/object anti-symmetry** (95A–97A) — Objects hide data and expose behavior, which makes new types cheap and new operations costly. Data structures expose data and have no meaningful behavior, which is the reverse. Choose by which kind of change you expect. → G23 Don't flag.
- **Law of Demeter, train wrecks, tell don't ask** (97A–100A) → G36. Demeter governs objects, not data structures.
- **Hybrids** (99A) — A class that both does real work and exposes its fields makes both kinds of change hard. Decide which one it is.
- **DTOs and Active Record** (100A–101A) — Pure data structures are the right tool at database and messaging boundaries. Entities that mirror tables are data structures too, so don't grow business rules on them; put the rules in separate objects (→ G14 Don't flag). The repo's entity/DTO split, mapped by MapStruct, is deliberate.

## Ch7 Error Handling (Michael Feathers)

- **Keep error handling out of the way** (103A, 112A) — Error handling is necessary, but when it obscures what the code does, it's wrong. Treat it as a separate concern.
- **Exceptions over return codes** (104A–105A) → Ch3.
- **Write the try first** (105A–106A) — A `try` block works like a transaction: whatever happens inside, the program must be left consistent. This stack's version of the risk is a flow that pairs a DB write with an external call (Auth0) and can fail halfway. That is a possible bug, not a clean-code finding.
- **Unchecked exceptions** (106A–107A) — Moot in Kotlin and TypeScript. The argument behind it still applies to typed error results: a new failure deep down shouldn't force signature changes through every layer.
- **Provide context** (107A) — An exception should say what operation failed and what kind of failure it was, with enough detail to log at the catch site. Reactor stack traces are mostly operator plumbing, so the message matters more (`onErrorMap`, `checkpoint()`). Keep ids and personal data in logs, not in response bodies.
- **Define exception classes by how callers handle them** (107A–109A) — When every cause gets the same handling, translate them into one type. The chapter endorses wrapping a vendor API and translating its exceptions (109A).
  - Often one exception class per area of code is enough; add another only when some handler treats it differently.
  - Here the handlers are `@ControllerAdvice` mappings and `onErrorResume`, so ask whether a different status or recovery applies.
  - Spring already translates driver errors into `DataAccessException` subtypes (`DuplicateKeyException` becomes a 409 in `ExceptionHandler.kt`); don't wrap them again.
- **Define the normal flow** (109A–110A) — When the "error" is an expected business case, return a special-case value so callers need no exceptional path. Reserve this for genuine business outcomes: an `onErrorResume { Mono.just(default) }` or a `catch { setItems([]) }` that turns a real failure into a default hides it (G26).
- **Don't return null** (110A–111A) — Return an empty collection or a special case, or fail. Kotlin's `T?` and TypeScript's strict mode make absence compiler-checked, so the real targets are:
  - an empty `Mono` from a lookup whose caller expects a value (no compiler help there);
  - Java platform types;
  - `!!` (G4);
  - nullable lists where an empty list would do;
  - nullable parameters used as mode switches (F3).
  
  Nullable types where absence is meaningful are the Kotlin adaptation, not a violation.
- **Don't pass null** (111A–112A) — Unless an API expects it. Guard clauses document the rule but don't fix it. Optional React props and `@RequestParam(required = false)` are idiomatic.

## Ch8 Boundaries (James Grenning)

- **Confine third-party types** (114A–115A) — Broad vendor interfaces give every holder powers you didn't intend. Keep a boundary type inside the class, or small family of classes, that uses it, and out of public signatures. Not every use needs a wrapper, and don't wrap the platform itself (Reactor, Spring, React, MUI). Kotlin's read-only `List` and `Map` already solve the book's example of a mutable map passed around.
- **Keep vendor references few** (120A) — The smell is many places knowing about one boundary, such as HTTP calls that each handle their own tokens, URLs, and status checks (also G5, G11). Report it once as a pattern, not per file. Consolidating it is an L-effort change that needs approval.
- **Learning tests and boundary tests** (116A–118A) — Explore a third-party API with small tests that call it the way the app will. Keep them, and rerun them on upgrades to catch behavior changes. Tests that need the real network conflict with Repeatable (Ch9), so stub the HTTP side in the main suite.
- **Code that doesn't exist yet** (118A–119A) — Define the interface you wish you had, code against it with a fake, and bridge to the real API later with an adapter. The adapter is then the single place to change as that API evolves.

## Ch9 Unit Tests

- **Dirty tests are as bad as none** (123A–124A) — Tests change with the code. Messy ones become a burden, get abandoned, and the code rots behind them. Test code deserves production-level care, readability above all.
- **Clean tests** (124A–127A) — Strip out detail irrelevant to a test's point, and make build–operate–check (given/when/then) visible. Grow a domain-specific test vocabulary by refactoring tests — for example rendering as a signed-in citizen, or seeding a bill — on top of React Testing Library's queries and WebTestClient.
- **A dual standard** (127A–130A) — Test code must be clean but needn't be efficient, so don't raise performance nitpicks about tests. That doesn't relax T9: suite runtime still matters.
- **Asserts and concepts** (130A–132A) — One assert per test is a good guideline, not a rule. The rule is one concept per test, with few asserts per concept. Several `expect`s about one state are fine; a test that marches through unrelated checks should be split, which often reveals missing cases (T5).
- **F.I.R.S.T.** (132A–133A):
  - **Fast** → T9.
  - **Independent** — No test sets up another; each runs alone and in any order. Watch for data shared through the Testcontainers database (`AbstractIntegrationTest` enables container reuse).
  - **Repeatable** — Tests run in any environment, offline included. The skill extends this to time, which the book doesn't mention: tests should control the clock rather than read it, so direct `LocalDateTime.now()` calls in production code want an injected `Clock`.
  - **Self-validating** — Pass or fail; nobody reads logs.
  - **Timely** — Write each test right before the code that makes it pass. Tests written afterwards tend to meet code that's hard to test.
- **The three laws of TDD** (122A–123A) — A process, which a diff can't show. The skill applies it through SKILL.md's rule of pinning behavior with tests before refactoring untested code.

## Ch10 Classes (with Jeff Langr)

- **Organization and encapsulation** (136A) — Fields first, then public functions, each followed by the private helpers it calls (≈ G10, G24). Private by default; widen visibility for a test only as a last resort (→ G8).
- **Size is measured in responsibilities** (136A–138A) — A small class can still do two jobs. Two tests:
  - it should have a concise name; weasel words like `Processor`, `Manager`, or `Super` hint at too many jobs;
  - you should be able to describe it in about 25 words without "if", "and", "or", or "but".
  
  Spring suffixes (`*Service`, `*Controller`) are vocabulary, so judge the description, not the suffix.
- **Single Responsibility Principle** (138A–140A) — One reason to change, for a class or a module, so it applies to Kotlin files, TS modules, and components too. Making code work and making it clean are separate steps; don't stop after the first. Many small classes don't make a system harder to understand; they make things easier to find.
- **Cohesion** (140A–141A) — Keep fields few, and have each method use at least one. Aim for high cohesion, not maximal. When some fields serve only some methods, a second class is hiding there.
- **Don't promote locals to fields to ease extraction** (141A) — It erodes cohesion; split the class or pass a parameter object instead. In a singleton Spring bean, per-request state in fields is also a data race (concurrency.md, CON2). In React, don't park per-render values in module-level variables.
- **Private helpers that serve part of a class** (147A) — A clue to a hidden class. In React, state and helpers used by one render section suggest a subcomponent or a hook.
- **Let change trigger restructuring** (147A) — A logically complete class that nobody needs to change can be left alone; when a change opens it, improve it then (SKILL.md, section 4).
- **Open–closed** (147A–149A) — Split along the axes of change, so new features arrive as new code rather than as edits to working code.
- **Isolate volatile details** (149A–150A) — Where a detail is volatile or external, depend on an abstraction, inject it, and stub it in tests: an injected `Clock` instead of `LocalDateTime.now()`, or a wrapper around Auth0. Don't add an interface for every service: mockito-kotlin can mock classes, and chapter 12 calls interface-per-class dogma (176A).
- **Refactor in tiny steps under tests** (Maintaining Cohesion Results in Many Small Classes, 146A) — The skill's name for the lesson of the chapter's PrimeGenerator example, which the book stresses "was not a rewrite". Pin current behavior with tests, then change in tiny steps, running the tests after each. A longer result with descriptive names is acceptable.

## Ch11 Systems (Kevin Dean Wampler)

- **Separate construction from use** (154A–157A) — Wiring happens at startup (here `@SpringBootApplication`, `@Configuration`, `@Bean`); the rest of the code assumes it's done.
  - Flag collaborators constructed inside services, getters that lazily construct a concrete collaborator, and container lookups. `ApplicationContext.getBean` is only partial dependency injection.
  - Prefer primary-constructor injection, plus an injected factory when the application must decide when something is created.
  - `by lazy` for an expensive value is fine.
  - React has no DI container; imports and context providers are normal.
- **One home per cross-cutting concern** (160A–164A) — Persistence, transactions, security, and error mapping should each follow one strategy, declared in one place:
  - API: `SecurityConfig` and `WebFilter`s, `@Transactional`, `@ControllerAdvice`;
  - UI: one HTTP client or hook, context providers, error boundaries.
  
  Flag copies of that logic in individual endpoints or components, once, as a pattern. Note that Spring's proxy-based annotations don't apply to calls within the same class.
- **Keep the domain core framework-free** (163A, 166A) — Put rules (eligibility, voting windows, tallies, validation) in plain Kotlin or TS functions with no Spring, R2DBC, Reactor, React, or fetch types, so they test fast. Orchestration necessarily uses `Mono`/`Flux`, and mapping annotations (`@Table`, `@Id`, Jackson) are an acceptable compromise.
- **Grow with the stories; postpone decisions** — The skill's grouping of four of the book's sections:
  - Scaling Up (157A–158A): implement only today's stories, then refactor and expand the system for new ones;
  - Test Drive the System Architecture (166A): keep concerns separated so the architecture can evolve, with no big design up front;
  - Optimize Decision Making (167A): defer decisions until the last responsible moment;
  - Use Standards Wisely, When They Add Demonstrable Value (168A).
  
  Don't propose speculative layers, plugin points, or generic frameworks.
- **Domain-specific languages** (168A–169A) — Code that reads in the domain's terms is the goal, and Kotlin builders and extension functions make small internal DSLs idiomatic. Don't hide behavior behind cleverness (G16).

## Ch12 Emergence (Jeff Langr; rules by Kent Beck)

The four rules of simple design, in the book's ranking, are SKILL.md's tie-breaker. Beyond the ranking:

- **Testability drives design** (172A) — Making code testable pushes it toward small, single-purpose classes and low coupling.
- **Refactor continuously** (172A) — With tests in place, pause every few lines and ask whether the design just got worse. If it did, clean up and rerun the tests.
- **Three forms of duplication** (173A–174A) — Identical lines; similar lines (make them identical, then extract); and duplicated implementation (derive one value from another). → G5.
- **Expressiveness takes effort after it works** (175A–176A) — Before moving on, spend time on names, size, and tests that document behavior.
- **Minimal classes and methods** (176A) — Resist dogma that multiplies them: an interface for every class, mandatory data/behavior splits, single-use micro-functions or components created only to shrink size. Framework-required types (Spring Data repository interfaces, `*RepositoryCustom`/`*Impl`, MapStruct mappers) don't count.
