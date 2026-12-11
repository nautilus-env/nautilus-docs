# Scheduled PostgreSQL Jobs

A top-level `job` block schedules a SQL command in PostgreSQL through
`pg_cron`. Declare the extension in the datasource and use a server where
`pg_cron` is available and configured.

```prisma
datasource db {
  provider   = "postgresql"
  url        = env("DATABASE_URL")
  extensions = [pg_cron]
}

#[schedule("0 3 * * *")]
job nightly_cleanup {
  """
  DELETE FROM sessions
  WHERE expires_at < now()
  """
}

#[schedule("*/5 * * * *")]
#[active(false)]
job "refresh-stats" {
  "CALL refresh_stats()"
}
```

Use an identifier for the job name or a quoted name such as `"refresh-stats"`.
Names must be nonempty and at most 63 bytes. The body is a nonempty string
containing the command pg_cron will run. `#[schedule]` is required.
`#[active(false)]` keeps a job scheduled in a paused state. The default is
`#[active(true)]`.

## Schedule Syntax

| Format | Examples |
| --- | --- |
| Five cron fields | `0 3 * * *` for 03:00 daily, `*/5 * * * *` for every five minutes. |
| Macro | `@daily`, `@hourly`, `@weekly`, `@monthly`, `@yearly`, `@annually`, `@midnight`, `@reboot`, `@restart`. |
| Interval | `1 second` through `59 seconds`. |

The fields are minute, hour, day of month, month and day of week. Use
wildcards, ranges, steps and comma-separated lists. Use three-letter names
for months and weekdays, `0` or `7` for Sunday, and `$` in the day-of-month
field for the last day of the month. Nautilus validates the schedule with
pg_cron syntax, including valid ranges and steps. Cron times use GMT by
default and follow the server's `cron.timezone` setting when configured.

## Job Management

Nautilus uses the PostgreSQL role and database from the migration connection.
It schedules new jobs after the other changes in a plan and updates a named
job's command, schedule or active state when it differs. A declared job with
the same name as one that role uses in another database blocks `db push`
and `migrate generate`.

By default, removing a `job` block leaves the job scheduled. Set
`manage_jobs = true` to unschedule undeclared named jobs owned by the
migration role in the current database. `db push` requests confirmation
for unscheduling, or accepts `--accept-data-loss` in automation. Unnamed
jobs, jobs of other roles and jobs in other databases stay outside this scope.
Generated down migrations restore the prior jobs and their state.

`db pull` writes representable jobs for the connection role and preserves
`manage_jobs` from the supplied schema. It adds comments for unsupported
jobs it can see. Job introspection requires read access to `cron.job`.
`db drop` leaves scheduled jobs in place. The drop phase of `db reset` does
the same, then the schema-apply phase reconciles jobs using the datasource
settings.
