---
description: Prepare and open a pull request to an open source repo you don't own, so it merges without the maintainer fixing it
disable-model-invocation: true
allowed-tools: Bash(git *) Bash(gh api *) Skill(branch) Skill(commit)
---

Prepare a contribution to someone else's repo, then open the PR from my fork. The goal is a PR the maintainer can merge without pushing a commit of their own. Every GitHub call is `gh api` REST: never `gh pr` or `gh repo`, which use GraphQL and fail in Claude Code cloud sessions.

Stop and ask me before anything that reaches the upstream repo: opening the PR, commenting, pushing to a branch a maintainer has pushed to.

## 1. Read the house rules

1. Find `<upstream>` as `<owner>/<repo>`: the `upstream` remote if there is one, else the fork's parent (`gh api repos/<fork> --jq .parent.full_name`).
2. Read in full: `CONTRIBUTING.md`, the PR template (`.github/PULL_REQUEST_TEMPLATE*`), and any `AGENTS.md` or `CLAUDE.md`.
3. List every hard requirement found, such as docstring format, doctest `Examples:` sections, test layout, changelog entries and commit format. Step 7 checks the change against this list.
4. If the repo uses a CLA, tell me before any work starts, so I can confirm I've signed the current version. A project can publish a new version, which resets every signature.

## 2. Agree the approach

- If there's an issue, read it and every comment on it. If there's no issue and the change is more than a small fix, suggest opening one first.
- When more than one fix is possible, pick the route:
  - **One option is clearly right:** one PR, with the alternative and why it lost in the description.
  - **Either option is large or slow to throw away:** post the options on the issue and wait for a maintainer to pick.
  - **Both are small and the choice is the project's policy** (for example, keep supporting an old version or raise the minimum): two PRs are fine. Each description links the other and says to merge one, and the second stays a draft. Update both once a maintainer decides.

## 3. Size the change

- `git grep` every function, class and option the change touches, private ones included, and say what the change means for each caller.
- Give security paths extra attention: trust flags, deserialization, auth, file writes, anything that skips a check.

## 4. Messages users see

- Errors, warnings and docs point only to public options, never to private names (leading underscore).
- Before naming a minimum version of anything, check its release notes and security advisories. Recommend the safe version, not the first one that works.

## 5. Test it where it really runs

1. Install the dev dependencies the way the project's docs say.
2. Run its pre-commit hooks (`pre-commit run --all-files` if present), its linter and type checker, and the tests for every touched file.
3. Build the docs if docs were touched.
4. If any test needs hardware or a platform this session doesn't have (a GPU, macOS, Windows), **stop and tell me before the PR is opened**. Give the exact commands to run it on my machines, and wait for my results. The PR should say what I ran and on which hardware, never "not verified".

## 6. Review on the fork first

1. Use the `branch` and `commit` skills, following the upstream's commit format if it has one.
2. Push and open a PR against my fork's own default branch.
3. Review it against the step 1 list and steps 3 to 5. Request a Copilot review there if it's available.
4. Fix every finding, or say why it doesn't apply.

## 7. Open the real PR

1. Show me the title and body first, and wait for my go-ahead.
2. The body states the problem, the fix, the trade-offs, the issue it fixes, and what was tested and on what hardware.
3. Then open it:

   ```bash
   gh api -X POST repos/<upstream>/pulls -f head=<me>:<branch> -f base=<upstream default branch> -f title='<title>' -F body=@- --jq .html_url <<'EOF'
   <body>
   EOF
   ```

   Show me the URL it prints.

## 8. After it's open

- Check the CLA bot and every status check right away.
- Bot reviewers such as Copilot often run only once a maintainer requests them, a day or more later. When I come back to the PR, check for new reviews and answer every finding: fix it, or reply with the reason.
- Never push to a branch a maintainer has pushed to without asking them first. When a branch needs updating, merge the base in rather than rebasing, so their commits aren't rewritten.
- A draft PR is marked ready by its author once it can actually merge.
