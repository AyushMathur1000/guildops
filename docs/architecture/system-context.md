# System Context

## Intended setting

GuildOps is planned as a backend for guild-related data and actions in a
shared fantasy game world. It will offer an **API**: a defined way for another
program to ask GuildOps to do work and receive a response. The planned API
uses HTTP and JSON.

A JavaFX game client may be built separately. This repository contains only
the GuildOps backend.

## Who will call it?

The game integration is expected to call GuildOps, but the team has not yet
decided whether requests come from a trusted game server or directly from game
clients. This is the **trust boundary**: which system is allowed to send a
request, and how GuildOps checks who sent it. DEV-001 in the
[developer backlog](../DEVELOPER_TASKS.md) tracks that decision.

## What is built?

Spring MVC, a library for handling web requests, is included. No request
routes, outside connections, or callers are implemented in the source yet.

Do not treat the planned game client as the caller until the trust-boundary
decision is made.
