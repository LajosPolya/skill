---
name: clean-code
description: Review or refactor code against Robert C. Martin's Clean Code — the chapter 17 "Smells and Heuristics" catalog (comments C1–C5, environment E1–E2, functions F1–F4, general G1–G36, names N1–N7, tests T1–T9, Java rules J1–J3), the guidance of chapters 2–12, and the chapter 13 concurrency recommendations, adapted to Kotlin/Reactor/R2DBC and React/TypeScript. Use when the user asks for a clean-code or code-smell review, a readability/maintainability pass, or a behavior-preserving cleanup or refactor of a diff, branch, file, or directory in this repo (Kotlin + Spring WebFlux API, React + TypeScript UI, Flyway SQL). `review` mode (default) only reports findings; `fix` mode applies small refactors, re-running checks after each step. Not for hunting correctness bugs or building features.
argument-hint: "[review|fix] [diff | branch | <git-range> | <path>...]"
---

# Clean Code: review and refactor

Two reference files hold the book's guidance, paraphrased and mapped onto this repo's stack:

- [heuristics.md](heuristics.md):
  - **Part 1** is chapter 17's catalog, cited by code (`G5`).
  - **Part 2** is what chapters 2–12 add beyond it, cited by chapter and section (`Ch7 Don't return null`).
  
  Read it before the first scan in a session.
- [concurrency.md](concurrency.md) — chapter 13's fourteen recommendations (CON1–CON14) and Appendix A, translated to Reactor, R2DBC/MySQL, and React. Read it only when the scope involves any of:
  - shared mutable state in beans or modules;
  - concurrent writes to the same rows (check-then-act, read-modify-write);
  - transactions, locking, stored procedures, or retries;
  - reactive scheduling (`subscribe()`, `block()`, `Schedulers`, `flatMap` concurrency);
  - async ordering in the UI.

The book closes chapter 17 by saying the list is incomplete and that its real point is the values behind it. So treat each heuristic as a question — *would changing this make the code easier to read and change?* — not as a rule to enforce. A finding that doesn't buy clarity is noise; drop it.

Invocation arguments (may be empty): `$ARGUMENTS`

## 1. Resolve mode and scope

**Mode** (first argument):

- `review` — the default. Report findings; edit nothing.
- `fix` — review, then apply behavior-preserving refactors (step 6).

**Scope** (remaining arguments):

| Argument | Scope |
|---|---|
| *(none)* or `diff` | Uncommitted work: `git diff HEAD` plus untracked files from `git status --porcelain`. If the tree is clean, fall back to `branch`. |
| `branch` | `git diff main...HEAD`. If that is empty too, ask the user what to review. |
| `<a>..<b>` | That commit range. |
| paths, globs, directories | Those files, in full. |

For diff scopes, judge changed lines in the context of their whole function. Smells already present inside a touched function are in scope (the Boy Scout Rule) — label them *pre-existing*. Untouched code elsewhere is out of scope.

Every finding must point at a line inside the scope. Evidence can come from anywhere — callers, collaborators, tests, sibling code — and a fix may propose edits outside the scope, but those edits need approval.

If the scope exceeds ~20 files or ~3,000 changed lines, start with the most-changed files and state exactly what was and wasn't covered.

Run `git status` before anything else and note uncommitted changes you didn't make. They are the user's work: never revert, stash, overwrite, or bulk-reformat them.

## 2. Find the safety net (E1, E2, T1)

| Area | Lint / format | Compile / types | Tests |
|---|---|---|---|
| `api/` Kotlin — run from `api/` | `./gradlew ktlintCheck` | `./gradlew compileKotlin compileTestKotlin` | `./gradlew test --tests '*<ClassName>*'` (Testcontainers: Docker must be running) |
| `ui/` React/TS — run from `ui/` | `npx eslint <files>`, `npx prettier --check <files>` | `npx tsc --noEmit` | `CI=true npx react-scripts test --watchAll=false <name-pattern>` |
| `api/database/sql` Flyway | — | — | `AbstractIntegrationTest` applies `filesystem:database/sql`, so any API integration test exercises the migrations |

In **both** modes, run the lint/format and type checks for the in-scope files. They are fast and read-only, and step 4's "don't report anything a tool owns" depends on their output. `./gradlew ktlintCheck` checks the whole project, so filter its output to your scope by path. Run tests in `fix` mode only.

In `fix` mode, capture a baseline **before the first edit**:

