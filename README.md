# d_rocket_engine_postgres

<p align="center">
  <img src="assets/banner.png" alt="d_rocket_engine_postgres banner" width="100%">
</p>

> **PostgreSQL engine for [d_rocket 3.0](https://pub.dev/packages/d_rocket).**
> The runtime that powers the `PgDb` facade over the
> Postgres wire protocol. Lockstep with
> [`d_rocket_engine_sqlite`](https://pub.dev/packages/d_rocket_engine_sqlite):
> the Postgres engine in the 3.0 compatibility line.

`d_rocket` is engine-agnostic. Each database
backend (SQLite, Postgres, IndexedDB on the web, …)
ships as its own `d_rocket_engine_*` package.
This package is the **Postgres** implementation.

## When to use this package

| Backend | Use case |
| --- | --- |
| `d_rocket_engine_sqlite` | Local / single-user apps. Embedded engine. ~500KB binary. |
| `d_rocket_engine_postgres` | Multi-user / multi-machine apps. Server-side backend. |
| `d_rocket_engine_web` | Browser runtime backed by IndexedDB. |

For a single-player or single-user app,
**`d_rocket_engine_sqlite` is the right choice** —
the binary is smaller and the engine has no
network round-trips. For a multi-user / server-side
app, **`d_rocket_engine_postgres` is the right
choice** — Postgres handles concurrent writers,
replication, and large datasets.

## Status: 3.0.0 compatibility line

| Feature | Current contract |
| --- | --- |
| `PostgresEngine` (`DbEngine`) | Supported |
| `PostgresQueryProvider` (`AsyncQueryProvider`) | Supported |
| `PgDb` facade + `DbContext` | Supported |
| `dRocketPostgres()` registration | Supported |
| Auto-migrator through d_rocket core | Supported |
| `BEGIN` / `COMMIT` / `ROLLBACK` | Supported |
| `?` placeholder rewrite to `$N` | Supported |
| Error wrapping with `DatabaseException` | Supported |
| SQL LINQ pushdown | Explicitly SQLite-only |
| Connection pooling | Built-in `PostgresPool` with configurable min/max connections |
| `LISTEN` / `NOTIFY` | `PostgresListenNotify` uses a dedicated listener connection |
| libpq FFI | Not included; wire protocol only |

## What you can do

* Connect to any Postgres 9.6+ instance over TCP.
* Run raw SQL (SELECT / INSERT / UPDATE / DELETE) with
  `?`-style placeholders (auto-rewritten to `$N`).
* Use the engine-agnostic `DbContext` for
  migrations, change tracking, and the
  auto-migrator (via `db.context`).
* Open the connection from a URL or from
  individual host/port/database/username/password.
* Use `PostgresListenNotify` for typed LISTEN/NOTIFY events. The `PgDb.provider`
  property exposes the shared `AsyncQueryProvider` contract; applications that
  need a raw `package:postgres` connection can open an explicit
  `PostgresQueryProvider` and own its lifecycle.

## Explicit boundaries

* SQL LINQ `Queryable<T>` pushdown is not advertised for this engine. Use
  `db.provider.selectAsync(...)` and `db.provider.executeAsync(...)` for raw
  asynchronous SQL. SQLite remains the authoritative LINQ engine.
* The built-in pool is intentionally asynchronous and exposes the common
  `AsyncQueryProvider` contract. A transaction pins all operations to one
  physical connection until commit or rollback, so temporary tables and
  session state remain valid inside the transaction.

## Wire protocol vs libpq FFI

This package uses `package:postgres` (by
stablekernel), a **pure-Dart** implementation
of the Postgres v3 wire protocol over TCP. It
is **not** an FFI binding to libpq. The
trade-off:

| | Wire protocol (`postgres`) | libpq FFI |
| --- | --- | --- |
| Native lib to bundle | None (pure Dart) | `libpq.so` / `libpq.dylib` |
| Works on Flutter Web | ✅ | ❌ |
| Works on Android / iOS | ✅ | ✅ (with extra setup) |
| Bulk `COPY` support | Limited (extended query only) | Full |
| `LISTEN` / `NOTIFY` async | Polling | Native (PQconsumeInput) |
| Server-side cursors | Partial | Full |
| Network transport | TCP only | TCP / Unix socket |

The wire protocol covers the common
case and works on every platform Dart
supports (including Flutter on Android, iOS,
and Web). A future release may add a
parallel `libpq` FFI binding for cases that
need libpq's extra features; that capability
is not part of the current package contract.

## Usage

### pubspec.yaml

```yaml
dependencies:
  d_rocket: ^3.0.0
  d_rocket_engine_postgres: ^3.0.0
```

### main.dart

```dart
import 'package:d_rocket_engine_postgres/d_rocket_engine_postgres.dart';

Future<void> main() async {
  // Required: register the Postgres engine
  // once at app startup. Without this call,
  // `PgDb.open` throws a clear "no engine
  // registered" error.
  dRocketPostgres();
  initializeD();

  final db = await PgDb.open(
    url: 'postgres://app:secret@localhost:5432/mydb',
  );
  try {
    // Raw SQL with `?` placeholders.
    // (The provider auto-rewrites them to $N.)
    final rows = await db.provider.selectAsync(
      'SELECT id, name FROM users WHERE active = ?',
      [true],
    );
    print(rows);
  } finally {
    await db.close();
  }
}
```

### Opening a connection

```dart
// From a URL.
final db = await PgDb.open(
  url: 'postgres://app:secret@localhost:5432/mydb',
);

// From a URL with no embedded password.
final db = await PgDb.open(
  url: 'postgres://app@localhost:5432/mydb',
  password: 'secret',
);

// From individual parameters.
final provider = await PostgresQueryProvider.open(
  host: 'localhost',
  port: 5432,
  database: 'mydb',
  username: 'app',
  password: 'secret',
);
```

### Using the auto-migrator

```dart
dRocketPostgres();
initializeD();

final db = await PgDb.open(
  url: 'postgres://app:secret@localhost:5432/mydb',
  entityMetas: [bookMeta, authorMeta],
  autoMigrate: true, // runs the auto-migrator
);
```

The auto-migrator lives in d_rocket core and is
engine-agnostic. It creates the `schema_state`
table on first run and applies the safe diffs
(create column, drop column, etc.).

## Topics & search keywords

`postgres` `postgresql` `d_rocket` `engine`
`engine-agnostic` `wire-protocol` `libpq` `orm`
`pubspec` `flutter` `dart`

## License

MIT. See [LICENSE](https://github.com/torogoz-tech/d_rocket_engine_postgres/blob/main/LICENSE).

## Author

**Abner Velasco** — *Arquitecto de Soluciones*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Abner%20Velasco-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abnervelasco/)
