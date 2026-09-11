---
name: cleanup-merged-branch
description: Switch from a work-on-issue feature branch back to main and delete the branch locally, only if the related PR is closed or merged. Use when this skill is attached, or when the user asks to clean up a feature branch, switch back to main after a PR, or delete a finished issue branch.
disable-model-invocation: true
---

# Cleanup Merged Branch

when im in a feature branch (anything that is formatted according to the work-on-issue skill) and this skill is used. you should switch back to main only if the pr related has been closed/merged. delete the branch locally.

## Hard rules

- Use `gh` for all GitHub work.
- Internet access is required (not sandboxed). The sandbox cannot access GitHub.
- Never force push. Never skip hooks. Never delete the remote branch.
- Stay on the current branch unless the related PR is `MERGED` or `CLOSED`.
- Do not use extra skills unless instructed.

## Feature branch

work-on-issue format: `<number>-<slugified-title>` (e.g. `42-add-dark-mode-toggle`).

If the current branch is `main`, or does not match `^[0-9]+-.+`, stop.

## Workflow

1. **Identify the branch and PR**

   ```bash
   git branch --show-current
   gh pr view --json number,title,url,state,headRefName
   ```

   The related PR is the one for the current branch. If `gh pr view` fails, there is no related PR — stop. Do not switch.

2. **Gate on PR state**

   - `OPEN` → stop. Stay on the branch. Say the PR is still open and give the URL.
   - `MERGED` or `CLOSED` → continue.
   - Any other state → stop.

3. **Switch to main and delete locally**

   Remember the feature branch name. Then:

   ```bash
   git checkout main
   git pull
   git branch -D <feature-branch>
   ```

   Use `-D` (GitHub is the source of truth; squash merges are not fully merged in git).

   If checkout fails (dirty tree, etc.), stop. Do not delete the branch.

4. **Report**

   Say you are on `main`, that the local feature branch was deleted, and the PR number + state + URL.
