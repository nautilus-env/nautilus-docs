# MySQL

MySQL is a solid middle ground when you need a mainstream SQL backend but do not require every PostgreSQL-specific feature.

## Datasource

```prisma
datasource db {
  provider = "mysql"
  url      = env("DATABASE_URL")
}
```

## What to Expect

- `Json` works, but `Jsonb` does not apply
- schema enums are created as native MySQL `ENUM(...)` columns
- `FullText` indexing is the main provider-specific index type documented here
- computed columns can be stored or virtual
- the client reads inserted `createMany` rows back on the same connection when row data is requested
- `DateTimeTz` stores UTC in a `DATETIME(6)` column. `db pull` reports that column as `DateTime`.

## Connections in Nautilus 2.0

If `caching_sha2_password` requires full authentication or the account uses `sha256_password`, connect over TLS. Enable TLS on the server and add `ssl-mode=required` to the URL.

Connections inherit the server's default `utf8mb4` collation. Existing columns retain their own collations. To preserve the earlier connection collation for literals and parameters, add `collation=utf8mb4_general_ci` to the URL.

The engine and generated Rust client enable strict SQL mode for their
sessions. Writes that exceed a column's length or range fail. An insert
that omits a required column without a default raises a `NOT NULL`
constraint error (engine protocol code `3008`). With duplicate skipping
enabled on `createMany`, the engine also checks MySQL's warnings and rolls
back the batch if a warning signals anything other than a duplicate key.

Before applying schema changes, Nautilus checks key sizes against the target
engine and character set. For indexed strings, the character set can affect
how many bytes an indexed value needs. MySQL `Bytes` fields cannot be
primary keys.

## Native Enum Example

```prisma
enum OrderStatus {
  PENDING
  PAID
  CANCELLED
}

model Order {
  id     Int         @id @default(autoincrement())
  status OrderStatus @default(PENDING)

  @@index([status])
}
```

On MySQL, `status` is emitted as
`ENUM('PENDING', 'PAID', 'CANCELLED')`, so enum defaults and indexes do not fall
back to a text column. Existing schemas created by an older Nautilus version may
show a destructive `TEXT` to `ENUM(...)` change on the first `db push`; inspect
stored values before accepting it.

MySQL does not support partial indexes. An index such as
`@@index([status], where: status = PENDING)` is rejected during validation
instead of being widened silently.

## Good Use Cases

- apps already deployed on MySQL
- teams that want a provider with broader hosting familiarity than PostgreSQL-specific features
- schemas that do not depend on PostgreSQL-only index or type features
