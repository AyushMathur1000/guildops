# Testing Strategy

## Existing tests

The repository contains one test class,
[GuildopsNewApplicationTests](../../src/test/java/com/d20/guildops/GuildopsNewApplicationTests.java),
with a test that checks whether Spring Boot can start. No other test classes
were found.

## Running tests

From the repository root on Windows:

```powershell
.\mvnw.cmd test
```

The GitHub Actions workflow, which runs checks automatically on GitHub, uses:

```bash
bash ./mvnw --batch-mode --no-transfer-progress verify
```

It uses `./target/guildops-ci.db` through `GUILDOPS_DB_PATH`. For local tests,
point `GUILDOPS_DB_PATH` at a disposable database file so tests do not touch
important data. The app uses Flyway to apply schema changes and Hibernate to
check the result. No migration files exist yet.

## Coverage and recommendations

No tests for guild rules, application tasks, API requests, database changes,
or feature boundaries were found. The project guide calls for these tests as
features are built. For example, once sign-in is agreed, tests should prove a
caller cannot access another guild's data. Do not add tests for features that
do not exist yet.

Automatic checks run for pushes and pull requests targeting `develop` and
`main`. The workflow definition is in
[.github/workflows/ci.yml](../../.github/workflows/ci.yml).
