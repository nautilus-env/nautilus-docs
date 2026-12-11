# CLI Reference

This section documents the current Nautilus CLI surface.

Top-level help currently reports:

| Command group | Purpose |
| --- | --- |
| `generate` | Generate client code from a schema file or directory |
| `validate` | Validate a schema file or directory without generating code |
| `format` | Format a `.nautilus` file in place |
| `db` | Database management commands |
| `migrate` | Versioned migration commands |
| `engine` | Engine runtime commands |
| `python` | Python shim install/uninstall |
| `studio` | Nautilus Studio lifecycle management |
| `update` | Update the CLI through its installation channel |

## Common CLI Rules

- Without `--schema`, Nautilus looks for `.nautilus` files in the current directory, skips imported fragments, and prefers a root that declares a datasource. It warns if several roots remain. Pass `--schema` to choose a specific file or assemble a directory of schemas.
- `validate`, `generate`, `db push`, `db status`, `db reset`, `db drop` and the `migrate` commands print schema validation warnings on stderr with `file:line:column: message`. Warnings allow the command to continue. `db push` prints schema warnings once, even when it also generates a client.
- `--database-url` overrides datasource connection settings. The `db` and `migrate` commands, including `db seed`, load `.env` before resolving the connection. Variables already set in the process take precedence.
- Connection errors surface the underlying cause and redact credentials in database URLs.
- generation behavior is target-specific and can be adjusted with `--no-install`

## Command Pages

- [Core Commands](/reference/cli/core-commands)
- [Database Commands](/reference/cli/database-commands)
- [Migration Commands](/reference/cli/migration-commands)
- [Runtime and Tooling Commands](/reference/cli/runtime-and-tools)
