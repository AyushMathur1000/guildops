# GuildOps

GuildOps is a small, single-instance Spring Boot backend that exposes
REST endpoints for guild-related game data and operations in a shared
fantasy world.

The project is intentionally a **modular monolith**: one application
process, one local SQLite database file, and clear internal domain
boundaries. The JavaFX client is a separate project and is not part of
this repository.

## Current status

This repository currently contains the Spring Boot application bootstrap
and build configuration. Guild, identity, membership, and other business
functionality are tracked separately in
[`docs/DEVELOPER_TASKS.md`](docs/DEVELOPER_TASKS.md).

## Technology baseline

- Java 25
- Spring Boot 4.2.0
- Maven 3.10.1 (pinned by the Maven Wrapper; wrapper scripts 3.3.4)
- Spring Modulith 2.2.0
- SQLite with Xerial JDBC
- Hibernate ORM with the SQLite community dialect
- Flyway for schema migrations

Use the Maven Wrapper so everyone uses the repository's pinned Maven
version. The checked-in Unix wrapper is invoked through Bash because its
executable bit is not currently set in Git.

## Prerequisites

- JDK 25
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

## Database schema policy

- Flyway migrations are the source of truth for application schema changes.
- Add new migrations under `src/main/resources/db/migration`.
- Never use Hibernate `ddl-auto=update` to evolve a shared database.
- Hibernate is configured to validate entity mappings against the
  migrated schema.
- Do not commit database files or SQLite WAL/SHM files.

Spring Modulith's core module support is enabled, but its optional JPA
event-publication registry is deliberately not included yet. Add that
registry only when the application introduces transactional event
listeners, together with a reviewed SQLite-compatible Flyway migration
and persistence tests.

There are no domain schema migrations yet. The first persistence feature
should introduce its initial migration alongside its domain
implementation.

## Branch and commit workflow

- `main` is the protected, release-ready branch.
- `develop` is the primary integration branch.
- Never push feature work directly to `develop` or `main`.
- Create short-lived branches from `develop`, then open pull requests
  targeting `develop`.
- Use Conventional Commit messages, for example
  `feat(guild): add guild creation use case` or
  `build(backend): configure SQLite migrations`.

See the project instructions in
[`docs/GuildOps_Project_Instructions.md`](docs/GuildOps_Project_Instructions.md)
and the implementation backlog in
[`docs/DEVELOPER_TASKS.md`](docs/DEVELOPER_TASKS.md).
