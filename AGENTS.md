# Rules for AI Agents

## Assumption Policy

Do not guess about missing requirements, important design choices, game rules,
or expected behavior.

When encountering uncertainty:

1. Check the relevant project documentation.
2. Inspect the existing implementation for established conventions.
3. Check related tests and interfaces.
4. If the answer remains unclear, stop and report the ambiguity.

Classify uncertainties as:

- BLOCKING: Cannot safely proceed without clarification.
- NON-BLOCKING: Can proceed without guessing about an important decision.
- INFORMATIONAL: A potential concern worth reporting.

Do not make major design choices without approval.

## Implementation Policy

- Understand existing code before modifying it.
- Use existing code patterns instead of adding new layers.
- Avoid unrelated refactoring.
- Do not modify public interfaces without approval.
- Add or update tests for changed behaviour.
- Update relevant documentation when implementation changes.

## Reporting Policy
Before implementation, explain:
- What you understand the task to mean.
- Which existing components will be affected.
- What you intend to change.
- Any unresolved questions.

After implementation, explain:
- What changed.
- Which tests were executed.
- Which assumptions, if any, were necessary.
- Any deviations from the original plan.

## Project Understanding

Before changing code:

1. Read this file and [PROJECT_STATE.md](PROJECT_STATE.md).
2. Read the project direction in
   [docs/GuildOps_Project_Instructions.md](docs/GuildOps_Project_Instructions.md)
   and the current implementation plan in
   [docs/DEVELOPER_TASKS.md](docs/DEVELOPER_TASKS.md).
3. Read the relevant design guides under [docs/architecture/](docs/architecture/).
4. Read notes for the affected feature area under [docs/modules/](docs/modules/), if any exist.
5. Inspect the code, tests, and interfaces used by the affected feature.

The repository is the primary source of project knowledge. Do not rely only on
conversation history or assume that documentation is current.

## Assumptions and Human Decisions

Do not invent product needs, expected behavior, system design, data
relationships, API promises, security rules, feature responsibilities, or how
other systems work. Read the code and project documents first.
If uncertainty remains, report it as:

- **BLOCKING** — stop and ask the human developer before proceeding.
- **NON-BLOCKING** — proceed only if no consequential assumption is needed.
- **INFORMATIONAL** — report a concern or improvement without expanding scope.

Human approval is required before major design changes, security-sensitive
changes, breaking API changes, database table changes or migrations, or adding
a software dependency. A **migration** is a versioned database change. Do not
change interfaces that other code depends on without approval.

## Change Proposal and Scope

Before implementation, explain:

- Your understanding of the task and affected modules.
- Other software or tools the change relies on, and what will change.
- Potential side effects and unresolved questions.
- Whether any approval gate applies.

Wait for approval when an important decision is required. Stay within the
agreed scope; do not make unrelated cleanups. Reuse existing code patterns.

## Implementation and Documentation

- Follow existing style and write code that is clear and easy to maintain.
- Handle errors explicitly; do not hide failures behind silent defaults.
- Add or update tests for behavior changed by the task.
- Keep existing callers working unless a breaking change is approved.
- Never report a test as passing unless it was run and passed.
- When behavior or structure changes, update the relevant documentation and
  [PROJECT_STATE.md](PROJECT_STATE.md). Update module documentation when a
  feature area's job or interface changes. Record significant approved design
  choices in [docs/decisions/](docs/decisions/). An Architecture Decision
  Record (ADR) explains why an important design choice was made.

## Completion Report

Report the change summary; files created, modified, or deleted; architectural
decisions; tests and results; documentation updates; deviations; remaining
issues; and suggested next tasks. Explicitly disclose failed checks and
unapproved assumptions. Do not claim a decision was approved unless the human
developer approved it.

## Communication Requirements

All human-facing communication must follow the `simple-communication` skill located at:

`.agents/skills/simple-communication/SKILL.md`

Read and apply this skill before communicating with the human developer or creating human-facing documentation.

This applies to all agents and all project activities, including planning, implementation, code reviews, explanations, reports and documentation.

Technical accuracy must never be sacrificed for simpler language.

If the skill is unavailable in the current agent environment, follow its communication principles directly using the requirements documented here.

## Architecture Teaching Requirements

When discussing architectural decisions, system design, structural changes or component interactions, use the `architecture-explainer` skill.

The purpose is to help the human developer understand the reasoning behind engineering decisions, not merely approve AI-generated implementations.

Apply both skills together:
- `simple-communication` controls how explanations are written.
- `architecture-explainer` controls what architectural reasoning should be explained.

The human developer must retain ownership of consequential architectural decisions.

## Git and Commit Requirements

Follow `.agents/skills/git-workflow/SKILL.md` for all Git operations.

Agents may independently prepare changes, inspect diffs, run tests and stage their own task-related files.

Human approval is required before creating commits, pushing, merging or performing destructive Git operations.

Never include unrelated working-tree changes in a task commit.
