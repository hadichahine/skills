---
name: verify-issue
description: Walk a GitHub issue's How to verify section (Gherkin and named proofs from plan-issue acceptance) against the linked PR and attach screenshots, HTTP, and command output as evidence. Use when this skill is attached, or when the user asks to verify an issue, run acceptance, collect proof, or attach evidence to a PR.
disable-model-invocation: true
---

# Verify Issue

Read `## How to verify` on a GitHub issue (written by plan-issue acceptance). Load the closing PR from the issue. Perform those checks. Post the named proof as comments on that PR.

Do not implement, do not fix failures, do not change product code. Do not use extra skills unless instructed.

## Input

Accept only what the user gives in this message:

- Issue number (e.g. `123`) — current repo
- GitHub issue URL (`https://github.com/owner/repo/issues/123`)

If neither is given, stop and ask. Do not pick an issue from chat history, branch names, or open items. Do not require a PR — load it from the issue.

Parse `owner/repo` and the number from a URL; otherwise use the current repo.

## Hard rules

- Don't use any extra skills unless instructed.
- Do not run lint. Not as a scenario and not as a preamble check, even if How to verify names it.
- Do not invent tests. Only what `## How to verify` names (Gherkin, named commands, named proofs). Other issue sections are context for operating the app, not extra cases.
- Do not edit the issue body, the PR body, labels, or product files. Do not merge. Do not close the issue. Do not commit evidence to the branch.
- never force push ever. Never skip hooks.
- Use `gh` for all GitHub work. Internet access is required (not sandboxed).
- Evidence goes on the **PR** as comments with `--attach`. Not a commit. Never put scenario results on the issue. The issue gets a comment only when verification aborts (see Abort).
- The PR must be loaded from the issue (`closedByPullRequestsReferences`). It must be open and not draft. Draft → abort.
- Never fabricate a pass. BLOCKED is not PASS.
- Verify against a locally running app. Do not fall back to deployed. Discover how to run via the explore subagent; this session starts the servers. If it is not runnable locally, abort — no scenarios, no PR comments.
- One subagent per scenario. The parent does not walk Given/When/Then itself. Run them in How to verify order, not in parallel.
- When AWS is required, use only the profile in the repo-root `.aws-profile` file. Read that file, trim whitespace, set `AWS_PROFILE` to that value (and pass `--profile` only with that value). Do not use `default`, the caller’s existing `AWS_PROFILE`, `~/.aws/credentials` default, or any other profile. If `.aws-profile` is missing, empty, or contains more than one profile name, abort (see Abort). Do not invent or fall back.

## Source of truth

`## How to verify` is the spec. Typical shape (plan-issue acceptance):

- Optional preamble: setup once, repo checks, environment URLs
- `###` groups
- `gherkin` fences with `Scenario:` / Given / When / Then
- A `**Proof:**` line listing the artifacts for that group

If the heading is missing or the section is empty, stop. Acceptance has not been run.

Follow the preamble's setup (which apps, unpacked extension, sign-in). Always against a locally running app — see Local run. Do not use deployed admin/public URLs when local ones exist.

If it names a test runner, run those commands. If it says there is no runner, walk the scenarios yourself. Named typecheck or other repo checks are extra proofs, not a substitute for the scenarios. Do not run lint, even if How to verify names it.

## Evidence

Save files under a temp dir (`/tmp/verify-issue-<n>/`), never in the repo.

| Proof named | What to collect |
| --- | --- |
| Screenshot / UI Then | Screenshot of **that state**. Key states, not a single after shot. |
| HTTP / CDN / status | Method, URL, status, short body snippet |
| Command / runner | The command, exit code, proving tail of output (not a megabyte log) |
| Absent UI / absent row | Screenshot or query that shows it is not there |

Need `gh` ≥ 2.99.0 (`gh pr comment --help` lists `--attach`). If missing, stop and say to upgrade. Do not fall back to committing files.

Write the comment markdown with local image paths so `--attach` rewrites them:

```markdown
![empty bag, Send disabled](/tmp/verify-issue-1/send-disabled.png)
```

