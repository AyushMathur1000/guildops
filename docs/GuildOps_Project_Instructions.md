# GuildOps --- Project Instructions and Engineering Guide

**Purpose:** This document is the source of truth for future GuildOps
development chats. Attach it to the GuildOps project as a project
instruction/source file and consult it before proposing architecture,
changing scope, or generating code.

**Status:** Living project guide. Update it when a deliberate project
decision changes.\
**Current direction:** A deliberately small, single-instance backend
service for guild-related game data and operations.\
**Dev Team:** Two developers only with little time at their disposal. (AI assistance is used to avoid complexity and reduce time spent on boilerplate code.)\

------------------------------------------------------------------------

## 1. Product vision

GuildOps is a fun, reasonably minimal software project that provides the
database-backed functionality and REST endpoints needed for guild
operations in a fantasy game.

It should support different guild specializations, for example:

-   Adventurer guilds
-   Merchant guilds
-   Healer or doctor guilds
-   Blacksmith guilds
-   Mage guilds
-   Hunter guilds
-   Other guild types that may be added later

The product should provide shared capabilities where they make sense,
while allowing specialized guild workflows to be added incrementally.

GuildOps is a backend service, not the game itself and not necessarily
the game's entire backend. Its responsibility is guild-related data,
rules, and operations exposed through an API.

### Product principles

1.  **Keep it fun and reasonably minimal.** Prefer a clear, working
    solution over enterprise-scale abstractions.
2.  **Build only what the current use case needs.** Do not implement
    speculative infrastructure.
3.  **Keep the code understandable.** Prefer explicit, conventional Java
    and Spring patterns.
4.  **Allow growth without prebuilding for it.** Keep boundaries clean,
    but do not prematurely introduce distributed systems or plugin
    frameworks.
5.  **Preserve game-domain clarity.** Model guild concepts in terms that
    make sense in the fantasy game.
6.  **Treat data integrity as important.** Simplicity does not mean
    allowing invalid relationships or inconsistent state.

------------------------------------------------------------------------

## 2. Confirmed product and architecture decisions

These decisions are established unless the project owner explicitly
changes them.

  -----------------------------------------------------------------------
  Topic                               Decision
  ----------------------------------- -----------------------------------
  Product                             Backend system for guild-related
                                      game operations

  Deployment                          One running backend instance

  Application architecture            Modular monolith

  Backend language                    Java

  Backend framework                   Spring Boot

  Build tool                          Maven

  Persistence                         SQLite

  Database topology                   One local SQLite database file

  API                                 REST over HTTP, JSON payloads

  Frontend                            Not part of this repository; a
                                      JavaFX client may be developed
                                      separately

  Guild model                         Multiple guilds managed by one
                                      GuildOps installation

  World model                         One shared fantasy world

  Guild specialization                Configuration and domain
                                      capabilities, not dynamically
                                      loaded executable plugins

  Schema evolution                    Flyway database migrations

  Initial priority                    A small, complete guild and
                                      membership vertical slice
  -----------------------------------------------------------------------

### Deployment implications

-   Run one Spring Boot application process.
-   Use one SQLite database file on local persistent storage.
-   Do not design for multiple application instances sharing the same
    SQLite file.
-   Do not put the SQLite database on a network share or distributed
    filesystem.
-   Do not add PostgreSQL, Redis, Kafka, a service mesh, Kubernetes, or
    other infrastructure unless a concrete requirement justifies it.
-   SQLite supports concurrent readers but serializes writes. Keep write
    transactions short and configure a suitable busy timeout.
-   Consider SQLite WAL mode where supported and appropriate for the
    deployment.
-   Backups must include the database consistently. If WAL mode is
    enabled, use SQLite's backup facilities or a safe checkpoint/backup
    procedure rather than casually copying only the main database file
    while it is active.

------------------------------------------------------------------------

## 3. Repository and technology direction

The backend repository is:

`https://github.com/AyushMathur1000/guildops`

The repository is intended to contain the GuildOps backend and its
supporting documentation. The JavaFX client is a separate future project
and should not be added here unless that decision is explicitly
revisited.

### Backend baseline

