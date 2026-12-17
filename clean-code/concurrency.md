# Concurrency — reference

Source: *Clean Code* chapter 13, "Concurrency", and Appendix A, "Concurrency II", both by Brett L. Schuchert. Paraphrased and adapted to this repo. The book's examples use Java threads, but this codebase owns none, so read every entry through the translation below. Page numbers such as 185A refer to the book.

## When to read this

Read this file when the scope involves any of:

- **Shared mutable state:** `var`s or mutable collections in a Spring bean (`@Service`, `@Component`, `@RestController`, `@Configuration`) or in an `object`/`companion object`; module-level variables or caches in `ui/`.
- **Concurrent writes to the same rows:** check-then-act or read-modify-write across DB calls; counters, votes, uniqueness, status transitions.
- **Transactions, locking, stored procedures, or retries.**
- **Scheduling in reactive code:** `subscribe()`, `block()`, `Schedulers`, `publishOn`/`subscribeOn`, `flatMap` concurrency, blocking libraries.
- **Async ordering in the UI:** effects that fetch, in-flight flags, double submits, out-of-order responses.

## How concurrency shows up in this stack

- **API.**
  - Requests run on Reactor Netty's small set of event-loop threads and can hop threads between operators.
  - Spring beans are singletons shared by every request, so requests share no memory unless a bean holds mutable state.
  - Requests do share database rows and the R2DBC connection pool (Spring Boot's default is 10 connections).
  - Each SQL statement is atomic; a sequence of statements across round trips is not.
  - InnoDB defaults to REPEATABLE READ, so a plain `SELECT` inside a transaction reads a snapshot and takes no lock.
- **UI.** The browser runs JavaScript on one thread, so there are no data races. But every `await` and callback is a point where other work can interleave: anything read before it may be stale after it. React StrictMode, which is on in this repo, runs effects twice in development.
- **Three myths** (179A):
  - concurrency always makes things faster — it only helps when there is waiting to overlap;
  - concurrent design is the same as sequential design — it changes the structure;
  - a framework spares you from understanding it — Spring and React manage threads and scheduling, not your invariants.

## Recommendations (chapter 13)

CON1–CON14 is this skill's numbering of the 14 items the book labels "Recommendation:", in book order. Cite findings as `[CON6 …]`.

**CON1 Keep concurrency code separate** (181A) — Concurrency logic changes for its own reasons and fails in its own, harder-to-debug ways. Don't tangle it with business logic.
- Look for, API:
  - scheduling choices (`subscribeOn`/`publishOn`, `boundedElastic`), `flatMap` concurrency, retries, timeouts, and transaction boundaries scattered through business logic;
  - multi-row atomicity spread across several Kotlin calls instead of one statement or procedure.
- Look for, UI: fetch, abort, stale-response checks, and in-flight flags written inline in every component.
- Fix: keep that policy in a few named places — configuration, small wrappers, a procedure; in `ui/`, custom hooks or one API module. Keep domain rules pure (Ch11 in heuristics.md).

**CON2 Limit the scope of shared data** (181A) — Encapsulate anything shared and keep the code that can touch it to a minimum. Every extra writer is another critical section to get wrong.
- Look for, API:
  - `var`s, mutable collections, or ad-hoc caches in singleton beans or `object`s;
  - a table or column written from many service methods, each saving a full entity it read earlier.
- Look for, UI: module-level mutable variables and caches; state mutated in place.
- Fix: no mutable state in beans. If something must be shared, give it one owner that uses `AtomicLong`, `ConcurrentHashMap`, or Reactor `cache()`. Route all writes to a row or column through one method, statement, or procedure.
- The book's corollary, **use copies of data** (181A–182A): avoid sharing in the first place. Copy objects and treat them as read-only, or collect results in per-thread copies and merge them in one place. The copying usually costs less than the synchronization it avoids. In this stack that means immutable `data class`es and `val`s, operators that return new values instead of mutating, and new objects or arrays in React state. A copy only protects memory, though: a copied entity written back with `save` still races in the database (CON6).

**CON3 Keep units of work independent** (182A) — Partition the data so each request uses only its own inputs and locals; then it needs no synchronization.
- Look for, API: pipelines that read bean fields, `ThreadLocal`s, or MDC. Those values don't follow a request across Reactor's thread hops; use the Reactor `Context` (as `ReactiveSecurityContextHolder` does).
- Look for, UI: effects that apply a result without checking that its input (a `billId`, say) is still current.
- Fix: depend only on the path, body, principal, and values flowing through the operators. Where requests meet at the same rows, constraints and transactions take over (CON6).

**CON4 Know your library** (182A–183A) — Use the concurrency tools the platform provides instead of hand-rolling them. They're tested, and they offer atomic composite operations.
- The tools in this stack:
  - Reactor: `zip`, bounded `flatMap`, `cache`, `Schedulers`, `retryWhen`;
  - Spring's reactive transactions and the R2DBC pool;
  - MySQL itself: primary and unique keys, `INSERT … ON DUPLICATE KEY UPDATE`, conditional `UPDATE … WHERE`, and `SELECT … FOR UPDATE [NOWAIT | SKIP LOCKED]`;
  - the browser: `AbortController`, `Promise.all`/`allSettled`, functional state updaters, `useTransition`/`useOptimistic`.
- Look for: hand-rolled locking or retry loops where one of these fits; `java.util` mutable collections or a `SimpleDateFormat` shared between requests (Appendix A, 328A).

**CON5 Know the execution models** (183A–185A) — Most problems are variants of three classics:
- producer–consumer: bounded buffers and backpressure;
- readers–writers: a resource mostly read and occasionally updated, where the challenge is balancing throughput against starvation. Favoring readers can starve writers and leave the information stale, while favoring writers hurts throughput;
- dining philosophers: several shared resources, with a risk of deadlock.

Recognize which one you are in. The book's vocabulary, translated to this stack:
- bound resources: the connection pool;
- mutual exclusion: row locks;
- starvation: a blocking call hogging an event-loop thread, or long transactions hogging connections;
- deadlock;
- livelock: retries that collide in lockstep. The fix of adding jitter is the skill's, not the book's.

**CON6 Beware dependencies between operations on shared state** (185A; Appendix A, 328A–333A) — The book's recommendation is to avoid using more than one method on a shared object. Each call can be atomic while the sequence isn't, because another request can act between the calls. This is the API's main concurrency risk.
- Look for, API:
  - check-then-act across two DB round trips: "has this citizen voted?" then insert; `existsBy…` then `save`; `findById` then `save`;
  - read → `copy()` → `save` of a full entity, which overwrites columns another request just changed;
  - a boundary checked in Kotlin but not enforced by the write, such as a close date checked before an insert that doesn't recheck it.
- Look for, UI: read-then-write across an `await`; `setX(x + 1)` from a stale closure.
- Fix, best first:
  1. Let the database decide in one statement: insert, and let a primary or unique key reject duplicates. The repo's `cast_vote` and `cast_bill_vote` procedures already work this way.
  2. A conditional `UPDATE … WHERE <expected state>`, checking the affected-row count.
  3. Optimistic locking with `@Version`.
  4. Where unavoidable, a transaction with `SELECT … FOR UPDATE`.
  
  When a sequence is unavoidable, the book offers three ways to make it correct (185A):
  - **Server-based locking**, the book's preference (332A): the shared resource offers one compound operation. Options 1–4 above are this kind.
  - **Adapted server**: when the resource can't be changed, an intermediary performs the locking. This is still server-based locking; here it means one repository method or procedure that wraps the sequence.
  - **Client-based locking**: every caller follows a check-first protocol, and one forgotten caller breaks the invariant.
  
  Make sure the losing request surfaces as a mapped error (`DuplicateKeyException` → 409 in `ExceptionHandler.kt`), not as a generic exception that becomes a 500. In the UI, use functional updaters and recheck relevance after each `await`.
- Don't flag: a check that exists only to produce a friendlier error, as long as a constraint remains the real guard.

**CON7 Keep critical sections small** (185A) — Hold locks no longer than necessary; long ones increase contention.
- Look for, API:
  - a transaction or row lock held across an external HTTP call (Auth0), slow computation, or anything else that isn't the write itself — it pins a pooled connection and holds the locks;
  - transactional flows that acquire more while already holding some.
- Look for, UI: async work between a state read and the update based on it.
- Fix: do external calls and computation outside the transaction, and keep it to the statements that must be atomic.

**CON8 Plan shutdown early** (186A) — Graceful shutdown is hard and prone to deadlock, so design it up front.
- In this stack, Spring Boot 3.4 already drains in-flight requests on shutdown. What remains:
  - fire-and-forget `subscribe()` work that gets cut off;
  - long-lived streams or intervals;
  - UI effects. A component "shuts down" on unmount or when its inputs change, so effect cleanups must abort fetches, clear timers, and stop late results from setting state.

### Testing concurrent code

**CON9 Write tests that can expose concurrency bugs** (186A) — and run them often, under varied settings and load. Proofs are impractical; tests reduce the risk.
- API: Testcontainers integration tests that fire many simultaneous requests at the same citizen, bill, or policy (`Flux.range(1, n).flatMap({ … }, n)`), then check invariants: exactly one vote row, and as many poll rows as vote rows. Brute force can need enormous iteration counts before it catches anything (339A–341A). The book's answers are Monte Carlo testing, varied load, and tools like ConTest that jiggle timing (CON14). This skill adds another option: force the interleaving deterministically, by lining requests up behind a latch or stepping two connections through the critical window.
- UI: fetch mocks that resolve out of order or on command; double clicks; unmounting mid-request.

**CON10 Never dismiss a failure as a one-off** (187A) — Treat these as race symptoms until proven otherwise:
- intermittent duplicate-key (1062), deadlock (1213), or lock-wait (1205) errors;
- flaky integration tests;
- drifting totals;
- a UI that occasionally shows another item's data.

**CON11 Get the non-concurrent code right first** (187A) — Don't chase both kinds of bug at once. Test pure logic (mappers, rules) without Reactor or a database, a pipeline with `StepVerifier` (reactor-test is in the build), and a procedure with a single caller. Only then test concurrency.

**CON12 Make concurrent code pluggable** (187A) — Inject repositories, `WebClient`, `Clock`, and schedulers, so tests can add latency, vary concurrency and pool size, and swap in fakes. Making these settings tunable (187A–188A) lets you choose values by measurement.

**CON13 Run on every platform, early and often** (188A) — Here "platform" means the laptop, CI, and the production container. They differ in core count (and so event-loop threads), pool size, and MySQL configuration. Test against real MySQL with production-like settings, and overload the bottleneck: far more concurrent requests than pool connections (the stack's version of 188A's "more threads than processors").

**CON14 Instrument to force failures** (188A–190A) — Perturb timing ("jiggling") so rare interleavings happen often.
- API, in tests only: wrap repositories or `WebClient` with random `Mono.delay`, or put Toxiproxy in front of MySQL.
- UI: randomize mock-response delays.
- Never leave delays in production code. In reactive code, a `Thread.sleep` would also block the event loop.

## From Appendix A

**Don't block the event loop** — The book distinguishes I/O-bound work, which concurrency speeds up, from CPU-bound work, which it doesn't (318A). The rest of this entry is the skill applying that to WebFlux, whose event loop must never wait.
- Blocking calls (JDBC, blocking SDKs, `Thread.sleep`, `.block()`, `Future.get()`) move to `Schedulers.boundedElastic()` or get replaced with non-blocking clients.
- Heavy computation goes off the loop or into SQL.
- BlockHound can fail tests that block a non-blocking thread.
- In the UI, large synchronous work blocks input; defer it or chunk it.

**Bound fan-out, and overlap independent I/O** (319A, 333A–335A) — Unbounded concurrency is the reactive version of a thread per request. `flatMap` subscribes to up to 256 inner publishers by default, so per-element DB lookups can swamp a 10-connection pool. Bound it (`flatMap(f, n)`, `concatMap`) or replace it with a join. Conversely, run genuinely independent queries concurrently (`Mono.zip`) instead of chaining them; that is where concurrency earns throughput. In the UI, use `Promise.all` for independent fetches and debounce per-keystroke requests.

**Deadlock** (335A–339A) — Deadlock needs all four of: mutual exclusion, lock-and-wait, no preemption, and circular wait. Break any one and it can't happen.
- **Pool deadlock:** a flow that holds a connection (an open transaction) while waiting for another connection from the same exhausted pool, or for an external resource, hangs. Set `spring.r2dbc.pool.max-acquire-time`, which by default waits forever, and don't nest transactional flows.
- **Lock-order deadlock:** transactions that lock rows or tables in different orders.
  - Access tables in one fixed order (parent before child, as the procedures insert `bill_vote` before `bill_poll`) and rows in key order.
  - MySQL detects the cycle and aborts one transaction with error 1213. Retry the whole transaction, never a step inside it, with capped, jittered backoff (`retryWhen(Retry.backoff(…).jitter(…))`). This retry policy is the skill's adaptation; the book only warns that retries in lockstep can livelock.
- **Avoid locks where you can:**
  - append-only inserts counted later (the repo's `poll` and `bill_poll` tables) instead of a hot counter row;
  - lock-free snapshot reads for analytics;
  - `FOR UPDATE NOWAIT` or `SKIP LOCKED` when waiting isn't acceptable.
- Every strategy has a cost (339A). Keep locking and retry policy in one place so it can be changed.

**Tolerate the failure — only behind a guard** (330A) — The book calls catching a concurrency failure and cleaning up afterwards sloppy. The exception in this stack: when a constraint makes check-and-insert atomic, letting the loser fail and mapping its error to 409 (or idempotent success) is the right design. In the UI, treat a 409 "already voted" as success.
