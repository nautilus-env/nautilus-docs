# CRUD Events

Nautilus generates CRUD event hooks for Python, JavaScript / TypeScript, Rust,
and Java clients. Events run inside the generated client
around write operations, so application code can add auditing, validation,
metrics, policy gates, and failure reporting without wrapping every delegate
call by hand.

Events are emitted for `create`, `createMany`, `update`, `updateMany`, `delete`,
and `deleteMany`. Reads, raw SQL calls, `count`, `aggregate`, `groupBy`, and
`explain` do not emit CRUD events. `upsert` has no dedicated event name and its
native engine path does not emit a CRUD event; call `create` or `update`
explicitly when that distinction must be observable to handlers.

## Event Lifecycle

Each supported mutation can run handlers in three phases:

| Phase | When it runs | Typical use |
| --- | --- | --- |
| `before` | Before the generated client sends the mutation to the engine | validation, policy checks, metrics start markers |
| `after` | After the mutation succeeds and the result has been decoded | audit logs, cache invalidation, domain notifications |
| `error` | After the mutation fails or a handler raises | telemetry, alerting, cleanup |

Handlers are registered per model, operation, and phase. Priorities are integers
from `0` to `255`; higher priority handlers run first. `before` and `after`
handlers can stop the remaining handler chain and replace the operation result
with `StopPropagation` / `EventControl::StopPropagation`.

Use an explicit stop result whenever callers depend on the returned value. The
default stopped result is `null` / `None` for single-row `create` and `delete`,
an empty list for row-returning bulk operations, and `0` for count-returning
bulk operations in clients that expose count-returning writes.

## Generated Context

The `createMany` event arguments include `skipDuplicates` in JavaScript and `skip_duplicates` in Python, reflecting the duplicate policy for the batch.

Every handler receives a generated `CrudEventContext` with the same conceptual
fields in each language:

| Field | Meaning |
| --- | --- |
| `db` | Current generated client or transaction client |
| `model` | Generated model token/class |
| `modelName` / `model_name` | Schema model name, for example `User` |
| `operation` | One of `create`, `createMany`, `update`, `updateMany`, `delete`, `deleteMany` |
| `phase` | `before`, `after`, or `error` |
| `args` | Language-native arguments passed to the generated delegate |
| `payload` | Normalized protocol payload that will be sent to the engine |
| `result` | Decoded result on `after`; absent on `before` and usually absent on `error` |
| `error` | Failure value on `error` |
| `transactionId` / `transaction_id` | Transaction identifier when the mutation runs inside a transaction |
| `state` | Mutable per-operation map shared by `before`, `after`, and `error` handlers |

`args` is the best place to inspect what application code requested. `payload`
is useful when you need the normalized engine shape, such as mapped field names
or the final delete filter. `state` is intentionally mutable and is the normal
way to carry values from `before` to `after`.

## Registration Surface

| Operation | Python | JavaScript / TypeScript | Rust macro | Java annotation |
| --- | --- | --- | --- | --- |
| `create` | `User.onCreate` | `User.onCreate` | `#[on_create(User)]` | `@OnCreate(User.class)` |
| `createMany` | `User.onCreateMany` | `User.onCreateMany` | `#[on_create_many(User)]` | `@OnCreateMany(User.class)` |
| `update` | `User.onUpdate` | `User.onUpdate` | `#[on_update(User)]` | `@OnUpdate(User.class)` |
| `updateMany` | `User.onUpdateMany` | `User.onUpdateMany` | `#[on_update_many(User)]` | `@OnUpdateMany(User.class)` |
| `delete` | `User.onDelete` | `User.onDelete` | `#[on_delete(User)]` | `@OnDelete(User.class)` |
| `deleteMany` | `User.onDeleteMany` | `User.onDeleteMany` | `#[on_delete_many(User)]` | `@OnDeleteMany(User.class)` |

Python and JavaScript / TypeScript register handlers from generated model
tokens. Java scans packages passed through `NautilusOptions.eventPackages(...)`.
Rust can register directly through `client.events()` or use the
`nautilus-events-macros` attribute helpers shown below.

## Real Examples

The examples below assume a `User` model with `id`, `email`, `name`, and `role`
fields. They cover common production use cases: carrying audit metadata from
`before` to `after`, limiting bulk imports, blocking risky updates, protecting
broad deletes, and reporting failed deletes.

::: code-group

