---
description: Merge the current branch's PR (rebase-merge by default, keeps every commit), restack and retarget any stacked PRs, delete the branch, and pull latest
allowed-tools: Bash(git *) Bash(gh api *)
argument-hint: "[squash]"
---

Merge the current branch's PR into its base, then automatically restack any PRs stacked on top of it. The merge method is **rebase** by default, which keeps every commit on the base branch (checkpoints, `git bisect`, per-commit RCA). Only use squash if the user passed `squash` as the argument. Every GitHub call is `gh api` REST: never `gh pr` or `gh repo`, which use GraphQL and fail in Claude Code cloud sessions. Run these steps in order:

1. **Check branch**: Run `git branch --show-current` and remember the name as `<branch>`.
   - If on `main` or `master`, stop and tell the user there is nothing to merge.

2. **Check for uncommitted changes**: Run `git status --short`.
   - If there are uncommitted or untracked files, stop and tell the user to commit or stash their changes first.

3. **Find the repo and the PR**: Run `git remote get-url origin | sed -E 's#\.git$##; s#.*[:/]([^/]+/[^/]+)$#\1#'` and remember it as `<owner>/<repo>`. Then run `gh api 'repos/<owner>/<repo>/pulls?state=open&head=<owner>:<branch>' --jq '.[] | {number, base: .base.ref}'` and remember them as `<number>` and `<base>`.
   - If it prints nothing, stop and tell the user `<branch>` has no open PR.

4. **Record the stack before merging**: Run `git fetch origin`.
   - Compare `git rev-parse <branch>` with `git rev-parse origin/<branch>`. If they differ, stop and tell the user to push or pull first, so the merged PR is exactly what is local.
   - Walk the stack: list open PRs whose base is `<branch>` with `gh api --paginate 'repos/<owner>/<repo>/pulls?state=open&base=<branch>&per_page=100' --jq '.[] | {number, head: .head.ref}'`, then repeat for each of those heads, and so on. Keep the result as an ordered list of descendants, parents before children.
   - For `<branch>` and every descendant, record its current tip with `git rev-parse <name>` (use the local branch; if a descendant has no local branch, `git rev-parse origin/<name>`). These tips are the cut points for the restack, so write them down before merging.
   - Do this before merging. Once the branch is deleted, GitHub closes any PR that still targets it instead of retargeting it.

5. **Merge**: Run `gh api -X PUT repos/<owner>/<repo>/pulls/<number>/merge -f merge_method=rebase` (or `-f merge_method=squash` if the argument was `squash`).
   - Rebase keeps each commit's content and message as its own commit on `<base>`. Squash collapses the PR into one commit and loses the per-commit history, so never choose it unprompted.
   - If it fails (HTTP 405: not mergeable, or checks or reviews pending; HTTP 409: the branch moved), stop and show the user GitHub's message.

6. **Retarget direct children**: For each open PR whose base was `<branch>`, run `gh api -X PATCH repos/<owner>/<repo>/pulls/<n> -f base=<base> --jq .base.ref`.
   - This must happen before step 7. Deleting the branch first closes dependent PRs rather than retargeting them.
   - If any retarget fails, stop. Do not run step 7, and tell the user which PRs still target `<branch>`.

7. **Delete the remote branch**: Run `git push origin --delete <branch>`.
   - Best-effort: some environments (Claude Code cloud sessions) refuse branch deletes. If it fails, warn the user that `<branch>` is still on origin and needs deleting from GitHub, then carry on. The merge already succeeded.

8. **Restack descendants**: Run `git fetch origin`, then for each descendant in order:
   - New parent: `origin/<base>` for a direct child of `<branch>`, otherwise the already-restacked parent branch.
   - Old parent tip: the tip recorded in step 4 for that descendant's parent (for a direct child, the tip of `<branch>`).
   - Run `git rebase --onto <new parent> <old parent tip> <descendant>`. This replays only the descendant's own commits. It works whether the parent was rebase-merged or squashed, because the parent's old commits are cut off by hash.
   - If a rebase stops on a conflict, stop everything. Tell the user which branch conflicted, which branches are already restacked, and which are still pending. Do not guess at a resolution unless it is trivial, and never run `git rebase --skip` or `--abort` on the user's behalf.
   - After each successful rebase, run `git push --force-with-lease origin <descendant>`. Never use plain `--force`.

9. **Switch branch and pull**: If there are descendants, ask the user whether to check out the first direct child (name it) or stay on `<base>`. Otherwise run `git checkout <base> && git pull`. When staying on or returning to `<base>`, run `git pull` so it is up to date. When the user checks out a child instead, `git pull` is not possible without leaving it, so fast-forward the local base in place with `git fetch origin <base>:<base>` (it refuses non-fast-forwards, so it cannot clobber local commits; if it refuses, say so in the report and carry on).

10. **Clean up local branches**: Run `git fetch --prune`, then list local branches whose upstream is gone with `git branch -vv | grep ': gone]'`. For each one that is not the checked-out branch:
    - Run `git cherry origin/<base> <name>`. Use `origin/<base>`, not the local `<base>`: the local branch is stale whenever the user chose a child branch in step 9 (it is only pulled when staying on `<base>`), and a stale base makes already-merged commits show as `+`. Only if it prints no `+` lines (every commit is already on `<base>` by patch, which also holds after a rebase-merge) delete it with `git branch -D <name>`. `-d` would refuse after a rebase-merge because the hashes changed.
    - If it prints any `+` line, leave the branch alone and name it in the report as having commits not on `<base>`.
    - Never delete a branch that still has an upstream, and never delete a branch just because its name looks old.

11. **Report**: show the branch that was merged and the method used, list every PR that was retargeted or restacked and force-pushed (with its new base), name any local branches that were deleted or skipped in step 10, and confirm which branch the user is on and that it is clean. Remind the user that the descendants were rewritten and pushed, so any other checkouts of them need a reset.
    - If the remote delete was refused, repeat that `<branch>` still needs deleting on GitHub.
    - If the PR had no descendants, this is a plain merge: just confirm the user is on a clean, up-to-date `<base>`.