- Compile/type-check and the relevant tests must be green. If they're red, stop and report — never refactor on a red bar.
- Lint and formatting may already report violations, in scope or not. Record them. The rule is *no new violations*, not *fix everything*.
- If the code you'd change has no tests, the plan starts with adding focused tests. That is the book's order: pin current behavior with tests, then change it in tiny steps (Ch10 Refactor in tiny steps under tests; Ch12 rule 1). Ask first if that is more than a small addition.
- Until those tests exist, limit yourself to refactors the compiler can vouch for: rename, move, extract without reordering effects. Restructuring Reactor chains or React effects and state is not compiler-checked.

## 3. Read before judging

- Read whole files, not just hunks, and the tests that cover them.
- Before proposing a rename, move, signature change, or deletion, search for usages across both `api/` and `ui/`. Some usages are invisible to a symbol search:
  - the UI calls endpoints by URL string;
  - Jackson serializes DTOs by property name;
  - MapStruct generates code at compile time;
  - Spring wires beans reflectively.
- Learn the local conventions first (G11, G24). Where the codebase's convention and the book disagree, the codebase wins. The main ones:
  - `*Controller` → `*Service` → `*Repository`;
  - `*Dto`s mapped by MapStruct `*Mapper`s;
  - Reactor `Mono`/`Flux` chains;
  - errors mapped to responses by the `@ControllerAdvice` classes in `controller/exception/`;
  - one component per `.tsx` file, with a sibling `.test.tsx`.
- Count before you call something the convention. A pattern used by one file in twenty isn't the convention, even if it looks like the intended direction.
- If the code mirrors a sibling feature (bill voting and policy voting, for example), diff the two. Copies reveal duplication (G5), and the places where they differ often reveal drift bugs.

## 4. Scan with the catalog

Read [heuristics.md](heuristics.md) before the first scan in a session, and [concurrency.md](concurrency.md) when its triggers apply. Each entry says what to look for in this stack, the usual fix, and when *not* to flag it. Walk the code in payoff order:

1. **Names** — N1–N7, G16, G20; Ch2
2. **Functions** — F1–F3, G15, G30, G31, G34; Ch3 (argument shapes, command–query separation, error handling as one thing)
3. **Duplication** — G5; Ch12's three forms, including duplicated implementation
4. **Dead code and clutter** — F4, G9, G12, C5
5. **Comments** — C1–C4; Ch4
6. **Placement and coupling**:
   - G1, G6–G8, G10, G13, G14, G17, G18, G22, G32, G35, G36;
   - Ch5 (file size, ordering);
   - Ch6 (objects vs. data structures);
   - Ch8 (boundaries);
   - Ch10 (responsibilities, cohesion);
   - Ch11 (construction vs. use, cross-cutting concerns).
7. **Conditionals and constants** — G19, G23, G25, G27–G29, G33, J2, J3
8. **Errors, precision, and safeties** — G2–G4, G21, G26; Ch7
9. **Concurrency** — CON1–CON14, only when concurrency.md's triggers apply
10. **Tests** — T1–T9; Ch9 (clean tests, one concept per test, F.I.R.S.T.)
11. **Environment** — E1, E2, only when the scope touches build files, scripts, or READMEs

While scanning:

- Prefer five findings that matter over thirty nits. Collapse a repeated pattern into one finding with a count and two or three example locations.
- Don't report anything a tool owns. ktlint and Prettier decide formatting and imports; this overrides the mechanical parts of Ch5, and J1.
- Let change drive structure (Ch10): improve what the change touches. A logically complete class that nobody needs to change can stay as it is.
- Don't propose layers, interfaces, plugin points, or libraries for needs that don't exist yet (Ch11 Grow with the stories; postpone decisions; rule 4 below).
- Never propose editing an applied Flyway migration (`api/database/sql/V*__*.sql`): its checksum would no longer match on every database that already ran it. Schema cleanups go in a new migration.

### When heuristics conflict

