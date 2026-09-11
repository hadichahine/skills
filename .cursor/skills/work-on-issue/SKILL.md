---
name: work-on-issue
description: Implement a GitHub issue by number or URL and open a PR that closes it. Requires the user to give the issue number or URL — do not infer it. Use when the user attaches this skill or asks to work on an issue.
disable-model-invocation: true
---

# Work on Issue

Implement a GitHub issue. The end result is a PR against the issue.

don't use any extra skills unless instructed.

## Input

the issue number or url should be given. dont infer what issue to use.

Accept only what the user gives in this message:

- Issue number (e.g. `123`) — current repo
- GitHub issue URL (`https://github.com/owner/repo/issues/123`)

If neither is given, stop and ask. Do not pick an issue from chat history, branch names, open issues, or anything else.

Parse `owner/repo` and the issue number from a URL; otherwise use the current repo.

## Hard rules

- Don't use any extra skills unless instructed.
- the issue number or url should be given. dont infer what issue to use.
- never force push ever.
- if the current branch is not `main` dont work and stop.
- pull `main` before starting always.
- use a new branch when working.
- The deliverable is a PR that closes the issue. Do not stop at a local commit.
- Do not expand scope beyond the issue.
- Use `gh` for all GitHub work.
- Internet access is required (not sandboxed). The sandbox cannot access GitHub.
- Never skip hooks or rewrite history.
- When AWS is required, use only the profile in the repo-root `.aws-profile` file. Read that file, trim whitespace, set `AWS_PROFILE` to that value (and pass `--profile` only with that value). Do not use `default`, the caller’s existing `AWS_PROFILE`, `~/.aws/credentials` default, or any other profile. If `.aws-profile` is missing, empty, or contains more than one profile name, stop. Do not invent or fall back.

## Branch

use a new branch when working. Infer the name from the issue number and title. Slugify the title: lowercase, non-alphanumeric → `-`, collapse repeats, trim.

Format: `<number>-<slugified-title>`

**Example:** issue `42` titled `Add dark mode toggle` → `42-add-dark-mode-toggle`

## Workflow

1. **Fetch the issue**

   ```bash
   gh issue view <n> --json number,title,body,labels,comments,url,state
   ```

   For a URL in another repo, pass `--repo owner/repo`.

2. **Check state before coding**

   - if the current branch is not `main` dont work and stop.
   - pull `main` before starting always (`git pull`).
   - If the issue is closed, stop and say so.
   - If a PR already targets it, stop and say so. Do not switch to that branch.
   - If the working tree has unrelated dirty files, stop and ask before touching them.
   - use a new branch when working. Create it from updated `main` using the Branch format above.

   ```bash
   git checkout -b <number>-<slugified-title>
   ```

3. **Implement**

   Read the issue (and comments). Implement only what it asks.

   Analyze the project's runtime and package manager before running anything. Match existing conventions.

   If the work needs AWS, use only `.aws-profile` as in Hard rules. Export `AWS_PROFILE` from that file before any `aws`, Terraform, or SDK call.

4. **PR against the issue**

   Commit, push (`-u` if no upstream; never force push ever), and open the PR with `gh pr create`.

   PR body must include `Closes #<n>` so GitHub links and auto-closes the issue.

   Follow the repo's commit and PR style (`git log`, existing PRs). Title should make the issue's intent obvious.

5. **Show the result**

   Run any dev servers if theyre not run to show the result if anything is worth showing (UI stuff). if it's an api/backend only change no need.

   - Check existing terminals first. Reuse a server that is already running.
   - For UI changes, start the project's dev server and give the user the URL.
   - Skip this for API/backend-only work.