-   Java 25 (current repository target; change only through an explicit project decision)
-   Spring Boot 4.2.0 (current repository baseline)
-   Maven 3.10.1 via Maven Wrapper (wrapper scripts 3.3.4; use `bash ./mvnw` or `mvnw.cmd`)
-   Spring Modulith 2.2.0 core support (current repository baseline).
    Do not add its optional persistent event-publication registry until
    transactional event listeners are actually introduced and a
    SQLite-compatible migration is prepared.
-   Spring Web for REST endpoints
-   Spring Data JPA / Hibernate only where it provides useful value
-   SQLite JDBC driver
-   Hibernate community SQLite dialect compatible with the selected
    Hibernate version, if using JPA
-   Flyway for schema migrations, with the SQLite database support
    module compatible with the selected Flyway version
-   Bean Validation for request validation
-   Spring Boot Actuator only for useful operational health information
-   JUnit 5 and Spring Boot Test for tests

Use the Spring Boot dependency management/BOM rather than independently
pinning versions of Spring ecosystem dependencies. Keep related Flyway
modules on the same version. Verify that the selected versions are
mutually compatible before changing the build.

Do not add Spring Security automatically just because the application
has users or roles. First define the actual trust boundary and
authentication mechanism between the game server/client and GuildOps.
Never expose write endpoints without an intentional
authentication/authorization decision for the intended deployment.

### Build and configuration practices

-   Keep configuration in `application.properties` (the current repository convention) or `application.yml`, with environment/profile-specific overrides where needed. Use one format consistently.
-   Do not commit secrets, real credentials, tokens, or production data.
-   Keep the SQLite database file outside the packaged JAR and exclude
    it from Git.
-   Use a configurable database path, with a sensible local development
    default.
-   Ensure the parent directory for the database file exists before
    startup, or document/create it as part of startup.
-   Use Flyway migrations as the source of truth for schema changes.
-   Avoid relying on Hibernate schema auto-generation to manage
    production schema. Prefer `ddl-auto: validate` or an equivalent
    validation-oriented setting after migrations are in place.
-   Disable Open Session in View unless a specific reason requires it.
-   Make timezone handling explicit. Prefer UTC for persisted timestamps
    and API instants; use ISO-8601 formats in JSON.

------------------------------------------------------------------------

## 4. Domain model and terminology

Keep these concepts distinct. Do not collapse them into a single generic
"user" or "guild" record.

### User

A global account or identity known to GuildOps. A user can potentially
participate in more than one guild.

A user's global identity must not contain a single global guild role,
because their role can differ between guilds.

### World

The shared fantasy setting in which guilds exist. It may contain shared
locations or other world-level records. Avoid building a complex world
simulation unless the game needs it.

### Guild

An organization operating in the shared world. Each guild has its own
identity, configuration, membership, and guild-owned operational data.

Examples include an Adventurer Guild or Merchant Guild.

### Membership

The relationship between a user and a guild. Membership is the place to
represent guild-specific status and role assignments.

Possible lifecycle states may include pending, active, suspended, and
departed, but implement only those states needed by actual workflows.

### Guild roles and permissions

Roles and permissions are scoped to a guild membership. A person may be
a receptionist in one guild, a member in another, and a guild master in
a third.

Authorization must be evaluated against the active guild context and the
requested action. A guild ID supplied by a caller is context, not proof
of access.

### Guild specialization

Guild type should initially be represented as configuration and enabled
capabilities, not as runtime-loaded code or third-party plugins.

Shared behavior belongs in shared modules. Specialized behavior belongs
in clearly separated domain modules and should be added only when a real
use case exists.

### Ownership and tenant isolation

-   Guild-owned records should be associated with the owning guild,
    directly or through a clearly defined aggregate relationship.
-   World-owned records should be explicitly world-scoped.
-   Global identity data should not be duplicated per guild.
-   Every guild-scoped read and write must enforce guild boundaries.
-   Never trust a caller-provided `guildId` without checking that the
    authenticated principal is allowed to perform the requested
    operation in that guild.
-   Cross-guild operations should be explicit workflows, not accidental
    access through missing filters.

------------------------------------------------------------------------

## 5. Architecture: modular monolith

Use a modular monolith: one deployable Spring Boot application, one
process, one database, and internally clear module boundaries.

Do not split modules into microservices.

### Suggested logical layers

1.  **API layer**
    -   REST controllers
    -   Request/response DTOs
    -   Input validation
    -   HTTP status mapping
    -   API exception handling