```python [Python]
import asyncio

from db import EventPhase, Nautilus, StopPropagation
from db.models import (
    User,
    UserCreateEventContext,
    UserCreateManyEventContext,
    UserDeleteEventContext,
    UserDeleteManyEventContext,
    UserUpdateEventContext,
)

audit_log: list[dict[str, object]] = []


@User.onCreate
async def remember_create_request(ctx: UserCreateEventContext) -> None:
    ctx.state["requested_email"] = ctx.args["data"].get("email")


@User.onCreate(EventPhase.AFTER)
async def audit_user_created(ctx: UserCreateEventContext) -> None:
    if ctx.result is not None:
        audit_log.append({
            "type": "user.created",
            "id": ctx.result.id,
            "email": ctx.state.get("requested_email"),
            "tx": ctx.transaction_id,
        })


@User.onCreateMany(priority=20)
async def limit_bulk_import(ctx: UserCreateManyEventContext) -> None:
    if len(ctx.args["data"]) > 1000:
        raise StopPropagation(result=[])


@User.onUpdate(priority=20)
async def block_email_rewrite(ctx: UserUpdateEventContext) -> None:
    if "email" in ctx.args["data"]:
        result = [] if ctx.payload["returnData"] else 0
        raise StopPropagation(result=result)


@User.onDeleteMany(priority=50)
def protect_broad_user_delete(ctx: UserDeleteManyEventContext) -> None:
    if not (ctx.args.get("where") or {}):
        result = [] if ctx.payload["returnData"] else 0
        raise StopPropagation(result=result)


@User.onDelete(EventPhase.ERROR)
def report_delete_failure(ctx: UserDeleteEventContext) -> None:
    audit_log.append({
        "type": "user.delete_failed",
        "where": ctx.args["where"],
        "error": repr(ctx.error),
    })


async def main() -> None:
    async with Nautilus() as db:
        user = await db.user.create({
            "email": "alice@example.com",
            "name": "Alice",
        })

        blocked = await db.user.update(
            where={"id": user.id},
            data={"email": "new@example.com"},
            return_data=False,
        )
        assert blocked == 0


asyncio.run(main())
```

```typescript [JavaScript / TypeScript]
import { EventPhase, Nautilus, StopPropagation, User } from './db/index.js';

const auditLog = [];

User.onCreate((ctx) => {
  ctx.state.requestedEmail = ctx.args.data.email;
});

User.onCreate(EventPhase.After)((ctx) => {
  if (ctx.result) {
    auditLog.push({
      type: 'user.created',
      id: ctx.result.id,
      email: ctx.state.requestedEmail,
      tx: ctx.transactionId,
    });
  }
});

User.onCreateMany({ priority: 20 })((ctx) => {
  if (ctx.args.data.length > 1000) {
    throw new StopPropagation({ result: [] });
  }
});

User.onUpdate({ priority: 20 })((ctx) => {
  if ('email' in ctx.args.data) {
    throw new StopPropagation({
      result: ctx.payload.returnData ? [] : 0,
    });
  }
});

User.onDeleteMany({ priority: 50 })((ctx) => {
  if (!ctx.args.where || Object.keys(ctx.args.where).length === 0) {
    throw new StopPropagation({
      result: ctx.payload.returnData ? [] : 0,
    });
  }
});

User.onDelete(EventPhase.Error)((ctx) => {
  auditLog.push({
    type: 'user.delete_failed',
    where: ctx.args.where,
    error: String(ctx.error),
  });
});

const db = new Nautilus();
await db.connect();
try {
  const user = await db.user.create({
    data: {
      email: 'alice@example.com',
      name: 'Alice',
    },
  });

  const blocked = await db.user.update({
    where: { id: user.id },
    data: { email: 'new@example.com' },
    returnData: false,
  });
  console.assert(blocked === 0);
} finally {
  await db.disconnect();
}
```

