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
  nodes --> nexus["Nexus"]
  nodes --> den["Den"]

  products --> dataPlane["Data plane: DAPP"]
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

- **Nodes** own where things run: La Passione (Hermes agents + agent CI/CD), Nexus (private operator monolith; temporary name), Den (private-machine GitOps; not created yet).
- **Products** own what gets built. Headless-first. They publish GHCR images and do not deploy themselves.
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
  Nexus -->|is a| Controller
  Den -->|is a| Controller
  DAPP -->|is a| Product
```

Locked relationships to keep in view:

- Private nodes decide where workloads run. Nexus and Den are Controllers: they deploy products by pulling pinned GHCR images. Nexus is also the private operator monolith; CGE is an internal extension, not a Product. The Nexus name is temporary. La Passione is a Node that runs Hermes agents; it is not a product controller.
- Products publish images. PR merge publishes `:staging` and `:sha-*`. Manual semantic release publishes `:vX.Y.Z` and `:production`. Controllers pin `:vX.Y.Z`.
- DAPP is the headless data-plane product. Den will deploy DAPP by pulling GHCR.
- Primary consumers are Hermes agents first, then Nexus and Den APIs.
- Utils document nodes and products. They do not own hosts, runners, or production secrets.
