# ADR 0006: Nexus is the private operator monolith

- Status: Accepted
- Date: 2026-12-23

## Context

Nexus, formerly Jager, already holds n8n workflows, including CGE content generation for LinkedIn and Substack. The earlier controller model treated Nexus as GitOps only. CGE is middleware between Hermes and Buffer. Putting every product inside Nexus would collapse the satellite model.

## Decision

- `nexus` is the private operator monolith. The name is temporary. `Command Center` is only a placeholder. The real name needs a separate discussion.
- The monolith owns the private operator stack: Hermes-facing ops, CGE, n8n, and Hetzner deploy of that stack.
- CGE lives inside the monolith as an extension. It is not a satellite product repo unless a later decision makes CGE self-hostable for others.
- Satellite products stay separate repos. People can use them, self-host them, and contribute to them.
- The monolith consumes satellite products over HTTP or by pulling GHCR images. It does not absorb CDB, DAPP, InShort, or the other products.
- La Passione and Den remain separate private nodes.

## Consequences

- Extracting CGE from the current Nexus n8n workflows means moving it into a first-class extension of the monolith, not into a new product repo.
- Docs may say `nexus` or a temporary label. They must not treat `Command Center` as the chosen name.
- ADR 0001 still holds: nodes, products, and utils remain separate classes.
