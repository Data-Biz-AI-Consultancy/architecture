# Taxonomy and ontology

Two views of the same locked model. They answer different questions.

| View | Question | Diagram |
|---|---|---|
| Taxonomy | What kinds of assets exist, and how are they grouped? | [diagrams/taxonomy.svg](../diagrams/taxonomy.svg) |
| Ontology | What are those things, and how do they relate? | [diagrams/ontology.svg](../diagrams/ontology.svg) |

The runtime overview stays in [target-architecture.md](target-architecture.md). Repo inventory stays in [repo-classification.md](repo-classification.md).

## Taxonomy

Taxonomy is the classification hierarchy. It shows classes and members. It does not show deploy, publish, or consume arrows.

![Data Biz taxonomy](../diagrams/taxonomy.png)

```mermaid
flowchart TB
  org["Organization: Data Biz"]
  org --> nodes["Nodes"]
  org --> products["Products"]
  org --> utils["Utils"]
  org --> other["Other"]

  nodes --> laPassione["La Passione"]
  nodes --> regia["Regia"]
  nodes --> den["Den"]

  products --> dataPlane["Data plane: DAPP"]
  products --> workspace["Workspace: AI Biz, Marketing CGE product docs"]
  products --> crm["CRM: cdb, cdb-hub"]
  products --> agentFacing["Agent-facing: InShort, LM-Artifacts"]
  products --> stale["Older / stale: ravioli, MeetingMinds, famiglia-core, lead-enricher, cdb-lineage-sync"]

  utils --> codice["codice"]
  utils --> skills["skills"]

  other --> site["databiz"]
  other --> docsHost["cdb-hub-docs"]
  other --> demo["famiglia-demo"]
  other --> stubs["mandamento, famiglia-nobile"]
  other --> leftovers["Jager-Deployment, cognee_customized"]
```

- **Nodes** own where things run: La Passione (Hermes agents + agent CI/CD), Regia (private operator monolith), Den (private-machine GitOps; not created yet).
- **Products** own what gets built. Headless-first. They publish GHCR images and do not deploy themselves. AI Biz is the workspace Product in `ai-biz`. Marketing owns the public CGE product surface. InShort stays a satellite product. The locked target is that Regia deploys the hosted instance from pinned GHCR images. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md) and [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md).
- **Utils** own shared knowledge: this `codice` repo, later `skills`.
- **Other** holds the consultancy site, docs hosting, demo, stubs, and archived leftovers.

## Ontology

Ontology is the concept model. Types such as Node, Product, Utils, Image, Release, Controller, Agent, API, GHCR, and Host, plus the relationships among them.

![Data Biz ontology](../diagrams/ontology.png)

```mermaid
flowchart LR
  Utils -->|documents| Node
  Utils -->|documents| Product
  Host -->|hosts| Node
  Controller -->|is a| Node
  Controller -->|deploys| Product
  Controller -->|pins| Release
  Product -->|publishes| Image
  Product -->|exposes| API
  Release -->|identifies| Image
  Image -->|stored in| GHCR
  Agent -->|consumes| API
  LaPassione["La Passione"] -->|is a| Node
  LaPassione -->|runs| Agent
  Regia -->|is a| Controller
  Den -->|is a| Controller
  DAPP -->|is a| Product
  AIBiz["AI Biz"] -->|is a| Product
```

Locked relationships to keep in view:

- Private nodes decide where workloads run. Regia and Den are Controllers: they deploy products by pulling pinned GHCR images. Regia is also the private operator monolith; n8n is an internal extension and keeps the private CGE runtime. AI Biz Marketing owns the public CGE product surface. Buffer stays a channel adapter behind CGE. La Passione is a Node that runs Hermes agents; it is not a product controller.
- Products publish images. PR merge publishes `:staging` and `:sha-*`. Manual semantic release publishes `:vX.Y.Z` and `:production`. Controllers pin `:vX.Y.Z`.
- DAPP is the headless data-plane product. Den will deploy DAPP by pulling GHCR.
- AI Biz is the workspace Product in `ai-biz`. Marketing owns the public CGE product surface. Private CGE runtime stays in Regia. Regia deploys the personal instance on Hetzner by pulling a pinned GHCR image. See [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md).
- Source-tree rule: whatever stays in Regia is private and proprietary to Data Biz. Operator JSON, personas, brand prompts, CRM lead prompts, and almost all non-markdown stay in Regia. Reusable public product documentation lives in AI Biz as markdown. AI Biz stays private until [OD-3](open-decisions.md) chooses a LICENSE; the visibility flip is a later operator step. Satellite products keep their own reusable code: CDB specs go to `cdb`, the data plane stays in DAPP, and the newsletter stays in InShort. AI Biz is the home for reusable workspace-product documentation, not a dump of operator runtime files.
- InShort is a satellite Product. Regia deploys the hosted instance onto the current Fedora x64 box by pulling pinned `:vX.Y.Z` images. CAX11 is retired after cutover. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md). Implementation is in progress.
- Primary consumers are Hermes agents first, then Regia and Den APIs.
- Utils document nodes and products. They do not own hosts, runners, or production secrets.
