# d_rocket_engine_postgres 3.0.1

This maintenance release hardens the runtime contract and adds regression
coverage for the coordinated 3.0.1 package family.

Aligned with the d_rocket 3.0.0 core contract. The Postgres engine keeps its
explicit asynchronous provider and typed raw-SQL boundaries, connection pool,
LISTEN/NOTIFY support and shared contract tests.

`PgDb.provider` exposes `AsyncQueryProvider`, so the facade works with the
built-in `PostgresPool`. Operations inside `beginTransactionAsync()` and
`commitAsync()` or `rollbackAsync()` remain pinned to the same physical
connection. `LISTEN/NOTIFY` obtains a separate dedicated listener connection.

This package does not claim full SQLite LINQ push-down parity.
