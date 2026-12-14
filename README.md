# GuildOps

GuildOps is a small backend for guild-related game data and operations in a
shared fantasy world. Other programs will use its REST API: web requests that
send or receive JSON.

The project is intentionally a **modular monolith**: one application
process, organized into clear feature areas, using one local SQLite database
file. In other words, the service stays as one app but its code is divided by
feature. The JavaFX game client is a separate project and is not part of this
repository.

## Current status

This repository currently contains the Spring Boot application bootstrap
and build configuration. Guild, identity, membership, and other business
functionality are tracked separately in
[`docs/DEVELOPER_TASKS.md`](docs/DEVELOPER_TASKS.md).

## Technology baseline

- Java 25
- Spring Boot 4.2.0
- Maven 3.10.1 (pinned by the Maven Wrapper; wrapper scripts 3.3.4)
- Spring Modulith 2.2.0 (checks that code feature areas stay separate)
- SQLite with Xerial JDBC
- Hibernate ORM (maps Java data to tables) with SQLite support
- Flyway for schema migrations

SQLite stores data in a local file. Flyway applies numbered database changes
so the database can be updated in a known order. Spring Modulith helps check
that feature areas stay separate. Hibernate connects Java data to database
tables and checks that they match.

Use the Maven Wrapper so everyone uses the repository's pinned Maven
version. The checked-in Unix wrapper is invoked through Bash because its
executable bit is not currently set in Git.

## Prerequisites

- Java Development Kit (JDK) 25
- Git
- No separate database server is required

Check your environment:

```bash
java -version
bash ./mvnw -version
```

On Windows, use `mvnw.cmd` instead of `mvnw`.

## Run locally

```bash
bash ./mvnw spring-boot:run
```

By default, SQLite creates/uses `guildops.db` in the repository working
directory. The database file is ignored by Git.

To use a different database path:

Linux/macOS:

```bash
GUILDOPS_DB_PATH=/absolute/path/to/guildops.db bash ./mvnw spring-boot:run
```

PowerShell:

```powershell
$env:GUILDOPS_DB_PATH = "C:\path\to\guildops.db"
.\mvnw.cmd spring-boot:run
```

Keep the database on local persistent storage. Do not share one SQLite
file between multiple GuildOps processes or place it on a network
filesystem.

## Build and test

```bash
bash ./mvnw test
bash ./mvnw verify
```

The GitHub Actions build runs `verify` for pull requests targeting
`develop` and `main`, and for pushes to those branches.

## Database update rules

- Flyway migrations are the source of truth for application schema changes.
- Add new migrations under `src/main/resources/db/migration`.
- Do not use Hibernate's `ddl-auto=update` setting to change database tables.
- Hibernate checks that Java data matches the tables created by migrations.
- Do not commit database files or SQLite WAL/SHM files.

Spring Modulith's core support is enabled. Its optional database-backed event
registry is not. That registry saves event messages with a database change.
Add it only if the app later needs code that reacts to a saved change; review
the SQLite database update and tests first.

There are no feature database updates yet. The first feature that saves data
should add its database update with the code that uses it.

## Branch and commit workflow

- `main` is the protected, release-ready branch.
- `develop` is the primary integration branch.
- Never push feature work directly to `develop` or `main`.
- Create short-lived branches from `develop`, then open pull requests
  targeting `develop`.
- Use Conventional Commit messages (a short label that says what kind of
  change was made), for example
  `feat(guild): add guild creation use case` or
  `build(backend): configure SQLite migrations`.

See the project instructions in
[`docs/GuildOps_Project_Instructions.md`](docs/GuildOps_Project_Instructions.md)
and the implementation backlog in
[`docs/DEVELOPER_TASKS.md`](docs/DEVELOPER_TASKS.md).

## Engineering documentation

- [AI agent rules](AGENTS.md) and [current project state](PROJECT_STATE.md)
- [Requirements](docs/requirements/overview.md)
- [Architecture](docs/architecture/architecture.md) and
  [module index](docs/modules/README.md)
- [Development workflow](docs/development/development-workflow.md),
  [testing strategy](docs/testing/testing-strategy.md), and
  [security guidance](docs/security/security-guidelines.md)
- [ADRs](docs/decisions/README.md) and
  [planning overview](docs/planning/roadmap.md)
