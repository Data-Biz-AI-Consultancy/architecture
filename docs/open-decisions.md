# Open decisions

These items were left TBD on 2026-12-23. Do not treat a guess in another repo as the decision.

| ID | Decision | Options / notes |
|---|---|---|
| OD-1 | Den repo name | `Den` or `The-Den` |
| OD-3 | Default OSS license | TBD before visibility changes. Org default stays open. InShort license is MIT and does not close this default. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md) |
| OD-4 | Hosted DAPP placement | Hetzner also runs DAPP, or DAPP lives only on Den |
| OD-5 | `skills` visibility | Private at first, or public for non-secret operator skills |
| OD-6 | OSS timing for current private products | Deferred for remaining current private products. InShort MIT license is decided. The InShort GitHub visibility flip is a later operator step. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md) |
| OD-10 | Proton Mail Bridge placement for the Hetzner AI Biz instance | Sidecar on the Hetzner host, or a private tunnel to a Bridge that stays on loopback |

## Closed

| ID | Decision | Resolution |
|---|---|---|
| OD-2 | Operator monolith rename target | Closed: the node is named **Regia**. GitHub slug `Regia`. Runtime `jager_*` names and hostname `nexus.databizaitech.com` stay until a later production cutover. See [ADR 0007](../adr/0007-regia-operator-monolith-name.md). |
| OD-7 | `codice` visibility | Closed: `codice` is public. It documents hosts, runners, and deploy ownership by design. See [ADR 0005](../adr/0005-codice-repo.md). |
| OD-8 | CGE placement | Closed: the public CGE product surface is AI Biz Marketing; private CGE runtime stays in Regia. Buffer stays a channel adapter behind CGE. See [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md). |
| OD-9 | AI Biz GitHub slug | Closed: the product name is **AI Biz**. GitHub slug `ai-biz`. Repository [Data-Biz-AI-Consultancy/ai-biz](https://github.com/Data-Biz-AI-Consultancy/ai-biz). See [ADR 0009](../adr/0009-ai-biz-github-slug.md). |
| OD-11 | InShort OSS license | Closed: InShort is MIT. Org-wide default remains [OD-3](open-decisions.md). GitHub visibility flip is a later operator step. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md). |

When an open decision is closed, add an ADR and update this table.
