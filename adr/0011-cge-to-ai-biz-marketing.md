# ADR 0011: CGE product surface is AI Biz Marketing; private runtime stays in Regia

- Status: Accepted
- Date: 2026-12-24
- Amended: 2026-12-24
- Related: [ADR 0001](0001-repo-classes.md), [ADR 0006](0006-nexus-operator-monolith.md), [ADR 0007](0007-regia-operator-monolith-name.md), [ADR 0008](0008-ai-biz-workspace-product.md), [ADR 0009](0009-ai-biz-github-slug.md), [RFC 0002](../rfc/0002-ai-biz-workspace.md), [OD-3](../docs/open-decisions.md), [OD-8](../docs/open-decisions.md)

## Context

[ADR 0006](0006-nexus-operator-monolith.md) kept CGE inside the private operator monolith as middleware between Hermes and Buffer. [ADR 0008](0008-ai-biz-workspace-product.md) then made AI Biz the workspace Product, with Marketing talking to CGE as an external Regia extension. [OD-8](../docs/open-decisions.md) recorded that placement.

Reusable workspace-product documentation belongs in AI Biz, including the public CGE product surface. Whatever stays in Regia is private and proprietary to Data Biz. Operator JSON, personas, brand prompts, CRM lead prompts, and almost all non-markdown stay in Regia. Reusable public product documentation lives in AI Biz as markdown. Satellite products keep their own reusable code: CDB specs stay with `cdb`, the data plane stays in DAPP, and the newsletter stays in InShort. AI Biz is the home for reusable workspace-product documentation, not a dump of operator runtime files. AI Biz remains private until a LICENSE is added. See [OD-3](../docs/open-decisions.md). The visibility flip is a later operator step.

The first landing of this ADR moved CGE workflow JSON, the Giusy persona, brand prompts, and CRM lead prompts into AI Biz. Those files are operator-specific and stay private.

## Decision

- AI Biz Marketing owns the public CGE product abstraction. The `ai-biz` tree holds markdown product documentation for that surface.
- Buffer stays a channel adapter behind CGE. Other channel adapters may sit behind CGE later.
- Private CGE runtime stays in Regia: n8n workflow JSON, the Giusy persona, and brand/marketing prompts.
- CRM lead prompts stay in Regia. They are operator-specific.
- Almost all non-markdown stays in Regia. AI Biz public reuse is markdown product documentation.
- Regia stays the private operator monolith. It keeps GitOps, n8n, secrets, Hetzner deploy of the operator stack and hosted product instances, and the private CGE runtime.
- Later, AI Biz may expose CGE over HTTP or MCP without publishing those private operator files. Until that surface exists, Regia n8n remains the CGE runtime.
- AI Biz stays private until [OD-3](../docs/open-decisions.md) closes and a LICENSE is added. Public reuse is the destination. The visibility flip stays later.
- CDB, DAPP, and InShort stay in their current classes. Their reusable code stays in those product repos.

## Consequences

- [ADR 0006](0006-nexus-operator-monolith.md) is amended: Regia remains the private operator monolith and keeps the private CGE runtime.
- [ADR 0008](0008-ai-biz-workspace-product.md) is amended: Marketing owns the public CGE product surface inside AI Biz. Private runtime stays in Regia until HTTP/MCP exists.
- [OD-8](../docs/open-decisions.md) is closed: the public CGE product surface is AI Biz Marketing; private CGE runtime stays in Regia. Buffer stays a channel adapter behind CGE.
- Living codice docs record the source-tree rule: Regia source is private and proprietary; operator JSON, personas, brand prompts, and almost all non-markdown stay in Regia; reusable workspace-product markdown lives in AI Biz.
- Implementation of the source-tree split is a later Regia and AI Biz change. Codice records the node-boundary first.
