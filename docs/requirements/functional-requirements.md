# Functional Requirements

The following describes the first planned complete feature, from the request
through saving data, as listed in the
[project guide](../GuildOps_Project_Instructions.md) and
[developer backlog](../DEVELOPER_TASKS.md). None of these behaviors is
implemented in the current application source.

## Initial planned behavior

- Create and retrieve guilds.
- Add or invite a user to a guild and represent membership status.
- List members for a guild and memberships for a user, as required by the
  chosen integration.
- Once the caller is identified, allow it to use only the guild data it has
  permission to access.
- Keep each person's overall account separate from their guild membership
  and role. A person may have different roles in different guilds.

The first guild attributes, which rules make a name unique, guild status
changes, input checks, and exact request sequence require the decisions in
DEV-001 and DEV-002.
Illustrative later capabilities in the project guide are not approved
implementation scope by themselves.

Use the [feature specification template](../templates/feature-specification.md)
for additional behavior and acceptance criteria.
