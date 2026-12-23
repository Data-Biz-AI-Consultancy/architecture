# ADR 0005: This repo is the architecture home

- Status: Accepted
- Date: 2026-12-23

## Context

Org-wide decisions were previously scattered across chat, node READMEs, and stale skills. Den and Nexus should not become the documentation store for the whole organisation.

## Decision

- Create Utils repo `architecture`. It was created private; the accepted decision going forward is that it is public.
- Store target architecture, current-state review, contracts, rollout, and ADRs here.
- Keep architecture public. It documents hosts, runners, and deploy ownership by design.
- Create `skills` later, after the CI contract is stable.

## Consequences

- Future architecture changes update this repo first.
- Product and node READMEs should link here for org-wide contracts.
