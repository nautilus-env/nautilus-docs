# Models, Relations, and Attributes

This page is the practical reference for modeling data in Nautilus.

## Scalar and User Types

### Built-in scalar types

| Type | Notes |
| --- | --- |
| `String` | Unbounded text |
| `Boolean` | Boolean |
| `SmallInt` | Signed 16-bit integer |
| `Int` | 32-bit integer style field |
| `BigInt` | Large integer |
| `Float4` | Single-precision floating-point |
| `Float` | Double-precision floating-point |
| `DateTime` | Date and time without a zone, treated as UTC by Nautilus |
| `DateTimeTz` | An instant, read back in UTC |
| `Date` | Calendar date |
| `Time` | Time of day |
| `Interval` | PostgreSQL interval with separate months, days and microseconds |
| `Inet` | PostgreSQL host address with an optional network prefix |
| `Cidr` | PostgreSQL network prefix |
| `Bytes` | Binary data |
| `Json` | JSON value |
| `Jsonb` | PostgreSQL-specific JSONB |
| `Uuid` | UUID |
| `Xml` | XML/text-like database type where supported |
| `Char(N)` | Fixed-length text |
| `VarChar(N)` | Bounded text |
| `Decimal(P, S)` | Precision/scale decimal |
| `Citext` | PostgreSQL `citext` extension, string-like |
| `Hstore` | PostgreSQL `hstore` extension key/value map |
| `Ltree` | PostgreSQL `ltree` extension path value |
| `Geometry` | PostgreSQL PostGIS `GEOMETRY` |
| `Geography` | PostgreSQL PostGIS `GEOGRAPHY` |
| `Vector(N)` | PostgreSQL pgvector embedding with dimension `N` |

`DateTime` uses `TIMESTAMP` without time zone on PostgreSQL, `DATETIME(6)`
on MySQL and `DATETIME` on SQLite. Nautilus converts offsets on input to UTC.
For SQLite `DateTime` values written with an offset by another tool, reads
preserve the stored wall-clock time.

`DateTimeTz` accepts RFC 3339 offsets and returns the instant in UTC. A
value supplied without an offset is interpreted as UTC. PostgreSQL stores
it in `TIMESTAMPTZ`, MySQL stores UTC in `DATETIME(6)`, and SQLite uses
`TIMESTAMPTZ` as its declared column type. `db pull` on MySQL reads the
column back as `DateTime`.

`Date` takes `YYYY-MM-DD`. `Time` takes a time of day such as
`09:30:00.123456`. `Interval` uses ISO 8601 duration text such as
`P1M3DT2H`. `Inet` and `Cidr` take strings such as `192.168.1.5/24`
and `10.0.0.0/8`, respectively. These five types accept a string
`@default`, for example `Date @default("2026-01-01")`. `DateTime`
and `DateTimeTz` support `@default(now())` and `@updatedAt`.

Built-in scalar names are reserved for types. If an existing model, enum
or composite type uses one of the new names, rename the declaration and
its references before validating the schema.

