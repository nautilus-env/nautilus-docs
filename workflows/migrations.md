# Migrations

Nautilus migrations use the same underlying diff engine as `db push`, but they materialize the change set as versioned SQL files before application.

## When to Use Migrations

Use migrations when you need:

- reviewed SQL files in version control
- reproducible deployment order
- rollback files alongside forward files
- a production-friendly workflow

Use `db push` when you need speed in development and do not want to maintain migration files yet.

## Migration Command Surface

| Command | Purpose |
| --- | --- |
| `nautilus migrate generate [LABEL]` | Create a new migration from the current schema diff |
| `nautilus migrate generate --baseline` | Create the first migration offline from the schema |
| `nautilus migrate apply` | Apply pending migrations in chronological order |
| `nautilus migrate rollback` | Roll back the last applied migration set |
| `nautilus migrate status` | Show applied vs pending migrations |
| `nautilus migrate resolve` | Reconcile recorded history after adopting or repairing a database |

## How the Workflow Looks

### 1. Generate a migration

```bash
nautilus migrate generate add_users --schema schema.nautilus
```

Options:

| Option | Meaning |
| --- | --- |
| `[LABEL]` | Human-readable label such as `add_users` |
| `--schema <SCHEMA>` | Explicit schema path |
| `--database-url <DATABASE_URL>` | Connection override |
| `--migrations-dir <MIGRATIONS_DIR>` | Custom migrations directory |
| `--rename-enum-label <ENUM.OLD=NEW>` | Preserve existing values when changing a [mapped enum label](/schema/models-relations-and-attributes#enum-labels-and-ordering). Repeat for multiple labels. |

By default, Nautilus writes to `migrations/` beside the schema file. When `--schema` names a directory, `migrations/` is a sibling of that directory. Pass `--migrations-dir` to use a different location.

Online generation stops if a migration is pending. Apply the pending file to the database you use for generation before diffing the next schema change.

### 2. Review the generated SQL

Each migration is a directory named after its timestamp and label, holding the
forward and rollback SQL:

```text
migrations/
  20260301120000_add_users/
    up.sql
    down.sql
```

Review these before applying them to shared environments.

### 3. Apply migrations

```bash
nautilus migrate apply --schema schema.nautilus
```

Options:

| Option | Meaning |
| --- | --- |
| `--schema <SCHEMA>` | Explicit schema path |
| `--database-url <DATABASE_URL>` | Connection override |
| `--migrations-dir <MIGRATIONS_DIR>` | Custom migrations directory |

### 4. Check status

```bash
nautilus migrate status --schema schema.nautilus
```

Status lists applied, pending and partially applied migrations. When migration files are available locally, Nautilus compares them with its recorded history and reports edited SQL and missing migration directories. Apply and rollback stop when they find either kind of history mismatch.

### 5. Roll back if needed

```bash
nautilus migrate rollback --schema schema.nautilus --steps 1
```

Options:

| Option | Meaning |
| --- | --- |
| `--steps <STEPS>` | Number of applied migrations to roll back, default `1` |
| `--schema <SCHEMA>` | Explicit schema path |
| `--database-url <DATABASE_URL>` | Connection override |
| `--migrations-dir <MIGRATIONS_DIR>` | Custom migrations directory |

Review `down.sql` before rolling back, including across a baseline. If the
generated file requires manual SQL, Nautilus refuses to roll it back
automatically. Complete the reversal first, then reconcile the history.

## Baseline an Existing Database

1. Capture the managed schema in a `.nautilus` file. Use [`db pull`](/workflows/database-workflows#db-pull) to start from a live database.
2. Run `nautilus migrate generate --baseline --schema schema.nautilus` in a project with an empty migrations directory. The command uses the datasource provider and works offline.
3. Review `up.sql` and `down.sql`. Add any database objects new deployments need that the schema cannot represent.
4. Verify that the existing database already matches `up.sql`. Record the migration with `nautilus migrate resolve --applied MIGRATION_NAME --schema schema.nautilus`, using the full directory name printed by `generate`.
5. Commit the SQL files. Use `migrate apply` on new databases to run the baseline and subsequent migrations.

## Repair Migration History

Restore the original migration files if a directory is missing or SQL was
edited unintentionally. After completing a partially applied migration by
hand and verifying the live schema, use `migrate resolve --applied MIGRATION_NAME`
to record the current checksum. After manually undoing a migration, use
`migrate resolve --rolled-back MIGRATION_NAME` to let `migrate apply` run it
again. Both commands update history without executing `up.sql` or `down.sql`.

## What Nautilus Tracks

The migration executor maintains a migration tracking table in the database. The upstream migration docs refer to `DB + _nautilus_migrations` as the tracked state.

That means migration status is not inferred purely from files on disk. Nautilus compares:

- files in the migrations directory
- applied migration records in the database

`migrate apply`, `migrate rollback`, `migrate resolve` and `db push`
serialize schema changes on the target database through a migration lock.

## `db push` vs Migrations

| Question | `db push` | Migrations |
| --- | --- | --- |
| Writes SQL files to disk | no | yes |
| Fast local iteration | excellent | slower |
| Production review story | weak | strong |
| Rollback files | no | yes |
| Best for | local development | shared and production environments |


## Notes on Provider Differences

Migration SQL remains provider-aware:

- PostgreSQL supports the richest index and native-type surface
- PostgreSQL migrations create declared datasource `extensions` before enum, composite type, table, and index DDL
- PostgreSQL extension diffs are declarative unless `preserve_extensions = true`
- PostgreSQL can commit an enum addition before running SQL that uses the new label. MySQL DDL can commit implicitly. If a migration fails after such a change, verify the live state before repairing history.
- SQLite may rebuild tables for changes that other providers handle with `ALTER TABLE`. Rebuilds preserve objects such as indexes, triggers and dependent views when their definitions still fit the rebuilt table.
- Handwritten migration SQL can contain trigger and routine bodies with internal semicolons, including SQLite and MySQL `BEGIN … END` bodies and PostgreSQL `BEGIN ATOMIC` bodies.

PostgreSQL migration plans include declared
[grants and row-level security](/schema/postgresql-security),
[routines and triggers](/schema/postgresql-routines) and
[scheduled jobs](/schema/postgresql-jobs). Review revocations and object
drops in `up.sql`, and check the corresponding definitions in `down.sql`.
For a baseline on a new database, provision the roles, any foreign-key
targets represented by `@@external`, and any server extensions required by
the schema before applying the migration.

This is one reason to review generated SQL instead of assuming every diff is equally cheap across providers.
