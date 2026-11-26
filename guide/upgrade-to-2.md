# Upgrade from Nautilus 1.x to 2.0

This guide covers the upcoming 2.0 release. Check the installed CLI and the binaries used by each app before regenerating clients.

## Upgrade the CLI and Regenerate Clients

1. Upgrade the CLI through your existing installation channel. Once 2.0 is installed, [the `update` command](/reference/cli/runtime-and-tools#nautilus-update) can preview future updates.
2. Regenerate each client with `nautilus generate --schema <SCHEMA>`. Generated 2.0 Python, JavaScript and Java clients require a 2.0 engine. A 2.0 engine can also serve a client that still speaks protocol 1.
3. Point `NAUTILUS_ENGINE_PATH` or Java's `NautilusOptions.enginePath(...)` at `nautilus` if you set an override. Generated clients launch `nautilus engine serve`. The lookup order and the default 30-second response timeout are in [Language-Specific Notes](/clients/language-notes#engine-lookup-and-timeouts).

## Review the Schema and Database

- Rename any model, enum or composite type named `SmallInt`, `Float4`, `DateTimeTz`, `Date`, `Time`, `Interval`, `Inet` or `Cidr`. Rename any field named `_count`.
- If you used `db pull` on 1.x, [review the inferred types](/workflows/database-workflows#db-pull) before applying the next schema change. PostgreSQL `smallint`, `real` and `timestamptz` now preserve their SQL types when pulled and pushed.
- On MySQL, check the [TLS and collation changes](/providers/mysql#connections-in-nautilus-2-0). On PostgreSQL, `hostaddr` and `PGHOSTADDR` now supply the address directly, while `host` names the server for TLS.
- `DateTime` values outside years −9999 through 9999, and leap-second timestamps such as `23:59:60`, are rejected by the new Rust date and time library.

## Review Application Code

- Python models built from engine results skip Pydantic validation. A returned `NULL` column is now part of `model_fields_set` and appears in `model_dump(exclude_unset=True)`.
- Bulk create rows accept scalar fields. Move relation fields to [nested writes](/clients/query-api#nested-relation-writes) through `create` or `update`. A nested `createMany` accepts only `data`.
- Java models with to-many relations add a `relationCount` record component. If you call the canonical constructor directly, supply that argument. Rust struct literals for models with to-many relations must supply `_count`.
- A [generated Rust client](/clients/#rust) now has its own manifest and requires Rust 1.94 or later. `DateTime` uses `time::PrimitiveDateTime`. For list fields, replace `contains_elem`, `contains_all` and `overlaps` with `has`, `has_every` and `has_some`. List updates use `ListUpdate::Set` or `ListUpdate::Push`.

## Update Direct Rust Crate and RPC Integrations

- Use `ColumnRef` for structured table and column names in Rust expressions, ordering and `distinct`. For RPC requests, use field names in `select`, `distinct`, `orderBy`, `cursor` and `nearest.field`, including names that contain `__`.
- Read `EngineState` through its accessors and transaction methods. Public engine startup and state creation return `EngineError`. Use `nautilus_codegen::type_helpers::field_to_rust_type` for code generation that called `ScalarType::rust_type`.
- Build a `nautilus_dialect::Sql` value with `Sql::new(text, params)`. Public protocol results expose `ResultJson` and `RpcResponse::write_line`; see the [upstream changelog](https://github.com/nautilus-env/nautilus/blob/main/CHANGELOG.md) for the Rust API changes and response formats.
