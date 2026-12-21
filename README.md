# claude-skills

Custom skills for [Claude Code](https://github.com/anthropics/claude-code).

## Skills

### `/branch`
Creates a new git branch with a type-prefixed kebab-case name.

- Infers the type prefix and description from staged changes if they exist
- Prompts if no changes and no description is provided
- Format: `type/kebab-case-description` (max 50 chars)
- Types: `feat`, `fix`, `chore`, `refactor`, `docs`, `test`, `hotfix`

### `/commit`
Stages and commits changes using Angular commit format.

- Format: `type(scope): subject`
- Subject: lowercase, imperative mood, no trailing period, under 72 chars
- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`

### `/pr`
Creates a pull request, automatically chaining `/branch` and `/commit` as needed.

1. If on `main` or `master`, calls `/branch` first
2. If there are uncommitted changes, calls `/commit` first
3. Pushes the branch and opens a PR against the default branch via the REST API (`gh api`)

### `/merge`
Merges the current branch's PR, then restacks any PRs stacked on it and cleans up. Rebase-merges by default, which keeps every commit. Pass `squash` to squash instead.

1. Stops if on `main`/`master`, if there are uncommitted changes, or if the branch differs from its remote
2. Records the whole stack of PRs on this branch, and each branch's tip, before merging
3. Merges the PR through the REST API
4. Retargets each direct child PR to this PR's base
5. Deletes the remote branch (best-effort: a refused delete warns and carries on)
6. Rebases each stacked branch onto its new parent and pushes it with `--force-with-lease`
7. Switches to the base branch (or asks which child to check out) and pulls
8. Deletes local branches whose remote is gone and whose commits are all merged

Retargeting happens before the branch is deleted because deleting it first closes stacked PRs instead of retargeting them.

### `/contribute`
Prepares and opens a pull request to an open source repo you don't own, so the maintainer can merge it without fixing it first.

1. Reads the project's CONTRIBUTING.md, PR template and agent instructions, and checks for a CLA
2. Picks how to offer more than one fix: one PR, options on the issue, or two linked PRs for a policy choice
3. Checks every caller of what changes, with extra care on security paths
4. Runs the project's own hooks, type checks and tests, and stops for you to run anything that needs hardware the session lacks
5. Reviews the change on your fork before opening the upstream PR
6. Shows you the PR before opening it, then follows up on bot reviews and CLA checks

Use it for upstream contributions. Reviewing and merging your own repos' PRs is a different job.

### `/complete`
Closes out the current session. Makes no further edits or tool calls, and replies with a single `result:` line, which is what marks a background session as completed on the agent dashboard.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and running
- [GitHub CLI (`gh`)](https://cli.github.com/) installed and authenticated (`gh auth login`), required by `/pr`, `/merge` and `/contribute`. They call only `gh api` REST, never `gh pr`, so they also work in Claude Code cloud sessions, which block GitHub GraphQL.
- Git configured with a remote

## Installation

Clone this repo, then run the install script:

```bash
bash install.sh
```

This symlinks each skill directory into `~/.claude/skills/` so Claude Code can discover and invoke them.

> **Git Bash on Windows:** Enable Developer Mode (Settings > System > For developers > Developer Mode). Git Bash also needs `MSYS=winsymlinks:nativestrict` for `ln -s` to create real symlinks instead of copying directories — `install.sh` sets this automatically. If you previously ran install and got copies, remove them first: `rm -rf ~/.claude/skills/{branch,commit,complete,contribute,merge,pr}` then re-run `bash install.sh`.

## Usage

Open Claude Code inside any git repo and invoke a skill by name:

```
/branch
/commit
/pr
/merge
/contribute
```
