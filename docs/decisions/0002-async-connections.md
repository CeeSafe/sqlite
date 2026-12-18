# Decision 0002 — An async connection API

- Status: **Accepted** by the owner, 2026-12-17, every question of §6 answered as recommended (1 the thin layer; 2 in
  this package; 3 `Async.blocking` per call; 4 the interrupt, first and on its own; 5 after 0001). Proposed the same
  day.
- Raised by: Laravel for Rust's port to CeeSafe, `CEESAFE_GAPS.md` section "sqlite" (checked against e13adbf): "The
  API is blocking only: no async connection", a workaround for "every query from an async handler, migration or
  command": "each call runs in `Async.blocking`".
- Relates to: README.md "The API" ("No async methods. The engine is in-process and synchronous…"), `src/api.cee`,
  `src/pool.cee`; CeeSafe's type-system §40.4 (`Async.blocking`), its ADR 0094 (a thread pool for
  `Async.blocking`) and ADR 0365 (`AsyncFiles`, whole-file operations through `Async.blocking`).

## 1. Context

**Why there is no async API.** The engine runs a statement on the calling thread from start to end: it reads and
writes pages of a local file, and waits only in two places, for a lock another connection holds (the busy timeout's
sleeps, `pagerw.cee`) and for `fsync`. There is no network round trip to overlap. CeeSafe forbids blocking calls in
an async fn (N0295), so async code must run each call on a worker thread: `await Async.blocking(() => c.query(…))`.

**What the Laravel port does** (`laravel/src/db.cee`): each SQLite call of its `Connection` (`execute`, `query`,
`executeScript`, open and close) is wrapped in `Async.blocking`, about ten places. Two things are awkward:

1. `Async.blocking`'s closure lends its captures (§38.6), so moving the connection in, to close it on the worker,
   goes through a vector it pops (`db.cee` around line 392).
2. `ConnectionPool.checkout` waits for a free connection with `Channel.recvTimeout`, which blocks its thread: from
   async code the whole checkout has to go through `Async.blocking` too, and a task holding a worker thread to wait
   for another task to give a connection back is the pattern ADR 0094 §2.2 keeps unbounded threads for.

Also, a cancelled task cannot stop its statement: `Async.blocking`'s wait is not cancelled (§40.4), so a cancelled
request (an `Async.timeout` around a slow query) still waits for the whole statement.

**What it costs.** With ADR 0094's pool, `Async.blocking` costs 4 to 9 µs a call. A point query here takes tens of
microseconds and up, so the hop is a small share; it is not a reason for an async engine.

**What an "async engine" would mean.** Making the executor itself async (yielding between rows, `await` on page
reads through `AsyncFiles`) would put an `await` on every page read of every b-tree walk, each of them a worker hop
since a regular file is always ready (§40.4, `AsyncFiles`), so it would be slower, and it would split the engine into
two colours. Nothing in an in-process engine is waiting for the outside world except locks.

## 2. Decision

A thin async layer over the blocking engine, in this package, with no change to the executor:

### 2.1 `AsyncConnection`

```
var db = await AsyncConnection.open("app.db")?;           // the open runs on a worker
let rows = await db.query("SELECT …", borrow params)?;     // each call: Async.blocking around Connection's
let n = await db.execute("UPDATE …", borrow params)?;
let id = await db.transaction<i64>(work)?;                 // `work` is a sync fn(borrow mut Connection), run whole on one worker
await db.close()?;                                         // moves the connection to the worker and closes it there
let c: Connection = db.intoBlocking();                     // and back
```

- It owns a `Connection` and runs each call as `Async.blocking` does today in the port, so it has the same costs and
  the same results; the API mirrors `Connection` (`execute`, `query`, `scalar`, `executeScript`, the `…Bytes` forms,
  `begin`/`commit`/`rollback`, `transaction`, `lastInsertRowid`, `changes`), every method `async`.
- `transaction(work)` runs the whole closure on one worker thread: many statements for one hop, and the transaction
  never spans an `await` of other tasks' work, so it cannot be left open by a cancelled task.
- It is `Send` (a `Connection` is), so a `spawnSend` child or another worker of `Async.runWorkers` may own it.
- `close` takes `this` and does the move-through-a-slot the port does today, once, here.

### 2.2 An async checkout

`await pool.checkoutAsync()` is `checkout` that waits for a free connection with `idle.recvAsync()` inside
`Async.timeout(busyTimeout, …)` rather than `recvTimeout`, so a waiting task holds no thread; it returns an
`AsyncPooledConnection` (an `AsyncConnection` over the lease, given back when dropped). Opening a new connection,
when the pool is not full, runs on a worker.

### 2.3 Cancellation: an interrupt