2.  **Application layer**
    -   Use cases and application services
    -   Transaction boundaries
    -   Coordination of domain operations
    -   Authorization checks or calls to the authorization policy layer
3.  **Domain layer**
    -   Domain entities and value objects
    -   Business invariants
    -   Domain policies
    -   Domain events where they clarify meaningful business facts
4.  **Infrastructure layer**
    -   JPA mappings and repository implementations
    -   SQLite-specific configuration
    -   Flyway migrations
    -   External adapters

Keep dependencies pointing inward: API and infrastructure may depend on
application/domain abstractions; domain logic should not depend on
Spring MVC, HTTP DTOs, or SQLite implementation details.

Do not create interfaces and abstractions mechanically for every class.
Add an abstraction when it protects a meaningful boundary, supports a
real alternative, or makes domain logic easier to test.

### Suggested package organization

Choose either package-by-feature with clear internal layers or a small
set of Maven modules only if the project genuinely benefits. For a small
project, a single Maven module with package-by-feature is preferred
initially.

An illustrative package structure:

``` text
com.guildops
  GuildOpsApplication
  shared
    config
    error
    persistence
  identity
    api
    application
    domain
    infrastructure
  guild
    api
    application
    domain
    infrastructure
  membership
    api
    application
    domain
    infrastructure
  authorization
    api
    application
    domain
    infrastructure
```

This is a guide, not a requirement to create empty packages in advance.
Add a module when there is actual functionality to put in it.

### Module communication

-   Prefer direct application-service calls for synchronous work in the
    same process.
-   Use domain events when they represent a meaningful business fact or
    decouple secondary reactions.
-   Do not add a message broker.
-   Do not add an outbox pattern until durable external event
    publication is genuinely needed.
-   Avoid modules reaching into another module's persistence tables or
    repositories. Expose an intentional application/domain API instead.

------------------------------------------------------------------------

## 6. API conventions

Use a versioned API prefix such as `/api/v1`.

Guidelines:

-   Use resource-oriented URLs and standard HTTP methods.
-   Use JSON request and response bodies.
-   Use DTOs rather than exposing JPA entities.
-   Validate request payloads at the API boundary.
-   Return appropriate HTTP status codes.
-   Use a consistent error response format, preferably Problem Details
    (RFC 9457) where supported by the chosen Spring Boot version.
-   Do not leak stack traces, SQL, internal class names, or secrets in
    API errors.
-   Document important endpoints and request/response examples.
-   Keep API naming consistent and game-domain-oriented.
-   Avoid exposing persistence implementation details in public API
    contracts.

Illustrative endpoints (final names should follow the implemented domain
model):

``` text
POST   /api/v1/guilds
GET    /api/v1/guilds/{guildId}
GET    /api/v1/guilds
POST   /api/v1/guilds/{guildId}/memberships
GET    /api/v1/guilds/{guildId}/memberships
GET    /api/v1/users/{userId}/memberships
```

Do not assume every endpoint above belongs in the first implementation.
Build the smallest useful set.

------------------------------------------------------------------------

## 7. Persistence and SQLite rules

SQLite is an intentional choice for the current single-instance project,
not a temporary mistake to work around.

### Required practices

-   Use one local SQLite database file.
-   Keep the file out of Git.
-   Use Flyway for all schema evolution.
-   Give every migration a unique, sequential version and descriptive
    name.
-   Never edit a migration that has already been applied to a shared or
    important database. Add a new migration to correct it.
-   Use database constraints for important invariants where practical:
    `NOT NULL`, `UNIQUE`, foreign keys, and checks.
-   Enable and verify SQLite foreign-key enforcement for every
    connection.
-   Use transactions for operations that must succeed or fail
    atomically.
-   Keep write transactions short.
-   Use prepared statements/parameterized queries; never concatenate
    untrusted input into SQL.
-   Add indexes based on actual query patterns, especially for foreign
    keys and guild-scoped lookups.
-   Test migrations against SQLite itself, not only against a different
    in-memory database.

### SQLite-specific cautions

-   SQLite has a single-writer model. Avoid long-running write
    transactions.
-   Do not run multiple GuildOps instances against the same SQLite file.
-   Avoid network filesystems for the database.
-   Be deliberate with column types, generated IDs, date/time storage,
    and migration SQL because SQLite differs from PostgreSQL.
-   Confirm that ORM-generated SQL and the chosen Hibernate dialect are
    compatible with the SQLite version and driver.
