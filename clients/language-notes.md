# Language-Specific Notes

## Engine Lookup and Timeouts

Python, JavaScript and Java clients start `nautilus engine serve`. Install the CLI in the environment where your app runs. Python uses the CLI installed by `pip install nautilus-orm` or another installation on `PATH`.

The clients look for the CLI through `NAUTILUS_ENGINE_PATH`, then `PATH`. Java checks `NautilusOptions.enginePath(...)` first. Point each override at the `nautilus` executable. Set `NAUTILUS_DEV_ENGINE=1` when developing Nautilus itself to enable local `target/debug` and `target/release` lookup as a fallback.

These clients wait up to 30 seconds for each engine response by default and send a cancellation request when the wait expires. Set the timeout through the generated client's options.

| Client | Option | Wait indefinitely |
| --- | --- | --- |
| Python | `Nautilus(rpc_timeout=60)` in seconds | `rpc_timeout=None` |
| JavaScript / TypeScript | `new Nautilus({ rpcTimeoutMs: 60_000 })` in milliseconds | `rpcTimeoutMs: null` |
| Java | `new NautilusOptions().rpcTimeoutMs(60_000L)` in milliseconds | `rpcTimeoutMs(0L)` |

The response timeout covers waiting on the engine, including streaming responses. The engine's statement timeout controls database execution separately.

The startup handshake has its own 30-second timeout. Set `connect_timeout`
in Python (seconds), or `connectTimeoutMs` in JavaScript and Java
(milliseconds). By default, the next operation after a subprocess crash
starts a new engine and restores query listeners. Work interrupted by the
crash returns an error and must be handled by the caller. Set
`auto_restart=False` in Python, `autoRestart: false` in JavaScript, or
`NautilusOptions.autoRestart(false)` in Java to disable the restart.

On disconnect, the client gives the engine up to five seconds to finish
in-flight work and flush telemetry before stopping it.

## Scalar Types in Generated Clients

| Schema | Python | JavaScript / TypeScript | Rust | Java |
| --- | --- | --- | --- | --- |
| `SmallInt` | `int` | `number` | `i16` | `Short` |
| `Float4` | `float` | `number` | `f32` | `Float` |
| `DateTime` | `datetime` | `Date` | `time::PrimitiveDateTime` | `OffsetDateTime` |
| `DateTimeTz` | timezone-aware `datetime` | `Date` | `time::OffsetDateTime` | `OffsetDateTime` |
| `Date` | `datetime.date` | `string` | `time::Date` | `LocalDate` |
| `Time` | `datetime.time` | `string` | `time::Time` | `LocalTime` |
| `Interval` | `Interval` | `Interval` | `nautilus_core::Interval` | `JsonSupport.Interval` |
| `Inet` | `IPv4Interface` or `IPv6Interface` | `string` | `nautilus_core::Inet` | `String` |
| `Cidr` | `IPv4Network` or `IPv6Network` | `string` | `nautilus_core::Cidr` | `String` |

JavaScript preserves `Date` and `Time` as text so the runtime's time zone cannot shift them. Import `Interval` from the generated Python package or JavaScript entry point. Python also accepts `timedelta` for interval input, and `Interval.to_timedelta()` works for an interval with zero months. Java provides `JsonSupport.Interval.of(...)` for `Duration` and `Period`.

## Python

### Manual Connect / Disconnect

```python
import asyncio
from db import Nautilus

async def main():
    client = Nautilus()
    await client.connect()
    try:
        users = await client.user.find_many()
    finally:
        await client.disconnect()

asyncio.run(main())
```

### Auto-Register

If you enable auto-register mode, generated model classes expose a direct Nautilus accessor:

```python
from db import Nautilus
from db.models import User

async with Nautilus(auto_register=True) as client:
    admins = await User.nautilus.find_many(where={"role": "ADMIN"})
```

### `recursive_type_depth`

This setting is currently Python-only. It controls how many levels of recursive include type helpers Nautilus generates.

### Python version baseline

Both the `nautilus-orm` PyPI package and generated Python clients require
Python 3.11 or later. Python 3.14 is required only for t-string raw SQL syntax.

### `chunk_size` on `find_many`

The current generated Python client exposes `chunk_size` on `find_many` and forwards it to the engine as protocol-level `chunkSize`.

### Streaming reads

Async Python clients expose `stream_many(...) -> AsyncIterator[...]` for large forward scans. It accepts the same filter, order, cursor, distinct, and `select` shape as `find_many`, plus `chunk_size`.