`Connection.interruptHandle()` gives an `InterruptHandle` (an `Arc<AtomicBool>`, `Send` and `Share`); `handle.interrupt()`
makes the running statement stop at its next row or page step with `SqliteError.Interrupted` ("interrupted",
SQLITE_INTERRUPT), rolled back as a failed statement is, and the flag is cleared when the next statement starts, as
`sqlite3_interrupt` does. `AsyncConnection` raises it when its task is cancelled while it waits for its worker (a
shielded watcher beside the `Async.blocking`, or a check in a drop block of the wait), so `Async.timeout` around a
query ends soon after the deadline instead of after the statement. The interrupt is also useful without async (a
thread that times out a query on another), so it goes into `Connection` itself.

### 2.4 Where it lives

`src/async.cee` in this package, `public` types beside `Connection`; the blocking API is unchanged and stays the
primary one. README.md's "No async methods" paragraph is replaced by a description of the layer and of what it does
not do (the engine still runs a statement on one thread from start to end).

## 3. Alternatives considered

- **A. Nothing in the library; each application wraps calls in `Async.blocking`** (today). It works and costs no
  code here, but every async user writes the same ten wrappers and the close-through-a-slot trick, the pool's
  checkout blocks a thread, and cancellation cannot stop a statement.
- **B. A connection thread (actor):** each `AsyncConnection` owns a thread that holds the `Connection` and serves
  requests from a channel (`sendAsync`/`recvAsync`). The connection never moves between threads, and the hop is a
  channel round trip rather than a pool handoff. But it is a thread per connection for its whole life, requests and
  results have to be owned values (no borrowed `Params`), and with ADR 0094's pool the hop is already cheap. Worth it
  only if measurements show the pool's handoff matters.
- **C. An async executor** (`await` inside the engine, rows streamed to the task): §1's "What an async engine would
  mean". Slower for an in-process engine, a second colour of every function, and a large change. Not proposed.
- **D. A separate package** (`sqlite-async`) depending on this one: keeps the core free of async, but the interrupt
  (§2.3) needs the core anyway, and one more package to version for some 250 lines. Question 2.

## 4. Consequences

- **API:** new types `AsyncConnection`, `AsyncPooledConnection`, `InterruptHandle`; new methods
  `ConnectionPool.checkoutAsync`, `Connection.interruptHandle`; a new error `SqliteError.Interrupted`. Nothing
  existing changes.
- **Semantics:** unchanged for the blocking API. Async calls run statements on `Async.blocking`'s workers, so a
  statement still occupies a thread for its duration, and lock waits (busy timeout) still sleep on that thread.
- **The interpreter** (`ceesafec run --interp`) runs `Async.blocking` on the calling thread, which is still correct.
- **Size:** about 250 lines for `AsyncConnection` and the async checkout, about 80 for the interrupt (a check in the
  executor's row loop and the b-tree cursor's step, the error, the reset), and about 250 lines of tests. The Laravel
  port would then drop its wrappers (about 60 lines of `db.cee`).

## 5. Testing

- **Same answers:** the API tests' differential scripts run again through `AsyncConnection` inside `Async.run`, with
  the same expected output as `Connection`'s.
- **Transactions:** `transaction(work)` commits on `Ok` and rolls back on `Err`, and a task cancelled while its
  transaction runs leaves no transaction open on the connection.
- **The pool:** with every connection out, `checkoutAsync` from several tasks waits without a worker thread each
  (counted with a runtime probe or by `Async.runWorkers(1, …)` staying responsive: a timer task keeps firing), gets a
  connection when one is given back, and fails with `Busy` after the busy timeout.
- **Interrupt:** a long query (a recursive CTE counting to 10^8) interrupted from another thread fails with
  "interrupted" within a few milliseconds, and the next statement runs normally; `Async.timeout(50, …)` around it
  returns within, say, 200 ms; an interrupt raised between statements does not affect the next one. sqlite3 answers
  "interrupted" for the same case (`.timeout`/Ctrl-C in the shell, or Python's `Connection.interrupt()`).
- **Threads:** an `AsyncConnection` moved into a `spawnSend` child under `Async.runWorkers(4, …)`.
- The leak check, and ThreadSanitizer on the interrupt flag where the CI has it.

## 6. Questions for the owner

1. **Worth it at all?** A thin layer (§2, proposed) rather than nothing (A)? **Recommended: yes, the thin layer**:
   the engine stays synchronous, but the async checkout and the interrupt are things callers cannot build well
   outside the library, and every async user otherwise writes the same wrappers.
2. **Where:** in this package (`src/async.cee`, proposed) or a separate package (D)? **Recommended: this package**;
   CeeSafe's `Async` is in the hosted profile, as this package's file locks already are.
3. **Hop:** `Async.blocking` per call (proposed) or a thread per connection (B)? **Recommended: `Async.blocking`**,
   with B left for if measurements ever ask for it.
4. **Interrupt:** add `Connection.interruptHandle` and `SqliteError.Interrupted` (proposed), which is the only part
   that touches the executor? **Recommended: yes**, as a first step on its own; it is useful to threads without
   async.
5. **Order:** this after decision 0001, so that the Laravel port can move to a pool of a shared memory database and
   `checkoutAsync` together? **Recommended: yes**, 0001 first.
