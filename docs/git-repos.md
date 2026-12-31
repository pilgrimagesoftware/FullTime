# Git Repositories

## Repository Structure

All repositories live in the `pilgrimagesoftware` GitHub organization.
`FullTime` is the root meta-repository.

| Path | Repository |
|---|---|
| `.` | `FullTime` |
| `Apps` | `FullTime-Apps` |
| `Apps/rust` | `FullTime.rs` |
| `Libs` | `FullTime-Libs` |
| `Libs/plugin-api` | `fulltime-plugin-api` |
| `Libs/openligadb` | `openligadb` |
| `Libs/openligadb/rust` | `openligadb.rs` |
| `Libs/sportdbdev` | `FullTime-Lib-SportDBDev` |
| `Libs/sportdbdev/rust` | `sportdbdev.rs` |
| `Libs/thesportsdbcom` | `FullTime-Lib-TheSportsDBCom` |
| `Libs/thesportsdbcom/rust` | `thesportsdbcom.rs` |
| `Plugins` | `FullTime-Plugins` |
| `Plugins/<League>` | `FullTime-Plugin-<League>` |
| `Data` | `FullTime-Data` |
| `Design` | `FullTime-Design` |

`<League>` is one of `Bundesliga`, `EPL`, `LaLiga`, `MLS`, `NWSL`, `NationalTeams`, or `SerieA`.
`Apps/rust` also mounts the Bundesliga plugin at `plugins/bundesliga`.

## Branches

- Meta-repositories (`FullTime`, `FullTime-Apps`, `FullTime-Libs`, `FullTime-Plugins`) use `master`.
- Code repositories use `develop` for integration and `master` for releases. See [git-flow.md](git-flow.md).

## Commit Messages

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
