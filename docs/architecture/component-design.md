# Component Design

## What exists now

The application has two main pieces:

| Piece | What it does |
| --- | --- |
| `GuildopsNewApplication` | Starts the Spring Boot application. |
| `application.properties` | Sets the application name and database, error response, time, and shutdown options. |

Spring Boot is the Java framework that starts the service and connects its
parts. There are no guild features, data models, API routes, or business
services in the source yet.

## How future code should be grouped

The [project guide](../GuildOps_Project_Instructions.md) suggests four
responsibilities. These are guide rails for future work, not four existing
subsystems:

1. **API:** receives a request, checks its input, and sends a response.
2. **Application logic:** carries out the requested task and manages steps
   that must succeed or fail together.
3. **Game rules:** decides what is valid for guilds, users, and memberships.
4. **Database support:** stores and loads data, and applies schema changes.

Keeping these jobs separate means a change to an HTTP request format does not
need to rewrite a guild rule. It also makes each rule easier to test. Do not
create empty feature areas before there is real behavior to put in them.

## Planned feature areas

Guilds, identity, memberships, and authorization appear in the
[developer backlog](../DEVELOPER_TASKS.md). They are planned areas, not
implemented modules. See the [module index](../modules/README.md) before
adding module documentation.

The exact boundaries and public request/response contracts will become clear
when the first approved feature is designed.
