# ADR 0006: Regia is the private operator monolith

- Status: Accepted
- Date: 2026-12-23
- Amended: 2026-12-23 by [ADR 0007](0007-regia-operator-monolith-name.md)

## Context

The operator monolith, formerly Jager and then Nexus, already holds n8n workflows, including CGE content generation for LinkedIn and Substack. The earlier controller model treated this node as GitOps only. CGE is middleware between Hermes and Buffer. Putting every product inside the monolith would collapse the satellite model.

## Decision

- **Regia** is the private operator monolith. Formerly Nexus and Jager. See [ADR 0007](0007-regia-operator-monolith-name.md).
- The monolith owns the private operator stack: Hermes-facing ops, CGE, n8n, and Hetzner deploy of that stack.
- CGE lives inside the monolith as an extension. It is not a satellite product repo unless a later decision makes CGE self-hostable for others.
- Satellite products stay separate repos. People can use them, self-host them, and contribute to them.
- The monolith consumes satellite products over HTTP or by pulling GHCR images. It does not absorb CDB, DAPP, InShort, or the other products.
- La Passione and Den remain separate private nodes.

## Consequences

- Extracting CGE from the current n8n workflows means moving it into a first-class extension of the monolith, not into a new product repo.
- Docs may mention Nexus or Jager as continuity names until the runtime cutover.
- ADR 0001 still holds: nodes, products, and utils remain separate classes.
