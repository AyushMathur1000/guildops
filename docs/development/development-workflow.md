# Development Workflow

Use these steps for new work. Skip steps that do not apply to a small change.

1. **Clarify the need:** use the project guide and backlog. Write down what the
   task should accomplish and how to tell it is done.
2. **Check for unknowns:** resolve open questions DEV-001 and DEV-002 when
   they affect the task. Stop if a safe answer needs the developer's decision.
3. **Inspect the project:** read these agent rules, project state, relevant
   design notes, code, and tests.
4. **Explain the plan:** list what will change, what it depends on, possible
   effects, and questions still open.
5. **Get approval when needed:** the project owner decides major design and
   security changes, breaking API changes, database table changes, changes to
   confirmed project direction, and new software dependencies.
6. **Split the work:** turn approved work into small steps that can be tested.
7. **Make the change:** stay within the approved plan.
8. **Run checks:** run relevant tests and report the real results.
9. **Review the change:** look for mistakes, unexpected effects, and work
   outside the agreed task.
10. **Update the docs:** change any guides affected by the new behavior.
11. **Open a review request:** for feature work, use a short-lived branch from
    `develop` and open a pull request to `develop`. Follow the
    [Git workflow](git-workflow.md).
12. **Update project state:** update `PROJECT_STATE.md` after meaningful
    changes.

Agents may investigate, draft docs, and make routine changes within an
approved scope. Ask for the developer's decision at the points above. If
approval is unclear, stop and ask; do not treat silence as approval.

See [AGENTS.md](../../AGENTS.md) for the required proposal and reporting
format, [project instructions](../GuildOps_Project_Instructions.md) for
confirmed direction, and the [developer backlog](../DEVELOPER_TASKS.md) for
planned work.
