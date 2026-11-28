# GuildOps — Developer Task Backlog

This backlog describes the first implementation work after the repository
bootstrap. It deliberately separates **business/domain coding** from the
configuration work in this branch.

The team is two developers with limited time. Keep tasks small, deliver
vertical slices, and use AI assistance for intricate framework,
persistence, and security work when useful.

## Working agreement

- `develop` is the primary integration ("god") branch.
- `main` is protected and release-ready; do not push feature work
  directly to either branch.
- Create short-lived branches from `develop` and open PRs back into
  `develop`.
- Use Conventional Commits.
- Do not change build or runtime configuration casually; discuss
  configuration changes separately.
- Do not implement speculative modules just to populate the package tree.
- Each task should include tests for its behavior.
- Do not use Hibernate schema auto-update. Persistence changes must be
  represented by Flyway migrations.

## Milestone 0 — Confirm integration assumptions

These are short design checks, not a request to build a large security
framework.

### DEV-001 — Confirm the game-to-GuildOps trust boundary

**Suggested owner:** Both developers, with AI assistance

Decide whether GuildOps is called only by a trusted game server or
directly by game clients. Record what identifies a caller and what
prevents unauthorized writes.

**Acceptance criteria**

- The caller type is documented.
- The initial authentication mechanism is agreed.
- User identity supplied in a request is not treated as authenticated
  identity.
- The decision is recorded in a short ADR before protected write
  endpoints are exposed.

### DEV-002 — Confirm first-slice guild lifecycle

**Suggested owner:** Developer 1

Agree on the minimum guild fields and lifecycle needed by the game.
Avoid inventing fields without a gameplay requirement.

**Acceptance criteria**

- Required guild attributes are listed.
- Guild creation and retrieval behavior is described.
- Guild name uniqueness/scope is decided.
- Validation rules are captured in examples.

## Milestone 1 — Guild foundation vertical slice

### DEV-010 — Implement the Guild domain model

**Suggested owner:** Developer 1

Create the initial Guild domain model and its invariants. Keep it small;
do not build every guild specialization yet.

**Acceptance criteria**

- Guild identity and required attributes are represented.
- Invalid guild state is rejected by domain logic.
- Unit tests cover the core invariants.
- No REST or persistence annotations leak into pure domain rules unless
  the team deliberately chooses a simpler combined model.

**Suggested commit:** `feat(guild): add initial guild domain model`

### DEV-011 — Add the initial Guild database migration and mapping

**Suggested owner:** Developer 2, with AI assistance for SQLite/JPA edge
cases

Add the first Flyway migration and persistence mapping for Guild.

**Acceptance criteria**

- Migration is under `src/main/resources/db/migration`.
- SQLite constraints represent important required/unique fields.
- The application starts with the migrated schema and Hibernate
  validation enabled.
- Repository integration tests use SQLite itself.
- An applied migration is never edited to change its meaning;
  corrections use a new migration.

**Suggested commit:** `feat(guild): add guild persistence schema`

### DEV-012 — Implement Guild application use cases

**Suggested owner:** Developer 1

Implement the first application operations, initially create and
retrieve guilds.

**Acceptance criteria**

- Business rules are invoked through application services/use cases.
- Transaction boundaries are explicit.
- Duplicate or invalid input has deterministic behavior.
- Unit/application tests cover success and failure paths.

**Suggested commit:**
`feat(guild): implement guild management use cases`

### DEV-013 — Expose Guild REST endpoints

**Suggested owner:** Developer 2

Expose the minimum HTTP API for creating and retrieving guilds.

**Acceptance criteria**

- Endpoints are versioned under `/api/v1`.
- Request and response DTOs are used; JPA entities are not returned
  directly.
- Bean Validation is applied at the API boundary.
- HTTP status codes and error responses are consistent.
- API integration tests cover successful and invalid requests.

**Suggested commit:** `feat(guild): expose guild REST endpoints`

