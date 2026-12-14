# Security Guidelines

## Discovery

No security-specific dependencies, authentication or authorization
configuration, controllers, or protected operations were found in checked-in
application source. No Spring Security dependency is configured. This
describes the inspected source only; it is not proof that a deployed
environment has no additional controls.

The application does suppress error messages, binding details, and stack
traces in server error responses, and SQL statement logging is disabled. These
settings do not provide caller authentication or authorization.

The project backlog leaves the caller and its proof of identity to DEV-001.
Do not add write routes that rely on a caller's word alone. The project
instructions require GuildOps to verify the caller, check whether it may do
each protected action, and limit guild data to the right guild.

## Agent requirements

- Do not treat a user ID or guild ID in a request as proof of who sent it or
  what they may access.
- Once the caller is agreed, identify it using a checked credential or a
  trusted connection.
- Check permission for every protected action. Make sure a caller from one
  guild cannot read or change another guild's data. Add tests for this.
- Do not build a full sign-in service or one-size-fits-all permission system
  before a real feature needs it.
- Get human approval before changing security behavior.
- Do not add credentials, tokens, or other secrets to source or documentation.
- Do not expose user or database contents in logs, examples, or reports.
- Get approval before changing who can see or change data, or how database
  updates work.
- Report security questions and findings clearly. The absence of security code
  does not prove that the system is safe.

The specific sign-in method, threat review, deployment protections, privacy
rules, and response plan for security problems remain **UNKNOWN** until
clarified.
