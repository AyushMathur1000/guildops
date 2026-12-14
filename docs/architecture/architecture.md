# Architecture

## The chosen shape

GuildOps is planned as one backend application that runs as one process and
uses one local SQLite database file. Its code will be grouped into clear
feature areas, such as guilds and memberships. This is called a **modular
monolith**: one application, organized into separate parts.

The project owner chose this shape to keep the service small and practical.
Running several separate services would add setup and maintenance work that
the current project does not need. Keeping all code in one unstructured area
would make it harder to see which feature owns each rule. The chosen approach
keeps one application while giving its feature areas clear responsibilities.

The trade-off is that this setup is meant for one running GuildOps instance.
SQLite allows many reads but only one write at a time. If future needs require
multiple instances or much higher write volume, the owner should review the
design before changing it.

This direction comes from the
[project guide](../GuildOps_Project_Instructions.md). It is the intended
design, not proof that all parts are already built.

## How a request is meant to work

The planned flow is:

```text
Game integration (the exact caller is not decided)
        |
        v
REST API (planned; receives HTTP requests)
        |
        v
Application logic (runs a requested task)
        |
        v
Guild and membership rules (planned)
        |
        v
SQLite database (stores the data)
```

The API is the front door. Application logic carries out a task. Guild and
membership rules decide whether the requested change is valid. The database
stores the result. These are planned responsibilities; the request path is not
implemented yet.

On startup, the planned database setup uses Flyway to apply numbered schema
changes called **migrations**. Hibernate then checks that the code's database
maps match the current tables and rules. No migration files or app data models exist
yet.

If the request has invalid information, the API should reject it. If the
caller is not allowed to act, GuildOps should deny the request. If saving
fails, it should return an error instead of pretending the change worked. The
exact error messages and recovery steps will be decided with each feature.

If a future request has invalid input, the API should reject it. If the caller
is not allowed to act, the request should be denied. If saving fails, the app
must report a failure rather than pretend the change succeeded. The exact
error format and recovery steps will be set with the feature that introduces
each behavior.

## What exists today

The only application class is
[GuildopsNewApplication](../../src/main/java/com/d20/guildops/GuildopsNewApplication.java).
It starts Spring Boot. The project has libraries for web requests, input
checks, database access, Flyway, and organizing feature areas, but no guild
features, API routes, data models, or business services yet.

The current settings are in
[application.properties](../../src/main/resources/application.properties).
They select SQLite, allow the database path to be set with `GUILDOPS_DB_PATH`,
turn on Flyway, make Hibernate check rather than change the schema, enable
SQLite foreign-key checks for connections, use UTC, and allow a graceful
shutdown. See [component design](component-design.md),
[data flow](data-flow.md), and [technical stack](technical-stack.md).

## Still to decide or verify

- Whether the caller is a trusted game server or a game client, and how it
  proves its identity.
- The final feature boundaries and API contracts.
- Whether the current Flyway setup includes the SQLite support needed at
  runtime.
- The operating and backup procedures for the target environment.

Use the [ADR process](../decisions/README.md) to record important future
decisions. An **ADR** (Architecture Decision Record) is a short note explaining
why an important design choice was made. Do not invent past reasons that were
never recorded.
