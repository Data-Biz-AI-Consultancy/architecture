# ADR 0005: This repo is the architecture home

- Status: Accepted
- Date: 2026-12-23

## Context

Org-wide decisions were previously scattered across chat, node READMEs, and stale skills. Den and Nexus should not become the documentation store for the whole organisation.

## Decision

- Create private Utils repo `architecture`.
- Store target architecture, current-state review, contracts, rollout, and ADRs here.
- Keep the repo private while it describes hosts, runners, and deploy ownership.
- Create `skills` later, after the CI contract is stable.

## Consequences

- Future architecture changes update this repo first.
- Product and node READMEs should link here for org-wide contracts.
