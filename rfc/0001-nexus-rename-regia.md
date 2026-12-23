# RFC 0001: Name the operator monolith Regia

- Status: Accepted
- Date: 2026-12-23
- Related: [OD-2](../docs/open-decisions.md), [ADR 0004](../adr/0004-oss-and-rename-deferred.md), [ADR 0006](../adr/0006-nexus-operator-monolith.md)

## Summary

Name the private operator monolith **Regia**. Open the rename window that ADR 0004 deferred. Rename the GitHub repository from `nexus` to `regia` after this RFC is accepted and the ADRs are updated.

## Context

[ADR 0006](../adr/0006-nexus-operator-monolith.md) records that `nexus` is the private operator monolith. The name is temporary. `Command Center` is only a placeholder. [OD-2](../docs/open-decisions.md) left the real name for a separate discussion.

[ADR 0004](../adr/0004-oss-and-rename-deferred.md) kept the current name during the controller refactor so identity work would not mix with deploy work. The naming discussion has now happened. The chosen name is **Regia**.

**Regia** means direction of a play, film, or broadcast, and the function that runs the show. Spoken set: **La Passione / La Regia / Den**. The GitHub slug is `Regia`.

This proposal does not change the monolith decision. CGE stays inside the node. Satellite products stay separate. La Passione and Den stay separate private nodes.

## Proposal

If this RFC is accepted:

1. Close OD-2. The private operator monolith is named **Regia**.
2. Leave `Command Center` unused.
3. Amend ADR 0004 so the Nexus rename is no longer deferred. OSS cleanup stays deferred.
4. Amend ADR 0006 so the node is **Regia**, formerly Nexus and Jager.
5. Rename the GitHub repository `Data-Biz-AI-Consultancy/nexus` to `regia`. GitHub keeps the old URL as a redirect.
6. Update codice docs, diagrams, and classification tables that still say Nexus as the current node name.

## Rename window

The rename window covers the public node name and the GitHub repository.

These live runtime names stay on a later production cutover, because production still uses them:

- hostname `nexus.databizaitech.com`
- GHCR package `jager`
- compose project `jager-main`
- Docker network `jager_network`

A GitHub rename does not move those names. The cutover needs its own plan, smoke tests, and secret or DNS changes.

Until that cutover, docs may mention Nexus and Jager as continuity names.

## Out of scope

- OD-1, OD-3, OD-4, OD-5, and OD-6
- Phase 3 operator-monolith refactor
- CGE placement
- Product repo visibility
- Runtime hostname, GHCR, compose, and network rename

## Alternatives considered

- Keep **Nexus**: already in use, but it still reads as a hub that pulls products inward.
- **Command Center**: clear operator language, still only a placeholder, and it sounds like this node commands the satellites.
- **Comando**: Italian headquarters reading, with an English slang collision.
- **Cabina di Regia**: closer to a control room, longer as a repo slug.
- **Ufficio**, **Officina**, **Studiolo**: valid noir or workshop names, not chosen.

## Acceptance

Accepted on 2026-12-23. See [ADR 0007](../adr/0007-regia-operator-monolith-name.md). The GitHub rename happens after those ADR updates land. On 2026-12-24 the GitHub slug casing became `Regia`.
