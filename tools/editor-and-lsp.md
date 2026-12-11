# Editor and LSP

Nautilus ships a language server and a VS Code extension for `.nautilus` files.

## Current LSP Features

- Diagnostics on open, change and save, schema-aware completion, and hover.
- Go to definition, find references, and rename for models, views, enums, composite types, fields and enum variants. These follow imports and references in relations, indexes, defaults, checks and computed expressions.
- Document highlights, document outline, and workspace symbols across the schemas of open files.
- Folding for blocks, multiline brackets, comment runs, consecutive imports and `// #region` / `// #endregion` pairs.
- Whole-file formatting, semantic tokens, incremental text sync and watched `.nautilus` files.

The editor completes ordered index keys, PostgreSQL model attributes, routine signatures and attributes,
and `pg_cron` job attributes and schedules. The outline includes functions,
procedures, arguments and jobs. Go to definition, find references and rename
follow declared trigger function names in `@@trigger(..., execute: ...)`.

For example, opening this root file makes declarations from both paths
available to diagnostics, completion, hover, and go-to-definition:

```prisma
import "./enums.nautilus"
import "./models"
```

Imports are relative to the current schema file. Unsaved imported buffers take
precedence over their on-disk contents, and diagnostics are published against
the file and location where each problem originates. A file without imports is
still analyzed on its own; merely placing files next to each other does not join
them in the editor.

## Rename Schema Symbols

Rename updates references across the assembled schema. The editor adds
`@map` or `@@map` with the original name when needed to preserve table,
column, PostgreSQL composite type and enum label names. A PostgreSQL enum
type itself uses the schema enum name, so renaming the enum changes the SQL
type name proposed by the next schema diff.

The server refuses renames that introduce schema errors or change an implicit
many-to-many join table or the order of its columns. It also refuses renames
when the schema has syntax errors. The diagnostic points to the relevant
definition, including definitions in imported files.

## VS Code Extension

The extension lives in `tools/vscode-nautilus-schema` in the upstream repo and is distributed as a `.vsix` asset in the release bundle. VS Code starts the language server when the workspace is trusted. Restricted Mode provides syntax highlighting and snippets.

The extension includes highlighting for schema declarations and syntax, plus snippets for routine, trigger and job blocks
and PostgreSQL security attributes.

From the current release, the extension asset is:

- `vscode-nautilus-schema-*.*.*.vsix`

## Install the Extension

1. Download the `.vsix` from the upstream Nautilus release.
2. In VS Code, open `Extensions -> ... -> Install from VSIX...`.
3. Open a `.nautilus` file.

## Binary Resolution Order

The extension resolves `nautilus-lsp` in this order:

1. `cargo run -p nautilus-orm-lsp` in an extension development host with a Nautilus checkout and Cargo available
2. `nautilus.lspPath` from user settings
3. local repo debug build
4. cached downloaded binary
5. `nautilus-lsp` on `PATH`
6. `nautilus-lsp` in the workspace's `node_modules/.bin`
7. `npx` for an installed Nautilus npm package
8. GitHub release download, verified against the published SHA-256

## Manual Binary Override

If you manage the binary yourself, add `nautilus.lspPath` to your VS Code user settings.

```json
{
  "nautilus.lspPath": "/absolute/path/to/nautilus-lsp"
}
```

## Running the LSP From Source

From the upstream repo:

```bash
cargo run -p nautilus-orm-lsp
```

The server uses stdio and is intended to be launched by editor integrations.

