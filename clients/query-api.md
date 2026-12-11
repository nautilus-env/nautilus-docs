# Query API

The generated clients expose the same overall query surface in Python, JavaScript / TypeScript, Rust, and Java. The exact call shape is language-native, so the examples below show each method family in all supported targets.

The [SQLite example](#sqlite-example-schema-and-data) provides a complete
schema and seed data for trying `omit`, string and list filters, relation
counts, duplicate skipping, raw SQL and query events. Other snippets use
models such as `Profile`, `Order` and `OrderItem` to illustrate the API.

## Query Surface

| Category | Python | JavaScript / TypeScript | Rust | Java |
| --- | --- | --- | --- | --- |
| Reads | `find_many`, `find_first`, `find_unique`, `find_first_or_throw`, `find_unique_or_throw` | `findMany`, `findFirst`, `findUnique`, `findFirstOrThrow`, `findUniqueOrThrow` | `find_many`, `find_first`, `find_unique`, `find_first_or_throw`, `find_unique_or_throw` | `findMany`, `findFirst`, `findUnique`, `findFirstOrThrow`, `findUniqueOrThrow` |
| Streaming reads | `stream_many` on async clients | `streamMany` | `stream_many` on async clients | `streamMany` |
| Scalar projections | `select=...` returns dictionaries typed as `*Projection` | `select` narrows the returned object type | `find_many_select`, `find_first_select`, `find_unique_select` | `findManySelect`, `findFirstSelect`, `findUniqueSelect`, `streamManySelect` |
| Writes | `create`, `create_many`, `update`, `update_many`, `delete`, `delete_many`, `upsert` | `create`, `createMany`, `update`, `updateMany`, `delete`, `deleteMany`, `upsert` | `create`, `create_many`, `update`, `update_many`, `delete`, `delete_many`, `delete_many_count`, `upsert` | `create`, `createMany`, `update`, `updateMany`, `delete`, `deleteMany`, `upsert` |
| Aggregation | `count`, `aggregate`, `group_by` | `count`, `aggregate`, `groupBy` | `count`, `aggregate`, `group_by` | `count`, `aggregate`, `groupBy` |
| Diagnostics | `explain`, `client.metrics` | `explain`, `client.$metrics` | `explain`, `client.metrics` | `explain`, `client.metrics` |
| Raw SQL on the client | `query_raw`, `execute_raw` | `$queryRaw`, `$executeRaw`, `$queryRawUnsafe`, `$executeRawUnsafe` | `query_raw`, `execute_raw` | `queryRaw`, `executeRaw` |

General rules:

- use logical schema field names, not raw database column names from `@map`
- `select` is mutually exclusive with `include` and with `omit`
- Python, JavaScript / TypeScript, and Java projection payloads include requested scalar fields plus primary-key fields
- Rust typed projections return the exact column tuple passed to the projection method
- Python and JavaScript / TypeScript accept `select` on normal read and streaming methods
- Rust and Java keep full-model reads separate from projection reads; use the dedicated projection methods instead of passing `select` to model-returning methods
- `where` rejects unknown fields, including in logical groups and relation filters
- `cursor` must contain all primary-key fields for the target model
- relation includes page children with `take` and `skip`. Cursor pagination and `distinct` are available on top-level reads.
- `chunk_size` / `chunkSize` is exposed in Python, JS, and Java; the current Rust client supports cursor pagination but not chunk-size tuning
- streaming reads are intended for forward scans and exports; use buffered reads for backward pagination or relation-heavy include graphs
- the Rust generated client routes `include`, `count`, `aggregate`, `group_by`, `update_many`, `delete_many_count`, and `explain` through the embedded engine path
- some mutation return types differ by language: Python and JS can switch between rows and counts on some methods, while Rust and Java use fixed return shapes

## `find_many` / `findMany`

On PostgreSQL, pass a [function source](/clients/postgresql-routines#use-a-function-as-a-query-source)
to apply the read to rows returned by a declared function.

Offset pagination uses `skip` and `take`. On MySQL and SQLite, and on PostgreSQL through `skip: 1000`, different offsets can reuse the same prepared statement. PostgreSQL plans deeper offsets separately. On PostgreSQL, eligible `in` and `notIn` lists with at least ten values bind as one array. Lists containing `null` and types without an array binding, such as JSON and vector fields, use individual parameters.

Complex filters, ordering, and offset pagination:

::: code-group

```python [Python]
admins = await client.user.find_many(
    where={
        "AND": [
            {"role": "ADMIN"},
            {"email": {"contains": "@example.com"}},
            {
                "OR": [
                    {"name": {"contains": "Alice"}},
                    {"name": {"contains": "Bob"}},
                ]
            },
        ],
    },
    order_by={"createdAt": "desc", "email": "asc"},
    take=20,
    skip=20,
)
```

```typescript [JavaScript / TypeScript]
const admins = await client.user.findMany({
  where: {
    AND: [
      { role: 'ADMIN' },
      { email: { contains: '@example.com' } },
      {
        OR: [
          { name: { contains: 'Alice' } },
          { name: { contains: 'Bob' } },
        ],
      },
    ],
  },
  orderBy: [{ createdAt: 'desc' }, { email: 'asc' }],
  take: 20,
  skip: 20,
});
```

```rust [Rust]
use db::{Role, User};
use nautilus_core::FindManyArgs;

let admins = User::nautilus(&client)
    .find_many(FindManyArgs {
        where_: Some(
            User::role()
                .eq(Role::Admin)
                .and(User::email().contains("@example.com"))
                .and(
                    User::name()
                        .contains("Alice")
                        .or(User::name().contains("Bob")),
                ),
        ),
        order_by: vec![User::id().desc(), User::email().asc()],
        take: Some(20),
        skip: Some(20),
        ..Default::default()
    })
    .await?;
```

```java [Java]
import com.example.db.enums.Role;
import com.example.db.model.User;
import java.util.List;

List<User> admins = client.user().findMany(q -> q
    .where(w -> w
        .role(Role.ADMIN)
        .emailContains("@example.com")
        .and(and -> and
            .or(or -> or.nameContains("Alice"))
            .or(or -> or.nameContains("Bob"))
        )
    )
    .take(20)
    .skip(20)
).join();
```

:::

Nested includes with child filters and child pagination:

::: code-group

```python [Python]
users = await client.user.find_many(
    where={"email": {"contains": "@example.com"}},
    include={
        "orders": {
            "where": {"status": "CONFIRMED"},
            "order_by": {"createdAt": "desc"},
            "take": 5,
            "include": {
                "items": {
                    "order_by": {"quantity": "desc"},
                    "take": 3,
                }
            },
        }
    },
)
```

```typescript [JavaScript / TypeScript]
const users = await client.user.findMany({
  where: { email: { contains: '@example.com' } },
  include: {
    orders: {
      where: { status: 'CONFIRMED' },
      orderBy: [{ createdAt: 'desc' }],
      take: 5,
      include: {
        items: {
          orderBy: [{ quantity: 'desc' }],
          take: 3,
        },
      },
    },
  },
});
```

```rust [Rust]
use std::collections::HashMap;

use db::{Order, OrderItem, OrderStatus, User};
use nautilus_core::{FindManyArgs, IncludeRelation};

let users = User::nautilus(&client)
    .find_many(FindManyArgs {
        where_: Some(User::email().contains("@example.com")),
        include: HashMap::from([(
            "orders".to_string(),
            IncludeRelation::with_filter(Order::status().eq(OrderStatus::Confirmed))
                .with_order_by(Order::id().desc())
                .with_take(5)
                .with_include(
                    "items",
                    IncludeRelation::plain()
                        .with_order_by(OrderItem::quantity().desc())
                        .with_take(3),
                ),
        )]),
        ..Default::default()
    })
    .await?;
```

```java [Java]
import com.example.db.enums.OrderStatus;
import com.example.db.model.User;
import java.util.List;

List<User> users = client.user().findMany(q -> q
    .where(w -> w.emailContains("@example.com"))
    .include(i -> i.orders(o -> o
        .where(w -> w.status(OrderStatus.CONFIRMED))
        .take(5)
        .include(ii -> ii.items(items -> items.take(3)))
    ))
).join();
```

:::

Cursor pagination and large-read variants:

::: code-group

```python [Python]
next_page = await client.order.find_many(
    where={"status": "CONFIRMED"},
    order_by={"id": "asc"},
    cursor={"id": last_seen_order_id},
    take=10,
    chunk_size=500,
)

previous_page = await client.order.find_many(
    order_by={"id": "asc"},
    cursor={"id": last_seen_order_id},
    take=-10,
)
```

```typescript [JavaScript / TypeScript]
const nextPage = await client.order.findMany({
  where: { status: 'CONFIRMED' },
  orderBy: [{ id: 'asc' }],
  cursor: { id: lastSeenOrderId },
  take: 10,
  chunkSize: 500,
});

const previousPage = await client.order.findMany({
  orderBy: [{ id: 'asc' }],
  cursor: { id: lastSeenOrderId },
  take: -10,
});
```

```rust [Rust]
use std::collections::HashMap;

use db::Order;
use nautilus_core::{FindManyArgs, Value};

let next_page = Order::nautilus(&client)
    .find_many(FindManyArgs {
        order_by: vec![Order::id().asc()],
        cursor: Some(HashMap::from([(
            "id".to_string(),
            Value::I64(last_seen_order_id),
        )])),
        take: Some(10),
        ..Default::default()
    })
    .await?;

let previous_page = Order::nautilus(&client)
    .find_many(FindManyArgs {
        order_by: vec![Order::id().asc()],
        cursor: Some(HashMap::from([(
            "id".to_string(),
            Value::I64(last_seen_order_id),
        )])),
        take: Some(-10),
        ..Default::default()
    })
    .await?;
```

```java [Java]
import com.example.db.enums.OrderStatus;
import com.example.db.model.Order;
import java.util.List;

List<Order> nextPage = client.order().findMany(q -> q
    .where(w -> w.status(OrderStatus.CONFIRMED))
    .cursor("id", lastSeenOrderId)
    .take(10)
    .chunkSize(500)
).join();

List<Order> previousPage = client.order().findMany(q -> q
    .cursor("id", lastSeenOrderId)
    .take(-10)
).join();
```

:::

`find_many` / `findMany` also accepts `distinct`. On PostgreSQL this maps to `DISTINCT ON (...)`; on SQLite and MySQL it becomes plain `SELECT DISTINCT`, so it is most predictable when paired with a narrow projection.

## SQLite Example Schema and Data

In a new directory, save this as `schema.nautilus`. `User.passwordHash` is
stored in the database with `@omit` so you can compare which fields each
query returns. `Post` gives the same example a relation to count and a list
to filter.

```prisma
datasource db {
  provider = "sqlite"
  url      = "sqlite://./query-examples.db?mode=rwc"
}

generator client {
  provider = "nautilus-client-js"
  output   = "./db"
}

model User {
  id           Int    @id @default(autoincrement())
  email        String @unique
  name         String
  bio          String @default("")
  passwordHash String @omit @map("password_hash")
  posts        Post[]

  @@map("users")
}

model Post {
  id        Int      @id @default(autoincrement())
  title     String   @unique
  published Boolean  @default(false)
  tags      String[] @store(json)
  authorId  Int      @map("author_id")
  author    User     @relation(fields: [authorId], references: [id])

  @@map("posts")
}
```

For Python, replace the generator's provider with `"nautilus-client-py"`
and add `interface = "async"` inside the block. The rest of the schema
is the same.

Save these rows in `seed.sql`. The password hashes are sample strings.

```sql
INSERT INTO users (id, email, name, bio, password_hash) VALUES
  (1, 'Alice@Example.com', 'Alice', 'Writes release notes', 'demo-hash-alice'),
  (2, 'bob@example.com', 'Bob', 'Tests SQLite', 'demo-hash-bob');

INSERT INTO posts (id, title, published, tags, author_id) VALUES
  (1, 'Release notes', 1, '["rust", "async"]', 1),
  (2, 'Draft notes',   0, '["docs"]',          1),
  (3, 'SQLite tips',   0, '["sqlite"]',        2);
```

Create the database, generate the chosen client and insert the seed rows.
Run the seed command once for a fresh database.

```bash
nautilus db push --schema schema.nautilus --no-generate
nautilus generate --schema schema.nautilus --no-install
nautilus db seed seed.sql --schema schema.nautilus
```

Run the queries inside a connected client. For JavaScript, put the snippet
inside `try` in `demo.mjs` and run `node demo.mjs`. For Python, indent the
snippet inside `async with` in `demo.py` and run `python demo.py`.
The write examples show the result of running each write once on the seed data.

::: code-group

```javascript [JavaScript]
import { Nautilus } from './db/index.js';

const client = new Nautilus();
await client.connect();
try {
  // Paste a query example here.
} finally {
  await client.disconnect();
}
```

```python [Python]
import asyncio
from db import Nautilus

async def main():
    async with Nautilus() as client:
        # Paste a query example here.
        pass

asyncio.run(main())
```

:::

## Omitting Result Fields

In the schema above, `passwordHash String @omit` leaves the hash out of model
results by default. A query can hide another field with `true` and bring a
field marked `@omit` back with `false`. A `select` projection can also request
the field explicitly.

::: code-group

```javascript [JavaScript]
const where = { id: 1 };

console.log(await client.user.findUnique({ where }));
// { id: 1, email: 'Alice@Example.com', name: 'Alice', bio: 'Writes release notes' }

console.log(await client.user.findUnique({ where, omit: { bio: true } }));
// { id: 1, email: 'Alice@Example.com', name: 'Alice' }

console.log(await client.user.findUnique({
  where,
  omit: { bio: true, passwordHash: false },
}));
// { id: 1, email: 'Alice@Example.com', name: 'Alice', passwordHash: 'demo-hash-alice' }

console.log(await client.user.findUnique({ where, select: { name: true } }));
// { id: 1, name: 'Alice' }
```

```python [Python]
where = {"id": 1}

user = await client.user.find_unique(where=where)
print(user.model_dump(exclude_unset=True))
# {'id': 1, 'email': 'Alice@Example.com', 'name': 'Alice', 'bio': 'Writes release notes'}

compact = await client.user.find_unique(where=where, omit={"bio": True})
print(compact.model_dump(exclude_unset=True))
# {'id': 1, 'email': 'Alice@Example.com', 'name': 'Alice'}

with_hash = await client.user.find_unique(
    where=where, omit={"bio": True, "password_hash": False}
)
print(with_hash.model_dump(exclude_unset=True))
# {'id': 1, 'email': 'Alice@Example.com', 'name': 'Alice', 'password_hash': 'demo-hash-alice'}

projected = await client.user.find_unique(where=where, select={"name": True})
print(projected["id"], projected["name"])
# 1 Alice
```

:::

The primary key stays in every result. Pass either `select` or `omit` for
a given query. Python, JavaScript and Java also accept `omit` on relation
includes and on writes that return rows. For example, use
`include: { author: { omit: { bio: true } } }` on post 1 to return Alice
without her bio or password hash.

An omitted field is absent from a JavaScript result. Python assigns it
`None` and excludes it from `model_fields_set`. Java uses `null` and
exposes an `Omit` builder, for example `omit(o -> o.passwordHash(false))`.
Rust models use `Option` for fields declared `@omit`. A typed
`find_*_select` projection can read the field explicitly.

## Case-Insensitive String Filters

Set `mode: "insensitive"` on a string filter to compare both sides with `LOWER`. The mode applies to every operator in that field's filter. Omit `mode` or use `"default"` to follow the provider's standard comparison behavior. SQLite folds ASCII letters only.

In the [seed data](#sqlite-example-schema-and-data), Alice's email is stored
as `Alice@Example.com`. This lookup matches it using lowercase input.

::: code-group

```python [Python]
users = await client.user.find_many(
    where={"email": {"equals": "alice@example.com", "mode": "insensitive"}},
)
print([user.email for user in users])
# ['Alice@Example.com']
```

```javascript [JavaScript]
const users = await client.user.findMany({
  where: { email: { equals: 'alice@example.com', mode: 'insensitive' } },
});
console.log(users.map((user) => user.email));
// ['Alice@Example.com']
```

:::

The mode works on `String`, `Char`, `VarChar` and `Citext`. Use it in relation and include filters, counts, mutations, and `having` on grouped text fields or their `_min` or `_max`. Java exposes operators such as `nameContainsIgnoreCase(...)`. Rust provides `eq_ignore_case`, `contains_ignore_case`, `starts_with_ignore_case` and `ends_with_ignore_case` on string columns.

## List Filters and Updates

A scalar or enum list such as `tags String[]` can be filtered by its contents. Use relation predicates such as `some` on a to-many relation.

| JavaScript / TypeScript | Python | Meaning |
| --- | --- | --- |
| `has` | `has` | Contains the given element |
| `hasEvery` | `has_every` | Contains every supplied element. An empty operand matches every row. |
| `hasSome` | `has_some` | Contains any supplied element. An empty operand matches zero rows. |
| `isEmpty` | `is_empty` | `true` matches empty lists and `false` matches nonempty lists |

In the [seed data](#sqlite-example-schema-and-data), only `Release notes`
has both `rust` and `async`. Append a tag and inspect the saved list.

::: code-group

```javascript [JavaScript]
const posts = await client.post.findMany({
  where: { tags: { hasEvery: ['rust', 'async'] } },
});
console.log(posts.map((post) => post.title));
// ['Release notes']

const [updated] = await client.post.update({
  where: { title: 'Release notes' },
  data: { tags: { push: 'release' } },
});
console.log(updated.tags);
// ['rust', 'async', 'release']
```

```python [Python]
posts = await client.post.find_many(where={"tags": {"has_every": ["rust", "async"]}})
print([post.title for post in posts])
# ['Release notes']

(updated,) = await client.post.update(
    where={"title": "Release notes"}, data={"tags": {"push": ["release"]}}
)
print(updated.tags)
# ['rust', 'async', 'release']
```

:::

An update accepts `{ set: [...] }` to replace a list or `{ push: value }` to append one element or a list of elements. The database appends to the value stored when the update runs. A list left `NULL` is treated as empty for filters and `push`. Use a plain list in creates.

Java generates methods such as `tagsHas(...)`, `tagsHasEvery(...)`, `tagsHasSome(...)`, `tagsIsEmpty(...)` and `tagsPush(...)`. Rust exposes `has`, `has_every`, `has_some`, `is_empty` and `is_not_empty` on the list column, and `ListUpdate::Set` and `ListUpdate::Push` in update inputs.

PostgreSQL can use a GIN index for containment or overlap on native arrays. JSON-backed lists compare elements as JSON values, so the stored spelling of text values, including serialized timestamps and decimals, matters. Lists of composite types, `Json`, `Jsonb`, `Xml`, `Bytes`, `Hstore`, vectors and spatial types support `isEmpty` and whole-list replacement.

## Relation Counts

Use `_count` to return counts for to-many relations without loading their rows. `_count: true` counts every to-many relation. Use `_count: { select: { ... } }` to name the relations and optionally pass a `where` filter for each.

In the [seed data](#sqlite-example-schema-and-data), Alice has two posts
and Bob has one. Only Alice has a published post. This query shows the
published counts while sorting by the total number of posts.

::: code-group

```python [Python]
users = await client.user.find_many(
    include={"_count": {"select": {"posts": {"where": {"published": True}}}}},
    order_by=[{"posts": {"_count": "desc"}}, {"id": "asc"}],
)
for user in users:
    print(user.name, user.relation_count.posts)
# Alice 1
# Bob 0
```

```javascript [JavaScript]
const users = await client.user.findMany({
  select: {
    name: true,
    _count: { select: { posts: { where: { published: true } } } },
  },
  orderBy: [{ posts: { _count: 'desc' } }, { id: 'asc' }],
});
for (const user of users) console.log(user.name, user._count.posts);
// Alice 1
// Bob 0
```

:::

`_count` works in `include` and in `select`. Selecting only `_count` still returns the primary key. Included relations can request their own counts through a nested `include`. Relation count ordering also works inside an include and uses the total count for that relation, independently of any filter on the returned counts.

Java exposes counts through `relationCount()` and accepts `relationCount(...)` in its include and projection builders. Order by a relation count with `posts(r -> r.count(SortOrder.DESC))` in the generated ordering builder. Rust exposes `_count` on the model, accepts `RelationCounts` in read arguments, and uses `OrderBy::by_relation_count(...)` for ordering. Rust requires the embedded engine for reads with relation counts or count ordering. `EngineMode::Never` and typed Rust projection methods reject that combination.

## Buffered vs Streaming Reads

Use `find_many` / `findMany` when you want the final collection in memory and the result set is small or medium. Use `stream_many` / `streamMany` for large forward scans, exports, or row-by-row processing where lower time-to-first-row and bounded client memory matter more.

Streaming keeps a database connection busy until consumption finishes. Close Java streams early with try-with-resources, and drop Rust streams when you stop consuming.

::: code-group

```python [Python]
from typing import AsyncIterator

from db.models import User

users: AsyncIterator[User] = client.user.stream_many(
    where={"role": "ADMIN"},
    order_by={"id": "asc"},
    chunk_size=256,
)

async for user in users:
    print(user.email)
```

```typescript [JavaScript / TypeScript]
import type { UserModel } from './db/models/user.js';

const users: AsyncIterable<UserModel> = client.user.streamMany({
  where: { role: 'ADMIN' },
  orderBy: [{ id: 'asc' }],
  chunkSize: 256,
});

for await (const user of users) {
  console.log(user.email);
}
```

```rust [Rust]
use db::{Role, User};
use futures::TryStreamExt;
use nautilus_core::FindManyArgs;

let mut users = User::nautilus(&client).stream_many(FindManyArgs {
    where_: Some(User::role().eq(Role::Admin)),
    order_by: vec![User::id().asc()],
    ..Default::default()
})?;

// `users` implements `Stream<Item = nautilus_core::Result<User>>`.
while let Some(user) = users.try_next().await? {
    println!("{}", user.email);
}
```

```java [Java]
import com.example.db.dsl.SortOrder;
import com.example.db.enums.Role;
import com.example.db.model.User;
import java.util.stream.Stream;

Stream<User> users = client.user().streamMany(q -> q
    .where(w -> w.role(Role.ADMIN))
    .orderBy(o -> o.id(SortOrder.ASC))
    .chunkSize(256)
);

try (users) {
    users.forEach(user -> System.out.println(user.email()));
}
```

:::

## Scalar Projections

Use scalar projections when the caller only needs a subset of fields. Python and JavaScript / TypeScript use `select` on the normal read APIs. Rust uses typed column tuples through `find_many_select`, `find_first_select`, and `find_unique_select`. Java returns generated `*Projection` objects through `findManySelect`, `findFirstSelect`, `findUniqueSelect`, and `streamManySelect`.

For Python, JavaScript / TypeScript, and Java `select` payloads, primary-key fields are always available in projection results. Rust typed projections return the exact column tuple you pass, so include the key columns you need. In Java, generated projection classes expose `hasField()` helpers so you can distinguish omitted fields from nullable fields.

::: code-group

```python [Python]
summaries = await client.user.find_many(
    where={"role": "ADMIN"},
    order_by={"createdAt": "desc"},
    select={"id": True, "email": True, "name": True},
)

for user in summaries:
    print(user["email"])
```

```typescript [JavaScript / TypeScript]
const summaries = await client.user.findMany({
  where: { role: 'ADMIN' },
  orderBy: [{ createdAt: 'desc' }],
  select: { id: true, email: true, name: true },
});

for (const user of summaries) {
  console.log(user.email);
}
```

```rust [Rust]
use db::{Role, User};
use nautilus_core::FindManyArgs;

let summaries = User::nautilus(&client)
    .find_many_select(
        FindManyArgs {
            where_: Some(User::role().eq(Role::Admin)),
            order_by: vec![User::id().desc()],
            ..Default::default()
        },
        |u| (u.id(), u.email(), u.name()),
    )
    .await?;

for (id, email, name) in summaries {
    println!("{id}: {email} ({name})");
}
```

```java [Java]
import com.example.db.dsl.SortOrder;
import com.example.db.enums.Role;
import com.example.db.model.UserProjection;
import java.util.List;

List<UserProjection> summaries = client.user().findManySelect(q -> q
    .where(w -> w.role(Role.ADMIN))
    .orderBy(o -> o.id(SortOrder.DESC))
    .select(s -> s.id().email().name())
).join();

for (UserProjection user : summaries) {
    if (user.hasEmail()) {
        System.out.println(user.email());
    }
}
```

:::

## `find_first` / `findFirst`

Use `find_first` / `findFirst` when you want the first row after filtering:

::: code-group

```python [Python]
latest_confirmed_order = await client.order.find_first(
    where={"status": "CONFIRMED"},
    order_by={"createdAt": "desc"},
)
```

```typescript [JavaScript / TypeScript]
const latestConfirmedOrder = await client.order.findFirst({
  where: { status: 'CONFIRMED' },
  orderBy: [{ createdAt: 'desc' }],
});
```

```rust [Rust]
use db::{Order, OrderStatus};
use nautilus_core::FindManyArgs;

let latest_confirmed_order = Order::nautilus(&client)
    .find_first(FindManyArgs {
        where_: Some(Order::status().eq(OrderStatus::Confirmed)),
        order_by: vec![Order::id().desc()],
        ..Default::default()
    })
    .await?;
```

```java [Java]
import com.example.db.enums.OrderStatus;
import com.example.db.model.Order;

Order latestConfirmedOrder = client.order().findFirst(q -> q
    .where(w -> w.status(OrderStatus.CONFIRMED))
).join();
```

:::

## `find_unique` / `findUnique`

Supply an equality value for each field of one primary key or unique
constraint, including every field of a compound key. Use `findFirst` for
partial matches, ranges, nullable comparisons or case-insensitive filters.
The same selector rules apply to `findUniqueOrThrow`.

::: code-group

```python [Python]
user = await client.user.find_unique(
    where={"email": "alice@example.com"},
)
```

```typescript [JavaScript / TypeScript]
const user = await client.user.findUnique({
  where: { email: 'alice@example.com' },
  include: {
    profile: true,
    orders: {
      where: { status: 'CONFIRMED' },
      orderBy: [{ createdAt: 'desc' }],
      take: 3,
    },
  },
});
```

```rust [Rust]
use db::{Order, OrderStatus, User};
use nautilus_core::{FindUniqueArgs, IncludeRelation};

let user = User::nautilus(&client)
    .find_unique(
        FindUniqueArgs::new(User::email().eq("alice@example.com"))
            .with_include("profile", IncludeRelation::plain())
            .with_include(
                "orders",
                IncludeRelation::with_filter(Order::status().eq(OrderStatus::Confirmed))
                    .with_take(3),
            ),
    )
    .await?;
```

```java [Java]
import com.example.db.enums.OrderStatus;
import com.example.db.model.User;

User userByEmail = client.user().findUnique(q -> q
    .where(w -> w.email("alice@example.com"))
).join();

User user = client.user().findUnique(q -> q
    .where(w -> w.email("alice@example.com"))
    .include(i -> i
        .profile()
        .orders(o -> o
            .where(w -> w.status(OrderStatus.CONFIRMED))
            .take(3)
        )
    )
).join();
```

:::

## `find_first_or_throw` / `findFirstOrThrow` and `find_unique_or_throw` / `findUniqueOrThrow`

These variants fail when nothing matches:

::: code-group

```python [Python]
user = await client.user.find_unique_or_throw(
    where={"email": "alice@example.com"},
)

latest_order = await client.order.find_first_or_throw(
    where={"status": "CONFIRMED"},
    order_by={"createdAt": "desc"},
)
```

```typescript [JavaScript / TypeScript]
const user = await client.user.findUniqueOrThrow({
  where: { email: 'alice@example.com' },
});

const latestOrder = await client.order.findFirstOrThrow({
  where: { status: 'CONFIRMED' },
  orderBy: [{ createdAt: 'desc' }],
});
```

```rust [Rust]
use db::{Order, OrderStatus, User};
use nautilus_core::{FindManyArgs, FindUniqueArgs};

let user = User::nautilus(&client)
    .find_unique_or_throw(
        FindUniqueArgs::new(User::email().eq("alice@example.com")),
    )
    .await?;

let latest_order = Order::nautilus(&client)
    .find_first_or_throw(FindManyArgs {
        where_: Some(Order::status().eq(OrderStatus::Confirmed)),
        order_by: vec![Order::id().desc()],
        ..Default::default()
    })
    .await?;
```

```java [Java]
import com.example.db.enums.OrderStatus;
import com.example.db.model.Order;
import com.example.db.model.User;

User user = client.user().findUniqueOrThrow(q -> q
    .where(w -> w.email("alice@example.com"))
).join();

Order latestOrder = client.order().findFirstOrThrow(q -> q
    .where(w -> w.status(OrderStatus.CONFIRMED))
).join();
```

:::

## Querying Views

A generated `view` delegate uses the same read surface as a model. For a
`view PublishedPost` with `author` and `views` columns, filtering and ordering
look like this:

::: code-group

```python [Python]
published = await client.published_post.find_many(
    where={"author": "Grace"},
    order_by={"views": "desc"},
    take=10,
)

total = await client.published_post.count()
```

```typescript [JavaScript / TypeScript]
const published = await client.publishedPost.findMany({
  where: { author: 'Grace' },
  orderBy: { views: 'desc' },
  take: 10,
});

const total = await client.publishedPost.count({});
```

```rust [Rust]
use db::PublishedPost;
use nautilus_core::{FindManyArgs, OrderBy};

let published = PublishedPost::nautilus(&client)
    .find_many(FindManyArgs {
        where_: Some(PublishedPost::author().eq("Grace")),
        order_by: vec![OrderBy::desc("views")],
        take: Some(10),
        ..Default::default()
    })
    .await?;
```

```java [Java]
import com.example.db.dsl.SortOrder;
import com.example.db.model.PublishedPost;
import java.util.List;

List<PublishedPost> published = client.publishedPost().findMany(q -> q
    .where(w -> w.author("Grace"))
    .orderBy(o -> o.views(SortOrder.DESC))
    .take(10)
).join();
```

:::

Views also support `findFirst`, `findUnique`, `aggregate`, `groupBy`, streaming,
and `explain`. Their generated delegates omit `create`, `createMany`, `update`,
`updateMany`, `delete`, `deleteMany`, and `upsert`; a write sent directly to the
engine is rejected as read-only.

## `create` / `create_many` / `createMany`

Single-row and batch insert variants:

::: code-group

```python [Python]
user = await client.user.create({
    "email": "alice@example.com",
    "username": "alice",
    "name": "Alice Smith",
    "role": "ADMIN",
})

seeded = await client.user.create_many(
    [
        {
            "email": "bob@example.com",
            "username": "bob",
            "name": "Bob Jones",
        },
        {
            "email": "carol@example.com",
            "username": "carol",
            "name": "Carol Stone",
        },
    ],
    return_data=True,
)
```

```javascript [JavaScript]
const user = await client.user.create({
  data: {
    email: 'alice@example.com',
    username: 'alice',
    name: 'Alice Smith',
    role: 'ADMIN',
  },
});

const seeded = await client.user.createMany({
  data: [
    {
      email: 'bob@example.com',
      username: 'bob',
      name: 'Bob Jones',
    },
    {
      email: 'carol@example.com',
      username: 'carol',
      name: 'Carol Stone',
    },
  ],
  returnData: true,
});
```

```rust [Rust]
use db::{Metric, MetricCreateEntry, Role, User, UserCreateInput};

let user = User::nautilus(&client)
    .create(UserCreateInput {
        email: Some("alice@example.com".into()),
        username: Some("alice".into()),
        name: Some("Alice Smith".into()),
        role: Some(Role::Admin),
        ..Default::default()
    })
    .await?;

// `create_many` currently takes a generated `*CreateEntry` with one scalar field
// per entry. Using a tiny `Metric` model keeps the shape readable here.
let seeded = Metric::nautilus(&client)
    .create_many(vec![
        MetricCreateEntry {
            id: 1,
            bucket: "gold".into(),
            label: "gold-a".into(),
            points: 50,
        },
        MetricCreateEntry {
            id: 2,
            bucket: "silver".into(),
            label: "silver-a".into(),
            points: 30,
        },
    ])
    .await?;
```

```java [Java]
import com.example.db.dsl.UserDsl;
import com.example.db.enums.Role;
import com.example.db.model.User;
import java.util.List;

User user = client.user().create(u -> u
    .email("alice@example.com")
    .username("alice")
    .name("Alice Smith")
    .role(Role.ADMIN)
).join();

List<User> seeded = client.user().createMany(List.of(
    new UserDsl.CreateInput()
        .email("bob@example.com")
        .username("bob")
        .name("Bob Jones"),
    new UserDsl.CreateInput()
        .email("carol@example.com")
        .username("carol")
        .name("Carol Stone")
)).join();
```

:::

Batch rows may supply different fields. Omitted fields use their schema
defaults, including [IDs generated by Nautilus](/schema/models-relations-and-attributes#default).
On SQLite, consecutive rows with the same fields share an insert, since
SQLite has no per-cell `DEFAULT` in `VALUES`. A batch that needs multiple
engine statements rolls them back together if any fails. A model with a
default for every required field can be created with empty `data`.

Enable duplicate skipping to keep rows whose primary and unique keys do not collide with stored rows or successful entries earlier in the batch. Other constraint failures still fail the operation. Returned rows and the engine's inserted count reflect successful inserts. MySQL supports returning those rows through a read-back on the writing connection.

With the [SQLite example](#sqlite-example-schema-and-data), `Release notes`
already exists, so its unique title skips that row. The two new posts are
returned. `Project roadmap` uses the `published` default, while
`Upgrade checklist` sets it explicitly.

::: code-group

```python [Python]
seeded = await client.post.create_many(
    [
        {"title": "Release notes", "author_id": 1, "tags": ["docs"]},
        {"title": "Project roadmap", "author_id": 1, "tags": ["planning"]},
        {"title": "Upgrade checklist", "author_id": 1, "tags": ["release"], "published": True},
    ],
    skip_duplicates=True,
    return_data=True,
)
print([(post.title, post.published) for post in seeded])
# [('Project roadmap', False), ('Upgrade checklist', True)]
```

```javascript [JavaScript]
const seeded = await client.post.createMany({
  data: [
    { title: 'Release notes', authorId: 1, tags: ['docs'] },
    { title: 'Project roadmap', authorId: 1, tags: ['planning'] },
    { title: 'Upgrade checklist', authorId: 1, tags: ['release'], published: true },
  ],
  skipDuplicates: true,
  returnData: true,
});
console.log(seeded.map((post) => [post.title, post.published]));
// [['Project roadmap', false], ['Upgrade checklist', true]]
```

:::

Java exposes `createManySkipDuplicates(...)`. Rust exposes `create_many_skip_duplicates(...)` with generated `*CreateEntry` structs. On MySQL the Rust variant requires the embedded engine and rejects `EngineMode::Never`.

Use scalar fields in each batch row. To write relations, use [nested writes](#nested-relation-writes). A nested `createMany` accepts only its `data` argument.

## Nested Relation Writes

A relation field inside `data` can create or connect related records as part of
the same atomic write. These examples create a user and two posts; if either post
fails, the user insert is rolled back as well.

::: code-group

```python [Python]
user = await client.user.create({
    "email": "ada@example.com",
    "username": "ada",
    "name": "Ada Lovelace",
    "posts": {
        "create": [
            {"title": "On engines"},
            {"title": "On looms"},
        ],
    },
})
```

```typescript [JavaScript / TypeScript]
const user = await client.user.create({
  data: {
    email: 'ada@example.com',
    username: 'ada',
    name: 'Ada Lovelace',
    posts: {
      create: [
        { title: 'On engines' },
        { title: 'On looms' },
      ],
    },
  },
});
```

```rust [Rust]
use db::{PostCreateInput, User, UserCreateInput, UserPostsCreateNested};

let user = User::nautilus(&client)
    .create(UserCreateInput {
        email: Some("ada@example.com".into()),
        username: Some("ada".into()),
        name: Some("Ada Lovelace".into()),
        posts: UserPostsCreateNested {
            create: vec![
                PostCreateInput {
                    title: Some("On engines".into()),
                    ..Default::default()
                },
                PostCreateInput {
                    title: Some("On looms".into()),
                    ..Default::default()
                },
            ],
            ..Default::default()
        },
        ..Default::default()
    })
    .await?;
```

```java [Java]
import com.example.db.model.User;

User user = client.user().create(data -> data
    .email("ada@example.com")
    .username("ada")
    .name("Ada Lovelace")
    .posts(posts -> posts
        .create(post -> post.title("On engines"))
        .create(post -> post.title("On looms")))
).join();
```

:::

Python and JavaScript forward the nested `data` object to the engine unchanged;
Rust and Java generate typed nested-write inputs and builders. The current
Python `TypedDict` and TypeScript `CreateInput` declarations still describe only
scalar input fields, so strictly type-checked Python or TypeScript code must
widen the generated input type locally for relation keys.

Nested `createMany` accepts a `data` array. Use top-level `createMany` for duplicate skipping.

The operations available depend on which side owns the foreign key:

| Relation side | On `create` | Additional operations on `update` |
| --- | --- | --- |
| Field on the model that stores the foreign key | `create`, `connect`, `connectOrCreate` | `update`, `disconnect`, `delete` |
| Opposite or list side | `create`, `createMany`, `connect`, `connectOrCreate` | `set`, `update`, `updateMany`, `disconnect`, `delete`, `deleteMany` |

An implicit many-to-many relation is a list side in both directions. The join
table stays hidden, so links are managed through these nested operations:

::: code-group

```python [Python]
post = await client.post.create({
    "title": "On engines",
    "tags": {
        "connect": [{"label": "rust"}],
        "create": [{"label": "storage"}],
    },
})

await client.post.update(
    where={"id": post.id},
    data={"tags": {"set": [{"label": "rust"}]}},
)
```

```typescript [JavaScript / TypeScript]
const post = await client.post.create({
  data: {
    title: 'On engines',
    tags: {
      connect: [{ label: 'rust' }],
      create: [{ label: 'storage' }],
    },
  },
});

await client.post.update({
  where: { id: post.id },
  data: { tags: { set: [{ label: 'rust' }] } },
});
```

:::

`connect` is idempotent for implicit many-to-many links. Reads use the same
relation field with `include` or list predicates such as
`where: { tags: { some: { label: 'rust' } } }`; Nautilus resolves them through
the synthesized join table.

Python accepts snake-case operation names such as `connect_or_create` and
`update_many`; wire-style camelCase is accepted too. Nested `updateMany` and
`deleteMany` are scoped to the related rows of the selected parent, so they
cannot modify another parent's records.

Nested writes on `update` require the outer filter to match exactly one parent.
They participate in an existing interactive transaction when one is active;
otherwise Nautilus opens and commits a transaction for the call. `upsert` does
not accept nested writes, so use `create` or `update` for this flow.

## `update` / `update_many` / `updateMany`

`update` can return every changed row. Use `update_many` / `updateMany` when you
only need the affected-row count: the engine emits one statement without a
`RETURNING` projection, regardless of how many records match.

::: code-group

```python [Python]
updated_admins = await client.user.update(
    where={"email": {"contains": "@example.com"}},
    data={"role": "MODERATOR", "bio": "Promoted by bulk sync"},
)

affected = await client.user.update(
    where={"role": "USER"},
    data={"bio": "Needs profile review"},
    return_data=False,
)

updated_count = await client.user.update_many(
    where={"role": "USER"},
    data={"bio": "Needs profile review"},
)
```

```typescript [JavaScript / TypeScript]
const updatedAdmins = await client.user.update({
  where: { email: { contains: '@example.com' } },
  data: { role: 'MODERATOR', bio: 'Promoted by bulk sync' },
});

const affected = await client.user.update({
  where: { role: 'USER' },
  data: { bio: 'Needs profile review' },
  returnData: false,
});

const updatedCount = await client.user.updateMany({
  where: { role: 'USER' },
  data: { bio: 'Needs profile review' },
});
```

```rust [Rust]
use db::{Role, User, UserUpdateArgs, UserUpdateInput};

let updated_admins = User::nautilus(&client)
    .update(UserUpdateArgs {
        where_: Some(User::email().contains("@example.com")),
        data: UserUpdateInput {
            role: Some(Role::Moderator),
            name: Some("Promoted User".into()),
            ..Default::default()
        },
    })
    .await?;

let updated_count = User::nautilus(&client)
    .update_many(UserUpdateArgs {
        where_: Some(User::role().eq(Role::User)),
        data: UserUpdateInput {
            name: Some("Needs profile review".into()),
            ..Default::default()
        },
    })
    .await?;
```

```java [Java]
import com.example.db.enums.Role;
import com.example.db.model.User;
import java.util.List;

List<User> updatedAdmins = client.user().update(q -> q
    .where(w -> w.emailContains("@example.com"))
    .data(u -> u
        .role(Role.MODERATOR)
        .name("Promoted User")
    )
).join();

long updatedCount = client.user().updateMany(q -> q
    .where(w -> w.role(Role.USER))
    .data(u -> u.name("Needs profile review"))
).join();
```

:::

Only Python and JS expose `return_data=False` / `returnData: false` on the
row-returning `update`. Rust and Java always return rows from `update`; all four
clients expose the separate count-only bulk method shown above.

## `delete` / `delete_many` / `deleteMany`

`delete` removes the first matching record. `delete_many` / `deleteMany` removes all matching rows:

::: code-group

```python [Python]
deleted_user = await client.user.delete(
    where={"email": "alice@example.com"},
)

deleted_count = await client.order.delete_many(
    where={"status": "CANCELLED"},
)
```

```typescript [JavaScript / TypeScript]
const deletedUser = await client.user.delete({
  where: { email: 'alice@example.com' },
});

const deletedCount = await client.order.deleteMany({
  where: { status: 'CANCELLED' },
});
```

```rust [Rust]
use db::{Order, OrderDeleteArgs, OrderStatus, User, UserDeleteArgs};

let deleted_user = User::nautilus(&client)
    .delete(UserDeleteArgs {
        where_: Some(User::email().eq("alice@example.com")),
    })
    .await?;

let deleted_count = Order::nautilus(&client)
    .delete_many_count(OrderDeleteArgs {
        where_: Some(Order::status().eq(OrderStatus::Cancelled)),
    })
    .await?;
```

```java [Java]
import com.example.db.enums.OrderStatus;
import com.example.db.model.User;

User deletedUser = client.user().delete(q -> q
    .where(w -> w.email("alice@example.com"))
).join();

long deletedCount = client.order().deleteMany(q -> q
    .where(w -> w.status(OrderStatus.CANCELLED))
).join();
```

:::

Delete behavior differs slightly by language:

- Python, JS, and Java raise a not-found error for `delete` when nothing matches
- Rust returns `Ok(None)` for `delete`
- Python and JS can return either count or deleted rows for `delete_many` / `deleteMany`
- Rust returns deleted rows from `delete_many`; use `delete_many_count` for the optimized count-only path
- Java returns only the affected-row count from `deleteMany`

## `count`

`count` accepts `where`, `take`, `skip` and `cursor`. It rejects
`select`, `include`, `omit`, `orderBy` and `distinct`.

::: code-group

```python [Python]
open_orders = await client.order.count(where={"status": "PENDING"})

window_count = await client.order.count(
    where={"status": "CONFIRMED"},
    cursor={"id": last_seen_order_id},
    take=50,
    skip=1,
)
```

```typescript [JavaScript / TypeScript]
const openOrders = await client.order.count({
  where: { status: 'PENDING' },
});

const windowCount = await client.order.count({
  where: { status: 'CONFIRMED' },
  cursor: { id: lastSeenOrderId },
  take: 50,
  skip: 1,
});
```

```rust [Rust]
use std::collections::HashMap;

use db::{Order, OrderCountArgs, OrderStatus};
use nautilus_core::Value;

let open_orders = Order::nautilus(&client)
    .count(OrderCountArgs {
        where_: Some(Order::status().eq(OrderStatus::Pending)),
        ..Default::default()
    })
    .await?;

let window_count = Order::nautilus(&client)
    .count(OrderCountArgs {
        where_: Some(Order::status().eq(OrderStatus::Confirmed)),
        cursor: Some(HashMap::from([(
            "id".to_string(),
            Value::I64(last_seen_order_id),
        )])),
        take: Some(50),
        skip: Some(1),
    })
    .await?;
```

```java [Java]
import com.example.db.enums.OrderStatus;

long openOrders = client.order().count(q -> q
    .where(w -> w.status(OrderStatus.PENDING))
).join();

long windowCount = client.order().count(q -> q
    .where(w -> w.status(OrderStatus.CONFIRMED))
    .cursor("id", lastSeenOrderId)
    .take(50)
    .skip(1)
).join();
```

:::

## `aggregate`

`aggregate` computes totals over one filtered set without introducing a
grouping key. This example counts qualifying order items and calculates their
average and total quantity:

::: code-group

```python [Python]
totals = await client.order_item.aggregate(
    where={"quantity": {"gte": 1}},
    count={"_all": True},
    avg={"quantity": True},
    sum={"quantity": True},
)

print(totals["_count"]["_all"])
print(totals["_sum"]["quantity"])
```

```typescript [JavaScript / TypeScript]
const totals = await client.orderItem.aggregate({
  where: { quantity: { gte: 1 } },
  count: { _all: true },
  avg: { quantity: true },
  sum: { quantity: true },
});

console.log(totals._count?._all);
console.log(totals._sum?.quantity);
```

```rust [Rust]
use db::{
    OrderItem,
    OrderItemAggregateArgs,
    OrderItemAvgAggregateInput,
    OrderItemCountAggregateInput,
    OrderItemSumAggregateInput,
};

let totals = OrderItem::nautilus(&client)
    .aggregate(OrderItemAggregateArgs {
        where_: Some(OrderItem::quantity().gte(1)),
        count: Some(OrderItemCountAggregateInput {
            _all: true,
            ..Default::default()
        }),
        avg: Some(OrderItemAvgAggregateInput {
            quantity: true,
            ..Default::default()
        }),
        sum: Some(OrderItemSumAggregateInput {
            quantity: true,
            ..Default::default()
        }),
        ..Default::default()
    })
    .await?;

println!("{totals:?}");
```

```java [Java]
import com.fasterxml.jackson.databind.JsonNode;

JsonNode totals = client.orderItem().aggregate(q -> q
    .where(w -> w.quantityGte(1))
    .count(c -> c._all())
    .avg(a -> a.quantity())
    .sum(s -> s.quantity())
).join();

System.out.println(totals.path("_sum").path("quantity"));
```

:::

At least one of `count`, `avg`, `sum`, `min`, or `max` is required. The result
always represents one aggregate row: when no records match, counts are `0` and
the other aggregates are `None` / `null`.

## `group_by` / `groupBy`

`group_by` / `groupBy` supports grouped aggregates and pagination over
groups. Order groups by scalar fields listed in `by` or by aggregates such
as `_count`. Use `having` to filter by grouped fields or aggregates.

::: code-group

```python [Python]
per_order = await client.order_item.group_by(
    ["orderId"],
    count={"_all": True},
    avg={"quantity": True},
    sum={"quantity": True},
    max={"quantity": True},
    having={"_sum": {"quantity": {"gte": 5}}},
    order={"orderId": "asc"},
)
```

```typescript [JavaScript / TypeScript]
const perOrder = await client.orderItem.groupBy({
  by: ['orderId'],
  count: { _all: true },
  avg: { quantity: true },
  sum: { quantity: true },
  max: { quantity: true },
  having: {
    _sum: {
      quantity: { gte: 5 },
    },
  },
  order: [{ orderId: 'asc' }],
});
```

```rust [Rust]
use db::{
    OrderItem,
    OrderItemCountAggregateInput,
    OrderItemGroupByArgs,
    OrderItemGroupByOrderBy,
    OrderItemMaxAggregateInput,
    OrderItemScalarField,
    OrderItemSortOrder,
    OrderItemSumAggregateInput,
};

let per_order = OrderItem::nautilus(&client)
    .group_by(OrderItemGroupByArgs {
        by: vec![OrderItemScalarField::OrderId],
        count: Some(OrderItemCountAggregateInput {
            _all: true,
            ..Default::default()
        }),
        sum: Some(OrderItemSumAggregateInput {
            quantity: true,
            ..Default::default()
        }),
        max: Some(OrderItemMaxAggregateInput {
            quantity: true,
            ..Default::default()
        }),
        order_by: vec![OrderItemGroupByOrderBy::Field {
            field: OrderItemScalarField::OrderId,
            direction: OrderItemSortOrder::Asc,
        }],
        ..Default::default()
    })
    .await?;
```

```java [Java]
import com.example.db.dsl.OrderItemDsl;
import com.fasterxml.jackson.databind.JsonNode;
import java.util.List;

List<JsonNode> perOrder = client.orderItem().groupBy(q -> q
    .by(
        OrderItemDsl.ScalarField.OrderId
    )
    .count(c -> c._all())
    .sum(s -> s.quantity())
    .max(m -> m.quantity())
).join();
```

:::

Python and JS expose `having` as part of the normal query object. Rust and Java currently accept `having` in a more raw form (`serde_json::Value` / `JsonNode`) when you need aggregate post-filters.

## `upsert`

`upsert` performs an atomic insert-or-update. `where` must name exactly the
columns of one unique constraint or the primary key, and `data.create` must
supply those same columns:

::: code-group

```python [Python]
user = await client.user.upsert(
    where={"email": "alice@example.com"},
    data={
        "create": {
            "email": "alice@example.com",
            "username": "alice",
            "name": "Alice Smith",
            "role": "ADMIN",
        },
        "update": {
            "name": "Alice S.",
            "bio": "Updated during sync",
        },
    },
    include={
        "orders": {
            "order_by": {"createdAt": "desc"},
            "take": 3,
        }
    },
)
```

```typescript [JavaScript / TypeScript]
const user = await client.user.upsert({
  where: { email: 'alice@example.com' },
  data: {
    create: {
      email: 'alice@example.com',
      username: 'alice',
      name: 'Alice Smith',
      role: 'ADMIN',
    },
    update: {
      name: 'Alice S.',
      bio: 'Updated during sync',
    },
  },
  include: {
    orders: {
      orderBy: [{ createdAt: 'desc' }],
      take: 3,
    },
  },
});
```

```rust [Rust]
use db::{Role, User, UserCreateInput, UserUpdateInput, UserUpsertArgs};

let user = User::nautilus(&client)
    .upsert(UserUpsertArgs {
        where_: Some(User::email().eq("alice@example.com")),
        create: UserCreateInput {
            email: Some("alice@example.com".into()),
            username: Some("alice".into()),
            name: Some("Alice Smith".into()),
            role: Some(Role::Admin),
            ..Default::default()
        },
        update: UserUpdateInput {
            name: Some("Alice S.".into()),
            ..Default::default()
        },
        return_data: true,
    })
    .await?;
```

```java [Java]
import com.example.db.enums.Role;
import com.example.db.model.User;

User user = client.user().upsert(q -> q
    .where(w -> w.email("alice@example.com"))
    .create(u -> u
        .email("alice@example.com")
        .username("alice")
        .name("Alice Smith")
        .role(Role.ADMIN)
    )
    .update(u -> u
        .name("Alice S.")
    )
).join();
```

:::

PostgreSQL and SQLite use `INSERT ... ON CONFLICT`; MySQL uses `INSERT ... ON
DUPLICATE KEY UPDATE`. At the moment, `include` on `upsert` is only surfaced in
Python and JS. Rust and Java return the created or updated base record. Nested
writes are not accepted by `upsert`.

## `explain` and Engine Metrics

Use `explain` to inspect the SQL and database plan for the equivalent
`find_many` / `findMany` query. Runtime metrics are exposed on the client rather
than a model delegate:

::: code-group

```python [Python]
plan = await client.user.explain(
    where={"role": "ADMIN"},
    order_by={"createdAt": "desc"},
    take=10,
)
print(plan["sql"])
print(plan["plan"])

snapshot = await client.metrics()
interval = await client.metrics(reset=True)
```

```typescript [JavaScript / TypeScript]
const plan = await client.user.explain({
  where: { role: 'ADMIN' },
  orderBy: [{ createdAt: 'desc' }],
  take: 10,
});
console.log(plan.sql, plan.plan);

const snapshot = await client.$metrics();
const interval = await client.$metrics({ reset: true });
```

```rust [Rust]
use db::User;
use nautilus_core::FindManyArgs;

let plan = User::nautilus(&client)
    .explain(
        FindManyArgs {
            where_: Some(User::role().eq(db::Role::Admin)),
            order_by: vec![User::created_at().desc()],
            take: Some(10),
            ..Default::default()
        },
        false,
    )
    .await?;
println!("{plan:?}");

let snapshot = client.metrics(false).await?;
let interval = client.metrics(true).await?;
```

```java [Java]
import com.example.db.dsl.SortOrder;
import com.example.db.enums.Role;
import com.fasterxml.jackson.databind.JsonNode;

JsonNode plan = client.user().explain(q -> q
    .where(w -> w.role(Role.ADMIN))
    .orderBy(o -> o.createdAt(SortOrder.DESC))
    .take(10)
).join();
System.out.println(plan.path("sql"));
System.out.println(plan.path("plan"));

JsonNode snapshot = client.metrics();
JsonNode interval = client.metrics(true);
```

:::

The plan response contains rendered SQL, bound parameters in placeholder order,
and the provider's plan rows. Pass `analyze=True` / `analyze: true` (or the
language-native equivalent) only when you intend to execute the query to collect
real timings. SQLite returns its static query plan and ignores analyze mode.

Metrics include plan-cache entries, hits, misses, and evictions; pool size and
idle connections; open interactive transactions; and per-method call, error,
and latency counters. Resetting returns the current snapshot and then zeroes the
cumulative counters, which is useful for interval sampling.

## Raw SQL

Use the client or transaction client to run SQL. The query methods return
rows keyed by SQL column names and aliases. The execute methods return the
database's affected-row count. An update counts matched rows, including on
MySQL. Raw queries return the columns selected by the SQL statement.
Schema mappings and `@omit` apply to modeled queries.

Bind values as separate arguments. SQL strings use `$1`, `$2`, and so on
on PostgreSQL and `?` on MySQL and SQLite. A JavaScript tagged template or
Python 3.14 t-string supplies the provider's placeholders for you.

These statements read Alice's original name from the
[SQLite example](#sqlite-example-schema-and-data), then change it to
`Alice Rossi`. The update reports one matched row.

::: code-group

```python [Python]
email = "Alice@Example.com"
rows = await client.query_raw("SELECT name FROM users WHERE email = ?", email)
print(rows)
# [{'name': 'Alice'}]

changed = await client.execute_raw(
    "UPDATE users SET name = ? WHERE email = ?", "Alice Rossi", email
)
print(changed)
# 1
```

```javascript [JavaScript]
const email = 'Alice@Example.com';
const rows = await client.$queryRaw`
  SELECT name FROM users WHERE email = ${email}
`;
console.log(rows);
// [{ name: 'Alice' }]

const changed = await client.$executeRaw`
  UPDATE users SET name = ${'Alice Rossi'} WHERE email = ${email}
`;
console.log(changed);
// 1
```

```rust [Rust]
let email = "Alice@Example.com";
let rows = client
    .query_raw("SELECT name FROM users WHERE email = ?", vec![email.into()])
    .await?;
let changed = client
    .execute_raw(
        "UPDATE users SET name = ? WHERE email = ?",
        vec!["Alice Rossi".into(), email.into()],
    )
    .await?;
```

```java [Java]
import com.fasterxml.jackson.databind.JsonNode;
import java.util.List;

String email = "Alice@Example.com";
List<JsonNode> rows = client.queryRaw(
    "SELECT name FROM users WHERE email = ?", email
).join();
long changed = client.executeRaw(
    "UPDATE users SET name = ? WHERE email = ?", "Alice Rossi", email
).join();
```

:::

In JavaScript or TypeScript, pass SQL strings to `$queryRawUnsafe` or
`$executeRawUnsafe` with separate values. Compose fragments with `sql` and
`join(values)`. Python provides `Sql` and `join`, including on Python 3.11
through 3.13. In both languages, `raw(text)` inserts SQL text verbatim. Use it
only with trusted SQL fragments.

Typed values such as dates, decimals, bytes and native UUID objects bind as
their database types. UUID-shaped strings bind as text. Use a native UUID
value or an explicit SQL cast when querying a PostgreSQL UUID column. The
engine uses the datasource's `direct_url` for raw SQL outside a transaction
when configured. Rust uses the client's own connection.

## Query Events and Tracing

Register a query listener to see each SQL statement the engine runs for that
client. Events carry SQL with placeholders, bound values, timing, outcome,
and request and transaction IDs when available. They arrive before the query
response. Keep callbacks brief because they run on the client's response
reader. Bound values can contain application data.

Run this with the [SQLite example](#sqlite-example-schema-and-data). The
listener prints the duration and SQL for the lookup it wraps. The SQL text
contains the `?` placeholder for the email.

::: code-group

```javascript [JavaScript]
const unsubscribe = client.$on('query', (event) => {
  console.log(`${event.durationMs.toFixed(2)} ms  ${event.sql}`);
});
try {
  await client.$queryRaw`SELECT name FROM users WHERE email = ${'Alice@Example.com'}`;
} finally {
  unsubscribe();
}
```

```python [Python]
from db import QueryEvent

@client.on_query
def log_query(event: QueryEvent) -> None:
    print(f"{event.duration_ms:.2f} ms  {event.sql}")

try:
    await client.query_raw("SELECT name FROM users WHERE email = ?", "Alice@Example.com")
finally:
    client.off_query(log_query)
```

```java [Java]
import com.example.db.client.QueryEvent;
import java.util.function.Consumer;

Consumer<QueryEvent> log = event ->
    System.out.printf("%.2f ms  %s%n", event.durationMs(), event.sql());
client.onQuery(log);
try {
    client.queryRaw("SELECT name FROM users WHERE email = ?", "Alice@Example.com").join();
} finally {
    client.offQuery(log);
}
```

:::

For process-wide Python listeners, import `on_query` and `off_query` from
the generated package. These listeners receive events from existing and
future clients, identified by `event.client`. In Java, add a method with
one `QueryEvent` parameter and annotate it with `@OnQuery` in a package
listed in `NautilusOptions.eventPackages(...)`.

To export OpenTelemetry spans from the released CLI engine, set
`OTEL_EXPORTER_OTLP_ENDPOINT` or `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`.
The exporter uses OTLP over HTTP with Protobuf and creates one span per
request and a child span per SQL statement. Statement spans include
`db.system.name`, `db.operation.name` and SQL with placeholders in
`db.query.text`. Python, JavaScript and Java propagate the active trace
when their OpenTelemetry API is available. The Rust client emits `tracing`
spans at `info` on the `nautilus::query` target for the application's subscriber.
