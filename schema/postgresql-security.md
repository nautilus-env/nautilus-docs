# PostgreSQL Roles and Row-Level Security

Use `@@grant` to give PostgreSQL roles access to a table or specific columns.
Use `@@rls` and `@@policy` to control which rows those roles can access.
The role must have the relevant SQL privilege before row-level security
policies apply.

This example gives `app_reader` access to published articles and lets
`app_writer` read and insert articles owned by its current database role.
Create both roles in PostgreSQL before applying the schema.

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
  roles    = [app_reader, app_writer]
}

model Article {
  id        Int     @id @default(autoincrement())
  title     String
  ownerName String  @map("owner_name")
  published Boolean @default(false)

  @@rls
  @@policy("read published", for: Select, to: [app_reader], using: "published")
  @@policy("read own", for: Select, to: [app_writer], using: "owner_name = current_user")
  @@policy("insert own", for: Insert, to: [app_writer], check: "owner_name = current_user")
  @@grant([Select], to: [app_reader, app_writer])
  @@grant([Insert], to: [app_writer], fields: [title, ownerName])
  @@map("articles")
}
```

## Row-Level Security

| Attribute | Effect |
| --- | --- |
| `@@rls` or `@@rls(true)` | Enable row-level security and clear `FORCE` if it is set. |
| `@@rls(force: true)` | Enable row-level security and apply it to the table owner too. Superusers and roles with `BYPASSRLS` can still bypass it. |
| `@@rls(false)` | Disable row-level security. Declared policies are still stored in PostgreSQL. |

On a model with `@@rls`, the schema owns both the security settings and the
full policy list. An empty list of `@@policy` attributes removes every live
policy on that table. With no `@@rls`, the database retains the existing
settings and policies. Implicit many-to-many join tables retain their
database settings and policies as well.

### Policies

`@@policy` takes a name unique within its model. The remaining arguments
follow PostgreSQL's policy defaults.

| Argument | Meaning |
| --- | --- |
| `as:` | `Permissive` (default) or `Restrictive`. |
| `for:` | `All` (default), `Select`, `Insert`, `Update` or `Delete`. |
| `to:` | Applicable roles. Defaults to `public`, which covers every role. Quote names such as `"ops-team"`. |
| `using:` | SQL expression that filters existing rows. Excluded for `Insert` policies. |
| `check:` | SQL expression that validates inserted or updated rows. Excluded for `Select` and `Delete` policies. |

Use physical column names in policy SQL, such as `owner_name` in the
example. For column grants in `fields:`, use schema field names such as
`ownerName`. Combined with `@@rls(false)`, a policy produces a validation
warning because PostgreSQL will apply it only after row-level security is
enabled.

For `USING` and `WITH CHECK`, Nautilus uses PostgreSQL to normalize policy
expressions when the connection can create temporary objects. On read-only
connections, Nautilus compares expressions from the PostgreSQL catalog and
recognizes equivalent forms such as inferred scalar subquery aliases and
implicit casts of string literals in text comparisons and `IN` lists.
Changing only roles or expressions normally uses `ALTER POLICY`. Changing
the command or kind, or removing an expression, recreates the policy.

## Table and Column Privileges

`roles` is a nonempty datasource list of existing PostgreSQL roles. Use
identifiers or quoted strings and list each role once. A missing role or a
listed role that owns an inspected table prevents privilege introspection.

For each managed table, Nautilus aligns the privileges of those roles with
its `@@grant` attributes, including privileges PostgreSQL adds through
default grants on new tables. A model without `@@grant` has no grants for
the listed roles. Omitting datasource `roles` leaves table privileges under
database management. PostgreSQL's own role memberships and `PUBLIC` grants
can still affect effective access.

- Table privileges are `Select`, `Insert`, `Update`, `Delete`, `Truncate`,
  `References`, `Trigger`, `Maintain` (PostgreSQL 17 and later) and `All`.
- With `fields:`, use `Select`, `Insert`, `Update`, `References` or `All`.
  Supply actual model fields and leave relation fields out of the list.
- `to:` lists roles declared in datasource `roles`. Use `public` for the
  PostgreSQL `PUBLIC` role if managing it explicitly.
- An `Insert` grant also provides `USAGE` on sequences of the table's
  `autoincrement()` columns. When a role receives a table or column privilege,
  Nautilus adds schema `USAGE` if required. Each implicit many-to-many join
  table gets the table privileges its two models grant in common.

Use these attributes on managed PostgreSQL models. Views, composite types,
`@@external` models and `@@ignore` models do not accept them.

## Push, Migrate and Pull

`db status` shows pending changes. `db push` requests confirmation when a
change disables row-level security, removes `FORCE`, drops policies or
revokes managed privileges, including grant options. In automation the
override for those changes is `--accept-data-loss`. Generated down migrations
restore the prior row-level security settings, policies and managed grants.

`db pull` writes row-level security settings and policies. If a table has
policies and row-level security is off, the pulled model includes
`@@rls(false)`. Pass the schema with datasource `roles` to `db pull` to
capture `@@grant` declarations for those roles.
