# PostgreSQL Routines and Triggers

Declare PostgreSQL functions and procedures as top-level schema blocks. A
model's `@@trigger` can reference one of those functions.

## Functions and Procedures

The example assumes a managed `Post` model mapped to `posts`, with `id`,
`published` and `created_at` columns. Functions can return a value or rows.
Procedures are invoked with `CALL`.

```prisma
#[language(sql)]
#[volatility(Stable)]
function recent_posts(max_rows Int = 20) Post[] {
  """
  SELECT * FROM posts
  WHERE published
  ORDER BY created_at DESC
  LIMIT max_rows
  """
}

#[language(sql)]
procedure publish_post(post_id Int) {
  "UPDATE posts SET published = true WHERE id = post_id"
}
```

A body is a quoted string containing SQL or code in the declared procedural
language. Use [triple-quoted strings](/schema/language#expressions) for
multiline bodies. Arguments are named and typed. A default is a literal or
`dbgenerated("...")`. Every argument after the first default requires its
own default.

Signatures accept schema scalars, enums, composite types, model or view row
types, and arrays. `Post[]` as a return type means `SETOF` the `Post` row
type. Use a quoted SQL type for a type such as `"tsvector"`. PostgreSQL
ignores scalar length and precision in signatures. A function without a
return type returns `Void`. A trigger function takes zero arguments, uses a
procedural language such as `plpgsql` and returns `Trigger`.

| Attribute | Meaning |
| --- | --- |
| `#[language(sql)]` | Required on functions and procedures. Use `sql`, `plpgsql` or another installed language. |
| `#[volatility(Stable)]` | Functions only. Accepts `Volatile` (default), `Stable` or `Immutable`. |
| `#[security(Definer)]` | Run with the routine owner's privileges. The default is `Invoker`. |
| `#[strict]` | Functions only. Return `NULL` if any argument is `NULL`. |
| `#[search_path(app, public)]` | Set the routine's search path. Use `#[search_path("")]` for an empty path and schema-qualify names in the body. |
| `#[schema("app")]` | Place the routine in a schema listed by the datasource. Required for routines in a multi-schema datasource. |
| `#[execute(to: [app_reader])]` | Give `EXECUTE` to roles in the datasource's [`roles` list](/schema/postgresql-security#table-and-column-privileges). |
| `#[client_name(recent_public_posts)]` | Set a snake_case name for the [generated client method](/clients/postgresql-routines#overloads-and-client-names). |

### Routine Management

A declared routine name owns every overload with that name in its database
schema. Include each overload you want to keep. With
`manage_functions = true`, Nautilus also drops other undeclared routines in
the managed schemas. Extension-owned routines are excluded from inspection.

Changes to a body, a default or an attribute usually use `CREATE OR REPLACE`.
Changing kind, return type or argument names, or removing a default, requires
dropping and recreating the routine. When Nautilus recreates a function,
the plan removes dependent defaults on retained columns before the drop and
applies the target defaults after recreation in the same transaction. The
down migration restores the original default expressions. Other dependencies,
such as policies, triggers or views, can still cause PostgreSQL to reject
the drop.

Nautilus revokes PostgreSQL's default `PUBLIC` execute grant on new routines.
For existing routines, datasource `roles` and `#[execute]` declare the
execute grants Nautilus reconciles. Grants to other roles are restored if a
routine has to be recreated. Dropping routines outside a declared overload
set via `manage_functions` or revoking a managed execute grant requires
confirmation in `db push`, or `--accept-data-loss` in automation.

## Triggers

`@@trigger` declares a trigger on a managed PostgreSQL table. This trigger
sets a timestamp before each inserted or updated row is stored.

```prisma
model Post {
  id        Int      @id @default(autoincrement())
  title     String
  updatedAt DateTime @map("updated_at")

  @@trigger("touch_post", before: [Insert, Update], execute: touch_post)
  @@map("posts")
}

#[language(plpgsql)]
function touch_post() Trigger {
  """
  BEGIN
    NEW.updated_at := now();
    RETURN NEW;
  END;
  """
}
```

| Argument | Meaning |
| --- | --- |
| First argument | Trigger name, unique within the model. |
| `before:` or `after:` | Required timing and a list of events from `Insert`, `Update`, `Delete` and `Truncate`. |
| `of:` | Schema fields to watch when `Update` is among the events. |
| `each:` | `Row` (default) or `Statement`. `Truncate` requires `Statement`. |
| `when:` | SQL condition. Use physical column names and PostgreSQL's `OLD` and `NEW` where the event supports them. |
| `execute:` | Required trigger function. Use a schema function identifier or a string such as `"extensions.moddatetime"` for a function managed elsewhere. An unqualified string uses PostgreSQL's `search_path`. |
| `args:` | String arguments available to the trigger function as `TG_ARGV`. |
| `enabled:` | Set `false` to disable the trigger. Defaults to `true`. |

Each declaration manages the trigger with that name on its table. The
default leaves other triggers in place, including the trigger for a removed
declaration. With `manage_triggers = true`, Nautilus drops undeclared
triggers on managed model tables. Internal foreign-key triggers and implicit
many-to-many join-table triggers are outside that scope. Disabling an
existing trigger or dropping an undeclared one requires confirmation in
`db push` or `--accept-data-loss`.

When a column changes type, Nautilus temporarily suspends unchanged ordinary
`UPDATE OF` triggers that watch that column. The migration and its automatic
rollback preserve the trigger's identity, comment and firing mode.

## Migration Order and Introspection

Nautilus creates routines needed by defaults, checks, index predicates or
policies before the tables, and routines that depend on table row types
after the tables. Nautilus creates triggers once the necessary tables,
columns and functions exist. Down migrations restore previous definitions and
trigger states.

`db pull` writes routines and triggers it can represent and carries over
`manage_functions` and `manage_triggers` from the supplied schema. It adds
comments for unsupported definitions such as routines with `OUT` or
`VARIADIC` arguments, SQL-standard routine bodies, constraint triggers,
triggers with transition tables or triggers enabled for replica sessions.
Full `db drop` and `db reset` include inspected PostgreSQL routines.
