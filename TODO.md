# PenguinDB — Development TODO

> **Project:** PenguinDB  
> **Goal:** A lightweight, embedded, transactional relational database written in C.  
> **Initial platform:** Linux  
> **Language:** C17  
> **Initial workload:** General-purpose OLTP, with edge/offline applications as the first target use case.

This roadmap is intentionally ambitious but staged. Build and test each layer before depending on it elsewhere. A feature is not complete merely because the happy path works: it must also handle invalid input, I/O errors, and relevant failure cases.

## 0. Project foundations

- [x] Choose and document the licence.
- [x] Create the Git repository and initial commit.
- [x] Set up the CMake build.
- [x] Require C17 and disable compiler-specific language extensions.
- [x] Establish compiler warnings (`-Wall -Wextra -Wpedantic`).
- [x] Define a consistent error-code and error-reporting convention.
- [x] Add a small test executable and enable CTest.
- [x] Add a `.gitignore` for build directories, IDE files, and generated database files.
- [x] Document supported platforms and build instructions.
- [x] Decide and document the database file-format versioning policy.

## 1. Core API and database lifecycle

- [ ] Design the public C API and keep internal structures opaque.
- [ ] Implement `db_open()` and `db_close()`.
- [ ] Implement database creation and opening of existing files.
- [ ] Implement a version and build-information function.
- [ ] Define stable public error codes.
- [ ] Handle invalid paths, permissions, and failed file operations.
- [ ] Ensure one process can safely open and close a database before adding concurrency.

## 2. On-disk format and page storage

- [ ] Specify the database file header and its magic value.
- [ ] Store a file-format version in the header.
- [ ] Define a fixed page size (start with 4096 bytes).
- [ ] Define page identifiers and page types.
- [ ] Implement explicit byte-level encoding and decoding for on-disk fields.
- [ ] Do not write raw C structs directly to disk.
- [ ] Implement page reads and writes (`pager`).
- [ ] Implement database-file growth and page allocation.
- [ ] Implement page validation and basic corruption detection.
- [ ] Add unit tests for page encoding, decoding, and boundary conditions.
- [ ] Verify that pages can be written, closed, reopened, and read back correctly.

## 3. Records, schemas, and catalog

- [ ] Define the initial data types: `INTEGER`, `REAL`, `TEXT`, `BLOB`, and `BOOLEAN`.
- [ ] Define NULL representation.
- [ ] Implement record serialization and deserialization.
- [ ] Implement variable-length field handling.
- [ ] Implement a slotted-page layout for storing variable-sized records.
- [ ] Define table and column metadata structures.
- [ ] Implement the system catalog that stores table schemas.
- [ ] Implement table creation and lookup through the internal API.
- [ ] Add constraints: `NOT NULL` and primary key.
- [ ] Add tests for empty, large, NULL, and malformed records.

## 4. Indexing

- [ ] Implement a B+ Tree for integer keys.
- [ ] Implement search and point lookup.
- [ ] Implement insertion and leaf-node splitting.
- [ ] Implement internal-node splitting and root growth.
- [ ] Implement ordered iteration and range scans.
- [ ] Implement deletion, merging, and rebalancing.
- [ ] Persist B+ Tree nodes through the pager.
- [ ] Add a B+ Tree integrity checker.
- [ ] Test against a simple in-memory reference implementation using randomized operations.
- [ ] Add secondary indexes after the primary-key path is stable.

## 5. SQL front end

- [ ] Implement a tokenizer/lexer.
- [ ] Define an abstract syntax tree (AST).
- [ ] Implement a parser with clear syntax errors and source positions.
- [ ] Support `CREATE TABLE`.
- [ ] Support `DROP TABLE`.
- [ ] Support `INSERT INTO`.
- [ ] Support `SELECT` with column selection and `*`.
- [ ] Support `WHERE` with comparisons.
- [ ] Support `UPDATE` and `DELETE`.
- [ ] Support `AND`, `OR`, and parentheses in expressions.
- [ ] Support `ORDER BY` and `LIMIT`.
- [ ] Support `CREATE INDEX` and `DROP INDEX`.
- [ ] Add SQL parser tests, including malformed and adversarial input.

