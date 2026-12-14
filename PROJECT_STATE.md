# Project State

Last updated: 2026-12-14

## Objective and milestone

- **Objective:** Provide a reasonably minimal backend for guild-related
  operations in a shared fantasy game world. The JavaFX game client is
  separate from this repository.
- **Current milestone:** Milestone 0 — decide which game system may call
  GuildOps and what the first guild feature needs, as listed in
  [DEVELOPER_TASKS.md](docs/DEVELOPER_TASKS.md).

## Delivery status

- **Completed:** Basic Spring Boot start-up code and initial build/runtime
  settings.
- **In progress:** No backlog task is marked in progress.
- **Pending:** Decide who may call GuildOps and what the first guild flow
  requires (DEV-001, DEV-002), then build one small, complete guild feature
  through the app and database.
- **Implemented product features:** None found in the application source.
- **Known bugs:** None are recorded. Other possible defects are unknown.

## Engineering status

- The confirmed direction is one Spring Boot app with clearly separated
  feature areas, one local SQLite database file, and a web API that uses JSON.
- Flyway applies numbered database updates. Hibernate checks that Java data
  models match the database. No update files, data models, database access
  classes, web routes, or business feature areas were found in app source.
- One test checks that Spring Boot starts. The automated build runs Maven
  `verify`; tests for actual features remain future work.
- The project guide records design choices, but there are no separate ADR
  (Architecture Decision Record) files yet.
- The operating environment, exact API promises, and caller trust boundary
  (which system may call GuildOps and how it proves its identity) still need
  clarification. See
  [security notes](docs/security/security-guidelines.md).
- **Recent changes:** Start-up settings now enable Flyway, check that Java data
  models match the database, turn on SQLite foreign-key checks, and allow the
  database path to be set in the environment. No feature or database update
  file was added.
- **Technical debt:** No list exists yet. Check that the selected Flyway
  libraries support SQLite before adding the first database update.

## Open questions

- Is GuildOps called by a trusted game server or directly by game clients, and
  what initial authentication mechanism will be used?
- What information must a guild have, what changes can happen to it, and
  which rules should be checked when it is created?
- Which identity and membership workflows are required for the initial
  integration?
- What deployment environment and operational requirements apply?

## Next recommended tasks

1. Complete DEV-001 and DEV-002 in
   [the developer task backlog](docs/DEVELOPER_TASKS.md).
2. Build the approved guild feature, including its rules, database update, and
   tests.
3. Add the needed web requests and membership actions. Then make sure each
   caller can only see or change data for the right guild.

No feature is considered implemented solely because it appears in the
project guide or backlog.