-   Do not assume every database feature available in PostgreSQL exists
    in SQLite.
-   If using WAL, account for the associated `-wal` and `-shm` files
    during backup and operational handling.

### Identifiers and timestamps

Use stable identifiers consistently. UUIDs are a reasonable default for
externally visible entities, provided the SQLite/JPA mapping is chosen
and tested deliberately.

Store timestamps consistently, preferably as UTC instants. Avoid
ambiguous local-time values for persisted event timestamps.

------------------------------------------------------------------------

## 8. Security and authorization

The game integration's actual trust boundary must be established before
choosing authentication details. For example, if only a trusted game
server calls GuildOps, a server-to-server credential may be sufficient
initially. If untrusted clients call it directly, stronger user
authentication and authorization are required.

Regardless of the chosen authentication mechanism:

-   Never treat a user-supplied user ID or guild ID as authenticated
    identity.
-   Derive the caller's identity from a verified credential or trusted
    integration context.
-   Authorize every protected read and write.
-   Check guild membership and guild-scoped permission for guild
    operations.
-   Prevent insecure direct object reference (IDOR) vulnerabilities by
    checking ownership/scope on every resource access.
-   Do not store plaintext passwords or secrets.
-   Do not log credentials, tokens, or sensitive request bodies.
-   Keep authorization rules centralized enough to be consistent, but do
    not build a generic policy engine prematurely.
-   Add tests for cross-guild access denial.

Do not implement a large identity provider, OAuth authorization server,
or elaborate role/permission editor unless the integration actually
requires it.

------------------------------------------------------------------------

## 9. Testing strategy

Tests should provide confidence in business behavior and prevent
regressions without making the project cumbersome.

### Minimum expectations

-   Unit tests for non-trivial domain rules.
-   Application/service tests for use cases and transaction behavior.
-   API integration tests for important endpoints and error cases.
-   Repository and migration tests using SQLite.
-   Authorization tests proving that one guild cannot access another
    guild's data.
-   Tests for invalid input and important uniqueness/foreign-key
    constraints.

### Test design

-   Test observable behavior, not private implementation details.
-   Use descriptive test names.
-   Keep tests deterministic and independent.
-   Do not depend on production data or external services.
-   Use temporary test database files or a correctly configured SQLite
    in-memory database. Be aware that SQLite in-memory databases can be
    connection-specific; configure shared-cache/connection behavior
    deliberately if using a connection pool.
-   Run the full Maven test suite before merging or completing a
    meaningful change.

Useful commands:

``` bash
bash ./mvnw test
bash ./mvnw verify
bash ./mvnw clean verify
```

Use the least expensive command that provides adequate confidence during
iteration, and run the full relevant suite before committing.

------------------------------------------------------------------------

## 10. Initial implementation scope and roadmap

### First vertical slice: guild foundation

Build a small end-to-end path through the application:

1.  Create or register a user identity, if user identity is required by
    the chosen game integration.
2.  Create a guild.
3.  Retrieve guild details.
4.  Add or invite a user to a guild.
5.  Represent membership status.
6.  List memberships for a user or members for a guild.
7.  Enforce guild-scoped access rules appropriate to the initial
    authentication model.

The exact first endpoint sequence may be adjusted to fit the game's
integration, but the goal is a complete, testable vertical slice rather
than a large collection of disconnected entities.

### Later capabilities (not commitments to implement now)

Potential shared capabilities:

-   Organization structure, departments, positions
-   Workforce and task management
-   Inventory
-   Finance and accounting
-   Contracts
-   Scheduling
-   Notifications
-   Communication
-   Reputation
-   Reporting and audit history

Potential specialized capabilities:

-   Adventurer quests, parties, contracts, rewards
-   Merchant trading, stock, orders
-   Healer patient visits, treatment records, supplies
-   Blacksmith crafting jobs, recipes, materials
-   Mage research, spells, magical resources
-   Hunter expeditions, tracking, trophies

Add each capability only when a concrete gameplay requirement exists. Do
not create all of these modules, tables, and APIs up front.

------------------------------------------------------------------------

## 11. Git workflow and commit strategy

Git history should tell a clear story of the project's evolution. Prefer
small, focused, reviewable commits over large batches of unrelated
changes.

### Branching model

For this small project, use a lightweight trunk-based workflow:

