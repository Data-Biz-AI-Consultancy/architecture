# ADR 0007: The operator monolith is named Regia

- Status: Accepted
- Date: 2026-12-23
- Related: [RFC 0001](../rfc/0001-nexus-rename-regia.md), [OD-2](../docs/open-decisions.md)

## Context

[ADR 0006](0006-nexus-operator-monolith.md) recorded the private operator monolith under the temporary name Nexus. [OD-2](../docs/open-decisions.md) left the real name for a separate discussion. `Command Center` was only a placeholder.

## Decision

- The private operator monolith is named **Regia**.
- The GitHub slug is `regia`.
- Spoken set: **La Passione / La Regia / Den**.
- `Command Center` is unused.
- Rename the GitHub repository from `nexus` to `regia` after this decision lands. GitHub keeps the old URL as a redirect.
- Runtime hostname `nexus.databizaitech.com`, GHCR `jager`, compose `jager-main`, and Docker network `jager_network` stay until a later production cutover.

## Consequences

- Living codice docs use **Regia** as the current node name.
- Docs may still mention Nexus and Jager as continuity names until the runtime cutover.
- ADR 0006 remains the monolith and CGE decision. This ADR records the name.
