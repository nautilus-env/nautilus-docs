# Runtime and Tooling Commands

This page covers the remaining runtime and utility commands.

## `nautilus engine serve`

Start the JSON-RPC engine used by generated clients.

```text
Usage: nautilus engine serve [OPTIONS]
```

| Option | Meaning |
| --- | --- |
| `-s, --schema <SCHEMA>` | Schema path |
| `--database-url <DATABASE_URL>` | Database URL override |
| `--migrate` | Create missing database objects before entering the request loop |
| `--max-connections <MAX_CONNECTIONS>` | Maximum pool size |
| `--min-connections <MIN_CONNECTIONS>` | Minimum number of warm pooled connections |
| `--acquire-timeout-ms <ACQUIRE_TIMEOUT_MS>` | Connection acquisition timeout |
| `--idle-timeout-ms <IDLE_TIMEOUT_MS>` | Idle connection reap threshold |
| `--disable-idle-timeout` | Disable idle connection reaping |
| `--test-before-acquire <TEST_BEFORE_ACQUIRE>` | Ping pooled connections before acquisition |
| `--statement-cache-capacity <STATEMENT_CACHE_CAPACITY>` | Per-connection statement cache capacity |
| `--statement-timeout-ms <STATEMENT_TIMEOUT_MS>` | Time limit for a database statement |
| `--max-concurrent-requests <MAX_CONCURRENT_REQUESTS>` | Concurrent request limit |

Use this command to launch the engine manually for debugging. Use `nautilus db push` or versioned migrations to change existing tables. Python, JavaScript and Java clients launch `nautilus engine serve` themselves. See [engine lookup and timeouts](/clients/language-notes#engine-lookup-and-timeouts).

A 2.0 engine accepts JSON-RPC protocol versions 1 and 2 and replies in the version requested. Version 2 row results list columns once and send rows as arrays in column order. Included rows can describe their own columns. Generated Python, JavaScript and Java clients from 2.0 require a 2.0 engine and expose the same model and projection APIs.

The engine exposes the PostgreSQL methods
`query.callFunction` and `query.callProcedure`. A request identifies a
declared routine by SQL `name`, optional `schema` and ordered PostgreSQL
`argTypes`. The `args` object contains named arguments and `transactionId`
is optional. Both methods require `protocolVersion`. A row-returning function
uses the standard query row format. A scalar result is a single `value`
column, and a procedure or `Void` function returns no rows. See
[Calling PostgreSQL Routines](/clients/postgresql-routines).

PostgreSQL reads can also use `args.source` on `query.findMany`,
`query.findFirst`, `query.count`, `query.aggregate`, `query.groupBy` and
`query.explain`. The `source` object uses the routine call fields `name`,
`schema`, `argTypes` and `args`. The function must return rows of the
queried model. Use a Nautilus 2.1 or later engine for these requests.
See [function sources](/clients/postgresql-routines#use-a-function-as-a-query-source).

`--max-connections` must be greater than zero and at least as large as
`--min-connections`. See [query events and tracing](/clients/query-api#query-events-and-tracing)
for configuring OpenTelemetry export from the engine process.

## `nautilus python install`

Install a `.pth` shim for Python CLI access.

```text
Usage: nautilus python install [OPTIONS]
```

| Option | Meaning |
| --- | --- |
| `--python <PYTHON>` | Python executable override |

Notes:

- after installation, the shim is intended to make `python -m nautilus` and `import nautilus` resolve to the CLI wrapper
- this is separate from client generation
- a generated Python client installed into `site-packages/nautilus` can shadow the shim. Configure `output` and import the client from there to keep both modules accessible.

## `nautilus python uninstall`

Remove the Python shim.

```text
Usage: nautilus python uninstall [OPTIONS]
```

| Option | Meaning |
| --- | --- |
| `--python <PYTHON>` | Python executable override |

## `nautilus studio`

Manage the Nautilus Studio Next.js app checkout/build and launch flow.

```text
Usage: nautilus studio [OPTIONS]
```

| Option | Meaning |
| --- | --- |
| `--update` | Download the latest Studio release again before starting |
| `--uninstall` | Remove the locally cached Studio release files |
| `--host <HOST>` | Listen address, default `127.0.0.1` |
| `--port <PORT>` | Listen port, using Next.js's default when omitted |

Studio runtime notes from the current implementation:

- Node.js is required
- npm is required
- the CLI downloads a platform-specific release asset from the configured Studio GitHub repo
- it verifies the archive's SHA-256 and installs runtime dependencies from `package-lock.json` with lifecycle scripts disabled
- it launches the app from the current project directory. Anyone who can reach the listen address can read and change the database.

## `nautilus update`

Update the CLI through the channel that installed the running binary. If the same channel installed `nautilus-lsp`, the command updates it too.

```text
Usage: nautilus update [OPTIONS] [VERSION]
```

| Argument or option | Meaning |
| --- | --- |
| `VERSION` | Target release. Omit it for the latest release. An older version may also be requested. |
| `--check` | Show the planned commands and check package availability |
| `-y, --yes` | Skip the confirmation prompt. Required to apply an update without a terminal. |

The updater recognizes pip, pipx, uv, global npm, Cargo, the Nautilus installer scripts and Homebrew. Homebrew follows the version available in its formula. Omit `VERSION` for Homebrew installs. For project-managed npm or Python dependencies and MSI installs, the updater prints the corresponding command for you to run. For an unrecognized installation it prints commands for the available channels. A build in a Cargo `target` directory is updated by rebuilding it with Cargo.