For generated language types, see [Scalar types in generated clients](/clients/language-notes#scalar-types-in-generated-clients).

`Jsonb` is PostgreSQL's `JSONB`. On PostgreSQL, `Json` maps to `JSONB` too.
JSON fields accept objects, arrays, strings, numbers and booleans. A string
containing JSON syntax is stored as a JSON string.

### User-defined types

You can also use:

- enums
- models
- composite `type` declarations

The field name `_count` is reserved for relation counts.

### Enum Labels and Ordering

Use the schema variant name in defaults, filters and generated clients. A
variant's `@map("…")` sets the label stored in the database.

```prisma
enum OrderStatus {
  PENDING @map("pending")
  PAID    @map("payment received")
  CLOSED  @map("closed")
}

model Order {
  id     Int         @id @default(autoincrement())
  status OrderStatus @default(PENDING)
}
```

Enum ordering, range filters and min/max follow declaration order on every
provider. On SQLite and MySQL, Nautilus computes the variant rank for sorting,
so an index on the enum column cannot serve that sort.

If you change `PAID` to `PAID @map("paid")` in the example, use the logical
enum name and the two stored labels when generating the migration:

```bash
nautilus migrate generate rename_paid --rename-enum-label "OrderStatus.payment received=paid"
```

`db push` accepts the same flag. Nautilus checks for obsolete labels in
managed enum columns before generating or applying a schema diff. If you use
the enum in a JSON-stored composite, inspect those values separately.

## Field Modifiers

```prisma
name     String
bio      String?
code     String!
tags     String[]
notes    String[]?
labels   String[]! @default([])
author   User
posts    Post[]
profile  Profile?
```

`String[]` and `String[]?` both allow a SQL `NULL`. `String[]!` requires a
value and creates a `NOT NULL` column. An empty list is a valid value. Use
`@default([])` to make an omitted list default to an empty list. Python and
JavaScript/TypeScript create inputs require a `[]!` field that has no default.
Rust and Java keep their existing create input shapes. Inside a composite,
a `[]!` field must be present and non-null in every value written.

To-many relation fields such as `Post[]` accept only `[]`. When you pull an
existing `NOT NULL` PostgreSQL array column, Nautilus writes `[]!`. Match the
desired nullability in your schema before pushing or generating a migration.

## Composite Types

Composite `type` blocks are reusable embedded structures.

```prisma
enum CountryCode {
  DE
  FR
  US
}

type Address {
  street  String
  city    String
  zip     String
  country CountryCode
}
```

Constraints:

- fields inside `type` blocks may be scalar, lists or enum types
- nested composite types are not allowed
- model relations are not allowed inside composite types
- composite fields often need `@store(json)` on providers without native equivalents

Nautilus checks composite writes against the declared fields and types. When
adding a required composite field, backfill existing values before running
`db push` or online `migrate generate`. Native PostgreSQL composites can
contain arrays, including arrays of mapped enum values.

## Field Attributes

### `@id`

Marks a field as the primary key.

```prisma
id Uuid @id @default(uuid())
```

### `@unique`

Adds a unique constraint.

```prisma
email String @unique
```

### `@default(...)`

Declares a default value or function.

```prisma
id        Int      @default(autoincrement())
uuid      Uuid     @default(uuid())
createdAt DateTime @default(now())
active    Boolean  @default(true)
role      Role     @default(USER)
```

| Function | Behavior |
| --- | --- |
| `autoincrement()` | Database-generated integer. On MySQL and SQLite, the field must be the single-column primary key. |
| `now()` | Database timestamp for `DateTime` or `DateTimeTz`. |
| `uuid()`, `uuid(4)` | Version 4 UUID on all providers. |
| `uuidv7()`, `uuid(7)` | Version 7 UUID on PostgreSQL. |
| `cuid()`, `cuid(2)` | Nautilus-generated ID. CUID is 25 characters and CUID2 is 24. |
| `nanoid()`, `nanoid(n)` | Nautilus-generated URL-safe ID. The default length is 21 and `n` can be 2 through 255. |
| `ulid()` | Nautilus-generated 26-character ID ordered by creation millisecond. |
| `dbgenerated("expression")` | Provider SQL expression for the column's default. Use the spelling reported by `db pull` to avoid repeated diffs. |
| `dbgenerated()` | A database mechanism such as a trigger supplies the value. No column default is emitted. |

`cuid`, `nanoid` and `ulid` work on `String`, `Char(N)` and
`VarChar(N)`. Size a bounded field for the full ID. Nautilus generates these
IDs for omitted or null fields on create, including bulk and nested creates
and the create branch of an upsert. Raw inserts need to supply their own
values. Generated create inputs allow fields with these defaults or
`dbgenerated` to be omitted.

### `@map("...")`

Maps a logical field name to a physical column name.

```prisma
userId Uuid @map("user_id")
```

### `@store(json | native)`

Controls how arrays and composite-type fields are stored.

```prisma
tags    String[] @store(json)
address Address? @store(json)
```

Use `json` when you need portability or when the provider does not expose a suitable native type.

### `@updatedAt`

Marks a `DateTime` or `DateTimeTz` field that Nautilus updates automatically on create and update.

```prisma
updatedAt DateTime @updatedAt
```

Important note:

- the CLI warns when a field has both `@updatedAt` and `@default`, since Nautilus already manages `@updatedAt`

### `@computed(expr, Stored | Virtual)`

Declares a generated database column.

```prisma
lineTotal Decimal(10, 2) @computed(quantity * unitPrice, Stored)
```

Rules:

- computed fields are read-only
- they cannot also be `@id`, `@default(...)`, or `@updatedAt`
- they cannot be relation or array fields
- `Virtual` is not supported for PostgreSQL
- changing an existing column between computed and ordinary storage requires data-loss confirmation in `db push`

### `@check(expr)`

Adds a field-level check constraint.

```prisma
price Decimal(10, 2) @check(price >= 0)
stock Int            @check(stock >= 0)
```

In the schema expression form, a field-level check may only refer to the decorated field.

#### Raw SQL predicates

The schema expression language covers comparisons, `AND`, `OR`, `NOT` and `IN [...]`. Write a quoted SQL predicate to use syntax such as `IS NULL`, functions or typed literals. Nautilus inserts that text into the generated SQL.

```prisma
notes String? @check("notes IS NULL OR length(notes) > 3")
```

Use the physical column names in the quoted predicate, including any names set by `@map`. Use syntax available on the chosen provider. For example, PostgreSQL supports the `~` regex operator.

```prisma
address String @check("address ~ '^[1-9A-HJ-NP-Za-km-z]{32,44}$'")
```

`@@check` and the `where:` argument of `@@index` also accept quoted predicates.

### `@ignore`

Marks a database column that exists but is not managed by Nautilus. Ignored
fields are omitted from generated clients and migrations, which is useful after
`db pull` encounters a native database type that has no Nautilus spelling:

```prisma
model Device {
  id       Int     @id
  name     String
  uptime   String? @ignore // For example, a pulled PostgreSQL interval column
  imported Boolean @default(false)
}
```

Nautilus never creates, changes, or drops the ignored column. It also leaves out
indexes, foreign keys, and checks that reference that field.

An ignored field cannot also be `@id`, `@unique`, or `@relation`, and cannot
appear in `@@id`, `@@unique`, or `@@index`. A required ignored field without a
database default would make generated creates impossible; make it optional,
give it a default, or ignore the whole model with `@@ignore`.

### `@omit`

Leaves a field out of generated model results by default, including included rows, streamed rows and rows returned by writes.

```prisma
model User {
  id           Int    @id @default(autoincrement())
  email        String @unique
  passwordHash String @omit
}
```

A regular read returns `id` and `email` for this model. Supply
`passwordHash` when creating a user because the stored field is required.
A read can request it explicitly with `select` or restore it with
`omit: { passwordHash: false }` where the client exposes `omit`. Raw SQL
can also read the column. Primary keys, relation fields, fields marked
`@ignore` and fields inside a composite type cannot use `@omit`.
See the [SQLite setup](/clients/query-api#sqlite-example-schema-and-data)
and [results with and without `omit`](/clients/query-api#omitting-result-fields).

### `@relation(...)`

Defines relation metadata.

```prisma
author User @relation(
  fields: [authorId],
  references: [id],
  onDelete: Cascade,
  onUpdate: Restrict
)
```

Supported named arguments:

| Argument | Meaning |
| --- | --- |
| `name` | Relation name for disambiguation |
| `fields` | Foreign-key fields on the current model |
| `references` | Referenced fields on the target model |
| `onDelete` | Delete action |
| `onUpdate` | Update action |

Use `name` when you have multiple relations between the same two models.

### Supported actions:

- `Cascade`
- `Restrict`
- `NoAction`
- `SetNull`
- `SetDefault`

Example:

```prisma
user User @relation(
  fields: [userId],
  references: [id],
  onDelete: Cascade,
  onUpdate: SetNull
)
```

### Implicit Many-to-Many Relations

When both sides are arrays and neither side declares `fields` or `references`,
Nautilus creates and manages the join table automatically:

```prisma
model Post {
  id    Int    @id @default(autoincrement())
  title String
  tags  Tag[]
}

model Tag {
  id    Int    @id @default(autoincrement())
  label String @unique
  posts Post[]
}
```

`db push` creates `_PostToTag` with columns `A` and `B`, cascading foreign keys,
a composite primary key, and an index for reads from the other side. The join
table is an implementation detail and is not generated as a client model;
query `Post.tags` and `Tag.posts`, and use nested writes to create or remove
links.

Name the relation on both fields when it needs disambiguation. A relation name
also determines the join-table name:

```prisma
model Post {
  id       Int    @id
  related  Post[] @relation(name: "RelatedPost")
  relating Post[] @relation(name: "RelatedPost")
}
```

This self-relation uses `_RelatedPost`. Each participating model needs a
single-field primary key. For composite keys, declare an explicit join model
instead. Views cannot participate in an implicit many-to-many relation because
their join table would require managed writes.

## Model Attributes

### `@@map("...")`

Maps the model to a physical table name.

```prisma
@@map("users")
```

### `@@schema("...")`

Assigns a model or view to one of the schemas listed by a PostgreSQL datasource:

```prisma
model Event {
  id Int @id

  @@map("events")
  @@schema("analytics")
}
```

Once the datasource declares `schemas = [...]`, give managed models and views
an `@@schema` from the list. [External tables](#external-tables) can refer to
schemas outside that list. See [Multi-Schema PostgreSQL](/schema/datasource-and-generator#multi-schema-postgresql)
for a complete datasource example.

### `@@id([...])`

Composite primary key.

```prisma
@@id([userId, roleId])
```

### `@@unique([...])`

Composite unique constraint.

```prisma
@@unique([email, username])
```

### `@@index([...], type?, name?, map?, where?)`

Defines an index.

```prisma
@@index([authorId, createdAt])
@@index([createdAt, authorId], map: "idx_posts_created_author")
@@index([createdAt], type: Brin, map: "idx_posts_created")
```

The generated database name uses the table name and sorted column names.
Give one index a distinct `map:` when two different indexes cover the same
fields. Validation catches collisions caused by field order, `sort:`,
`nulls:`, `type:`, `where:` or index parameters. Omitting `type:` is equivalent
to specifying `type: BTree` for this check.

Supported index types:

- `BTree`
- `Hash`
- `Gin`
- `Gist`
- `Brin`
- `FullText`
- `Hnsw`
- `Ivfflat`

Provider support varies. See [Provider Matrix](/providers/provider-matrix).

### Index Key Order

Set the order of individual keys on a B-tree index. `sort: Asc` is the
default. `sort: Desc` works on PostgreSQL, MySQL and SQLite. PostgreSQL also
accepts `nulls: First` or `nulls: Last`. PostgreSQL places nulls last for an
ascending key and first for a descending key by default.

```prisma
@@index([authorId, createdAt(sort: Desc)])
@@index([publishedAt(sort: Desc, nulls: Last)])
```

`@@id` and `@@unique` take plain field names. `db pull` writes
non-default key ordering. If a live index has a different order from its
declaration, Nautilus replaces it to match the schema. For example, declare
`createdAt(sort: Desc)` to keep an existing descending index. On MySQL, Nautilus
replaces a same-name index in a single `ALTER TABLE` so a foreign key that
uses the index stays supported during the change.

### Partial indexes

Use `where:` to index only rows that satisfy a predicate. This is useful when a
hot query repeatedly targets a small subset, such as open tasks or non-deleted
records:

```prisma
model Task {
  id        Int     @id @default(autoincrement())
  ownerId   Int     @map("owner_id")
  completed Boolean @default(false)

  @@index([ownerId], where: completed = false, map: "idx_task_open")
}
```

The predicate accepts schema expressions or the quoted [raw SQL form](#raw-sql-predicates). In a schema expression, Nautilus resolves logical field names using `@map`. In a quoted predicate such as `where: "deleted_at IS NULL"`, supply the physical column names directly.
PostgreSQL and SQLite support partial indexes; a MySQL datasource rejects
`where:` during validation because MySQL has no equivalent index syntax.

### pgvector indexes

`Hnsw` and `Ivfflat` are PostgreSQL pgvector index types and must target exactly one `Vector(N)` field. They require an explicit opclass:

- `vector_l2_ops`
- `vector_ip_ops`
- `vector_cosine_ops`

```prisma
datasource db {
  provider   = "postgresql"
  url        = env("DATABASE_URL")
  extensions = [vector]
}

model Embedding {
  id        Int          @id @default(autoincrement())
  embedding Vector(1536)

  @@index([embedding], type: Hnsw, opclass: vector_cosine_ops, m: 16, ef_construction: 64)
}

model EmbeddingIvf {
  id        Int          @id @default(autoincrement())
  embedding Vector(1536)

  @@index([embedding], type: Ivfflat, opclass: vector_l2_ops, lists: 100)
}
```

`m` and `ef_construction` apply only to `Hnsw`; `lists` applies only to `Ivfflat`.

### `@@check(expr)`

Adds a table-level check.

```prisma
@@check(startDate < endDate)
```

A model-level check can refer to multiple scalar fields. On PostgreSQL, it can also use a quoted predicate with `num_nulls`.

```prisma
@@check("num_nulls(approved_at, approved_by) IN (0, 2)")
```

A model can declare several checks. Each generates its own `chk_<table>_<hash>` constraint, using the normalized predicate for the hash. Field-level checks generate `chk_<table>_<column>` constraints.

### `@@ignore`

Marks an entire database table as unmanaged. The model is omitted from generated
clients and migrations neither create nor drop its table:

```prisma
model LegacyAudit {
  id      Int    @id
  payload String @ignore

  @@map("legacy_audit")
  @@ignore
}
```

`db pull` uses `@@ignore` when a table cannot be modeled safely, for example
when its primary key or a required column without a default has an unsupported
native type. A managed model cannot relate to an ignored model; ignore that
relation field as well or bring the target model under Nautilus management.

### External Tables

Use `@@external` to reference a table owned by another system. Nautilus
manages the foreign key on the declaring model and excludes the external
table from schema diffs and generated migrations. The generated client
exposes the foreign-key scalar fields and omits the external model and its
relation fields.

```prisma
model AuthUser {
  id Uuid @id

  @@map("users")
  @@schema("auth")
  @@external
}

model Profile {
  id   Uuid     @id
  user AuthUser @relation(fields: [id], references: [id], onDelete: Cascade)
}
```

In this PostgreSQL example the `auth.users` table must already exist. Keep
`auth` outside the datasource's managed `schemas` list. An external model
may use `@@schema` even when the datasource has no `schemas` list. Declare
the referenced key using `@id`, `@unique` or a compound key as appropriate.
The external model needs only the columns referenced by the foreign key. A
back-relation field on that model is optional.

Define the foreign key on the managed side. Implicit many-to-many relations
with an external model are rejected. `@@external` is for model blocks and
cannot be combined with `@@ignore` or attributes that manage table storage or
indexes. `db pull` generates external models for foreign-key targets outside
its inspection scope and marks the referenced columns `@unique`.

Full `db drop` and `db reset` operate on inspected tables. Keep PostgreSQL
schemas owned by another system outside that scope.

### PostgreSQL Table Attributes

- Manage row-level security and its policies with [`@@rls` and `@@policy`](/schema/postgresql-security#row-level-security).
- Manage table and column privileges with [`@@grant`](/schema/postgresql-security#table-and-column-privileges).
- Declare table triggers with [`@@trigger`](/schema/postgresql-routines#triggers).

## View Blocks

A `view` maps a read-only database relation into Nautilus:

```prisma
view PublishedPost {
  id     Int    @id
  title  String
  views  Int
  author String

  @@map("published_posts")
}
```

The database must already own the view definition. Nautilus excludes it from
DDL, does not propose dropping a live view, and reconstructs the block during
`db pull`. Its generated delegate supports reads such as `findMany`,
`findUnique`, `count`, `aggregate`, `groupBy`, streaming, and `explain`, but has
no write methods.

Views cannot carry relation fields or be relation targets because they have no
foreign keys managed by Nautilus. Storage attributes are rejected too:
`@@index`, `@@check`, `@default`, `@updatedAt`, `@computed`, and `@check`.
`@@map` remains useful for mapping the block to its physical view name, and a
multi-schema PostgreSQL view may use `@@schema`.

`view` is a reserved keyword. Rename or map an existing model, field, or enum
that used that identifier before upgrading.

## A Complete Example

```prisma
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
  id        Uuid     @id @default(uuid())
  email     String   @unique
  role      Role     @default(USER)
  address   Address? @store(json)
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")
  posts     Post[]

  @@map("users")
  @@index([email])
}

model Post {
  id       Int     @id @default(autoincrement())
  authorId Uuid    @map("author_id")
  title    String
  rating   Int     @check(rating >= 0)
  author   User    @relation(fields: [authorId], references: [id], onDelete: Cascade)

  @@map("posts")
}
```
