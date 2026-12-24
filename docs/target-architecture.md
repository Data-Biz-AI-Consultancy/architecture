# Target architecture

Three private nodes own **where things run**. Those nodes run on **hosts** (machines). Product repos own **what gets built**. Utils repos own **shared knowledge and agent assets**.

## Repo alignment

The three private nodes sit at the center. Product repos are satellites: people can use them, self-host them, and contribute to them. `cdb-hub` stays a private SaaS extension on `cdb`. Utils and other repos sit outside that core/satellite model.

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

Inventory and visibility live in [repo-classification.md](repo-classification.md). Source: [`diagrams/repo-alignment.mmd`](../diagrams/repo-alignment.mmd).

## Runtime overview

```mermaid
flowchart TB
  subgraph utils ["Utils repos"]
    codice["codice"]
    skills["skills"]
  end

  subgraph nodes ["Private nodes"]
    laPassione["La Passione"]
    regia["Regia: operator monolith"]
    den["Den"]
  end

  subgraph hosts ["Hosts / machines"]
    hermesHost["private Hermes host"]
    hetznerMachines["Hetzner machine(s)"]
    privateMachines["private machine(s)"]
    dappPlace["DAPP placement: controller-chosen / TBD"]
  end

  subgraph products ["Product repos"]
    dapp["DAPP"]
    aiBiz["ai-biz"]
    cdb["cdb"]
    inshort["InShort"]
    otherProducts["Other products"]
  end

  subgraph ghcr ["GHCR"]
    staging["staging / sha"]
    production["vX.Y.Z / production"]
  end

  codice -.->|conventions| nodes
  codice -.->|conventions| products
  skills -.->|shared agent skills| laPassione
  skills -.->|shared agent skills| products

  dapp -->|PR merge| staging
  aiBiz -->|PR merge| staging
  cdb -->|PR merge| staging
  inshort -->|PR merge| staging
  otherProducts -->|PR merge| staging

  dapp -->|manual semantic release| production
  aiBiz -->|manual semantic release| production
  cdb -->|manual semantic release| production
  inshort -->|manual semantic release| production
  otherProducts -->|manual semantic release| production

  regia -->|pull pinned prod images| production
  den -->|pull pinned prod images| production
  laPassione -->|Hermes runtime| production

  hermesHost -->|hosts| laPassione
  hetznerMachines -->|hosts| regia
  privateMachines -->|hosts| den

  laPassione -->|deploys Hermes| hermesHost
  regia -->|deploys products| hetznerMachines
  den -->|deploys products| privateMachines

  den -.->|OD-4| dappPlace
  regia -.->|OD-4| dappPlace

  laPassione -->|HTTP API| dapp
  regia -->|HTTP API| dapp
  den -->|HTTP API| dapp
```

## Private nodes

Nodes run on hosts. Controllers deploy products onto those hosts by pulling pinned GHCR images.

### La Passione

