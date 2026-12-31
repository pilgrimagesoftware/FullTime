# Tasks

## 1. Root Documentation and ADR (`FullTime`, base `master`)

- [x] 1.1 Rewrite `docs/git-repos.md` to document FullTime's actual repository tree (`Apps`, `Libs`, `Plugins`, `Data`, `Design`) and branch model; verify `grep -i dtrpg docs/git-repos.md` returns no matches.
- [x] 1.2 Rewrite `docs/git-submodules.md` for FullTime's submodule structure and URLs; verify `grep -iE 'dtrpg|drivethru' docs/git-submodules.md` returns no matches.
- [x] 1.3 Rewrite `docs/openspec.md` for FullTime's umbrella, app, library, and plugin OpenSpec layout; verify `grep -i dtrpg docs/openspec.md` returns no matches.
- [x] 1.4 Update `docs/git-flow.md` to document the `pilgrimagesoftware/github-actions` 3-workflow release flow (`Prepare Release -> Tag Release -> Release` + merge-back) and mandate merge commits only (never squash); verify no squash recommendation remains.
- [x] 1.5 Add `docs/adr/0001-release-flow-and-merge-policy.md` and link it from `docs/git-flow.md`; verify the ADR renders cleanly and matches the live workflows.

## 2. Missing Submodule Mappings (`FullTime-Libs`, base `master`)

- [x] 2.1 Add `sportdbdev` (`git@github.com:pilgrimagesoftware/FullTime-Lib-SportDBDev.git`) and `thesportsdbcom` (`git@github.com:pilgrimagesoftware/FullTime-Lib-TheSportsDBCom.git`) entries to `Libs/.gitmodules`; verify `git -C Libs submodule status --recursive` exits 0 with no unmapped-submodule errors.

## 3. Remove Squash Advice in Library `RELEASING.md` Files (base `develop`)

- [x] 3.1 Update `Libs/plugin-api/RELEASING.md` to replace squash-merge guidance with merge-commits-only guidance; verify `grep -i squash Libs/plugin-api/RELEASING.md` only appears in a prohibition (or not at all).
- [x] 3.2 Update `Libs/openligadb/rust/RELEASING.md` to replace squash-merge guidance with merge-commits-only guidance; verify no squash recommendation remains.
- [x] 3.3 Update `Libs/sportdbdev/rust/RELEASING.md` to replace squash-merge guidance with merge-commits-only guidance; verify no squash recommendation remains.
- [x] 3.4 Update `Libs/thesportsdbcom/rust/RELEASING.md` to replace squash-merge guidance with merge-commits-only guidance; verify no squash recommendation remains.

## 4. Submodule Pointer Integration

- [x] 4.1 Bump submodule pointers inside-out (`Libs` -> `FullTime`) after child PRs merge and verify `git submodule status --recursive` succeeds from the root repo.

## Workflow follow-up

- Archive the change after all PRs are reviewed and merged.
