# Data Flow

## What the settings do today

When the app starts, Spring Boot reads its settings. The database path comes
from `GUILDOPS_DB_PATH`, or defaults to `./guildops.db`. SQLite foreign-key
checks are enabled for each connection.

Flyway is switched on to apply numbered database changes called migrations.
Hibernate checks that the database tables match the code. No migration files
or application data models exist yet, so the intended database startup has not
been proven with a real feature.

## Planned request flow

```text
Caller (not decided)
  -> API request (not implemented)
  -> application task (not implemented)
  -> guild or membership rule (not implemented)
  -> SQLite database (configured, no feature data yet)
```

For example, a future request to create a guild would be checked, passed to
the guild rules, then saved. The exact request and checks are still to be
defined.

The local database file and its contents were not inspected. See
[database notes](../database/README.md).
