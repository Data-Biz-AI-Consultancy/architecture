# RFCs

RFCs are proposed changes to the Data Biz code: architecture, contracts, repo classes, or deploy ownership.

| Kind | Meaning |
|---|---|
| RFC | A proposal, still open for argument |
| ADR | A decision that has been accepted |

## Flow

1. Open an RFC in this directory.
2. Discuss it in a pull request.
3. If accepted, add or update an ADR and the affected docs.
4. If rejected, close the RFC and leave the current ADRs unchanged.

Accepted decisions move to [`adr/`](../adr/). [ADR 0006](../adr/0006-nexus-operator-monolith.md) records that Regia is the private operator monolith. [ADR 0007](../adr/0007-regia-operator-monolith-name.md) records the name and the GitHub slug `Regia`. [ADR 0008](../adr/0008-ai-biz-workspace-product.md) records AI Biz as a workspace Product. [ADR 0009](../adr/0009-ai-biz-github-slug.md) records the GitHub slug `ai-biz`. [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md) records that InShort is a publish-only product and that Regia hosts the instance. [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md) records that the public CGE product surface is AI Biz Marketing and that private CGE runtime stays in Regia.

## RFC index

| RFC | Title | Status |
|---|---|---|
| [0001](0001-nexus-rename-regia.md) | Name the operator monolith Regia | Accepted |
| [0002](0002-ai-biz-workspace.md) | Propose the AI-first workspace product AI Biz | Accepted |
