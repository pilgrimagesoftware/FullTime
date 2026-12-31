# Git Submodules

`FullTime` is a meta-repository; development happens in the submodules.
`Apps`, `Libs`, and `Plugins` are meta-repositories with their own submodules, so use `--recursive`.
See [git-repos.md](git-repos.md) for the full tree.

## Initial Setup

```bash
git clone --recursive git@github.com:pilgrimagesoftware/FullTime.git

# Or, in an existing clone
git submodule update --init --recursive
```

## Updating Submodules

```bash
# Update all direct submodules to the latest commit on their tracked branches
git submodule update --remote --merge

# Update one submodule
git submodule update --remote --merge Libs

# Update nested submodules
git -C Libs submodule update --remote --merge
```

## Checking Status

```bash
git submodule status --recursive
```

## Making Changes

1. In the submodule, branch from its integration branch (`develop`, or `master` for meta-repositories).
2. Commit, push the branch, and open a pull request.
3. After it merges, update the submodule pointer in the parent repository through its own pull request.
4. Repeat up the tree, innermost repository first.

## Common Issues

### Detached HEAD

Submodules are often checked out detached. Switch to a branch before making changes:

```bash
git -C <submodule-directory> switch <branch>
```

### Submodule Not Initialized

```bash
git submodule update --init --recursive
```
