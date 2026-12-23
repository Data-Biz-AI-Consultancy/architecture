# ADR 0004: OSS cleanup is deferred; runtime rename stays later

- Status: Accepted
- Date: 2026-12-23
- Amended: 2026-12-23 and 2026-12-24 by [ADR 0007](0007-regia-operator-monolith-name.md)

## Context

The long-term default is open source for non-node repos. Current private products and licenses are not ready to change in the first migration wave. The operator-monolith name is now decided. Runtime `jager_*` names and the live hostname still need a production cutover.

## Decision

- Current private repos stay private until a later OSS cleanup pass.
- OSS-by-default applies to new non-node repos and to that later cleanup.
- The public node name is **Regia**. See [ADR 0007](0007-regia-operator-monolith-name.md).
- The GitHub repository is `Regia`, formerly `regia` and `nexus`. See [ADR 0007](0007-regia-operator-monolith-name.md).
- Runtime `jager_*` names, GHCR `jager`, and hostname `nexus.databizaitech.com` stay until a dedicated production cutover.

## Consequences

- DAPP becoming public is an explicit later step of ADR 0002, not an immediate visibility flip on day one of Phase 1.
- Docs may still mention Jager continuity names until the runtime cutover.
