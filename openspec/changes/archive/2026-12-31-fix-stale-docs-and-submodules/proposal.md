# Proposal

## Why

Root repository documentation (`docs/git-repos.md`, `docs/git-submodules.md`, `docs/openspec.md`) still carries stale DriveThruRPG (`dtrpg`) copy-paste references, `docs/git-flow.md` documents an obsolete manual release flow and recommends squash-merging, four `Libs/*/RELEASING.md` files still give squash-merge advice, and `Libs/.gitmodules` omits the `sportdbdev` and `thesportsdbcom` submodule mappings, breaking `git submodule status --recursive`.

## What Changes

- Rewrite `docs/git-repos.md`, `docs/git-submodules.md`, and `docs/openspec.md` to reflect FullTime's actual meta-repo and submodule layout (`Apps/`, `Libs/`, `Plugins/`, `Data/`, `Design/`).
- Update `docs/git-flow.md` to document the current `pilgrimagesoftware/github-actions` 3-workflow release flow (`Prepare Release -> Tag Release -> Release` with merge-back to `develop` and OIDC trusted publishing) and mandate merge commits only (never squash).
- Add `docs/adr/0001-release-flow-and-merge-policy.md` capturing the lasting release-workflow and merge-commit-only architecture decisions.
- Remove squash-merge advice and require merge commits only in `RELEASING.md` across `Libs/openligadb/rust`, `Libs/plugin-api`, `Libs/sportdbdev/rust`, and `Libs/thesportsdbcom/rust`.
- Add the missing `sportdbdev` (`git@github.com:pilgrimagesoftware/FullTime-Lib-SportDBDev.git`) and `thesportsdbcom` (`git@github.com:pilgrimagesoftware/FullTime-Lib-TheSportsDBCom.git`) entries to `Libs/.gitmodules`.

## Capabilities

### New Capabilities

None — documentation and git submodule metadata fixes only (`skip_specs: true`).

### Modified Capabilities

None.

## Impact

- Root `FullTime` (`master`): `docs/git-repos.md`, `docs/git-submodules.md`, `docs/openspec.md`, `docs/git-flow.md`, `docs/adr/0001-release-flow-and-merge-policy.md`.
- `Libs` (`FullTime-Libs`, `master`): `.gitmodules`.
- `Libs/openligadb/rust`, `Libs/plugin-api`, `Libs/sportdbdev/rust`, `Libs/thesportsdbcom/rust` (`develop`): `RELEASING.md`.
