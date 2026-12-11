# Schema Language Overview

Nautilus schema files use the `.nautilus` extension. A schema file can contain
these top-level declarations.

- `import`
- `datasource`
- `generator`
- `model`
- `view`
- `enum`
- `type`
- `function` and `procedure` for [PostgreSQL routines](/schema/postgresql-routines)
- `job` for [PostgreSQL `pg_cron` jobs](/schema/postgresql-jobs)

## Typical File Shape

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider  = "nautilus-client-py"
  interface = "async"
}

enum Role {
  USER
  ADMIN
}

type Address {
  street String
  city   String
  zip    String
}

model User {
  id      Uuid     @id @default(uuid())
  email   String   @unique
  role    Role     @default(USER)
  address Address? 
}
```

## Multi-File Schemas

You can keep a schema in one file, assemble every `.nautilus` file in a
directory, or use a root file with explicit imports. A practical imported layout
looks like this:

```text
schema/
  main.nautilus
  enums.nautilus
  models/
    user.nautilus
    post.nautilus
```

The root file owns the single datasource and generator for the assembled
schema, then imports the declarations it needs:

::: code-group

```prisma [main.nautilus]
import "./enums.nautilus"
import "./models"

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider  = "nautilus-client-py"
  output    = "../db"
  interface = "async"
}
```

```prisma [enums.nautilus]
enum Role {
  USER
  ADMIN
}
```

```prisma [models/user.nautilus]
model User {
  id    Int    @id @default(autoincrement())
  email String @unique
  role  Role   @default(USER)
  posts Post[]
}
```

```prisma [models/post.nautilus]
model Post {
  id       Int    @id @default(autoincrement())
  title    String
  authorId Int    @map("author_id")
  author   User   @relation(fields: [authorId], references: [id], onDelete: Cascade)
}
```

:::

Validate the root file to follow its imports transitively:

```bash
nautilus validate --schema ./schema/main.nautilus
```

An import path is relative to the file that declares it and may name either one
`.nautilus` file or a directory. Import cycles terminate safely and a file
reached through more than one path is included only once. Imports select files;
they do not create namespaces, so every imported declaration belongs to one flat
schema.

Alternatively, point `--schema` directly at a directory to assemble every
`.nautilus` file immediately inside it:

```bash
nautilus generate --schema ./schema
nautilus format --schema ./schema
```

Directory files are discovered in lexicographic order, but declarations may
refer to each other in any order. The assembled set must contain no duplicate
names and at most one `datasource` and one `generator`. Formatting a directory
formats each file separately. Parse-based commands follow imports from an
explicit root file. An explicit `format --schema <file>` formats just that
file. Without `--schema`, CLI discovery skips imported fragments, prefers a
root that declares a datasource, and formats the detected root with its imports.

## The Core Concepts

### Datasource

Declares the database provider and connection string source.

Supported providers:

- `postgresql`
- `mysql`
- `sqlite`

See [Datasource and Generator](/schema/datasource-and-generator) for field-level details and provider examples.

### Generator

Selects the generated client target and output shape.

Current generator providers:

- `nautilus-client-rs`
- `nautilus-client-py`
- `nautilus-client-js`
- `nautilus-client-java`

Generator blocks control where code is written and whether the generated API is sync or async.

### Model

Defines a database-backed entity with fields and model-level attributes.

Models are where you describe:

- primary keys
- unique constraints
- optional vs required fields
- lists and relations
- mapped physical names
- indexes and checks

### View

Describes a read-only database view. It has the same field shape as a model and
supports the read query surface, but Nautilus never creates, changes, drops, or
writes to it:

```prisma
view PublishedPost {
  id     Int    @id
  title  String
  views  Int
  author String

  @@map("published_posts")
}
```

`db pull` emits `view` blocks for live views. Generated clients expose their
read delegates without `create`, `update`, `delete`, or `upsert` methods.

### Enum

Defines a closed set of values used by model or composite fields. See
[enum labels and ordering](/schema/models-relations-and-attributes#enum-labels-and-ordering)
for variant mappings and migration behavior.

### Type

Defines a reusable composite type for embedded structured data.

Composite types are especially useful when you want one logical field with multiple nested scalar fields, typically stored as JSON on providers that do not have a native equivalent.

## Field Types

Nautilus supports:

- scalar types such as `String`, `Boolean`, `SmallInt`, `Int`, `BigInt`, `Float4`, `Float`, `DateTime`, `DateTimeTz`, `Date`, `Time`, `Bytes`, `Json`, `Jsonb`, `Uuid` and `Xml`
- native PostgreSQL scalars `Interval`, `Inet` and `Cidr`
- bounded strings such as `Char(2)` and `VarChar(255)`
- `Decimal(precision, scale)`
- PostgreSQL extension-backed scalars such as `Citext`, `Hstore`, `Ltree`, `Geometry`, `Geography`, and `Vector(dim)`
- user-defined enums
- user-defined models
- user-defined composite types

### PostgreSQL extension-backed types

Extension-backed scalars are valid only with `provider = "postgresql"`. Declare the matching extension in the datasource so `db push` and migrations can install it before table and index DDL:

```prisma
datasource db {
  provider   = "postgresql"
  url        = env("DATABASE_URL")
  extensions = [citext, hstore, ltree, postgis, vector]
}

