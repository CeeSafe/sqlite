# Decision 0001 — Named in-memory databases shared by the connections of a process

- Status: **Accepted** by the owner, 2026-12-17, every question of §6 answered as recommended (1 in-memory forms only;
  2 file locks; 3 the registry; 4 keep refusing `:memory:` in a pool; 5 ATTACH included). Proposed the same day.
- Raised by: Laravel for Rust's port to CeeSafe, `CEESAFE_GAPS.md` section "sqlite" (checked against e13adbf):
  "`:memory:` is a private database for each connection, as in SQLite, and there is no pool to keep one connection
  open." Laravel's tests use `sqlite::memory:` and expect every query of a test to see one database; the port uses a
  file in a temporary directory instead.
- Relates to: README.md "The API" (Configuration: "`file:` URIs are refused"), `src/api.cee`
  (`Connection.openWaiting`), `src/session.cee` (`Session.openWith`, `attachDatabase`, `privateDatabasePath`),
  `src/pool.cee` (`ConnectionPool.open` refuses `:memory:`).

## 1. Context

**What the engine does today.**

- `:memory:` and the empty name give a *private* database, as SQLite's do: here a file of its own in the temporary
  directory (`privateDatabasePath("sqlite-memory-")`), removed when the session closes. `ATTACH ':memory:'` and
  `ATTACH ''` likewise.
- A name starting `file:` is refused ("URI file names are not supported; give a file's path"), in `Connection.open`,
  `openReadOnly` and their `…Waiting` forms. ATTACH takes the text as a path.
- `ConnectionPool.open(":memory:", n)` is refused: its connections would share nothing.

