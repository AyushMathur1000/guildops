# Database Notes

SQLite is a database stored in a file. GuildOps is meant to use one local
database file for one running app process.

## Verified configuration

- SQLite is configured through the Xerial JDBC driver.
- The JDBC URL uses `GUILDOPS_DB_PATH` when set and otherwise defaults to
  `jdbc:sqlite:./guildops.db`; the default file path is relative to the process
  working directory.
- The Java-to-database mapping tools (Spring Data JPA and Hibernate) and
  Hibernate's SQLite support are configured.
- Flyway is enabled, Hibernate uses `ddl-auto=validate`, and SQL logging is
  disabled.
- The database connection manager reuses up to five connections. Each
  connection enables SQLite's foreign-key checks, which stop records from
  pointing to missing records.
- A setting that could keep database access open through the full web request
  is disabled. Hibernate and Jackson use UTC for time handling.
- No entity classes or repositories were found in checked-in application
  source.
- The `.gitignore` excludes SQLite database and WAL/SHM files.

## How schema changes work

The project uses Flyway to apply ordered database changes. The database
**schema** means its tables and the rules between them. Each schema change is
a **migration**, usually a numbered SQL file. Put new files under
`src/main/resources/db/migration`. Once a migration has been used on an
important database, do not edit it; add another migration to correct it.
Test migrations with SQLite.

Hibernate checks that the Java data models match the database. It is not
allowed to create or change the schema automatically.

No migration files or app data models currently exist. It has not been
confirmed that the Flyway libraries Maven downloads include SQLite support.
Check the downloaded libraries before the first migration.

## Operational constraints

Use one GuildOps process and one SQLite file on a local disk. Do not share
that file between app processes or on a network drive. Keep database writes
short. If write-ahead logging (WAL) is enabled, use SQLite's safe backup steps
so the database and its extra files stay in sync.

## Unknown

The existing local `guildops.db` schema and contents were not inspected.
Database models, data ownership, migration history, and backup/restore
procedures are not yet established. Do not assume a local database file is
disposable.

Database schema changes and migrations require human approval under
[AGENTS.md](../../AGENTS.md).
