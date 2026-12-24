# RFC 0002: Propose the AI-first workspace product AI Biz

- Status: Accepted
- Date: 2026-12-23
- Accepted: 2026-12-24
- Related: [ADR 0001](../adr/0001-repo-classes.md), [ADR 0002](../adr/0002-dapp-den-split.md), [ADR 0003](../adr/0003-product-image-contract.md), [ADR 0004](../adr/0004-oss-and-rename-deferred.md), [ADR 0005](../adr/0005-codice-repo.md), [ADR 0006](../adr/0006-nexus-operator-monolith.md), [ADR 0008](../adr/0008-ai-biz-workspace-product.md), [ADR 0009](../adr/0009-ai-biz-github-slug.md), [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md), [OD-3](../docs/open-decisions.md), [OD-4](../docs/open-decisions.md), [OD-8](../docs/open-decisions.md), [OD-10](../docs/open-decisions.md)

## Summary

Propose a new open-source, AI-first workspace Product with the working name **AI Biz**. The product is inspired by [Macro](https://github.com/macro-inc/macro) and is a greenfield build. Native MCP and HTTP/OpenAPI are required surfaces. Personal deploy is centralized on Regia on Hetzner. Source lives in a new product repository.

The core product thesis is domain abstraction. AI Biz owns Mail, Calendar, CRM, and Marketing in v1, and later Tasks, Docs, Messages, Finance, and HR. Adapters sit behind those abstractions. The product surface, MCP, and HTTP/OpenAPI talk to the abstraction. Named vendors are adapters.

The product name is **AI Biz**. The GitHub slug is `ai-biz`. See [ADR 0009](../adr/0009-ai-biz-github-slug.md).

## Context

[Macro](https://github.com/macro-inc/macro) is a unified workspace for email, calendar, messages, tasks, docs, CRM, and agents, with MCP. The license is AGPL-3.0. The stack is SolidJS and Rust. Email today is Gmail and Outlook; IMAP is coming. Macro ships its own CRM.

Data Biz already has satellite products that cover parts of that map:

- **CDB** is the CRM and CDP. License MIT. OpenAPI.
- **DAPP** is the headless data plane. License MIT. HTTP only. MCP is retired. Ontology and taxonomy are planned.
- **CGE** lived inside Regia, between Hermes and Buffer, when this RFC was accepted. [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md) later put the public CGE product surface in AI Biz Marketing and kept the private CGE runtime in Regia. Buffer stays a channel adapter behind CGE. Closed [OD-8](../docs/open-decisions.md).

The locked model is three private nodes: La Passione, Regia, and Den. Product repos publish GHCR images and leave host deploy to a controller. Regia consumes satellites over HTTP or by pulling GHCR images. New non-node repos are OSS-by-default. A LICENSE is required before any visibility change. The default OSS license is still [OD-3](../docs/open-decisions.md).

The personal instance uses Gmail and Proton.me as first mail adapters, and Google Calendar as the first calendar adapter. Those adapters serve the owner's personal instance. The product identity is the Mail and Calendar abstractions.

## Proposal

If this RFC is accepted:

1. Classify the new repository as a Product under [ADR 0001](../adr/0001-repo-classes.md). Keep La Passione, Regia, and Den as the three private nodes.
2. Create a new public product repository later. The README must declare the Product class and link to [codice](../README.md).
3. Build a greenfield product inspired by Macro's unified graph plus MCP and API model. AI Biz owns the domain abstractions listed in Summary. Adapters sit behind those abstractions.
4. Require every block to expose HTTP/OpenAPI and MCP. A UI is optional. Primary consumers are Hermes, coding agents, and Regia. Those surfaces talk to the abstraction.
5. Follow these product principles: AI-first, open-source native, and open standards first. Prefer IMAP, SMTP, CalDAV, iCalendar, OpenAPI, and MCP. Treat vendor APIs as adapters.
6. Host the personal instance on the same Hetzner machine as the Regia operator stack. Regia pulls a pinned `:vX.Y.Z` image. The product repository publishes images and leaves host deploy to Regia. DAPP remains on Den. AI Biz calls DAPP over HTTP. [OD-4](../docs/open-decisions.md) stays open.
7. After acceptance, add or update ADR(s) and the codice docs, diagrams, and classification tables. Those edits wait until acceptance.

## Runtime

```mermaid
flowchart TB
  subgraph lapassione ["La Passione"]
    hermes["Hermes"]
  end

  subgraph hetzner ["Hetzner machine"]
    subgraph regia ["Regia"]
      n8n["n8n"]
    end
    subgraph aibizHost ["AI Biz product"]
      ui["AI Biz UI: optional"]
      http["HTTP / OpenAPI"]
      mcp["MCP"]
      mail["Mail"]
      calendar["Calendar"]
      crm["CRM"]
      marketing["Marketing"]
      cge["CGE"]
      data["AI and data"]
    end
  end

  subgraph den ["Den"]
    dapp["DAPP"]
  end

  subgraph mailAdapters ["Mail adapters"]
    imap["IMAP / SMTP"]
    gmail["Gmail"]
    proton["Proton Mail Bridge"]
  end

  subgraph calAdapters ["Calendar adapters"]
    caldav["CalDAV / iCalendar"]
    google["Google Calendar"]
  end

  subgraph mktAdapters ["Channel adapters"]
    buffer["Buffer"]
  end

  cdb["CDB"]

  hermes -->|MCP| mcp
  ui --> http
  ui --> mcp
  http --> mail
  http --> calendar
  http --> crm
  http --> marketing
  http --> data
  mcp --> mail
  mcp --> calendar
  mcp --> crm
  mcp --> marketing
  mcp --> data
  mail -->|IMAP / SMTP adapters| imap
  imap --> gmail
  imap --> proton
  calendar -->|CalDAV adapter| caldav
  caldav --> google
  crm -->|OpenAPI| cdb
  marketing -->|owns| cge
  cge -->|channel adapters| buffer
  data -->|DAPP HTTP| dapp
  regia -->|"pins :vX.Y.Z"| aibizHost
```

Regia deploys the pinned AI Biz release onto the Hetzner machine. Hermes consumes MCP. The product surface talks to Mail, Calendar, CRM, Marketing, and data abstractions. Adapters sit behind those abstractions. Mail uses IMAP/SMTP adapters, with Gmail and Proton Mail Bridge first. Calendar uses a CalDAV adapter, with Google Calendar first. CRM talks to CDB over OpenAPI. Marketing owns CGE and goes through CGE to channel adapters, with Buffer first. Data talks to DAPP over HTTP.

## Component map

Every block talks to its abstraction. Adapters sit behind that abstraction.

### v1 Mail

Provider-agnostic email client. Unified inbox. The Mail abstraction is the product model. Default integration is IMAP/SMTP.

Gmail and Proton.me are first adapters for the owner's personal instance. Gmail uses IMAP/SMTP, with the Gmail API available as an adapter where IMAP cannot cover a needed operation.

Proton.me has no public mail API. The Proton adapter uses Proton Mail Bridge IMAP/SMTP. Bridge listens on loopback and requires a paid Proton plan. A Hetzner-hosted instance therefore needs an explicit Bridge placement: a sidecar on the host, or a private tunnel. That placement is an open question. Bridge is a Proton adapter constraint.

### v1 Calendar

Provider-agnostic calendar. The Calendar abstraction is the product model. Google Calendar via CalDAV is the first adapter. Use CalDAV ([RFC 4791](https://www.rfc-editor.org/rfc/rfc4791.html)) plus iCalendar. Use the Google Calendar API only where CalDAV cannot cover booking or free-busy.

### v1 CRM

AI Biz CRM talks to Data Biz's own CRM product, CDB. Adapters sit behind the CRM abstraction. The email client writes contacts, companies, and activities into CDB over OpenAPI. CDB remains a satellite product consumed over OpenAPI. CDB Hub stays private SaaS.

### v1 AI, data, and analytics

The data abstraction talks to DAPP. Call DAPP HTTP (`/run/*`, `/lake`, `/memory/*`). DAPP MCP is retired. AI Biz supplies the MCP facade over DAPP HTTP.

DAPP ontology and taxonomy are planned. Treat that ontology as a DAPP dependency. In codice, [ontology](../docs/taxonomy-and-ontology.md#ontology) is the architecture concept model. DAPP ontology is the planned data-plane ontology. Keep those two meanings distinct.

### v1 Marketing

AI Biz Marketing owns the public CGE product surface as the middle layer. CGE may publish through Buffer today or other channels later. Channel adapters sit behind CGE. Buffer is the first channel adapter. Private CGE runtime stays in Regia. See [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md) and closed [OD-8](../docs/open-decisions.md). Until AI Biz exposes CGE over HTTP or MCP, Regia n8n remains the CGE runtime.

### Later

The same abstraction pattern applies.

- Project management: a Tasks abstraction. Adapters sit behind it. Linear-like is the product shape.
- Documentation: a Docs abstraction. Notion-like is the product shape.
- Direct messages: a Messages abstraction, parked. Slack-like is the product shape.
- Finance: a Finance abstraction. NoCFO via its REST API and MCP is the first finance adapter. NoCFO is proprietary, with an open API and MCP. Field mapping is later work.
- HR: still TBD

## Repo and deploy

The product repository is [Data-Biz-AI-Consultancy/ai-biz](https://github.com/Data-Biz-AI-Consultancy/ai-biz). It stays private until a LICENSE is added.

Follow the [CI/CD contract](../docs/ci-cd-contract.md):

- `ci.yml` publishes `:staging` on merge to `main`
- `release.yml` runs on `workflow_dispatch` only
- A production release carries compose/runtime files, an env/secret contract, and health endpoints
- Controllers pin `:vX.Y.Z`
- Product compose accepts the Docker network name as config
- Product repositories do not hold production host secrets

The personal deploy lives on Regia. Other people can self-host the same published images.

## Out of scope

- [OD-1](../docs/open-decisions.md) Den repo name
- [OD-3](../docs/open-decisions.md) default OSS license
- [OD-4](../docs/open-decisions.md) DAPP placement
- [OD-5](../docs/open-decisions.md) `skills` visibility
- [OD-6](../docs/open-decisions.md) OSS timing for current private products
- Phase 1 through Phase 6 rollout implementation
- Runtime `jager_*` cutover
- Creating the GitHub repository in this RFC pass
- Extracting CGE from Regia. This RFC left CGE in Regia. [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md) later put the public CGE product surface in AI Biz Marketing and kept the private CGE runtime in Regia.
- HR design
- NoCFO field mapping
- Implementing the product

## Alternatives considered

- Fork Macro: AGPL-3.0, Gmail and Outlook first, and Macro's own CRM, which does not match CDB and DAPP.
- Self-host upstream Macro and wrap CDB, DAPP, and NoCFO: still binds the workspace to Macro's license, stack, and CRM model.
- Absorb the workspace into Regia: that would collapse the satellite model in [ADR 0006](../adr/0006-nexus-operator-monolith.md).
- Deploy the personal instance on Den instead of Hetzner: personal usage is meant to live on Regia and Hetzner.

## Open questions

- OSS license ([OD-3](../docs/open-decisions.md))
- Proton Bridge placement for the Hetzner instance ([OD-10](../docs/open-decisions.md))
- Later CGE channel adapters beyond Buffer
- Adapter inventory for Mail, Calendar, CRM, Marketing, and later blocks

## Acceptance

Accepted on 2026-12-24. See [ADR 0008](../adr/0008-ai-biz-workspace-product.md). The GitHub slug `ai-biz` is recorded in [ADR 0009](../adr/0009-ai-biz-github-slug.md). [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md) later put the public CGE product surface in AI Biz Marketing and kept the private CGE runtime in Regia.
