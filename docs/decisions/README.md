# Architecture Decision Records

An Architecture Decision Record (ADR) is a short note about an important
design choice: what problem it solves, what else was considered, and what the
choice means for future work.

Record significant, human-approved decisions here, one file per decision,
using sequential names such as `ADR-0001-short-title.md`. Use the
[ADR template](adr-template.md).

Do not make up a past decision or its reason. If the reason is not known, say
so. Get human approval before making an important design choice; record what
was chosen and its costs and benefits.

The project guide and README record the current owner-established direction
(one app with separate feature areas, SQLite, REST/JSON, and Flyway). These are
documented decisions, but no separate ADR files currently exist. Do not
retroactively invent rationale; future changes should follow the decision
change policy in the [project guide](../GuildOps_Project_Instructions.md).
