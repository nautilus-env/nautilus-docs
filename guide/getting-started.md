# Install and First Run

Nautilus is a schema-first ORM toolkit built around a Rust query engine. You define your data model in a `.nautilus` file, validate it, apply schema changes to a live database, and generate local client code for your target language.

## Install Nautilus

### Python

The PyPI package and generated clients require Python 3.11 or later.

```bash
pip install nautilus-orm
```

### JavaScript / TypeScript

```bash
npm install @y0gm4/nautilus-orm
```

### Rust

```bash
cargo install nautilus-orm
```

Building Nautilus or a newly generated Rust client requires Rust 1.94 or later.

### Platform installer scripts

macOS or Linux:

```bash
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/nautilus-env/nautilus/releases/latest/download/nautilus-orm-installer.sh | sh
```

Windows:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://github.com/nautilus-env/nautilus/releases/latest/download/nautilus-orm-installer.ps1 | iex"
```

### Check the CLI

```bash
nautilus --version
```

On Nautilus 2.0 and later, use `nautilus update --check` to preview a CLI update. See the [update command](/reference/cli/runtime-and-tools#nautilus-update) for supported install channels and options.

## A Minimal First Schema

If you want to start from scratch create a new file named `*.nautilus`, this is the smallest useful shape:

```prisma
datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
  direct_url = env("DIRECT_DATABASE_URL") // Optional: for direct database access
}

generator client {
  provider  = "nautilus-client-py"
  output    = "./db"       // Generate a package you can import locally
  interface = "async"     // Optional: defaults to "sync" if supported by the client
}

model User {
  id    Int    @id @default(autoincrement())
  email String @unique
  name  String
}
```

Then run:

```bash
nautilus format --schema schema.nautilus
nautilus db push --schema schema.nautilus
```

The CLI can discover a schema root in the current directory. Use
`--schema` to choose a file or directory explicitly.
`db push` applies the live schema diff immediately. By default it also triggers client generation unless you pass `--no-generate`.

To try queries against a seeded database, follow the
[SQLite example in the Query API guide](/clients/query-api#sqlite-example-schema-and-data).