Repo: [la-passione](https://github.com/Data-Biz-AI-Consultancy/la-passione)

- Always private
- Owns Hermes agents and their CI/CD
- Deploys the Hermes runtime, not product images
- Consumes products over HTTP, starting with DAPP
- Runs on the private Hermes host

Today it is a thin wrapper around `nousresearch/hermes-agent`. Merges to `main` semantic-release and SSH-deploy onto that private Linux host. The exact machine name is not documented. Live agent profiles sit on the host volume, not in git.

### Regia

Repo: [Regia](https://github.com/Data-Biz-AI-Consultancy/Regia)

Formerly `nexus`. GitHub keeps the old URLs as redirects.

- Always private
- Private operator monolith, not only a GitOps controller
- Owns the private operator stack: Hermes-facing ops, n8n, and CI/CD onto Hetzner machine(s)
- Pulls pinned production images from satellite product repos and calls their APIs
- Does not absorb satellite products such as CDB, DAPP, InShort, or AI Biz
- Owns the private CGE runtime: n8n workflow JSON, Giusy, and brand prompts. AI Biz Marketing owns the public CGE product surface. See [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md).

CGE sits between Hermes and Buffer. AI Biz Marketing owns the public product surface. Private runtime stays in Regia. Buffer stays a channel adapter behind CGE:

```mermaid
flowchart LR
  hermes["La Passione / Hermes"]
  marketing["AI Biz Marketing"]
  cge["CGE"]
  buffer["Buffer"]
  regiaMono["Regia"]

  hermes -->|request content| marketing
  marketing -->|owns| cge
  regiaMono -->|optional schedule trigger| cge
  cge -->|publish or queue| buffer
```

Target placement is a bigger Hetzner machine. That machine is not standing yet. Today Regia still runs on the current Hetzner 4GB Fedora box (runner `hetzner-fsn1`), and it still mixes n8n product code, leftover `jager_*` names, a stale DAPP deploy path, and CDB leftovers. Private CGE runtime stays in Regia n8n until AI Biz exposes CGE over HTTP or MCP. See [ADR 0006](../adr/0006-nexus-operator-monolith.md) and [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md).

### Den

Repo: to be created (`Den` or `The-Den`)

- Always private
- Same job as Regia, scoped to the owner's private machine(s)
- Takes the CI/CD and secrets currently in the DAPP release workflow
- First deployed product: DAPP, pulled from GHCR, unless [OD-4](open-decisions.md) places a hosted DAPP instance on Hetzner as well

DAPP remains the headless data-plane product. Den is the private deploy controller. Den is not created yet. The current closest private-machine deploy target is the DAPP self-hosted runner `fedora`.

## Hosts

Hosts are the machines that receive deploys. Ontology: **Host hosts Node**. The owning node deploys products onto its host.

| Node | Target host | Current note |
|---|---|---|
| La Passione | private Hermes host | SSH deploy to a private Linux host. Hostname is not documented. |
| Regia | Hetzner machine(s) | Target is a bigger Hetzner machine. Current runner `hetzner-fsn1` is on the 4GB Fedora box. Locked InShort host after cutover is this current Fedora x64 box. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md). |
| Den | private machine(s) | Not created yet. Current closest target is DAPP runner `fedora`. |

DAPP placement is controller-chosen / TBD. Open decision [OD-4](open-decisions.md) still asks whether Hetzner also runs a hosted DAPP instance, or DAPP lives only on Den. Until that is decided, product images stay environment-agnostic and the controller chooses the host.

Other current deploys sit outside the three-node target. They are hosts or workloads, not nodes:

- `databiz` consultancy site
- InShort, still running on CAX11 until cutover. The locked target is that Regia deploys the hosted instance onto the current Fedora x64 box from pinned `:vX.Y.Z` images, with Regia Caddy fronting `app.inshort.databizaitech.com`. CAX11 is retired after that cutover. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md). Implementation is in progress.
- `cdb-hub` staging and production
- stale `famiglia-demo`

## Product repos

Default for every runnable product that is not one of the three nodes:

- Open source later. Current private repos stay private until a later cleanup pass, except InShort. InShort OSS license is MIT. The GitHub visibility flip is a later operator step. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md).
- Headless-first: agents consume HTTP/OpenAPI first; any UI is optional.
- Same release contract:
  - PR merge to `main` publishes `ghcr.io/data-biz-ai-consultancy/<repo>:staging` and `:sha-*`
  - Manual semantic release publishes `:vX.Y.Z` and `:production`
  - Product repos do not deploy themselves
- Regia and Den pin `:vX.Y.Z`, never a floating `:production` tag

DAPP is the first product to follow this split: public image publisher, no self-hosted deploy.

