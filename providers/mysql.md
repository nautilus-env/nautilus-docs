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
- the SQL renderer does not use native `RETURNING`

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