```bash
gh pr comment <pr> --body-file /tmp/verify-issue-<n>/comment.md \
  --attach '/tmp/verify-issue-<n>/send-disabled.png#empty bag, Send disabled'
```

- Repeat `--attach` per file. Same path cannot be attached twice — copy the file if two places need it.
- Max 50 attachments per comment. Split by `###` group if over.
- Images/video only via `--attach` (png, jpeg, gif, webp, svg, mp4, mov, webm). Put command/HTTP proof in fenced blocks in the body.
- Alt text after `#` on `--attach` only matters when the body does not already reference that path.

## Results

Post results as **PR comments** only (`gh pr comment`). Never as issue comments.

Each scenario is **PASS**, **FAIL**, or **BLOCKED**.

- **PASS** — every Then held, named proof attached
- **FAIL** — you ran it; a Then did not hold. Attach what you saw
- **BLOCKED** — could not perform it yet. Research how to unblock (see Unblock) before keeping BLOCKED. Do not skip silently.

The parent relays leftover state into the next scenario prompt when a Given continues from an earlier Then (e.g. Send, then picker). When the next Given needs a clean start, clear what the previous test left (see Between runs).

## Abort

If verification cannot start — no ready PR, the PR is draft, the app is not runnable locally (subagent `Cannot run` is non-empty, install/start fails, a health check never passes, or `.aws-profile` is required and unusable) — stop immediately. Do not run scenarios. Do not comment on the PR. Do not use deployed URLs.

Post once on the **issue** (`gh issue comment <n>`), then stop:

```markdown
## Verification aborted

<one-line reason>. No scenarios were executed.

- <what failed: draft PR, missing env, failed start, health check, …>
- <PR URL or command, if any>
```

Do not print secret values. Then tell the user the issue comment URL.

## Workflow

```
Verify:
- [ ] 1. Fetch issue + How to verify
- [ ] 2. PR from the issue (must be open, not draft)
- [ ] 3. Discover how to run locally (subagent)
- [ ] 4. Start locally and health-check
- [ ] 5. One subagent per scenario; unblock with the user when needed; clear state when the next case needs a clean start
- [ ] 6. Comment results on the PR
- [ ] 7. Report
```

### 1. Fetch

```bash
gh issue view <n> --json number,title,body,labels,comments,url,state,closedByPullRequestsReferences
```

`--repo owner/repo` when the URL is another repo. Extract `## How to verify` (until the next top-level `##` or end of body).

### 2. PR from the issue

The PR comes from the issue. Use `closedByPullRequestsReferences` (PRs that close this issue). Then load each:

```bash
gh pr view <pr> --json number,title,url,state,isDraft,headRefName
```

A PR is **ready** only when `state` is `OPEN` and `isDraft` is `false`.

- None linked → abort (see Abort)
- Linked but none ready (all draft, merged, or closed) → abort. If the only open PR is draft, say so
- Several ready → stop and ask which
- One ready → use it

Do not verify a draft. Do not comment results on a draft.

```bash
gh pr checkout <pr>
git pull
```

If already on that branch, pull. If on a different branch and the tree is dirty, stop and ask. Do not create a new branch.

### 3. Discover how to run locally

The app under test must run locally. Do not skip this and hit production.

Launch a subagent (Task tool, `explore`, very thorough). Its only job is to find how to run this repo locally. It must not start long-running servers (they would not belong to this session). It must not edit files.

Prompt must include: the repo's full path, the How to verify preamble, and the instruction to read README, package/workspace scripts, compose/Makefile, env examples, and `.aws-profile`.

The subagent ends with `DONE` followed by:

```
## Local run
- Apps: name → start command, cwd, URL, health check
- Install: …
- Env: files and vars required (do not print secret values)
- Already running: …
- Cannot run: … (missing deps, missing env — empty if runnable)
```

If `Cannot run` is non-empty, abort (see Abort). Do not fall back to deployed.

### 4. Start locally

Using the recipe:

1. Check existing terminals. Reuse a server that already matches an app URL and passes its health check.
2. Install if needed. Start anything not running. AWS: `.aws-profile` as in Hard rules.
3. Sign in only with credentials already in the repo env or that the user supplies — do not invent.
4. Hit every health check until it passes. If install, start, or a health check fails, abort (see Abort).

