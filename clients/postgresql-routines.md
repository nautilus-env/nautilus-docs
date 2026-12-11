# Calling PostgreSQL Routines

Generated clients expose call methods for declared PostgreSQL functions and
procedures, including on transaction clients. Use Nautilus 2.1 or later for
client generation and for the engine used by Python, JavaScript and Java.
The Rust client runs calls in process.

## Declare and Call a Routine

This example shows a row-returning function and a procedure. Run a
[database workflow](/workflows/database-workflows) to create the table and
routines. Add a [generator block](/schema/datasource-and-generator#generator-examples)
for your language and generate the client.

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model Post {
  id        Int     @id @default(autoincrement())
  title     String
  published Boolean @default(false)

  @@map("posts")
}

#[language(sql)]
#[volatility(Stable)]
function published_posts(max_rows Int = 20) Post[] {
  "SELECT * FROM posts WHERE published ORDER BY id LIMIT max_rows"
}

#[language(sql)]
procedure publish_post(post_id Int) {
  "UPDATE posts SET published = true WHERE id = post_id"
}
```

Use the PostgreSQL routine owner to run this example, or use
[`#[execute]`](/schema/postgresql-routines#functions-and-procedures) to grant
the application role permission to call the routines. The default invoker
mode applies that role's database privileges when the routine runs.

::: code-group

```python [Python (async)]
await client.procedures.publish_post(post_id=42)
posts = await client.functions.published_posts(max_rows=5)
```

```typescript [JavaScript / TypeScript]
await client.$procedures.publishPost({ post_id: 42 });
const posts = await client.$functions.publishedPosts({ max_rows: 5 });
```

```java [Java (sync)]
client.procedures().publishPost(42);
var posts = client.functions().publishedPosts(options -> options.maxRows(5));
```

```rust [Rust (async)]
client.procedures().publish_post(42).await?;
let posts = client.functions().published_posts().max_rows(5).await?;
```

:::

## Argument Defaults and Nullability

Python uses keyword arguments, and JavaScript/TypeScript takes an object
with the declared SQL argument names. In Java and Rust, arguments without
defaults are positional. Java takes a `Consumer` to set optional arguments,
and Rust sets them on the returned call before awaiting it. In sync Rust,
finish the call with `.exec()`. In sync Python, call the same methods
without `await`.

Omit an argument with a default, or pass `undefined` in JavaScript, to use
its PostgreSQL default. Pass `None` in Python or Rust, or `null` in
JavaScript or Java, to send SQL `NULL` explicitly. Rust accepts `IntoArg<T>`
inputs, including plain values, `Option<T>` and `&str` for strings. An
argument without a default needs a value or an explicit null.

## Return Values

| Schema return type | Client result |
| --- | --- |
| `Post[]` | A collection of generated `Post` rows, empty when the query returns no rows. |
| `Post` | One generated `Post` row or the client's null value. |
| Scalar, enum or composite type | A nullable value using the client's field type. |
| Scalar, enum or composite array | A nullable collection whose elements can be null. |
| Quoted SQL type such as `"tsvector"` | Nullable text. |
| `Void` or a procedure | Completion without a return value. |

Trigger functions run through PostgreSQL triggers. Generation also skips
routines that take a table row as an argument and emits a warning for them.

## Overloads and Client Names

When multiple SQL signatures share a name, Python and JavaScript/TypeScript
select the overload by argument names. Java uses the types of its
positional arguments. Rust needs a distinct method name per signature.
Give an overload a different method name by putting
`#[client_name(published_posts_page)]` above its declaration. The schema
uses snake_case here, and JavaScript/TypeScript and Java generate
`publishedPostsPage`. Nautilus validates that the selected generator can
distinguish the generated methods.

## Use a Function as a Query Source

Pass `source` to read rows from a declared function that returns the queried
model, such as `published_posts` above. The source holds the arguments and
the function runs as part of the read. Filters, ordering, pagination,
projections, relation includes and counts apply to the returned rows. A
function that returns a single model row contributes zero rows when it
returns SQL `NULL`.

::: code-group

```python [Python (async)]
source = client.functions.published_posts.args(max_rows=50)
posts = await client.post.find_many(source=source, order_by={"id": "asc"}, take=10)
total = await client.post.count(source=source)
```

```typescript [JavaScript / TypeScript]
const source = client.$functions.publishedPosts.args({ max_rows: 50 });
const posts = await client.post.findMany({ source, orderBy: [{ id: 'asc' }], take: 10 });
const total = await client.post.count({ source });
```

```java [Java (sync)]
import com.example.db.dsl.SortOrder;

var source = client.functions().publishedPosts.args(options -> options.maxRows(50));
var posts = client.post().findMany(query -> query
    .source(source)
    .orderBy(order -> order.id(SortOrder.ASC))
    .take(10));
```

```rust [Rust (async)]
use nautilus_core::FindManyArgs;

let source = client.functions().published_posts().max_rows(50).source();
let posts = Post::nautilus(&client)
    .find_many(FindManyArgs {
        source: Some(source),
        order_by: vec![Post::id().asc()],
        take: Some(10),
        ..Default::default()
    })
    .await?;
```

:::

`.args(...)` follows the same argument and overload rules as a direct call.
Python, TypeScript and Java type the source by its model, and the engine
validates that the source returns rows of the queried model.

Use `source` with `find_many` / `findMany`, `find_first` / `findFirst`,
`find_first_or_throw` / `findFirstOrThrow`, `count`, `aggregate`,
`group_by` / `groupBy`, and `explain`. Function sources also work with
`stream_many` / `streamMany` in async Python, JavaScript and Java. Rust runs
queries with a source through its embedded engine and supports them on
buffered reads.

## Transactions

Call a routine through the [transaction client](/clients/transactions) to
run it on the active transaction. For example, in JavaScript/TypeScript:

```typescript
const posts = await client.$transaction(async (tx) => {
  await tx.$procedures.publishPost({ post_id: 42 });
  return tx.$functions.publishedPosts({ max_rows: 5 });
});
```

PostgreSQL requires a top-level `CALL` for a procedure that issues `COMMIT`
or `ROLLBACK`. Call such a procedure outside a client-managed transaction.
