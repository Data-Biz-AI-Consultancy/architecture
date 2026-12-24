# codice

The code of [Data Biz - AI Consultancy](https://github.com/Data-Biz-AI-Consultancy): org architecture, ADRs, RFCs, and deployment contracts.

This is a **Utils** repo. It documents how the organisation is structured and how that structure is allowed to change. It does not deploy services, hold host secrets, or publish product images.

## Why this repo exists

Data Biz grew as a set of loosely coupled GitHub repos: products, demos, a consultancy site, and a few private control planes. Deploy ownership, image publishing, and naming drifted (`Jager` / `Nexus`, `famiglia-core` / `la-passione`, DAPP deploying itself while the operator monolith still had a stale DAPP path).

This repo is the single place for:

- the target architecture
- the current-state review that motivated it
- RFCs for proposed changes
- architecture decision records (ADRs)
- the product CI/CD and controller contracts
- the phased rollout

An RFC is a proposal. An ADR is a ruling. If a later change contradicts a locked decision, open an RFC, then update the ADR here.

## Target model in one paragraph

Three **private nodes** decide where things run, each on its **host** class: **La Passione** on the private Hermes host, **Regia** on Hetzner machine(s) (target: a bigger Hetzner machine), and **Den** on the owner's private machine(s). Regia is the private operator monolith: n8n lives there as an operator extension, including the private CGE runtime. AI Biz Marketing owns the public CGE product surface; Buffer stays a channel adapter behind CGE. See [ADR 0011](adr/0011-cge-to-ai-biz-marketing.md). **Product** repos build headless-first services and publish versioned images to GHCR. **Utils** repos hold shared knowledge and, later, shared agent skills. Product repos do not deploy themselves. Nodes deploy products onto those hosts; Regia and Den pull pinned production images. DAPP host placement stays controller-chosen until OD-4 is decided.

## Source-tree rule

Whatever stays in Regia is private and proprietary to Data Biz. Operator JSON, personas, brand prompts, CRM lead prompts, and almost all non-markdown stay in Regia. Reusable public product documentation lives in AI Biz as markdown. AI Biz stays private until [OD-3](docs/open-decisions.md) chooses a LICENSE; the visibility flip is a later operator step. Satellite products keep their own reusable code: CDB specs go to `cdb`, the data plane stays in DAPP, and the newsletter stays in InShort. AI Biz is the home for reusable workspace-product documentation, not a dump of operator runtime files.

## Repo alignment

The three private nodes sit at the center. Product repos are satellites: people can use them, self-host them, and contribute to them. `cdb-hub` stays a private SaaS extension on `cdb`.

```mermaid
flowchart TB
  subgraph satellites ["Satellite products: use, self-host, contribute"]
    dapp["DAPP"]
    aiBiz["ai-biz"]
    cdb["cdb"]
    inshort["InShort"]
    lmArtifacts["LM-Artifacts"]
    ravioli["ravioli"]
    meetingMinds["MeetingMinds"]
    famigliaCore["famiglia-core"]
    leadEnricher["lead-enricher: archived"]
    cdbLineage["cdb-lineage-sync: archived"]
    cdbHub["cdb-hub: private SaaS on cdb"]
  end

  subgraph core ["Private nodes"]
    direction LR
    laPassione["la-passione"]
    regia["Regia"]
    den["Den: planned"]
  end

  subgraph aiBizMkt ["AI Biz Marketing"]
    cge["CGE product docs"]
  end

  subgraph regiaExt ["Regia extensions"]
    n8n["n8n / private CGE runtime"]
  end

  satellites -->|extend the private core| core
  aiBiz --> aiBizMkt
  regia --> regiaExt

  subgraph support ["Utils and other repos"]
    codice["codice"]
    skills["skills: planned"]
    databiz["databiz"]
    cdbHubDocs["cdb-hub-docs"]
    famigliaDemo["famiglia-demo"]
    mandamento["mandamento"]
    famigliaNobile["famiglia-nobile"]
    jagerDeployment["Jager-Deployment: archived"]
    cognee["cognee_customized"]
  end
```

Full inventory: [`docs/repo-classification.md`](docs/repo-classification.md). The same diagram is in [`docs/target-architecture.md`](docs/target-architecture.md).

![Target architecture](diagrams/target-architecture.png)

The editable source is [`diagrams/target-architecture.mmd`](diagrams/target-architecture.mmd). Vector and raster exports live in [`diagrams/`](diagrams/). GitHub also renders the Mermaid version in [`docs/target-architecture.md`](docs/target-architecture.md).

Two companion diagrams keep classification and relationships distinct:

- **Taxonomy** groups org assets: Nodes, Products, Utils, and Other. See [`diagrams/taxonomy.png`](diagrams/taxonomy.png).
- **Ontology** names the concepts and how they relate: Node, Product, Controller, Image, Release, Agent, API, GHCR, and Host. See [`diagrams/ontology.png`](diagrams/ontology.png).

Read both in [`docs/taxonomy-and-ontology.md`](docs/taxonomy-and-ontology.md).

## Start here

| Doc | What it covers |
|---|---|
| [docs/target-architecture.md](docs/target-architecture.md) | Nodes, hosts, products, utils, and how they connect |
| [docs/taxonomy-and-ontology.md](docs/taxonomy-and-ontology.md) | Asset classes, members, concepts, and relationships |
| [docs/current-state.md](docs/current-state.md) | Review of the org as of 2026-12-23 |
| [docs/repo-classification.md](docs/repo-classification.md) | Every current Data Biz repo and its class |
| [docs/ci-cd-contract.md](docs/ci-cd-contract.md) | Staging / production image policy and controller rules, including InShort GHCR packages |
| [docs/rollout.md](docs/rollout.md) | Phased migration plan |
| [docs/open-decisions.md](docs/open-decisions.md) | Decisions still TBD |
| [rfc/](rfc/) | Proposed changes |
| [adr/](adr/) | Locked decisions |

## Repo classes

- **Private nodes:** `la-passione`, `Regia`, `Den` (to be created)
- **Utils:** this repo, later `skills`
- **Products:** DAPP first, then CDB, InShort, LM-Artifacts, AI Biz, and the rest of the runnable services. InShort stays a satellite product. The locked target is publish-only GHCR images, with Regia deploying the hosted instance onto the current Fedora Hetzner box. See [ADR 0010](adr/0010-inshort-publish-and-regia-host.md). Implementation is in progress.

Utils repos stay out of the product GHCR staging/release contract unless a later util becomes a real runtime tool.

## Visibility

This repository is **public**. It documents hosts, runners, and deploy ownership by design.

## CI

Pushes and pull requests run a Markdown lint check. Pull requests can merge only after that check passes.

## Status

Phase 0 of the rollout: decisions are recorded. Implementation of Den, the DAPP publish-only split, and the Regia operator-monolith refactor has not started.

Review date: **2026-12-23**.
