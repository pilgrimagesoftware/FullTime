# Design

## Context

See `proposal.md` for motivation. Across the FullTime workspace, `git submodule status --recursive` currently fails with `fatal: no submodule mapping found in .gitmodules for path 'sportdbdev'` because `Libs/.gitmodules` only lists `openligadb` and `plugin-api` while `Libs`'s git index holds gitlinks for `sportdbdev` and `thesportsdbcom`. Separately, root docs were copied from `dtrpg` and never adapted, and both `docs/git-flow.md` and four library `RELEASING.md` files contradict the merge-commit-only policy needed for reliable `git-cliff` changelog generation and history fidelity.

## Goals / Non-Goals

**Goals:**
- Remove all stale `dtrpg` copy-paste references from root `docs/`.
- Align `docs/git-flow.md` and all library `RELEASING.md` files with the live `pilgrimagesoftware/github-actions` 3-workflow release flow and merge-commit-only rule.
- Record the release flow and merge policy in `docs/adr/0001-release-flow-and-merge-policy.md`.
- Restore `git submodule status --recursive` health by mapping both `sportdbdev` and `thesportsdbcom` in `Libs/.gitmodules`.

**Non-Goals:**
- Removing intentional cross-references to sibling repos `dtrpg-app.rs` or `dtrpg-sdk.rs` in `Apps/rust` source comments, archived OpenSpec changes, `create-rust-gui-app-template`, or `.agents/skills/repo-setup-standard`.
- Modifying GitHub repository merge settings via API (reported to the user separately).
- Migrating `Apps/rust` release workflows (tracked in `Apps/rust/openspec/changes/migrate-app-release-flow`).

## Decisions

1. **Map both `sportdbdev` and `thesportsdbcom` in `Libs/.gitmodules`**: Git exits at the first unmapped gitlink (`sportdbdev`), masking that `thesportsdbcom` is also unmapped. Fixing both in one PR makes `git submodule status --recursive` pass cleanly across the entire workspace.
2. **Merge commits only, never squash**: Conventional Commits drive `git-cliff` version bumping and changelog generation; squash-merging risks collapsing commit types and breaking markers behind PR titles. Both `docs/git-flow.md` and every `RELEASING.md` will explicitly mandate merge commits.
3. **Create `docs/adr/0001-release-flow-and-merge-policy.md`**: Establishes `docs/adr/` for lasting cross-repo decisions, starting with the 3-workflow release flow and merge-commit-only policy.

## Risks / Trade-offs

- [Multi-repo PR coordination] → Land child repo PRs (`Libs/*` `RELEASING.md` on `develop`, `Libs/.gitmodules` on `master`) and bump submodule pointers inside-out (`Libs` -> `FullTime`) after merges complete.