**What the Laravel port needs.** Laravel for Rust runs on sqlx. sqlx turns `sqlite::memory:` into a *named, shared*
in-memory database, `file:sqlx-in-memory-<n>?mode=memory&cache=shared`, so that the connections of its pool see one
database, which lives while the pool keeps a connection open. The CeeSafe port opens a connection for each
`DatabaseManager.connection` (there is no pool library: the gap list's "Database connection pool"), so a `:memory:`
database is gone between two queries of one test.

**What SQLite offers** (checked with SQLite 3.53.1, Python's `sqlite3` module, `uri=True`):

| Opened as | What it is |
|---|---|
| `:memory:`, `file::memory:` | a private database |
| `file:NAME?mode=memory` | a private database (the name is not shared without `cache=shared`) |
| `file:NAME?mode=memory&cache=shared` | the database `NAME`, shared by every connection of the process that opens the same name |
| `file::memory:?cache=shared` | one shared database named `:memory:` |

- A shared one lives while a connection has it open; when the last closes it is gone (a later open is empty).
- `PRAGMA database_list` shows its file as empty; `journal_mode` is `memory` and cannot become `wal`.
- ATTACH takes the same URIs (`ATTACH 'file:m2?mode=memory&cache=shared' AS m2`), on a connection opened with URIs
  enabled.
- Between connections of the shared cache, SQLite locks **tables**, not the file: while one connection has written
  `t` in an open transaction, another's `SELECT * FROM t` fails at once with SQLITE_LOCKED, "database table is
  locked: t" (no busy timeout applies), and `PRAGMA read_uncommitted` lets readers see uncommitted rows.

**What makes it cheap here.** A private database is already an ordinary file in the temporary directory, and two
connections of one process to one file are already kept apart by SQLite's file locks (open-file-description locks,
README "The pool and threads"). A shared in-memory database is then *a private file that several connections open*,
found by its name and removed when the last of them closes.

## 2. Decision

### 2.1 The names

`Connection.open`, `openWaiting`, `ConnectionPool.open` and ATTACH accept SQLite's in-memory URIs:

- `file:NAME?mode=memory&cache=shared` and `file::memory:?cache=shared`: the process's shared database `NAME`
  (`:memory:` for the second). Parameters are SQLite's (`sqlite3ParseUri`): `%HH` escapes decoded in the name and
  values, `&`-separated, order free, unknown parameters ignored as SQLite ignores them.
- `file::memory:` and `file:NAME?mode=memory` without `cache=shared` (or with `cache=private`): a private database,
  as `:memory:`.
- Every other `file:` URI is refused as today, with the message saying only the in-memory forms are taken
  (question 1 asks whether to take file URIs too). `vfs=` is refused ("no such vfs: X"), as SQLite refuses an
  unknown VFS.
- `openReadOnly` of a shared name opens it read-only (SQLITE_OPEN_READONLY on a memory database), which still needs
  the database to exist: "unable to open database file" when no connection has it.
- `:memory:` and `""` stay private, as in SQLite.

### 2.2 The registry

- `src/memory.cee` (new): a process-wide `static SHARED: Mutex<Vector<SharedMemoryDatabase>>`
  (`Mutex<T>.constant`, ceesafec ADR 0211), each entry `{ name: ByteString, path: OsString, users: usize }`.
- Opening a shared name, under the mutex: find the entry or make one with a new `privateDatabasePath("sqlite-shared-")`,
  and count one more user. The session keeps a `SharedMemoryLease` (the name), whose `drop` block, under the mutex,
  counts one fewer and, at none, removes the entry and the files (`removeDatabaseFiles`). A lease in a drop block
  covers every way a database leaves a session: `close`, a dropped `Connection`, DETACH, `closeOthers`, a failed
  open.
- The file is created and removed under the mutex, so an open racing the last close either finds the entry (and
  keeps the file) or makes a new, empty database, never a half-removed one.
- `PRAGMA database_list` shows the file as empty, as for `:memory:` (`databaseShownPaths`).
- `journal_mode` answers `delete` as it does for `:memory:` today; WAL is refused on a shared memory database
  (`PRAGMA journal_mode = wal` answers `delete`, as SQLite answers `memory`), since a `-wal` and `-shm` beside a
  file every user removes would outlive nothing useful.

### 2.3 Concurrency: file locks, not table locks

Connections to a shared memory database are kept apart as connections to one file are: readers together, one
writer, a commit waiting for readers up to the busy timeout, `SqliteError.Busy` ("database is locked") after it.
That differs from SQLite's shared cache, documented in README.md's differences with a test that shows it:

| Case | SQLite (shared cache) | Here |
|---|---|---|
| a reader while another connection's transaction has written | SQLITE_LOCKED at once, for the tables written ("database table is locked: t"); other tables can be read | the reader sees the last commit (rollback journal: until the writer commits, which waits for readers) |
| two writers | SQLITE_LOCKED on the second | the second waits up to its busy timeout, then `Busy` |
| `PRAGMA read_uncommitted` | readers see uncommitted rows | ignored |

The file-lock behaviour is the one an application gets from a file database, which is what Laravel's tests used
before (`CEESAFE_GAPS.md`: "the tests use a file in a temporary directory"), and it needs no new locking code.

### 2.4 The pool

`ConnectionPool.open("file:NAME?mode=memory&cache=shared", n)` is taken: its connections share the database, and
the pool's idle connection keeps it alive as long as the pool lives (the pool keeps the first connection it opens).
`:memory:` stays refused, the message naming the shared form.

That is what the Laravel port needs: a `sqlite::memory:` URL becomes `file:laravel-memory-<n>?mode=memory&cache=shared`
(sqlx's own translation), opened through a `ConnectionPool` that the `DatabaseManager` keeps, or through one
connection the manager holds open for the database's lifetime. (A pool checkout blocks its thread while every
connection is out; from async code that is the subject of decision 0002.)

## 3. Alternatives considered

- **A. A pool-private database: `ConnectionPool.open(":memory:", n)` shares one private file among the pool's
  connections.** No URIs and no process-wide state, and the pool's lifetime is the database's. But it is not
  SQLite's meaning of `:memory:` (each connection its own), only a pool can share, and URLs written for SQLite or sqlx
  (`file:…?mode=memory&cache=shared`) still fail. It could be added later on top of the registry.
- **B. An explicit handle: `var db = MemoryDatabase.create()?; var c = db.connect()?;`.** The most CeeSafe-like
  (ownership says when the database ends, no static), but no code written for SQLite opens a database that way, and
  the Laravel port would still have to map URLs onto it and keep the handle somewhere. It is a good *additional*
  API if the owner prefers to avoid a static (question 3).
- **C. A real in-memory pager** (pages in a `Vector`, no file), shared through an `Arc<Mutex<…>>`. It is what SQLite
  does and would make memory databases faster and leave nothing on disk, but the pager, journal and locks are built
  around a file: a much larger change, independent of sharing. It can come later behind the same names.
- **D. SQLite's shared-cache table locking** (SQLITE_LOCKED, `read_uncommitted`). Faithful, but a second locking
  scheme over the file locks, for a mode SQLite itself discourages ("shared-cache mode is obsolete" in its
  documentation). Not proposed.
- **E. Do nothing**: the port keeps using a temporary file. It works, but every port from a language whose SQLite
  driver shares `:memory:` meets the same gap.

## 4. Consequences

- **API:** no new type or method; `Connection.open` and `ConnectionPool.open` take more names, and ATTACH too. Code
  that relied on `file:` being refused (none in this repository) would see opens succeed.
- **Semantics:** a process-wide registry, the first global state of the package. Shared databases are still files
  in the temporary directory, removed by the last close; a process that is killed leaves them, as it leaves
  `:memory:` files today.
- **Differences from SQLite**, listed in README.md: §2.3's locking, and `journal_mode` answering `delete`.
- **Size:** about 250 lines (URI parsing about 80, registry and lease about 80, open, ATTACH and pool about 40, README
  and messages) and about 200 lines of tests.

## 5. Testing

- **Differential, where sqlite3 can answer:** the existing scripts' answers on a connection opened as
  `file:t?mode=memory&cache=shared` equal sqlite3's on `:memory:` (the shell takes URIs: `sqlite3 'file:…'`).
- **Sharing:** two connections see each other's commits; a third name is a database of its own; `mode=memory`
  without `cache=shared`, `file::memory:` and `:memory:` are private; `file::memory:?cache=shared` is shared.
- **Lifetime:** after the last close (and after the last *drop* without close, and after DETACH of the last
  attachment) the name opens an empty database and the temporary file is gone; while one connection lives, it
  persists.
- **Locks:** a writer's open transaction makes another connection's commit wait and then fail with `Busy` after its
  busy timeout; readers read during a write; §2.3's differences shown against Python's `sqlite3` module where it is
  installed (else the test states SQLite's answer, as `APPLE_DIFFERS` does).
- **Threads and the pool:** `Arc<ConnectionPool>` of a shared name, used by four threads inserting and counting;
  racing opens and closes of one name from several threads leave one database or none, never an error.
- **ATTACH** of a shared name from two connections; `database_list` shows an empty file.
- **URI parsing:** `%HH` escapes, parameter order, unknown parameters, `vfs=`, `cache=private`, `mode=ro` on a memory
  name, and other `file:` URIs still refused.
- The leak check of `ceesafec test` passes with the registry empty at the end of each test.

## 6. Questions for the owner

1. **Which `file:` URIs?** Only the in-memory forms (proposed), or SQLite's URI syntax for files as well
   (`file:/path/app.db?mode=ro`, `mode=rwc`, `immutable=1`)? **Recommended: only the in-memory forms now**; file URIs
   when a user asks, as a separate change.
2. **Locking:** file locks with `Busy` after the busy timeout (§2.3, proposed), rather than SQLite's shared-cache table
   locks and SQLITE_LOCKED? **Recommended: file locks**, documented as a difference.
3. **A process-wide registry** (a `static Mutex`), or an explicit `MemoryDatabase` handle instead (alternative B)?
   **Recommended: the registry**, so that names written for SQLite and sqlx work as they are; B can be added beside
   it if wanted.
4. **The pool and `:memory:`:** keep refusing `ConnectionPool.open(":memory:")` (proposed) or make it a pool-private
   shared database as sqlx does (alternative A)? **Recommended: keep refusing**, and name the shared URI in the
   message, so `:memory:` means what it means in SQLite everywhere.
5. **ATTACH of shared names**: included (proposed)? **Recommended: yes**, it is the same code path.
