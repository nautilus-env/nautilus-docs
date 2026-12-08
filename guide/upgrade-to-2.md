# Upgrade from Nautilus 1.x to 2.0

Upgrade the CLI and regenerate clients together. Review the schema and the
application call sites below before deploying Nautilus 2.0.

## Upgrade the CLI and Regenerate Clients

1. Upgrade the CLI through your existing installation channel. Once 2.0 is installed, [the `update` command](/reference/cli/runtime-and-tools#nautilus-update) can preview future updates.
2. Check each generator's `output`. Relative paths now resolve from the schema file that declares the generator. Generation requires a `.nautilus-generated` marker in nonempty output directories. Move old generated clients out of the way once or choose a fresh output directory. Keep hand-written code outside the output directory.
3. Regenerate each client with `nautilus generate --schema <SCHEMA>`. Generated 2.0 Python, JavaScript and Java clients require a 2.0 engine. Python installations and clients also require Python 3.11 or later.
4. Point `NAUTILUS_ENGINE_PATH` or Java's `NautilusOptions.enginePath(...)` at `nautilus` if you set an override. Generated clients launch `nautilus engine serve`. See [engine lookup, timeouts and restart options](/clients/language-notes#engine-lookup-and-timeouts).

## Review the Schema and Database

- Rename any model, enum or composite type named `SmallInt`, `Float4`, `DateTimeTz`, `Date`, `Time`, `Interval`, `Inet` or `Cidr`. Rename any field named `_count`.
- If you used `db pull` on 1.x, [review the inferred types](/workflows/database-workflows#db-pull) before applying the next schema change. PostgreSQL `smallint`, `real` and `timestamptz` now preserve their SQL types when pulled and pushed.
- On MySQL, check the [TLS and collation changes](/providers/mysql#connections-in-nautilus-2-0). On PostgreSQL, `hostaddr` and `PGHOSTADDR` now supply the address directly, while `host` names the server for TLS.
- Add `--allow-remote` to intentional remote PostgreSQL or MySQL `db drop` and `db reset` calls, including `--only-data`. The flag is required even with `--force`.
- Enums now sort by declaration order on every provider. Check range filters, cursor pagination or aggregates that relied on label ordering.
- `migrate apply` and `migrate rollback` stop at history mismatches. Restore missing or changed migration files, or verify the database and [repair the history](/workflows/migrations#repair-migration-history).

## Review Application Code

- Python models built from engine results skip Pydantic validation. A returned `NULL` column is now part of `model_fields_set` and appears in `model_dump(exclude_unset=True)`.
- Use schema field names inside Python composite dictionaries. For example, replace `eta_minutes` with `etaMinutes` if the composite declares `etaMinutes`.
- Replace delegate methods `raw_query` / `raw_stmt_query` and `rawQuery` / `rawStmtQuery` with [the client or transaction client's query and execute methods](/clients/query-api#raw-sql). Pass bound values separately.
- For `findUnique` and `findUniqueOrThrow`, supply equality values for a complete key. Move other predicates to `findFirst` or `findFirstOrThrow`. Within relation includes, use `take` and `skip` to page child rows.
- Bulk create rows accept scalar fields. Move relation fields to [nested writes](/clients/query-api#nested-relation-writes) through `create` or `update`. A nested `createMany` accepts only `data`.
- Java models with to-many relations add a `relationCount` record component. If you call the canonical constructor directly, supply that argument. Rust struct literals for models with to-many relations must supply `_count`.
- A [generated Rust client](/clients/#rust) now has its own manifest and requires Rust 1.94 or later. `DateTime` uses `time::PrimitiveDateTime`. For list fields, replace `contains_elem`, `contains_all` and `overlaps` with `has`, `has_every` and `has_some`. List updates use `ListUpdate::Set` or `ListUpdate::Push`.

## Update Direct Rust Crate and RPC Integrations

- Use `ColumnRef` for structured table and column names in Rust expressions, ordering and `distinct`. For RPC requests, use field names in `select`, `distinct`, `orderBy`, `cursor` and `nearest.field`, including names that contain `__`.
- Read `EngineState` through its accessors and transaction methods. Public engine startup and state creation return `EngineError`. Use `nautilus_codegen::type_helpers::field_to_rust_type` for code generation that called `ScalarType::rust_type`.
- Build a `nautilus_dialect::Sql` value with `Sql::new(text, params)`. Public protocol results expose `ResultJson` and `RpcResponse::write_line`. Protocol 2 sends row arrays in column order. The 2.0 engine still understands protocol 1, but direct RPC callers must use `query.queryRaw` or `query.executeRaw` in place of the old raw SQL methods.

See the release changelog for the full list of fixes and low-level API changes. [Nautilus v2.0.0 changelog](https://github.com/nautilus-env/nautilus/blob/v2.0.0/CHANGELOG.md#version-200)