```rust [Rust]
use db::{
    Client, EventControl, EventPhase, User, UserCreateEventContext,
    UserCreateManyEventContext, UserDeleteEventContext, UserDeleteManyEventContext,
    UserUpdateEventContext,
};
use nautilus_events_macros::events;
use serde_json::json;

#[events(client_crate = db)]
mod user_events {
    use super::*;

    #[nautilus_events_macros::on_create(User)]
    async fn remember_create_request(ctx: &mut UserCreateEventContext) {
        if let Some(email) = ctx.args.email.as_ref() {
            ctx.state.insert("requested_email".into(), json!(email));
        }
    }

    #[nautilus_events_macros::on_create(User, phase = EventPhase::After)]
    async fn audit_user_created(ctx: &mut UserCreateEventContext) {
        if let Some(user) = ctx.result.as_ref() {
            println!(
                "user.created id={} email={:?} tx={:?}",
                user.id,
                ctx.state.get("requested_email"),
                ctx.transaction_id,
            );
        }
    }

    #[nautilus_events_macros::on_create_many(User, priority = 20)]
    async fn limit_bulk_import(
        ctx: &mut UserCreateManyEventContext,
    ) -> EventControl<Vec<User>> {
        if ctx.args.len() > 1000 {
            return EventControl::StopPropagation(vec![]);
        }
        EventControl::Continue
    }

    #[nautilus_events_macros::on_update(User, priority = 20)]
    async fn block_email_rewrite(
        ctx: &mut UserUpdateEventContext,
    ) -> EventControl<Vec<User>> {
        if ctx.args.data.email.is_some() {
            return EventControl::StopPropagation(vec![]);
        }
        EventControl::Continue
    }

    #[nautilus_events_macros::on_delete_many(User, priority = 50)]
    async fn protect_broad_user_delete(
        ctx: &mut UserDeleteManyEventContext,
    ) -> EventControl<Vec<User>> {
        let empty_filter = ctx
            .payload
            .get("filter")
            .and_then(|filter| filter.as_object())
            .map_or(false, |filter| filter.is_empty());

        if empty_filter {
            return EventControl::StopPropagation(vec![]);
        }
        EventControl::Continue
    }

    #[nautilus_events_macros::on_delete(User, phase = EventPhase::Error)]
    async fn report_delete_failure(ctx: &mut UserDeleteEventContext) {
        eprintln!("delete failed for {}: {:?}", ctx.model_name, ctx.error);
    }
}

pub fn install_events<E>(client: &Client<E>)
where
    E: db::Executor + 'static,
{
    user_events::register(client);
}

async fn run() -> anyhow::Result<()> {
    let client = Client::postgres(&std::env::var("DATABASE_URL")?).await?;
    install_events(&client);
    Ok(())
}
```

```java [Java]
// com/example/events/UserEvents.java
package com.example.events;

import com.example.db.events.CrudEventContext;
import com.example.db.events.EventPhase;
import com.example.db.events.OnCreate;
import com.example.db.events.OnCreateMany;
import com.example.db.events.OnDelete;
import com.example.db.events.OnDeleteMany;
import com.example.db.events.OnUpdate;
import com.example.db.events.StopPropagation;
import com.example.db.model.User;
import java.util.ArrayList;
import java.util.List;

public final class UserEvents {
    private static final List<String> AUDIT = new ArrayList<>();

    public UserEvents() {
    }

    @OnCreate(User.class)
    public static void rememberCreateRequest(CrudEventContext ctx) {
        String email = ctx.payload().path("data").path("email").asText(null);
        ctx.state().put("requestedEmail", email);
    }

    @OnCreate(value = User.class, phase = EventPhase.AFTER)
    public static void auditUserCreated(CrudEventContext ctx) {
        User user = (User) ctx.result();
        AUDIT.add(
            "user.created id=" + user.id()
                + " email=" + ctx.state().get("requestedEmail")
                + " tx=" + ctx.transactionId()
        );
    }

    @OnCreateMany(value = User.class, priority = 20)
    public static void limitBulkImport(CrudEventContext ctx) {
        List<?> rows = (List<?>) ctx.args().get("data");
        if (rows != null && rows.size() > 1000) {
            throw new StopPropagation(List.of());
        }
    }

    @OnUpdate(value = User.class, priority = 20)
    public static void blockEmailRewrite(CrudEventContext ctx) {
        if (ctx.payload().path("data").has("email")) {
            throw new StopPropagation(List.of());
        }
    }

    @OnDeleteMany(value = User.class, priority = 50)
    public static void protectBroadUserDelete(CrudEventContext ctx) {
        if (ctx.payload().path("filter").size() == 0) {
            throw new StopPropagation(0L);
        }
    }

    @OnDelete(value = User.class, phase = EventPhase.ERROR)
    public static void reportDeleteFailure(CrudEventContext ctx) {
        Throwable error = ctx.error();
        AUDIT.add("user.delete_failed error=" + (error == null ? "unknown" : error.getMessage()));
    }
}

// com/example/App.java
package com.example;

import com.example.db.client.Nautilus;
import com.example.db.client.NautilusOptions;

public final class App {
    public static void main(String[] args) {
        var options = new NautilusOptions()
            .eventPackages("com.example.events");

        try (var db = new Nautilus(options)) {
            var user = db.user().create(u -> u
                .email("alice@example.com")
                .name("Alice")
            ).join();

            long blocked = db.user().deleteMany(q -> {}).join();
            System.out.println(user.email() + " blocked deleteMany=" + blocked);
        }
    }
}
```

