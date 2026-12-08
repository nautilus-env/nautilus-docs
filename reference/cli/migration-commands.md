# Migration Commands

The `migrate` group is the versioned SQL workflow.

## `nautilus migrate generate`

Create a migration directory with `up.sql` and `down.sql`. Online generation
diffs the schema against the live database and stops if a migration is still pending.

```text
Usage: nautilus migrate generate [OPTIONS] [LABEL]
```

| Option | Meaning |
| --- | --- |
| `[LABEL]` | Human-readable label such as `add_users` |
| `--baseline` | Generate the first migration offline from the schema's datasource provider. Requires an empty migrations directory. The default label is `baseline`. |
| `-s, --schema <SCHEMA>` | Schema path |
| `--database-url <DATABASE_URL>` | Database URL override for online generation |
| `--migrations-dir <MIGRATIONS_DIR>` | Migration directory override |
| `--rename-enum-label <ENUM.OLD=NEW>` | Rename a stored enum label when its variant's `@map` changes. Repeat for multiple labels. Available for online generation. |

## `nautilus migrate apply`

Apply pending migrations in chronological order. If an applied migration's
checksum changed or its directory is missing, Nautilus stops before running migration SQL.

```text
Usage: nautilus migrate apply [OPTIONS]
```

| Option | Meaning |
| --- | --- |
| `-s, --schema <SCHEMA>` | Schema path |
| `--database-url <DATABASE_URL>` | Database URL override |
| `--migrations-dir <MIGRATIONS_DIR>` | Migration directory override |

## `nautilus migrate rollback`

Run `down.sql` for the requested number of applied migrations. Nautilus
checks the same history as `migrate apply` before executing SQL. If a
generated rollback calls for manual SQL, complete the reversal manually and
record it with `migrate resolve --rolled-back`.

```text
Usage: nautilus migrate rollback [OPTIONS]
```

| Option | Meaning |
| --- | --- |
| `--steps <STEPS>` | Number of migrations to roll back, default `1` |
| `-s, --schema <SCHEMA>` | Schema path |
| `--database-url <DATABASE_URL>` | Database URL override |
| `--migrations-dir <MIGRATIONS_DIR>` | Migration directory override |

## `nautilus migrate status`

Show pending and applied migration state. When migrations are available locally, the output also flags applied migrations with modified SQL or a missing directory.

```text
Usage: nautilus migrate status [OPTIONS]
```

| Option | Meaning |
| --- | --- |
| `-s, --schema <SCHEMA>` | Schema path |
| `--database-url <DATABASE_URL>` | Database URL override |
| `--migrations-dir <MIGRATIONS_DIR>` | Migration directory override |

## `nautilus migrate resolve`

Reconcile the history with a database you have verified. This command holds
the migration lock and updates history without executing migration SQL.

```text
Usage: nautilus migrate resolve [OPTIONS] <--applied <MIGRATION>|--rolled-back <MIGRATION>>
```

| Option | Meaning |
| --- | --- |
| `--applied <MIGRATION>` | Record the migration and its current checksum. For an existing record, update its checksum and preserve its original application time. |
| `--rolled-back <MIGRATION>` | Clear the applied record after a manual reversal so a subsequent apply can run the migration again. |
| `-s, --schema <SCHEMA>` | Schema path |
| `--database-url <DATABASE_URL>` | Database URL override |
| `--migrations-dir <MIGRATIONS_DIR>` | Migration directory override |

Use the full migration directory name. See [baseline and history repair](/workflows/migrations#baseline-an-existing-database) for the adoption sequence.

## Recommended Use

Use this group when:

- you want committed SQL files
- reviewers should see the exact DDL
- rollback files matter
- environments must advance through the same ordered changes
