# ADR 0011: CGE moves into AI Biz Marketing

- Status: Accepted
- Date: 2026-12-24
- Related: [ADR 0001](0001-repo-classes.md), [ADR 0006](0006-nexus-operator-monolith.md), [ADR 0007](0007-regia-operator-monolith-name.md), [ADR 0008](0008-ai-biz-workspace-product.md), [ADR 0009](0009-ai-biz-github-slug.md), [RFC 0002](../rfc/0002-ai-biz-workspace.md), [OD-3](../docs/open-decisions.md), [OD-8](../docs/open-decisions.md)

## Context

[ADR 0006](0006-nexus-operator-monolith.md) kept CGE inside the private operator monolith as middleware between Hermes and Buffer. [ADR 0008](0008-ai-biz-workspace-product.md) then made AI Biz the workspace Product, with Marketing talking to CGE as an external Regia extension. [OD-8](../docs/open-decisions.md) recorded that placement.

Reusable workspace-product code belongs in AI Biz, including CGE. Whatever stays in Regia is private and proprietary to Data Biz. Whatever others can reuse moves to AI Biz for public use. Satellite products keep their own reusable code: CDB specs stay with `cdb`, the data plane stays in DAPP, and the newsletter stays in InShort. AI Biz is the home for reusable workspace-product material, not a dump of every other product. AI Biz remains private until a LICENSE is added. See [OD-3](../docs/open-decisions.md). The visibility flip is a later operator step.

## Decision

- CGE moves from Regia into AI Biz Marketing. Marketing owns CGE inside the `ai-biz` Product repository.
- Buffer stays a channel adapter behind CGE. Other channel adapters may sit behind CGE later.
- Regia stays the private operator monolith. It no longer owns CGE. It keeps GitOps, n8n, secrets, and Hetzner deploy of the operator stack and hosted product instances.
- During the move, Regia n8n may still execute CGE workflows as a temporary runtime until AI Biz exposes CGE over HTTP or MCP. The source of truth for reusable CGE material is AI Biz.
- AI Biz stays private until [OD-3](../docs/open-decisions.md) closes and a LICENSE is added. Public reuse is the destination. The visibility flip stays later.
- CDB, DAPP, and InShort stay in their current classes. Their reusable code stays in those product repos.

## Consequences

- [ADR 0006](0006-nexus-operator-monolith.md) is amended: Regia remains the private operator monolith and no longer owns CGE.
- [ADR 0008](0008-ai-biz-workspace-product.md) is amended: Marketing owns CGE inside AI Biz. AI Biz no longer merely consumes CGE as an external Regia extension.
- [OD-8](../docs/open-decisions.md) is closed: CGE placement is AI Biz Marketing.
- Living codice docs record the source-tree rule: Regia source is private and proprietary; reusable workspace-product code lives in AI Biz.
- Implementation of the source move is a later Regia and AI Biz change. Codice records the node-boundary first.
