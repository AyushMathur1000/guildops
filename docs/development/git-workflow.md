# Git Workflow

## Repository workflow

The repository workflow documented in the project guide and README is:

- `develop` is the primary integration branch; `main` is protected and
  release-ready.
- Do not push feature work directly to either branch. Start a short-lived
  branch from `develop` and open a pull request (a request for review)
  targeting `develop`.
- Use Conventional Commit messages: a short label for the change type, an
  optional feature name, then a short action. For example:
  `docs(architecture): explain GuildOps structure`.
- Keep changes and pull requests focused. Report what changed, its effect on
  the API or database, decisions, tests, and follow-up work.
- The review-request template asks for checks, database update checks where
  applicable, guild-scope checks, and documentation updates.
- GitHub runs the Maven `verify` build automatically for pushes and pull
  requests to `develop` and `main`.

See the [project guide](../GuildOps_Project_Instructions.md),
[pull request template](../../.github/pull_request_template.md), and
[CI workflow](../../.github/workflows/ci.yml).

## Agent guidance

Keep changes scoped and preserve unrelated working-tree changes. Do not
discard, stage, commit, push, or merge work unless the human developer asks.
Never commit database files, secrets, local environment files, IDE state, or
generated output. Follow repository protections and have an administrator
perform any restricted merge to `main`.