Use those local URLs for every scenario. Rewrite preamble production URLs (admin, public, API) to the local ones. Leave external proofs (CDN, third-party) as How to verify names them.

### 5. Run each scenario in a subagent

Repo checks from the preamble (typecheck, named runners — never lint): one subagent for that bundle. Skip any lint command.

Every `Scenario:` is its own subagent (Task tool, `generalPurpose`). Sequential, How to verify order. Do not parallelize. The parent does not perform the scenario.

Prompt must include: the repo's full path, local URLs from the recipe, the single Scenario (full Gherkin), that group's `**Proof:**` line, the temp dir and a filename prefix (`01-send-disabled`, …), any state from earlier DONE outputs this Given needs, and: do not edit files, do not post to GitHub, walk Given/When/Then on the real local app (browser for UI, curl/gh/shell for HTTP and commands), write proof files into the temp dir, do not invent tests.

The subagent ends with `DONE` followed by:

```
## Result
- Scenario: <name>
- Status: PASS | FAIL | BLOCKED
- Evidence: <absolute paths>
- Notes: <short; why FAIL/BLOCKED>
- State for later: <ids, names, URLs this test created — or none>
- Left in the app: <bag, form, pick, test rows — or none>
```

If the subagent does not return `DONE`, treat it as BLOCKED and Unblock.

#### Unblock

When a scenario is BLOCKED, do not leave it blocked yet. Find how to make that Given/When possible: the subagent Notes, How to verify preamble, README, and the repo.

- **Agent can unblock** (start a missing local URL, reuse a terminal, sign in with env already in the repo) → do that, then re-launch the same scenario subagent.
- **User can unblock** (host Chrome, load unpacked extension, OS/notification permission, log into a source site, a secret not in the repo) → stop and ask. Give numbered steps only they can do. Wait. When they say it is done, re-launch that scenario. Do not continue to the next scenario while waiting.
- **Not unblockable that way** (would need product code changes, or no user step would make the scenario executable here) → keep BLOCKED with the reason. Do not ask for theater.

Do not invent credentials. Do not change product code to unblock. If the same blocker remains after one user attempt, keep BLOCKED.

Do not stop the whole run on one FAIL. If a failed or still-BLOCKED Given makes later scenarios unrunnable, Unblock those too if they are the same missing setup; otherwise mark them BLOCKED without launching them.

#### Between runs

Before the next scenario, read its Given.

**Continues** (Given needs what the last test created — named stash, bag still full, unused picker row) → do not clear that. Pass `State for later` into the next prompt.

**Clean start** (Given is an empty/unstarted bag, no pick, visitor with no leftover, a new create flow, “no stash row”, etc.) → clear what the previous test left so that Given is actually true. Use the app: discard bag, cancel/leave create, clear a pick, remove verification-only rows this run created. Do not restart servers. Do not treat a page reload as the cleanup.

Clear only leftovers from this verification. Do not wipe unrelated local data.

### 6. Results on the PR

When all runnable scenarios are done (or you cannot continue after local run succeeded), post **comments on the PR** (`gh pr comment`). That is the only place results go. One comment if ≤50 files; otherwise one comment per `###` group.

```markdown
## Verification

Issue: #<n> — <title>
How to verify: <issue url>#how-to-verify

| Group | Scenario | Result |
| --- | --- | --- |
| Companion | Image context menu uses the pink P | PASS |
| Send | Any Send failure is all-or-none | FAIL |
| Companion | One bag across Chrome restarts | BLOCKED — needs host Chrome |

### <group heading>

**Scenario: Send stays disabled while the bag is empty** — PASS

![empty bag, Send disabled](/tmp/verify-issue-1/send-disabled.png)

**Scenario: Stash APIs reject non-admins** — PASS

`GET /api/admin/stashes/presign` no token → `401`
`GET /api/admin/stashes/presign` non-admin → `403`

### Summary

- Passed: N
- Failed: N
- Blocked: N
```

Do not edit a previous verification comment. Post a new one.

### 7. Report

PR comment URL(s). Counts of PASS / FAIL / BLOCKED. List FAIL and BLOCKED by scenario in one line each. No extra commentary.
