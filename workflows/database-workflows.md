# Database Workflows

Nautilus supports two main schema-to-database workflows:

- direct schema sync with `nautilus db ...`
- versioned migrations with `nautilus migrate ...`

This page covers the `db` command group.

## `db` Command Surface

| Command | Purpose |
| --- | --- |
| `nautilus db push` | Diff schema against the live database and apply changes immediately |
| `nautilus db status` | Show the pending diff without applying it |
| `nautilus db pull` | Introspect a live database and write a `.nautilus` schema |
| `nautilus db drop` | Drop tables and clear migration history |
| `nautilus db reset` | Drop and recreate schema state, or delete only data |
| `nautilus db seed` | Execute a SQL seed script |

## `db push`

Diff schema against the live database and apply changes immediately, `db push` is the fastest development loop, in production you should use a [reviewed migration workflow](migrations) instead:

```bash
nautilus db push --schema schema.nautilus
```

Current options:

| Option | Meaning |
| --- | --- |
| `--schema <SCHEMA>` | Explicit schema path |
| `--database-url <DATABASE_URL>` | Override datasource `url` / `direct_url` and environment variables |
| `--accept-data-loss` | Skip the destructive-change confirmation |
| `--rename-enum-label <ENUM.OLD=NEW>` | Preserve existing values when changing a [mapped enum label](/schema/models-relations-and-attributes#enum-labels-and-ordering). Repeat for multiple labels. |
| `--no-generate` | Apply schema changes without triggering client generation afterwards |


Important behavior:

- `db push` diffs the live database against the validated schema
- on PostgreSQL, declared datasource `extensions` are created before type, table, and index DDL
- on PostgreSQL, declared datasource `schemas` are created when missing but are never dropped
- implicit many-to-many relations create their synthesized join tables like other managed tables
- `view` blocks are read-only metadata and never produce create, alter, or drop DDL
- [`@@external` models](/schema/models-relations-and-attributes#external-tables) are excluded from schema diffs, and foreign keys on managed models can reference them
- destructive changes may require confirmation unless you pass `--accept-data-loss`
- if a stored composite is missing a required field, backfill it before pushing the schema change
- successful pushes regenerate the client unless `--no-generate` is used
- extra live PostgreSQL extensions are treated as destructive drops unless the datasource sets `preserve_extensions = true`

On PostgreSQL, Nautilus also compares declared
[grants and row-level security](/schema/postgresql-security),
[functions, procedures and triggers](/schema/postgresql-routines) and
[jobs](/schema/postgresql-jobs). Run `db status` to see which changes need
destructive-change confirmation before you push.

## `db status`

Show the pending diff without applying it, use this when you want a dry run:

```bash
nautilus db status --schema schema.nautilus
```

Options:

| Option | Meaning |
| --- | --- |
| `--schema <SCHEMA>` | Explicit schema path |
| `--database-url <DATABASE_URL>` | Override datasource connection |
| `--exit-code` | Exit with status 1 when changes are pending |

Use `db status` before `db push` when:

- you want to inspect pending DDL effects
- you suspect a destructive change
- you are comparing behavior across providers
- CI should fail when migrations leave the database out of sync with the schema. Run `nautilus db status --exit-code` against a database built from the committed migrations.

## `db pull`

`db pull` introspects a live database and writes a schema file.

Database views are emitted as read-only `view` blocks instead of being omitted.
The resulting block can be queried by generated clients, while later pushes and
migrations leave the database-owned view untouched.

```bash
nautilus db pull --database-url "$DATABASE_URL" --output pulled.nautilus
```

Current options:

| Option | Meaning |
| --- | --- |
| `--schema <SCHEMA>` | Optional schema file or directory used to resolve datasource values |
| `--database-url <DATABASE_URL>` | Explicit connection string override |
| `--output <OUTPUT>` | Output path, default `pulled.nautilus` |
| `--model-case <auto\|snake\|pascal>` | Naming mode for generated model names |
| `--field-case <auto\|snake\|pascal>` | Naming mode for generated field names |

After upgrading from 1.x, review fields mapped to the [new scalar types](/schema/models-relations-and-attributes#built-in-scalar-types) before the next `db push` or migration. `db pull` now preserves the distinctions for columns such as PostgreSQL `smallint`, `real`, `timestamptz`, `date`, `time`, `interval`, `inet` and `cidr`. Pull again or update those field types in the schema by hand to avoid unintended type changes.

Tables without a usable primary key become `@@ignore` models. Unrepresentable
MySQL column types become unmanaged `@ignore` fields. Defaults without a
schema equivalent are emitted as `@default(dbgenerated("…"))`. PostgreSQL
and MySQL enum labels that need a schema identifier are preserved with variant
`@map` attributes.

Nautilus emits `@@external` models for foreign-key targets
outside the inspection scope and preserves non-default
[index key ordering](/schema/models-relations-and-attributes#index-key-order).

PostgreSQL-specific behavior:

- when the datasource declares `schemas`, only those schemas are introspected and every pulled model or view receives `@@schema`
- installed extensions are serialized into datasource `extensions`
- extensions installed outside `public` are rendered with `extension(name = ..., schema = "...")`
- `citext`, `hstore`, `ltree`, PostGIS, and pgvector columns are mapped back to `Citext`, `Hstore`, `Ltree`, `Geometry`, `Geography`, and `Vector(N)` when possible
- Nautilus emits `[]!` for native arrays with `NOT NULL` and writes representable row-level security settings, policies, routines, triggers and pg_cron jobs
- pass the existing schema to preserve `roles`, `manage_functions`, `manage_triggers` and `manage_jobs`. The `roles` list selects which roles' `@@grant` declarations to write.


## `db drop`

This permanently drops tables and clears migration history. Run
`migrate apply` afterward to rebuild from the migration files.

On PostgreSQL, `db drop` also drops inspected routines. Scheduled
`pg_cron` jobs stay in place.

```bash
nautilus db drop --schema schema.nautilus
```

Options:

| Option | Meaning |
| --- | --- |
| `--schema <SCHEMA>` | Explicit schema path |
| `--database-url <DATABASE_URL>` | Explicit connection string override |
| `--force` | Skip the interactive confirmation |
| `--allow-remote` | Permit a non-local PostgreSQL or MySQL connection |

## `db reset`

Drop and recreate the schema, or delete its rows with `--only-data`.

On PostgreSQL, a full reset also drops inspected routines. Scheduled
`pg_cron` jobs survive the drop phase. The schema-apply phase reconciles jobs
with the datasource settings.

```bash
nautilus db reset --schema schema.nautilus
```

Options:

| Option | Meaning |
| --- | --- |
| `--schema <SCHEMA>` | Explicit schema path |
| `--database-url <DATABASE_URL>` | Explicit connection string override |
| `--force` | Skip the interactive confirmation |
| `--allow-remote` | Permit a non-local PostgreSQL or MySQL connection, including with `--only-data` |
| `--only-data` | Delete rows but keep the table structure |


## `db seed`

Run a SQL seed file using the project's datasource.

```bash
nautilus db seed ./seed.sql --schema schema.nautilus
```

Options:

| Option | Meaning |
| --- | --- |
| `<FILE>` | Path to the SQL seed file |
| `--schema <SCHEMA>` | Optional schema file or directory used to resolve the datasource |
| `--database-url <DATABASE_URL>` | Explicit connection string override |

`db seed` loads `.env` and uses `--database-url` if supplied. Otherwise it
uses the datasource's resolvable `direct_url`, then its `url`. With no
datasource URL configured, it uses `DATABASE_URL`.

The database parses the seed as a SQL script inside a transaction. DML rolls
back together on failure. MySQL DDL can commit implicitly.
