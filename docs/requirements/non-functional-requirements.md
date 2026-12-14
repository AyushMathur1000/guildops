# Non-Functional Requirements

## Confirmed project constraints

- Run one backend process with one SQLite database file stored on a local disk.
  Do not share that file between app processes or place it on a network drive.
- Keep GuildOps as one app, with its code grouped into clear feature areas.
  Avoid extra infrastructure or feature areas without a real need.
- Prefer simple, understandable implementations and preserve data integrity.
- Use Flyway, a tool for applying numbered database changes, and test those
  changes against SQLite.
- Use UTC, a standard time reference, for stored timestamps and API dates.
- Do not expose stack traces, SQL, or sensitive details in API errors.

These constraints are recorded in the
[project guide](../GuildOps_Project_Instructions.md); they are not evidence
that each operational property has been tested under real use.

Availability targets, performance thresholds, accessibility, data retention,
privacy, and compliance requirements remain unspecified. Authentication
requirements depend on the unresolved decision about which game system may
call the backend. See
[security guidelines](../security/security-guidelines.md).
