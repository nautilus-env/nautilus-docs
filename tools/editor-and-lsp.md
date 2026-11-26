# Editor and LSP

Nautilus ships a language server and a VS Code extension for `.nautilus` files.

## Current LSP Features

The upstream `nautilus-lsp` README describes these capabilities:

- diagnostics after open, change, and save
- completion
- hover
- go-to-definition
- whole-file formatting
- semantic tokens
- full-document sync
- multi-file analysis through `import`, including cross-file completion and go-to-definition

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

## VS Code Extension

The extension lives in `tools/vscode-nautilus-schema` in the upstream repo and is distributed as a `.vsix` asset in the release bundle. VS Code starts the language server when the workspace is trusted. Restricted Mode provides syntax highlighting and snippets.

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