## 6. Query execution and planning

- [ ] Define a small, explicit query execution model.
- [ ] Implement table scans.
- [ ] Implement filter and projection operators.
- [ ] Implement insert, update, and delete execution.
- [ ] Implement sorting and limit operators.
- [ ] Use a primary-key index for eligible point lookups.
- [ ] Use secondary indexes where appropriate.
- [ ] Add a basic `EXPLAIN` or query-plan inspection command.
- [ ] Compare query results against expected results in integration tests.

## 7. Transactions and durability

- [ ] Define transaction states and lifecycle.
- [ ] Implement `BEGIN`, `COMMIT`, and `ROLLBACK`.
- [ ] Specify the atomicity and durability guarantees precisely.
- [ ] Implement a write-ahead log (WAL) record format.
- [ ] Append WAL records before writing affected database pages.
- [ ] Define and test the required flush/synchronization ordering.
- [ ] Implement commit records and durable commit acknowledgement.
- [ ] Implement startup recovery.
- [ ] Ignore or undo incomplete transactions during recovery, according to the chosen WAL design.
- [ ] Implement checkpoints.
- [ ] Add crash-injection tests at transaction and checkpoint boundaries.
- [ ] Verify that committed transactions survive crashes and incomplete transactions do not appear committed.

## 8. Concurrency and locking

- [ ] Start with one writer and multiple readers.
- [ ] Define database-level and transaction-level locking rules.
- [ ] Implement process-level file locking.
- [ ] Implement in-process connection synchronization.
- [ ] Add a configurable busy timeout.
- [ ] Test competing readers and writers across threads and processes.
- [ ] Document isolation behavior and limitations.
- [ ] Consider MVCC only after the single-writer model is correct and tested.

## 9. Buffer pool and performance

- [ ] Add a bounded page cache/buffer pool.
- [ ] Track page pin counts and dirty pages.
- [ ] Implement a simple eviction policy (for example, LRU or clock).
- [ ] Add cache hit/miss and page I/O counters.
- [ ] Benchmark inserts, point lookups, range scans, and table scans.
- [ ] Profile before optimizing.
- [ ] Measure memory use and database-file growth.
- [ ] Record benchmark methodology and results.

## 10. CLI and developer tooling

- [ ] Build an interactive SQL shell.
- [ ] Support opening a database file from the command line.
- [ ] Support multi-line SQL statements and statement termination.
- [ ] Print tabular query results and useful errors.
- [ ] Add `.help`, `.quit`, and database-inspection commands.
- [ ] Add an integrity-check command.
- [ ] Add a database statistics command.
- [ ] Add examples that use the public C API without SQL.

## 11. Reliability, security, and release hardening

- [ ] Run unit and integration tests in CI.
- [ ] Run AddressSanitizer and UndefinedBehaviorSanitizer builds.
- [ ] Run a memory checker such as Valgrind.
- [ ] Fuzz the SQL lexer and parser.
- [ ] Fuzz or property-test page and record decoders.
- [ ] Test disk-full, permission, short-read, and short-write failures.
- [ ] Test malformed and corrupted database files.
- [ ] Test recovery after forced process termination.
- [ ] Document thread-safety and process-safety guarantees.
- [ ] Document file-format compatibility and backup expectations.
- [ ] Publish known limitations before calling a version production-ready.

## 12. Later features — do not start here

- [ ] Add `JOIN` support.
- [ ] Add aggregation and `GROUP BY`.
- [ ] Add composite indexes.
- [ ] Add foreign keys and additional constraints.
- [ ] Add prepared statements and parameter binding to the C API.
- [ ] Add a backup/restore facility.
- [ ] Add read-only database mode.
- [ ] Evaluate MVCC and more advanced concurrency.
- [ ] Evaluate a client/server mode only if a real use case requires it.
- [ ] Evaluate replication only if a real use case requires it.
