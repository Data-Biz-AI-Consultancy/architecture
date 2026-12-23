# architecture

Org-wide architecture and deployment decisions for [Data Biz - AI Consultancy](https://github.com/Data-Biz-AI-Consultancy).

This is a **Utils** repo. It documents how the organisation is structured. It does not deploy services, hold host secrets, or publish product images.

## Why this repo exists

Data Biz grew as a set of loosely coupled GitHub repos: products, demos, a consultancy site, and a few private control planes. Deploy ownership, image publishing, and naming drifted (`Jager` / `Nexus`, `famiglia-core` / `la-passione`, DAPP deploying itself while Nexus still had a stale DAPP path).

This repo is the single place for:

- the target architecture
- the current-state review that motivated it
- architecture decision records (ADRs)
- the product CI/CD and controller contracts
- the phased rollout

If a later change contradicts a locked decision, update the ADR here first.

## Target model in one paragraph

Three **private nodes** decide where things run: **La Passione** (Hermes agents), **Nexus** (bigger Hetzner machine), and **Den** (private machines). **Product** repos build headless-first services and publish versioned images to GHCR. **Utils** repos hold shared knowledge and, later, shared agent skills. Product repos do not deploy themselves. Nexus and Den pull pinned production images.

![Target architecture](diagrams/target-architecture.png)

The editable source is [`diagrams/target-architecture.mmd`](diagrams/target-architecture.mmd). Vector and raster exports live in [`diagrams/`](diagrams/). GitHub also renders the Mermaid version in [`docs/target-architecture.md`](docs/target-architecture.md).

## Start here

| Doc | What it covers |
|---|---|
| [docs/target-architecture.md](docs/target-architecture.md) | Nodes, products, utils, and how they connect |
| [docs/current-state.md](docs/current-state.md) | Review of the org as of 2026-12-23 |
| [docs/repo-classification.md](docs/repo-classification.md) | Every current Data Biz repo and its class |
| [docs/ci-cd-contract.md](docs/ci-cd-contract.md) | Staging / production image policy and controller rules |
| [docs/rollout.md](docs/rollout.md) | Phased migration plan |
| [docs/open-decisions.md](docs/open-decisions.md) | Decisions still TBD |
| [adr/](adr/) | Locked decisions |

## Repo classes

- **Private nodes:** `la-passione`, `nexus`, `Den` (to be created)
- **Utils:** this repo, later `skills`
- **Products:** DAPP first, then CDB, InShort, LM-Artifacts, and the rest of the runnable services

Utils repos stay out of the product GHCR staging/release contract unless a later util becomes a real runtime tool.

## Visibility

This repository is **private**. It currently names hosts, runners, and deploy ownership. Open-sourcing it is a later decision, after those operational details are either removed or accepted as public.

## Status

Phase 0 of the rollout: decisions are recorded. Implementation of Den, the DAPP publish-only split, and the Nexus controller refactor has not started.

Review date: **2026-12-23**.
