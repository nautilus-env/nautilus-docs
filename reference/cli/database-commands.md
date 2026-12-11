# Database Commands

The `db` group is the direct live-database workflow.

## `nautilus db push`

Push the current schema state to the database.

```text
Usage: nautilus db push [OPTIONS]
```

| Option | Meaning |
| --- | --- |
| `-s, --schema <SCHEMA>` | Schema path |
| `--database-url <DATABASE_URL>` | Database URL override |
| `--accept-data-loss` | Skip interactive confirmation for destructive changes |
| `--rename-enum-label <ENUM.OLD=NEW>` | Rename a stored enum label when its variant's `@map` changes. Repeat for multiple labels. |
| `--no-generate` | Apply schema changes without generating a client afterwards |

## `nautilus db status`

Show pending schema changes without applying them.

```text
Usage: nautilus db status [OPTIONS]
```

| Option | Meaning |
| --- | --- |
| `-s, --schema <SCHEMA>` | Schema path |
| `--database-url <DATABASE_URL>` | Database URL override |
| `--exit-code` | Return exit status 1 when changes are pending. Use this to fail a CI check on schema drift. |

## `nautilus db pull`

Introspect a live database and write an equivalent `.nautilus` schema.

```text
Usage: nautilus db pull [OPTIONS]
```

| Option | Meaning |
| --- | --- |
| `-s, --schema <SCHEMA>` | Optional schema path for datasource lookup |
| `--database-url <DATABASE_URL>` | Database URL override |
| `-o, --output <OUTPUT>` | Output file path, default `pulled.nautilus` |
| `--model-case <auto\|snake\|pascal>` | Naming mode for generated model names |
| `--field-case <auto\|snake\|pascal>` | Naming mode for generated field names |

The database URL override also accepts `env(NAME)`, including variables loaded from `.env`.

See the [`db pull` workflow](/workflows/database-workflows#db-pull) for
introspection of external foreign-key targets, index order and PostgreSQL objects.

## `nautilus db drop`

Drop tables and clear migration history without recreating the schema.

```text
Usage: nautilus db drop [OPTIONS]
```

| Option | Meaning |
| --- | --- |
| `-s, --schema <SCHEMA>` | Schema path |
| `--database-url <DATABASE_URL>` | Database URL override |
| `--force` | Skip confirmation |
| `--allow-remote` | Permit a non-local PostgreSQL or MySQL connection |

## `nautilus db reset`

Drop and recreate schema state, or truncate data only.

```text
Usage: nautilus db reset [OPTIONS]
```

| Option | Meaning |
| --- | --- |
| `-s, --schema <SCHEMA>` | Schema path |
| `--database-url <DATABASE_URL>` | Database URL override |
| `--force` | Skip confirmation |
| `--allow-remote` | Permit a non-local PostgreSQL or MySQL connection, including with `--only-data` |
| `--only-data` | Delete rows but keep table structure |

## `nautilus db seed`

Run a SQL seed script.

```text
Usage: nautilus db seed [OPTIONS] <FILE>
```

| Option | Meaning |
| --- | --- |
| `<FILE>` | Path to the SQL file |
| `-s, --schema <SCHEMA>` | Schema file or directory for datasource lookup. Nautilus can auto-detect a root. |
| `--database-url <DATABASE_URL>` | Database URL override |

The command loads `.env` and uses `--database-url` first, then the schema's
resolvable `direct_url` or `url`, then `DATABASE_URL` when no datasource URL is configured.

## Practical Advice

- use `db status` before risky pushes
- on PostgreSQL, review extension diffs carefully; undeclared live extensions are destructive drops unless `preserve_extensions = true`
- reserve `db drop` and `db reset` for deliberate cleanup
- use `db pull` when adopting Nautilus against an existing database
- use `db seed` only for raw SQL seeding, not schema definition