## Milestone 2 — Membership foundation

### DEV-020 — Implement membership lifecycle

**Suggested owner:** Developer 1

Model the relationship between a global user identity and a guild. Keep
global identity distinct from guild-specific membership.

**Acceptance criteria**

- One user can belong to multiple guilds.
- Membership status is represented explicitly.
- Guild-specific role information is not stored as a global user role.
- Lifecycle invariants have unit tests.

**Suggested commit:** `feat(membership): add guild membership lifecycle`

### DEV-021 — Add membership persistence and migrations

**Suggested owner:** Developer 2, with AI assistance

Add the membership schema and persistence mapping.

**Acceptance criteria**

- Foreign keys and uniqueness constraints prevent invalid
  relationships.
- Guild/user lookup paths have appropriate indexes.
- Migration tests run against SQLite.
- Hibernate validation passes after migration.

**Suggested commit:** `feat(membership): persist guild memberships`

### DEV-022 — Expose membership operations

**Suggested owner:** Developer 2

Add the smallest API surface required to add a member and list
members/memberships.

**Acceptance criteria**

- All operations are guild-scoped.
- DTOs are used.
- Validation and error handling are tested.
- Cross-guild access tests are included once authentication is in place.

**Suggested commit:** `feat(membership): expose membership endpoints`

## Milestone 3 — Authorization and isolation

### DEV-030 — Implement the initial authorization checks

**Suggested owner:** AI-assisted / joint review

Implement only the authentication and authorization mechanism agreed in
DEV-001. Do not add a generic policy engine unless the use cases require
it.

**Acceptance criteria**

- Protected writes require a verified caller identity.
- Membership and guild permissions are checked server-side.
- Caller-provided guild IDs are treated as context, not proof of access.
- Tests prove that one guild cannot read or modify another guild's
  records.

**Suggested commit:** `feat(auth): enforce guild-scoped access`

## Complex work best handled with AI assistance

The following areas are likely to contain framework-specific or subtle
edge cases. Developers should ask for focused help rather than spending
time experimenting blindly:

1. **SQLite + Hibernate compatibility:** verify generated SQL, UUID
   mapping, foreign-key enforcement, busy timeout, and transaction
   behavior.
2. **Flyway migration setup:** verify migration discovery and startup
   ordering against the selected Flyway/Spring Boot versions. If
   transactional event listeners are introduced, evaluate the
   Spring Modulith event-publication registry and add its SQLite schema
   through a migration before enabling the JPA registry.
3. **Spring Modulith verification:** once real modules exist, add
   architecture tests that detect unwanted cross-module dependencies.
4. **Authentication boundary:** help design a minimal mechanism based on
   the actual game-server/client trust model.
5. **Cross-guild authorization tests:** build reusable
   integration-test patterns for isolation and IDOR prevention.
6. **CI failures and dependency alignment:** diagnose
   Maven/Java 25/Spring Boot 4.2 issues without blindly upgrading or
   downgrading dependencies.

## Definition of done for the first milestone

The guild foundation is complete when:

- A guild can be created and retrieved through REST.
- The schema is created only through Flyway migrations.
- Invalid guild data is rejected consistently.
- The service starts against a local SQLite database.
- Automated tests cover domain, application, persistence, and API
  behavior.
- Membership operations are implemented at the agreed minimum level.
- Guild-scoped access checks prevent cross-guild data exposure.
- `bash ./mvnw verify` passes.
- The README and API documentation describe the implemented behavior.

## Suggested task order

1. DEV-001 and DEV-002 (brief decisions)
2. DEV-010 and DEV-011 (domain + schema)
3. DEV-012 and DEV-013 (use cases + API)
4. DEV-020 and DEV-021 (membership + schema)
5. DEV-022 (membership API)
6. DEV-030 (authorization, after trust boundary is agreed)

Do not start all tasks in parallel. Keep one coherent vertical slice
moving through domain, persistence, application, API, and tests.