-   `main` branch is always deployable but never commit or merge to it, only admins are allowed to merge.
-   `develop` is the primary integration ("god") branch and should remain buildable.
-   Never commit directly to `develop`.
-   Create short-lived feature branches for non-trivial work.
-   Merge completed work back into `develop` through a pull request when
    practical.
-   Avoid long-lived `feature`, `release`, or environment branches
    unless the project later needs them.
-   Keep branches narrowly scoped and delete them after merging.

Suggested branch names:

``` text
feat/guild-registration
feat/membership-management
feat/guild-details-api
fix/sqlite-foreign-keys
fix/membership-authorization
refactor/guild-domain-boundary
test/guild-api-integration
docs/architecture-decisions
build/spring-boot-upgrade
```

Use lowercase kebab-case and a concise description.

### Commit size and scope

A commit should represent one coherent, understandable change. Examples:

-   Add the initial Guild aggregate and its invariants.
-   Add the migration for guild persistence.
-   Add the create-guild application use case.
-   Expose the create-guild REST endpoint.
-   Add integration tests for guild creation.
-   Fix membership lookup to enforce guild scope.

Do not combine unrelated refactors, formatting, feature work, and
dependency upgrades in one commit.

Do not create a commit for every tiny keystroke. Commit when a logical
unit is complete, tests pass, and the repository is in a coherent state.

### Commit message convention

Use **Conventional Commits**:

``` text
<type>(<optional-scope>): <imperative summary>
```

Recommended types:

  Type         Use
  ------------ --------------------------------------------
  `feat`       New user-visible or domain capability
  `fix`        Bug fix
  `refactor`   Code restructuring without behavior change
  `test`       Tests only or test infrastructure
  `docs`       Documentation
  `build`      Build configuration or dependency changes
  `ci`         Continuous integration changes
  `perf`       Performance improvement
  `chore`      Maintenance that does not fit another type
  `revert`     Revert a prior commit

Examples:

``` text
feat(guild): add guild creation use case
feat(membership): support membership invitations
fix(auth): enforce guild scope on member lookup
test(guild): cover duplicate guild names
docs(architecture): record SQLite deployment decision
build(backend): add SQLite persistence dependencies
refactor(membership): isolate membership lifecycle rules
```

Commit message rules:

-   Use the imperative mood: "add", "fix", "enforce", not "added" or
    "fixes".
-   Keep the summary concise, ideally under 72 characters.
-   Do not end the summary with a period.
-   Add a body when the reason or trade-off is not obvious.
-   Reference issue IDs when the repository is using issues.
-   Use `!` and a `BREAKING CHANGE:` footer only for genuine breaking
    changes.

Example with a body:

``` text
fix(membership): prevent cross-guild member access

Resolve membership queries through the requested guild context so a
caller cannot retrieve another guild's membership by guessing its ID.
```

### Recommended commit sequence for a vertical slice

A feature may be split into commits like this:

1.  `docs(guild): define guild creation behavior`
2.  `build(backend): configure SQLite persistence`
3.  `feat(guild): add guild domain model`
4.  `feat(guild): add guild schema migration`
5.  `feat(guild): implement create-guild use case`
6.  `feat(guild): expose guild creation endpoint`
7.  `test(guild): cover creation and validation cases`

Do not force this exact number of commits. If a small change is clearer
as one commit, keep it together. If a change is risky or broad, split it
further.

### Before committing

Run the relevant checks and inspect the staged diff:

``` bash
mvn test
git status
git diff
git diff --cached
```

Stage intentionally. Prefer:

``` bash
git add path/to/relevant/file
```

over blindly staging everything. Before committing, verify that no
database files, IDE state, secrets, generated output, logs, or unrelated
files are staged.

Never commit:

-   SQLite database files or their WAL/SHM files
-   Credentials, API keys, private tokens, or passwords
-   Local environment files containing secrets
-   IDE-specific personal state unless intentionally shared
-   Build output such as `target/`
-   Logs, temporary files, or local test artifacts

Maintain `.gitignore` accordingly.

### Migration commit discipline

Database migrations deserve special care:

-   A migration is an immutable record once it has been applied to a
    database that matters.
-   Never silently rewrite an already-applied migration to change its
    meaning.
