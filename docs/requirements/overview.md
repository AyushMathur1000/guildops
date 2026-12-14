# Requirements Overview

## Status

The project guide describes GuildOps as a small backend for guild-related
game actions in a shared fantasy world. A game program will send web requests
and receive JSON responses. A JavaFX game client, if built, belongs in a
separate project.

The confirmed direction is one Spring Boot app, split into clear feature
areas, using one local SQLite database file. This is a **modular monolith**:
one app with its code grouped by feature. This is the intended design; the
repository currently contains only the app start-up code and settings, not
guild features.

The source of the product direction and planned first slice is
[GuildOps Project Instructions](../GuildOps_Project_Instructions.md) and
[Developer Task Backlog](../DEVELOPER_TASKS.md). Treat the implementation
backlog as planned work, not as evidence that those features exist.

See [functional requirements](functional-requirements.md) and
[non-functional requirements](non-functional-requirements.md). The concrete
game caller and trust boundary remain unresolved.
