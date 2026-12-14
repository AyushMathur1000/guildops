---
name: git-workflow
description: Manage Git operations, commits, branches, change tracking and repository history consistently. Use whenever preparing, reviewing, creating or managing commits.
---

# Git Workflow Skill

## 1. Objective

Maintain a clean, understandable and recoverable Git history.

Git operations should protect the project and make it easy to understand how the software evolved.

## 2. Before making changes

Before starting a task:

1. Check the current Git branch.
2. Check the working tree status.
3. Identify existing uncommitted changes.
4. Never overwrite, discard or reset changes that were not created as part of your current task.
5. Never assume all existing changes belong to you.

If unrelated changes exist, preserve them.

## 3. Branching policy

Use the following branch naming conventions:

- `main`: stable project state.
- `feature/<name>`: new features.
- `bugfix/<name>`: bug fixes.
- `refactor/<name>`: internal code improvements.
- `docs/<name>`: documentation changes.
- `chore/<name>`: maintenance tasks.

Do not commit directly to main unless explicitly authorized.

Do not create unnecessary branches for trivial documentation corrections.

## 4. Commit policy

Create commits at meaningful development checkpoints.

A commit should represent one logically complete change.

Examples:

- Add user registration endpoint.
- Implement password validation.
- Add authentication integration tests.
- Update authentication documentation.

Avoid:
- One enormous commit containing unrelated changes.
- Commits for every tiny edit.
- Vague messages such as "changes", "updates" or "fixed stuff".
- Mixing unrelated features and refactoring.

Use Conventional Commits where practical:

- `feat:` for new functionality.
- `fix:` for bug fixes.
- `refactor:` for internal restructuring.
- `test:` for test changes.
- `docs:` for documentation.
- `chore:` for maintenance.
- `build:` for build-system changes.

Example:

`feat(auth): add user registration endpoint`

## 5. Before committing

Perform these checks:

1. Review all changed files.
2. Examine the actual diff.
3. Ensure no unrelated changes are included.
4. Ensure no passwords, API keys, tokens or other secrets are included.
5. Ensure generated files and temporary files are not accidentally committed.
6. Run the relevant tests.
7. Check formatting and compilation when applicable.
8. Confirm documentation is updated where necessary.

Never claim a check passed unless it was actually performed.

## 6. Human approval policy

The agent may independently:

- Inspect Git status and history.
- Create and switch to appropriate task branches.
- Prepare changes.
- Stage files belonging to its own task.
- Run tests.
- Propose commit messages.
- Prepare a commit.

Before creating a commit, present:

- The intended commit message.
- The files that will be included.
- A brief summary of the changes.
- Test results.

Wait for human approval before committing.

Do not push to remote repositories, merge branches, force-push, rewrite history, delete branches or perform destructive Git operations without explicit approval.

## 7. After committing

Report:

- Commit hash.
- Commit message.
- Files included.
- Tests performed.
- Remaining uncommitted changes, if any.
- Current branch.

Never claim a commit was created unless Git confirms its success.

## 8. Important safety rules

Never execute these operations without explicit approval:

- `git reset --hard`
- `git clean -fd`
- Force pushing.
- Rewriting published history.
- Deleting branches containing potentially useful work.
- Overwriting another person's changes.

Do not amend existing commits unless explicitly instructed.

Do not disable hooks or bypass verification checks to make a commit succeed.

## 9. Final principle

Git history is the project's recovery mechanism and development record.

Prefer small, meaningful and understandable commits over large collections of unrelated changes.
