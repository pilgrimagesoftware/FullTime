# Git Flow: `master` + `develop`

Why the flow looks like this: [ADR 0001](adr/0001-release-flow-and-merge-policy.md).

## Branch Model

- **`master`**: released state. Changes arrive only through release and hotfix pull requests.
- **`develop`**: integration branch. Always builds and passes tests.
- **`feature/*`**, **`fix/*`**: branch from `develop`, merge back into `develop`.
- **`release/<version>`**: created by the Prepare Release workflow, merges into `master`.
- **`hotfix/*`**: branches from `master` for urgent fixes to a released version.

Meta-repositories have only `master`; branch from it and merge back through a pull request.

## Merge Policy

Merge pull requests with a **merge commit**. Never squash.

```sh
gh pr merge <number> --merge
```

`git-cliff` reads each commit's type and `!`/`BREAKING CHANGE:` marker to build the changelog and pick the next version.
Squashing replaces those commits with one message and loses them.

## Feature and Fix Work

```sh
git switch develop
git pull
git switch -c feature/add-retry-logic
# work, commit
git push -u origin feature/add-retry-logic
```

Open a PR into `develop`. Merge it once CI passes and it's reviewed, then delete the branch.

## Releases

Rust library repositories call the reusable `rust-*` workflows in
[`pilgrimagesoftware/github-actions`](https://github.com/pilgrimagesoftware/github-actions) from three workflow files.
There's no manual version bumping or changelog editing.
Each repository's `RELEASING.md` covers its specifics.

1. **Prepare Release** (`prepare-release.yaml`, run manually): computes the next version with `git-cliff`,
   updates `Cargo.toml` and `CHANGELOG.md`, and opens a `release/<version>` PR into `master`.
2. **Tag Release** (`tag-release.yaml`): when that PR merges, tags `master` as `v<version>`.
3. **Release** (`release.yaml`, on `v*` tags): tests, publishes to crates.io, creates the GitHub Release,
   and merges `master` back into `develop`.

Publishing uses crates.io OIDC trusted publishing, so no long-lived token is stored in CI.
Each crate needs a one-time first publish and a trusted publisher entry on crates.io before this works.

To re-run a failed release, run **Release** manually with the existing tag as the `tag` input.

## Hotfixes

```sh
git switch master
git pull
git switch -c hotfix/fix-panic-on-empty-input
# fix, bump the patch version, update CHANGELOG.md, commit
```

Open a PR into `master` and merge it. **Tag Release** only tags `release/*` merges, so push the `v<version>` tag
yourself. That runs **Release**, which merges `master` back into `develop`.