### Projections

Passing `select={...}` to `find_many`, `stream_many`, `find_first`, or
`find_unique` returns dictionaries typed as the generated `*Projection`.
Read selected fields with keys such as `user["email"]`. Primary-key fields
are included automatically.

### Model decoding

Generated clients build Pydantic models from typed engine rows. This decoding skips Pydantic validation and still converts values such as dates, decimals, UUIDs and enums to their Python types. `model_fields_set` includes a returned column even when its value is `None`. As a result, `model_dump(exclude_unset=True)` includes those columns.

The client uses `orjson` for parsing engine replies when it is installed. To install the optional dependency with the CLI, run `pip install "nautilus-orm[orjson]"`.

Composite dictionaries use the field names as written in the schema. For
example, a composite field declared `etaMinutes Int?` has the key
`etaMinutes`, and the key can be omitted from an input.

### Sync vs Async

If you use `interface = "sync"`, the client surface becomes synchronous instead of async.

### Local install behavior

With `output` configured, import the client from the generated directory. Passing `--install`, or generating without an output directory, installs the package into `site-packages/nautilus`, where it may shadow the CLI shim from `nautilus python install`. To generate to `output` and skip the install step, pass `--no-install`.

## JavaScript / TypeScript

### TypeScript declarations

Nautilus writes `.d.ts` declarations so the generated package is usable in both plain JS and TS projects.

`BigInt` fields accept `number` or `bigint`. Pass a `bigint` for values
outside JavaScript's safe integer range to preserve every digit. On modeled
reads, values outside that range are returned as `bigint`.

### `chunkSize` on `findMany`

The current generated JS client exposes `chunkSize` on `findMany` and forwards it to the engine at the protocol level.

### `streamMany`

Generated JavaScript / TypeScript clients expose `streamMany(...)` as an async iterable. Use it with `for await ... of` when you want row-by-row processing instead of one final array.

### Select and include

The generated types reflect logical field names from your schema, including mapped fields. That means `select` and `include` shapes are schema-aware rather than raw database-column-driven.

When `select` is present, TypeScript narrows the return type to the selected scalar fields plus the primary key fields.

### Local install behavior

With `output` configured, import from its `index.js`. Passing `--install`, or generating without an output directory, installs the package into the nearest `node_modules/nautilus`. To generate to `output` and skip the install step, pass `--no-install`.

## Rust

- the generated Rust API is schema-aware rather than raw-SQL-first
- Rust generation always writes a [complete Cargo crate](/clients/#rust), using edition 2024 and Rust 1.94 or later
- `--no-install` skips editing the containing workspace manifest
- async Rust clients expose `stream_many` for large forward scans
- scalar projections use `find_many_select`, `find_first_select`, and `find_unique_select` with generated typed column accessors
- use `time::macros::datetime!` or `nautilus_core::parse_datetime` to construct a `DateTime` value, and `nautilus_core::IsoDateTime` to format it

Nautilus 2.1 adds `source` to `FindManyArgs`. Use `source: None` in full
struct literals for ordinary table reads, or use `..Default::default()` to
set the default for omitted fields. See
[function sources](/clients/postgresql-routines#use-a-function-as-a-query-source).

If you want the low-level runtime building blocks instead of generated sources, the upstream workspace also exposes dedicated crates, but that is outside the main end-user scope of this site.

## Java

### Plain Java Compile / Run

::: code-group

```powershell [Windows]
javac --release 21 -cp "db\dist\nautilus-client.jar;db\dist\lib\*" Main.java
java -cp ".;db\dist\nautilus-client.jar;db\dist\lib\*" Main
```

```bash [POSIX]
javac --release 21 -cp "db/dist/nautilus-client.jar:db/dist/lib/*" Main.java
java -cp ".:db/dist/nautilus-client.jar:db/dist/lib/*" Main
```

:::

- the generated Java runtime loads dotenv data before spawning the engine
- `NautilusOptions` exposes `statementTimeoutMs`, `statementCacheCapacity` and `maxConcurrentRequests` for engine-side tuning
- `install = true` is currently ignored for Java in the upstream runtime notes
- `mode = "jar"` is the best fit when you want the most explicit local output story
- `streamMany` returns a `Stream<Model>`; close it with try-with-resources when you may stop early
- scalar projections use `findManySelect`, `findFirstSelect`, `findUniqueSelect`, and `streamManySelect`, returning generated `*Projection` classes with `hasField()` helpers
