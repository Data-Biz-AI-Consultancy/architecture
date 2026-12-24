# ADR 0006: Regia is the private operator monolith

- Status: Accepted
- Date: 2026-12-23
- Amended: 2026-12-23 by [ADR 0007](0007-regia-operator-monolith-name.md); 2026-12-24 by [ADR 0011](0011-cge-to-ai-biz-marketing.md)

## Context

The operator monolith, formerly Jager and then Nexus, already holds n8n workflows, including CGE content generation for LinkedIn and Substack. The earlier controller model treated this node as GitOps only. CGE is middleware between Hermes and Buffer. Putting every product inside the monolith would collapse the satellite model.

This ADR originally placed CGE inside the monolith. [ADR 0011](0011-cge-to-ai-biz-marketing.md) later moved CGE into AI Biz Marketing. The historical context stays.

## Decision

- **Regia** is the private operator monolith. Formerly Nexus and Jager. See [ADR 0007](0007-regia-operator-monolith-name.md).
- The monolith owns the private operator stack: Hermes-facing ops, n8n, and Hetzner deploy of that stack.
- Regia no longer owns CGE. CGE lives in AI Biz Marketing. See [ADR 0011](0011-cge-to-ai-biz-marketing.md). Buffer stays a channel adapter behind CGE.
- Satellite products stay separate repos. People can use them, self-host them, and contribute to them.
- The monolith consumes satellite products over HTTP or by pulling GHCR images. It does not absorb CDB, DAPP, InShort, AI Biz, or the other products.
- La Passione and Den remain separate private nodes.

## Consequences

- Extracting CGE from the current n8n workflows moves reusable CGE material into AI Biz Marketing. See [ADR 0011](0011-cge-to-ai-biz-marketing.md). Until AI Biz exposes CGE over HTTP or MCP, Regia n8n may still execute those workflows as a temporary runtime.
- Docs may mention Nexus or Jager as continuity names until the runtime cutover.
- ADR 0001 still holds: nodes, products, and utils remain separate classes.