:::

For synchronous Java generation, drop the `.join()` calls from the usage
example. The event annotations and context API stay the same.

## Auditing Count-Only Bulk Updates

The `updateMany` after hook receives the affected-row count as its result. This
makes bulk-change auditing possible without loading every changed record:

::: code-group

```python [Python]
from db import EventPhase
from db.models import User, UserUpdateManyEventContext

@User.onUpdateMany(EventPhase.AFTER)
async def audit_bulk_update(ctx: UserUpdateManyEventContext) -> None:
    audit_log.append({
        "type": "user.bulk_updated",
        "count": ctx.result,
        "where": ctx.args.get("where"),
    })
```

```typescript [JavaScript / TypeScript]
User.onUpdateMany(EventPhase.After)((ctx) => {
  auditLog.push({
    type: 'user.bulk_updated',
    count: ctx.result,
    where: ctx.args.where,
  });
});
```

```rust [Rust]
use db::{EventPhase, User, UserUpdateManyEventContext};

#[nautilus_events_macros::on_update_many(User, phase = EventPhase::After)]
async fn audit_bulk_update(ctx: &mut UserUpdateManyEventContext) {
    println!(
        "user.bulk_updated count={} filter={:?}",
        ctx.result.unwrap_or(0),
        ctx.args.where_,
    );
}
```

```java [Java]
import com.example.db.events.CrudEventContext;
import com.example.db.events.EventPhase;
import com.example.db.events.OnUpdateMany;
import com.example.db.model.User;

@OnUpdateMany(value = User.class, phase = EventPhase.AFTER)
public static void auditBulkUpdate(CrudEventContext ctx) {
    long count = ctx.result() instanceof Number value ? value.longValue() : 0L;
    AUDIT.add("user.bulk_updated count=" + count);
}
```

:::

A `StopPropagation` without an explicit replacement result defaults to `0` for
`updateMany`. Nested relation writes emit the outer `create` or `update` event;
they do not fire separate hooks for each child record written by the engine.

## Transactions

When a mutation runs inside a generated transaction helper, the event context
includes the transaction id in `transactionId` / `transaction_id`. Use this when
you need to correlate audit records produced by several handlers:

::: code-group

```python [Python]
@User.onUpdate(EventPhase.AFTER)
async def audit_transactional_update(ctx: UserUpdateEventContext) -> None:
    audit_log.append({
        "type": "user.updated",
        "tx": ctx.transaction_id or "outside-transaction",
        "count": len(ctx.result or []),
    })
```

```typescript [JavaScript / TypeScript]
User.onUpdate(EventPhase.After)((ctx) => {
  auditLog.push({
    type: 'user.updated',
    tx: ctx.transactionId ?? 'outside-transaction',
    count: Array.isArray(ctx.result) ? ctx.result.length : ctx.result,
  });
});
```

```rust [Rust]
#[nautilus_events_macros::on_update(User, phase = EventPhase::After)]
async fn audit_transactional_update(ctx: &mut UserUpdateEventContext) {
    println!(
        "user.updated tx={} count={}",
        ctx.transaction_id.as_deref().unwrap_or("outside-transaction"),
        ctx.result.as_ref().map_or(0, Vec::len),
    );
}
```

```java [Java]
@OnUpdate(value = User.class, phase = EventPhase.AFTER)
public static void auditTransactionalUpdate(CrudEventContext ctx) {
    Object result = ctx.result();
    int count = result instanceof List<?> rows ? rows.size() : 0;
    AUDIT.add(
        "user.updated tx="
            + (ctx.transactionId() == null ? "outside-transaction" : ctx.transactionId())
            + " count=" + count
    );
}
```

:::

## Notes

- Event handlers run in process, inside the generated client call.
- Long-running handlers add latency to the mutation that triggered them.
- Error handlers are best used for side effects such as logging or telemetry.
- Stop propagation is intended for explicit policy decisions; for data changes,
  issue a normal generated mutation before or after the original operation.
- Register handlers once during application startup. Re-registering the same
  handler adds another handler entry.
