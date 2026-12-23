# Repo classification

Review date: **2026-12-23**. Visibility is the current GitHub visibility, not the eventual OSS target.

## Private nodes

| Repo | Visibility | Role |
|---|---|---|
| [la-passione](https://github.com/Data-Biz-AI-Consultancy/la-passione) | private | Hermes agents and agent CI/CD |
| [regia](https://github.com/Data-Biz-AI-Consultancy/regia) | private | Private operator monolith and Hetzner deploy. Formerly `nexus`. Owns CGE as an internal extension. |
| Den | not created | Private-machine GitOps controller |

## Utils

| Repo | Visibility | Role |
|---|---|---|
| [codice](https://github.com/Data-Biz-AI-Consultancy/codice) | public | Org architecture, ADRs, RFCs, contracts |
| skills | not created | Org-wide agent skills, after the CI contract is stable |

## Products

| Repo | Visibility | Notes |
|---|---|---|
| [DAPP](https://github.com/Data-Biz-AI-Consultancy/DAPP) | private | First product to become publish-only, then public |
| [ai-biz](https://github.com/Data-Biz-AI-Consultancy/ai-biz) | private | AI-first workspace Product. Private until a LICENSE is added. See [ADR 0008](../adr/0008-ai-biz-workspace-product.md) and [ADR 0009](../adr/0009-ai-biz-github-slug.md) |
| [cdb](https://github.com/Data-Biz-AI-Consultancy/cdb) | public | MIT. Closest current product to the GHCR contract |
| [InShort](https://github.com/Data-Biz-AI-Consultancy/InShort) | private | Agent-first newsletter API. Still builds on the Hetzner box |
| [LM-Artifacts](https://github.com/Data-Biz-AI-Consultancy/LM-Artifacts) | public | MIT. API/MCP-first artifact drive. No CI yet |
| [ravioli](https://github.com/Data-Biz-AI-Consultancy/ravioli) | public | Older local DWH / vibe-analytics. No LICENSE. Idle since mid-2026 |
| [MeetingMinds](https://github.com/Data-Biz-AI-Consultancy/MeetingMinds) | public | Local meeting assistant. No LICENSE. UI-first |
| [cdb-hub](https://github.com/Data-Biz-AI-Consultancy/cdb-hub) | private | Proprietary SaaS on CDB. Stays private for now |
| [famiglia-core](https://github.com/Data-Biz-AI-Consultancy/famiglia-core) | public | Apache-2.0. Older LangGraph Famiglia stack. Frozen |
| [lead-enricher](https://github.com/Data-Biz-AI-Consultancy/lead-enricher) | public, archived | MIT enrichment microservice |
| [cdb-lineage-sync](https://github.com/Data-Biz-AI-Consultancy/cdb-lineage-sync) | private, archived | MIT lineage helper. Could open later |

## Not products, nodes, or utils

| Repo | Visibility | Why it stays out of those classes |
|---|---|---|
| [databiz](https://github.com/Data-Biz-AI-Consultancy/databiz) | public | Consultancy website |
| [cdb-hub-docs](https://github.com/Data-Biz-AI-Consultancy/cdb-hub-docs) | public | Built docs hosting for CDB Hub |
| [famiglia-demo](https://github.com/Data-Biz-AI-Consultancy/famiglia-demo) | public | Demo/ops stack for the old Famiglia runtime |
| [mandamento](https://github.com/Data-Biz-AI-Consultancy/mandamento) | public | Empty stub |
| [famiglia-nobile](https://github.com/Data-Biz-AI-Consultancy/famiglia-nobile) | private | Empty stub |
| [Jager-Deployment](https://github.com/Data-Biz-AI-Consultancy/Jager-Deployment) | private, archived | Historical GitOps; moved to Regia |
| [cognee_customized](https://github.com/Data-Biz-AI-Consultancy/cognee_customized) | public | Unmodified Cognee fork, behind upstream |

## Classification rules

1. If a repo decides **where** a workload runs, it is a node.
2. If a repo builds a runnable service or library for agents/APIs, it is a product.
3. If a repo stores shared decisions or shared skills, it is Utils.
4. Sites, generated docs, demos, stubs, and archived leftovers stay in their own buckets until archived or deleted.