-   Add a new forward migration for corrections.
-   Include migration tests for meaningful schema changes.
-   Review SQLite-specific SQL carefully.
-   Keep schema migration and the application code that depends on it
    logically close in history, ideally in the same feature branch.

### Pull request expectations

A pull request should state:

-   What changed
-   Why it changed
-   Important design decisions
-   API or schema impact
-   How it was tested
-   Any follow-up work or known limitations

Keep pull requests focused. A reviewer should be able to understand the
change without reverse-engineering unrelated edits.

### Tags and releases

Do not introduce a complicated release process early. When a meaningful
milestone is stable, use semantic version tags such as:

``` text
v0.1.0
v0.2.0
v1.0.0
```

Before `1.0.0`, breaking API or schema changes can be expected, but
document them. Use release notes for milestones that matter.

------------------------------------------------------------------------

## 12. Documentation and architecture decisions

Keep documentation close to the code and update it when behavior or
architecture changes.

Recommended documentation:

``` text
README.md
docs/
  architecture/
    overview.md
    decisions/
      0001-single-instance-sqlite.md
      0002-modular-monolith.md
  development/
    setup.md
    testing.md
  api/
    overview.md
```

Use short Architecture Decision Records (ADRs) for meaningful choices.
Each ADR should include:

-   Title and status
-   Context
-   Decision
-   Consequences and trade-offs
-   Date, if useful

Do not create an ADR for every minor implementation detail. Record
decisions that future contributors might reasonably question or
accidentally reverse.

When a decision changes, supersede the old ADR rather than silently
rewriting project history.

------------------------------------------------------------------------

## 13. How future ChatGPT sessions should work on GuildOps

At the beginning of a new GuildOps task, use this document as the
project context and follow these rules:

1.  Treat the confirmed decisions in this document as constraints, not
    open questions.
2.  Do not ask again whether the application is single-instance or
    whether it uses SQLite unless the user signals a change.
3.  Do not propose PostgreSQL, microservices, message brokers,
    Kubernetes, or complex plugin systems as defaults.
4.  Prefer the smallest complete implementation that solves the
    requested task.
5.  Explain meaningful trade-offs briefly and concretely.
6.  Before changing an architectural decision, explain why the current
    decision is insufficient and ask for confirmation if the change
    affects project direction.
7.  Inspect the existing repository structure and code before proposing
    file changes. Do not assume files exist based only on an earlier
    generated starter archive.
8.  Do not claim that files were pushed to GitHub or that repository
    changes were made unless a tool actually confirms the operation.
9.  When generating code, keep it consistent with the existing project's
    actual dependency versions, package structure, and conventions.
10. Include tests for non-trivial behavior and run the relevant
    build/test commands when tools permit.
11. For Git guidance, use the branching and Conventional Commit
    practices in this document.
12. Keep changes focused. Avoid opportunistic refactors unless they are
    required.
13. If a request is ambiguous, ask only the most important clarifying
    question; otherwise make a reasonable, low-complexity assumption and
    state it.
14. Clearly distinguish implemented facts from recommendations,
    assumptions, and future ideas.

### Expected response style

-   Be a pragmatic engineering collaborator.
-   Favor concise explanations with enough reasoning to make decisions
    understandable.
-   Use concrete Java/Spring/Maven examples when useful.
-   Do not over-engineer for hypothetical scale.
-   Point out security, data-integrity, migration, and cross-guild
    isolation risks even in a fun project.
-   When proposing a change, identify affected files/modules and the
    tests that should cover it.
-   When suggesting commits, provide realistic Conventional Commit
    messages.

------------------------------------------------------------------------

## 14. Decision change policy

The project owner has final authority over product and architecture
decisions.

If the owner changes a decision:

1.  Confirm the new direction.
2.  Identify consequences for code, data, configuration, tests, and
    documentation.
3.  Update this guide and the relevant ADR.
4.  Avoid maintaining contradictory old and new instructions.
5.  If existing databases or API clients may be affected, plan a
    migration and compatibility path.

This document is a practical guide, not a reason to resist deliberate
changes.

------------------------------------------------------------------------

## 15. Current next step

Proceed with the initial GuildOps backend foundation using the confirmed
single-instance Spring Boot + Maven + SQLite architecture.

The first meaningful milestone is a working, tested guild foundation:
create and retrieve guilds, manage memberships, and enforce the required
guild-scoped access rules. Keep the first milestone small enough to
understand end to end.
