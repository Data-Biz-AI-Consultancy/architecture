# Target architecture

Three private nodes own **where things run**. Product repos own **what gets built**. Utils repos own **shared knowledge and agent assets**.

```mermaid
flowchart TB
  subgraph utils ["Utils repos"]
    architecture["architecture"]
    skills["skills"]
  end

  subgraph nodes ["Private nodes"]
    laPassione["La Passione"]
    nexus["Nexus"]
    den["Den"]
  end

  subgraph products ["Product repos"]
    dapp["DAPP"]
    cdb["cdb"]
    inshort["InShort"]
    otherProducts["Other products"]
  end

  subgraph ghcr ["GHCR"]
    staging["staging / sha"]
    production["vX.Y.Z / production"]
  end

  architecture -.->|conventions| nodes
  architecture -.->|conventions| products
  skills -.->|shared agent skills| laPassione
  skills -.->|shared agent skills| products

  dapp -->|PR merge| staging
  cdb -->|PR merge| staging
  inshort -->|PR merge| staging
  otherProducts -->|PR merge| staging

  dapp -->|manual semantic release| production
  cdb -->|manual semantic release| production
  inshort -->|manual semantic release| production
  otherProducts -->|manual semantic release| production

  nexus -->|pull pinned prod images| production
  den -->|pull pinned prod images| production
  laPassione -->|Hermes runtime| production

  laPassione -->|HTTP API| dapp
  nexus -->|HTTP API| dapp
  den -->|HTTP API| dapp
```

## Private nodes

### La Passione

Repo: [la-passione](https://github.com/Data-Biz-AI-Consultancy/la-passione)

- Always private
- Owns Hermes agents and their CI/CD
- Deploys the Hermes runtime, not product images
- Consumes products over HTTP, starting with DAPP

Today it is a thin wrapper around `nousresearch/hermes-agent`. Merges to `main` semantic-release and SSH-deploy. Live agent profiles sit on the host volume, not in git.

### Nexus

Repo: [nexus](https://github.com/Data-Biz-AI-Consultancy/nexus)

- Always private
- Owns CI/CD onto the bigger Hetzner machine
- Pulls pinned production images from product repos
- Keeps n8n as a Nexus-owned runtime until a later product split
- Rename to Core is deferred

Today it still mixes n8n product code, leftover `jager_*` names, a stale DAPP deploy path, and CDB leftovers.

### Den

Repo: to be created (`Den` or `The-Den`)

- Always private
- Same job as Nexus, scoped to private machine(s)
- Takes the CI/CD and secrets currently in the DAPP release workflow
- First deployed product: DAPP, pulled from GHCR

DAPP remains the headless data-plane product. Den is the private deploy controller.

## Product repos

Default for every runnable product that is not one of the three nodes:

- Open source later. Current private repos stay private until a later cleanup pass.
- Headless-first: agents consume HTTP/OpenAPI first; any UI is optional.
- Same release contract:
  - PR merge to `main` publishes `ghcr.io/data-biz-ai-consultancy/<repo>:staging` and `:sha-*`
  - Manual semantic release publishes `:vX.Y.Z` and `:production`
  - Product repos do not deploy themselves
- Nexus and Den pin `:vX.Y.Z`, never a floating `:production` tag

DAPP is the first product to follow this split: public image publisher, no self-hosted deploy.

Primary consumers, in order:

1. Hermes agents on La Passione
2. Nexus APIs / n8n
3. Den-hosted local APIs

## Utils repos

Utils publish documents and skill packages. They do not own hosts, runners, or production secrets.

### architecture (this repo)

Org map, ADRs, image policy, classification, and deploy ownership.

### skills (later)

Org-wide coding-agent and Hermes operator skills: shared release contract, Den deploy, Nexus deploy, cross-repo consumption rules.

Skill ownership:

- Product-specific runbooks stay in the product repo under `.agents/skills/`
- Shared skills move to `skills`
- Runtime Hermes skill packages stay in DAPP lake storage under `hermes/{instance}/skills/`

These are not Utils: `databiz`, `cdb-hub-docs`, `famiglia-demo`, Nexus n8n workflows.

## Runtime split

```mermaid
flowchart LR
  hermes["La Passione / Hermes"]
  hetzner["Nexus on Hetzner"]
  privateDen["Den on private machines"]
  dappApi["DAPP HTTP API"]

  hermes --> dappApi
  hetzner --> dappApi
  privateDen --> dappApi
```

Open placement question: whether Hetzner also runs a hosted DAPP instance, or DAPP lives only on Den. Until that is decided, product images stay environment-agnostic and the controller chooses the host.

## Taxonomy and ontology

The diagram above is the runtime overview. Two companion diagrams keep grouping and relationships separate:

- [Taxonomy](taxonomy-and-ontology.md#taxonomy) shows the classification hierarchy: Organization → Nodes / Products / Utils / Other, with members under each class. Source: [`diagrams/taxonomy.mmd`](../diagrams/taxonomy.mmd).
- [Ontology](taxonomy-and-ontology.md#ontology) shows concepts and relationships: Node, Product, Utils, Image, Release, Controller, Agent, API, GHCR, and Host. Source: [`diagrams/ontology.mmd`](../diagrams/ontology.mmd).

Taxonomy answers what kinds of assets exist. Ontology answers what those things are and how they relate. Neither diagram changes the locked model on this page.