Decide with the four rules of simple design (Kent Beck's, as chapter 12 presents them). The book ranks them in order of importance:

1. **Runs all the tests.** A system that can't be verified shouldn't ship, and a refactor you can't check isn't safe. Nothing below outranks this.
2. **Contains no duplication.**
3. **Expresses the intent of the programmer.**
4. **Minimizes the number of classes and methods.** The book calls this the lowest priority of the four. It is there to stop the other rules from being taken too far.

How that settles the usual conflicts:

- **3 over 4.** Extract a well-named function, hook, or component when it makes a flow readable, even though it adds a method (G30). Don't extract when the new name would only restate the code: that adds a method without adding intent.
- **2 over 4.** One shared helper, hook, or strategy beats two copies, even if it adds a type.
- **2 over 3.** Remove real duplication even when the shared version reads slightly less directly. First confirm it is real: the copies must encode the same knowledge and change for the same reason (the skill's test in G5). If they don't, it isn't duplication, and rule 3 decides.
- **Not a rules question.** Whether logic belongs on an entity is settled by Ch6 (entities are data structures; see G14's Don't flag), not by counting classes.

If the rules don't separate the options, follow the codebase's convention (G24), then take the smaller change. Name the rule that decided each call.

## 5. Report

Use this shape in both modes; in `fix` mode it doubles as the plan.

```markdown
## Clean Code review — <scope> (<n> findings, <m> minor)

### 1. [<code> <heuristic name>] <one-line summary>
`<file>:<line>` (+ other locations)
<What's wrong, in one or two sentences.> **Why it matters:** <the concrete cost to a reader or to the next change.>
**Fix:** <the specific refactor.> · Effort: S/M/L · Behavior-preserving: yes/no · <**needs approval** if visible outside the file>

### Minor
- [<code>] `<file>:<line>` — <issue> → <fix>

### Possible bugs (outside clean-code scope)
- [<code>] `<file>:<line>` — <issue>. Not changed; needs a test or `/code-review`.

Checked, nothing to report: <categories>
Left alone as codebase convention (G24): <pattern> — <how widely it's used>
Tool baseline (tool-owned, not findings): <command> — <result for in-scope files>
```

- `<code>` takes one of three forms: a chapter 17 code (`G5`), a Part 2 chapter and section (`Ch7 Don't return null`), or a concurrency code (`CON6`). Cite the most specific source that applies.
- Order findings by payoff × confidence, not by catalog order.
- When the four rules decided a finding, name the rule under **Why it matters**.
- Mark anything visible outside its file as **needs approval**: REST paths, DTO/JSON field names, DB schema, exported props or types imported elsewhere.
- In `review` mode, finish by offering `/clean-code fix <scope>`. Name the items it would apply, the items that must wait until tests exist (step 2), and the items that need approval. Then stop.

## 6. Fix mode: small steps, always green

Follow the book's incremental discipline: many tiny changes, each one leaving the system working.

1. Apply the behavior-preserving findings with effort S or M. Ask before anything marked **needs approval** or effort L.
2. Make one refactoring at a time: rename, extract function/hook/component, move, inline, introduce an explaining variable or named constant.
   - After each step (or a small batch within one file), run the fastest relevant check — compile or `tsc` — then the targeted tests.
   - The result may be longer than the original. Many small, well-named pieces are fine (Ch10), as long as each one adds intent (rule 4).
3. If a step breaks anything, undo *your own edit* and rethink it. Don't stack fixes on a broken build, and never use `git checkout`, `git restore`, or `git stash` on files that contain the user's changes.
4. Preserve behavior exactly: no feature changes, no API-contract changes, no "while I'm here" bug fixes. List those under "Possible bugs" instead.
5. Delete dead code (F4, G9, C5) only after the usage search from step 3 comes back empty. Git keeps the history.
6. Never buy a green bar by overriding a safety (G4): no new `!!`, `@Suppress`, `@Disabled`, `it.skip`, `eslint-disable`, `@ts-ignore`, `as any`, or `--no-verify`.
7. Format touched files only.
   - UI: `npx prettier --write <files>`. If a file already failed `prettier --check` at baseline, this adds unrelated formatting churn, so call that out in the summary.
   - Kotlin: don't run `./gradlew ktlintFormat`. It rewrites every Kotlin file in the project, the user's uncommitted ones included. Fix any *new* violations in your files by hand, using `./gradlew ktlintCheck` and its report under `api/build/reports/ktlint/`.
8. Don't commit unless the user asks.

## 7. Verify and summarize

Re-run lint, compile/type-check, and the tests for every touched area, and report the exact commands and results. If something couldn't run — for example Docker isn't up, so the Testcontainers tests didn't execute — say so plainly. Don't present unverified changes as verified.

Summarize the changes grouped by heuristic, the files touched, the findings deliberately left alone and why, and what remains for a later pass.