model Place {
  id        Int        @id @default(autoincrement())
  slug      Citext     @unique
  labels    Hstore?
  path      Ltree?
  footprint Geometry?
  location  Geography?
  embedding Vector(1536)
}
```

When the matching extension is declared, generated clients emit `Citext`, `Hstore`, `Ltree`, `Geometry`, `Geography`, and `Vector` wrapper types for these fields. PostGIS wrappers still serialize WKT, EWKT, or EWKB text on the wire, and `Vector(dim)` requires a positive dimension for pgvector nearest-neighbor queries.

## Field Modifiers

| Syntax | Meaning |
| --- | --- |
| no suffix | required |
| `?` | optional / nullable |
| `!` | explicitly required |
| `[]` | nullable list field or to-many relation |
| `[]?` | explicitly nullable list field |
| `[]!` | required list field (`NOT NULL` on a model column) |

`[]?` and `[]!` apply to stored lists. To-many relations use `[]`. See the
[field modifier reference](/schema/models-relations-and-attributes#field-modifiers)
for defaults, composite values and client inputs.

## Attributes

Nautilus attaches attributes to fields, blocks and PostgreSQL declarations.

- field attributes such as `@id`, `@default(...)`, `@relation(...)` and `@omit`
- block attributes such as `@@map(...)`, `@@schema(...)`, `@@index(...)`, and
  `@@check(...)`, with the supported set depending on the block kind
- declaration attributes such as `#[language(sql)]` above a routine or
  `#[schedule("@daily")]` above a job

See [Models, Relations, and Attributes](/schema/models-relations-and-attributes) for the full reference.

## Expressions

Nautilus expressions are used inside defaults, checks, arrays, and some named arguments.

Supported expression building blocks include:

- string, number, and boolean literals
- function calls such as `uuid()`, `autoincrement()`, `now()`, `env("DATABASE_URL")`
- arrays such as `[userId, status]`
- identifiers such as enum variants or field names

Triple-quoted `"""` strings are available wherever the schema accepts a string.
Start the text on the line after the opening quotes. Nautilus normalizes line
breaks, removes shared indentation and trailing whitespace, and preserves
backslashes literally. This is useful for SQL bodies that span several lines.

## Formatting and Parsing Notes

- newlines terminate declarations and config fields
- both `//` and `/* ... */` comments are supported
- relation and index attributes can span several lines inside their argument delimiters
- `nautilus format` rewrites a schema into canonical formatting and preserves line and block comments
- parser recovery tries to continue after declaration-level errors so multiple problems can be reported in one run

## Where to Go Next

- [Datasource and Generator](/schema/datasource-and-generator)
- [Models, Relations, and Attributes](/schema/models-relations-and-attributes)