InShort stays a satellite product. The locked target is publish-only GHCR images: `ghcr.io/data-biz-ai-consultancy/inshort` (API) and `ghcr.io/data-biz-ai-consultancy/inshort-web` (UI). Staging on merge publishes `:staging` and `:sha-*`. Manual semantic release publishes `:vX.Y.Z` and `:production`. The product repo does not SSH, rsync, or compose-up. Regia pins `:vX.Y.Z` and deploys the hosted instance onto the current Fedora x64 box. Images build `linux/amd64` for Fedora plus `linux/arm64` for OSS ARM self-host. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md). The contract is locked. Implementation is in progress. Production still runs on CAX11 until cutover.

AI Biz is the AI-first workspace Product. See [ADR 0008](../adr/0008-ai-biz-workspace-product.md), [ADR 0009](../adr/0009-ai-biz-github-slug.md), and [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md). Repo: [ai-biz](https://github.com/Data-Biz-AI-Consultancy/ai-biz). It owns Mail, Calendar, CRM, and Marketing abstractions, with adapters behind them. CRM talks to CDB. Marketing owns the public CGE product surface. Buffer stays a channel adapter behind CGE. Private CGE runtime stays in Regia. Data talks to DAPP. The personal instance is deployed by Regia onto Hetzner from a pinned `:vX.Y.Z` image. The repository stays private until a LICENSE is added.

## Source-tree rule

Whatever stays in Regia is private and proprietary to Data Biz. Operator JSON, personas, brand prompts, CRM lead prompts, and almost all non-markdown stay in Regia. Reusable public product documentation lives in AI Biz as markdown. AI Biz stays private until [OD-3](open-decisions.md) chooses a LICENSE; the visibility flip is a later operator step. Satellite products keep their own reusable code: CDB specs go to `cdb`, the data plane stays in DAPP, and the newsletter stays in InShort. AI Biz is the home for reusable workspace-product documentation, not a dump of operator runtime files.

Primary consumers, in order:

1. Hermes agents on La Passione
2. Regia APIs / n8n
3. Den-hosted local APIs

## Utils repos

Utils publish documents and skill packages. They do not own hosts, runners, or production secrets.

### codice (this repo)

Org map, ADRs, RFCs, image policy, classification, and deploy ownership.

### skills (later)

Org-wide coding-agent and Hermes operator skills: shared release contract, Den deploy, Regia deploy, cross-repo consumption rules.

Skill ownership:

- Product-specific runbooks stay in the product repo under `.agents/skills/`
- Shared skills move to `skills`
- Runtime Hermes skill packages stay in DAPP lake storage under `hermes/{instance}/skills/`

These are not Utils: `databiz`, `cdb-hub-docs`, `famiglia-demo`, Regia n8n workflows.

## Runtime split

```mermaid
flowchart LR
  hermes["La Passione on private Hermes host"]
  hetzner["Regia on Hetzner machine(s)"]
  privateDen["Den on private machine(s)"]
  dappApi["DAPP HTTP API"]

  hermes --> dappApi
  hetzner --> dappApi
  privateDen --> dappApi
```

Open placement question: whether Hetzner also runs a hosted DAPP instance, or DAPP lives only on Den. Until that is decided, product images stay environment-agnostic and the controller chooses the host.

## Taxonomy and ontology

The repo alignment diagram lists every repository. The runtime overview shows how nodes, hosts, products, and GHCR connect. Two companion diagrams keep grouping and relationships separate:

- [Taxonomy](taxonomy-and-ontology.md#taxonomy) shows the classification hierarchy: Organization → Nodes / Products / Utils / Other, with members under each class. Source: [`diagrams/taxonomy.mmd`](../diagrams/taxonomy.mmd).
- [Ontology](taxonomy-and-ontology.md#ontology) shows concepts and relationships: Node, Product, Utils, Image, Release, Controller, Agent, API, GHCR, and Host. Source: [`diagrams/ontology.mmd`](../diagrams/ontology.mmd).

Taxonomy answers what kinds of assets exist. Ontology answers what those things are and how they relate. Neither diagram changes the locked model on this page. The runtime overview now names the host instances that ontology already types as **Host hosts Node**.
