# ADR 0008: AI Biz is an AI-first workspace product

- Status: Accepted
- Date: 2026-12-24
- Amended: 2026-12-24 by [ADR 0009](0009-ai-biz-github-slug.md); 2026-12-24 by [ADR 0011](0011-cge-to-ai-biz-marketing.md)
- Related: [RFC 0002](../rfc/0002-ai-biz-workspace.md), [ADR 0001](0001-repo-classes.md), [ADR 0003](0003-product-image-contract.md), [ADR 0006](0006-nexus-operator-monolith.md), [ADR 0009](0009-ai-biz-github-slug.md), [ADR 0011](0011-cge-to-ai-biz-marketing.md), [OD-3](../docs/open-decisions.md), [OD-10](../docs/open-decisions.md)

## Context

[RFC 0002](../rfc/0002-ai-biz-workspace.md) proposed a greenfield workspace product inspired by Macro. The product needs native MCP and HTTP/OpenAPI, provider-agnostic domain abstractions, and a personal deploy on Regia. Existing satellites already cover CRM, the data plane, and marketing middleware.

This ADR originally consumed CGE as an external Regia extension. [ADR 0011](0011-cge-to-ai-biz-marketing.md) later put the public CGE product surface in AI Biz Marketing and kept the private CGE runtime in Regia. The historical context stays.

## Decision

- The product name is **AI Biz**. The GitHub slug is `ai-biz`. See [ADR 0009](0009-ai-biz-github-slug.md).
- AI Biz is a **Product** under [ADR 0001](0001-repo-classes.md). La Passione, Regia, and Den remain the three private nodes.
- Source lives in [Data-Biz-AI-Consultancy/ai-biz](https://github.com/Data-Biz-AI-Consultancy/ai-biz). The README must declare the Product class and link to codice. The repository stays private until a LICENSE is added.
- The build is greenfield. AI Biz owns domain abstractions: Mail, Calendar, CRM, and Marketing in v1, and later Tasks, Docs, Messages, Finance, and HR. Adapters sit behind those abstractions. The product surface, MCP, and HTTP/OpenAPI talk to the abstraction.
- Every block exposes HTTP/OpenAPI and MCP. A UI is optional. Primary consumers are Hermes, coding agents, and Regia.
- Product principles: AI-first, open-source native, and open standards first. Prefer IMAP, SMTP, CalDAV, iCalendar, OpenAPI, and MCP. Treat vendor APIs as adapters.
- CRM talks to CDB over OpenAPI. Marketing owns the public CGE product surface inside AI Biz. Buffer stays a channel adapter behind CGE. Private CGE runtime stays in Regia. Data talks to DAPP over HTTP. AI Biz supplies the MCP facade over DAPP HTTP. See [ADR 0011](0011-cge-to-ai-biz-marketing.md).
- The personal instance runs on the same Hetzner machine as the Regia operator stack. Regia pulls a pinned `:vX.Y.Z` image. The product repository publishes images and leaves host deploy to Regia.
- DAPP remains on Den. [OD-4](../docs/open-decisions.md) stays open.
- A LICENSE is required before the new repository is public. The license follows [OD-3](../docs/open-decisions.md).
- Proton Mail Bridge placement for the Hetzner instance stays [OD-10](../docs/open-decisions.md).

## Consequences

- Living codice docs list `ai-biz` as the AI Biz Product repository.
- CDB and DAPP stay in their current classes. The public CGE product surface lives in AI Biz Marketing. Private CGE runtime stays in Regia. Regia consumes AI Biz over HTTP or by pulling GHCR images.
- Adapter inventory, NoCFO field mapping, and HR design stay later product work.
