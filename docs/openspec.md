# OpenSpec

OpenSpec is initialized in the root repository and in individual code repositories.

| Repository | Use for |
|---|---|
| `FullTime` | Umbrella changes spanning several repositories |
| `Apps/rust` | Desktop application behavior and UI |
| `Libs/plugin-api` | The plugin contract |
| `Libs/*/rust` | Data source client libraries |
| `Plugins/<League>` | League-specific plugin behavior |

`FullTime-Apps`, `FullTime-Libs`, and `FullTime-Plugins` have no `openspec/` directory.
A change that spans repositories gets an umbrella change in `FullTime` and a child change in each affected repository.

## GitHub Issues

Create one or more GitHub Issues to track the work required to implement an OpenSpec change.

Create each issue in the affected repository, and:

- set the labels, type (e.g. bug, feature, documentation), size, and level of effort
- set the project and milestone
- link to the OpenSpec change

When starting a change:

- set the assignee and start date
- move the issue's project status to "In Progress"
- use a branch name with the issue number (e.g. `fix/12-auth-session`)
- push the branch and open a pull request linked to the issue
- set the PR title to the issue title without the Conventional Commits prefix
- copy the issue's assignee, labels, project, and milestone to the PR

When completing a change:

- merge the PR with a merge commit
- set the end date and move the issue's project status to "Done"
- remove worktrees
