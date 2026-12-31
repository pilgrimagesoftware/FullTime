# ADR 0001: Release Flow and Merge Policy

- **Status:** Accepted
- **Date:** 2026-12-31

## Context

FullTime spans many repositories that each need versioned releases and changelogs.
`git-cliff` derives both from Conventional Commits, so the commit history has to survive merging.
Squash merges replace a branch's commits with one message, usually the PR title, which drops commit types
and breaking-change markers and under-bumps the version.

## Decision

1. Release through three workflows that call reusable workflows in `pilgrimagesoftware/github-actions`:
   Prepare Release, Tag Release, then Release, which merges `master` back into `develop`.
2. Publish to crates.io with OIDC trusted publishing.
3. Merge every pull request with a merge commit. Never squash.

## Consequences

- Versions and changelogs need no manual editing.
- History keeps every branch commit, so each one has to follow Conventional Commits.
- A new crate needs a one-time first publish and trusted publisher setup.
- Repository merge settings should disable squash merging to enforce the policy.

See [git-flow.md](../git-flow.md) for the procedure.
