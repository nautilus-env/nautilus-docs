# SQLite

SQLite is the easiest way to get started with Nautilus locally.

## Datasource

```prisma
datasource db {
  provider = "sqlite"
  url      = "sqlite://./nautilus.db"
}
```

## Why SQLite Is Great for Learning

- no separate database server required
- easiest local validation and iteration story

## Important SQLite Limits

- no native enum type
- no `Jsonb`
- no advanced index families like `Gin`, `Gist`, or `Brin`
- fewer `ALTER TABLE` capabilities, so some diffs may rebuild tables instead of altering them in place

## Migrations and Transactions

Table rebuilds preserve autoincrement sequences, indexes, triggers, dependent
views, collations, and constraint conflict policies where the rebuilt schema
still supports them. Review generated SQL for objects that depend on changed
columns. `db reset --only-data` also works when the database has no
`sqlite_sequence` table.

Transactions acquire the write lock at startup with `BEGIN IMMEDIATE`.
The generated transaction client runs its statements on that connection.

## Decimal Values

SQLite stores decimals using integer or floating-point storage. The engine
rounds writes and arithmetic updates to the field's declared scale and
rejects values beyond its precision. It also rejects values beyond 15
significant digits unless the rounded value is a whole number that fits in a
signed 64-bit integer. The generated Rust direct path binds and reads the
same representations and leaves these scale and precision checks to the caller.

## Recommended Modeling Style on SQLite

- prefer `@store(json)` for arrays and composite fields
- keep examples portable unless you explicitly want provider-specific behavior
- use SQLite for zero-setup experimentation, not as proof that every provider-specific feature is portable
