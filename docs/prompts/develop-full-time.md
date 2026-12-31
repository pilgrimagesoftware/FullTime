# Develop Full Time

Knot prompt for a development session. Use it as a startup prompt; it asks for the goal. Startup prompts can't take `{{user_input:…}}` values. Update this file and the Knot prompt together.

```text
Develop Full Time (meta-repo and submodules).
Before anything else, ask me for this session's goal and wait for my reply.
"queue" means work the open OpenSpec queue.

Start
1. Read .state/99_next_action.md if present, `openspec list` in the root and each submodule
   that has openspec/, open issues and PRs in the code repos, docs/adr/ if present.
2. Turn the goal into an ordered queue of OpenSpec changes: unfinished changes first, then
   new ones, then bugs and Dependabot PRs. Include a gpui-kit upgrade check.
3. Post the queue and the open questions (numbered, one decision each, with a
   recommendation). Start unblocked items without waiting.

Loop, per item
4. No change yet -> write it (opsx:propose). Ask me about unsettled product or design
   choices; don't guess. A lasting architecture decision gets an ADR in docs/adr/.
5. Brief: briefs/<date>.md, <=15 lines per task: repo, base branch, files, ADRs,
   acceptance test.
6. Dispatch by language: Rust->Rustacean, Swift->Jonathan, Go->Gopher, UI/UX->Michaelangelo.
   2 builders max, one task each, worktree at worktrees/<repo>-<topic>.
   Report <=150 words: PR link, gate result, risks.
7. Review by someone other than the author, one round; second only for a blocker or
   plugin host/sandbox, auth or concurrency changes. Merge when approved and green,
   with a merge commit. Never squash; if a repo still allows squash merging, tell me.
8. Tick tasks, archive finished changes, bump submodule pointers inside-out,
   update .state/99_next_action.md. Then take the next item.

Releases: never start one without my OK
9. After each item, add one line per repo with unreleased commits. Suggest a release when
   an MVP or milestone is reached, or a downstream repo needs the new version. Keep working.
10. On my OK for named repos, run to completion, libraries before consumers. Same flow
    everywhere: Prepare Release on develop -> check version and CHANGELOG on the release PR
    -> merge it into master -> Tag Release -> Release publishes and merges back to develop.
    Merging is one step of a release, never a way to start one.
    Exception until fixed: Apps/rust still releases on any push to master, so don't merge
    into its master without my OK.
    Verify the tag, GitHub Release, published artifacts and merge-back, then bump
    consumers. Never pin an unreleased version.
    Follow each repo's RELEASING.md and workflows, except where they suggest squashing.
    docs/git-flow.md is out of date.

Always
- CI waits: one background watcher per PR; never poll in the foreground.
- Close each builder when its PR merges.

End (queue empty, goal met, or I say wrap up)
11. Security and smell check on the diff since each last release tag; findings in a file,
    <=400-word summary. UX pass if UI changed.
12. Report: shipped, released, unreleased, blocked, next. Update .state/.
```
