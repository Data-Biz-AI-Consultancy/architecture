# ADR 0004: OSS cleanup and Nexus rename are deferred

- Status: Accepted
- Date: 2026-12-23

## Context

The long-term default is open source for non-node repos. Current private products, licenses, and the Nexus/Jager naming split are not ready to change in the first migration wave. Renaming Nexus during the GitOps refactor would mix identity work with deploy work.

## Decision

- Current private repos stay private until a later OSS cleanup pass.
- OSS-by-default applies to new non-node repos and to that later cleanup.
- Nexus keeps its current name during the controller refactor.
- Runtime `jager_*` names stay until a dedicated rename window.

## Consequences

- DAPP becoming public is an explicit later step of ADR 0002, not an immediate visibility flip on day one of Phase 1.
- Docs may still mention Jager continuity names until the rename window.
