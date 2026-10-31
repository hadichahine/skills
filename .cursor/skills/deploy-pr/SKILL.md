---
name: deploy-pr
description: Deploy a GitHub pull request after two subagents list requirements and absolute blockers, then a short deployment plan the user approves. Use when this skill is attached, or when the user asks to deploy a PR, ship a pull request, or roll out a branch. Checks out the PR, asks before downtime, commits deploy scripts to that PR, and stops when CI already deploys the change.
disable-model-invocation: true
---

# Deploy PR

Deploy the PR the user names. End state: that branch's change is what the target environment runs, and every deploy script you wrote or changed is committed on the PR.

Do not use extra skills unless instructed.

## User messages

Say almost nothing. Three kinds of message, and nothing else:

1. **A request.** One sentence. Only what you need from them: a missing PR, a decision you cannot look up, access you cannot get, a blocker they must clear, approval of the plan, or a new downtime step. No status, no recap, no recommended answer, no "which list".
2. **Start.** When step 4 begins, before the first deploy command: `Deploying.`
3. **Done.** When the plan finishes: `Deployed.`

Do not narrate checkout, subagents, commits, or steps. Do not show requirements or blockers unless that text is the request.

If a step fails, one sentence: the step and the error. Then stop.

If CI already ships the change, one sentence: the workflow that deploys it. Then stop.

## Input

Need a PR: number, GitHub PR URL, or the PR for the current branch (`gh pr view`).

If none of those exist, stop and ask. Do not pick a PR from chat history.

Parse `owner/repo` and the number from a URL; otherwise use the current repo.

## Hard rules

- Use `gh` for all GitHub work. Internet access is required (not sandboxed). The sandbox cannot access GitHub.
- never force push ever. Never skip hooks. Never merge the PR.
- Check out the PR branch. Do not create a branch. Do not deploy from `main` unless that is the PR head.
- When in doubt, ask. Do not guess the cluster, account, environment, or which script is safe to run.
- A blocker stops the process. Do not plan or deploy while one remains.
- Downtime needs the user's approval before the action. Approval of a draft is not approval to run it.
- If CI already deploys this change, make no edits. Tell the user and stop. Continue only if they then ask for a change.
- Commit deploy scripts you write or change onto the PR. Do not commit secrets, `.env`, or kubeconfigs.
- Do not print secret values.
- When AWS is required, use only the profile in the repo-root `.aws-profile` file. Read that file, trim whitespace, set `AWS_PROFILE` to that value (and pass `--profile` only with that value). Do not use `default`, the caller’s existing `AWS_PROFILE`, `~/.aws/credentials` default, or any other profile. If `.aws-profile` is missing, empty, or contains more than one profile name, stop. Do not invent or fall back.

## Workflow

```
Deploy:
- [ ] 1. Identify the PR and check it out
- [ ] 2. Requirements and blockers, in two subagents
- [ ] 3. Deployment plan. Wait. Comment it on the PR when approved
- [ ] 4. Wait for approval to proceed. Then commit scripts and run the plan
```

### 1. Identify the PR and check it out

```bash
gh pr view <n> --json number,url,title,body,state,isDraft,headRefName,baseRefName
```

`--repo owner/repo` when the URL is another repo.

Work in that repo's local clone. If the current directory is a different repo, find the clone whose `origin` is `owner/repo`. If you find none or more than one, stop and ask. Do not clone unless the user tells you where.

If the PR is not `OPEN`, stop and ask. Do not deploy a closed or merged PR unless they confirm that target.

If `isDraft` is true, say so and ask before continuing.

```bash
gh pr checkout <n>
git pull
```

If already on that branch, pull. If on a different branch and the tree is dirty, stop and ask. Do not stash.

### 2. Requirements and blockers

Launch two subagents in parallel (Task tool, `generalPurpose`). Do this before any plan and before any deploy command.

1. [requirements.md](requirements.md)
2. [blockers.md](blockers.md)

They cannot talk to the user. Each ends with `QUESTIONS` or `DONE`.

- On `QUESTIONS`: ask the user only the missing decision or access, in one sentence. Do not relay the ❓/➡️ format or the recommended answer. Resume that subagent with their answer. Repeat until `DONE`.
- On `DONE`: keep the returned list. Do not rewrite it. Do not show it to the user.

Every prompt must include: the repo's full path, the PR number and URL, the PR title and body, the changed files, and the instruction to read its file and follow it exactly. Tell it not to edit files, not to deploy, and not to comment on GitHub.

Facts in the repo, on GitHub, or in the cluster are the subagent's job. Do not ask the user for those. Ask only the open decisions and the access you cannot get yourself.

**Blockers first.** If the blockers list is not empty, the request is the blocker and what would clear it. One sentence. Then stop. A blocker is absolute. Do not write a plan over it. Do not turn it into a warning. If the user clears one, re-check that fact, then continue. If they cannot clear it, the process is finished. Say nothing more.

**CI.** If requirements say CI ships this change, one sentence naming the workflow. Make no edits. Do not comment on the PR. Stop. If the user then asks for a change, make that change and show the updated plan. No other text.

### 3. Deployment plan

Write the plan only after both subagents are `DONE`, every blocker is cleared, and every open decision is answered.

Short sentences. One fact each. Say downtime on the step that causes it. Say how long that step takes and how long the deploy takes.

```markdown
## Deployment plan

#<n> <title>
Estimated time: <total>

1. <what you will run>. Downtime: none. ~<time>.
2. <what you will run>. Downtime: <what stops, for how long>. ~<time>.

Scripts:
- <path> — <create or change>. <one sentence>.
- none.

CI does not ship this.
```

Send the plan and stop. No intro and no closing question. The plan is the request for approval. The first showing is not approval. Silence is not approval.

The user may change the plan in conversation.

- They ask for a change: make it, including script edits. Send the new plan. No summary of the edits. Do not comment yet. Do not deploy yet.
- They approve this plan: comment it on the PR (`gh pr comment <n> --body-file …`). Then one sentence: `Say proceed to deploy.` Do not run it yet.
- They approve this plan and tell you to proceed in the same message: comment, then do step 4.

Treat as approval only a clear yes to the current plan ("approved", "lgtm", "ship the plan"). A request to change it is not approval.

Downtime in the plan is the ask. Do not also ask them to re-approve those lines before commenting. Do not run them until step 4.

### 4. Proceed

Wait until the user tells you to proceed ("proceed", "deploy", "do it", "go"). Plan approval alone does not start the deploy.

Say `Deploying.` Then:

1. Commit deploy scripts you created or changed. Push (`-u` if no upstream; never force push). Message matches the repo's `git log` style. Include only those scripts, plus edits the user asked for while reviewing the plan.
2. If the plan is not already a PR comment, comment it now.
3. Run the plan in order. Do not report steps as they finish.
4. Before any downtime step that is not in the approved plan, stop and ask for that step only. This includes scaling to zero, Recreate, rollout restart, helm upgrade, and terraform apply.
5. If a step fails, stop. One sentence: the step and the error. Do not invent a follow-up step.
6. Further script fixes during the run get committed and pushed the same way.

When the plan has finished, say `Deployed.` Nothing else.

## Plan voice

```markdown
## Deployment plan

#40 Replace the per-turn agent spawn with a long-lived SDK host
Estimated time: 20 min

1. `./agents/build.sh runtime` pushes `ghcr.io/hadichahine/runtime:latest`. Downtime: none. ~8 min.
2. `./agents/build.sh plan-issue` and `./agents/build.sh browser-qa` push the type images. Downtime: none. ~10 min.
3. `./agents/apply.sh` applies the chart. The gateway template changed, so Helm rolls it. Downtime: `telegram-gateway` uses Recreate. Polling stops until the new pod is Ready. In-flight waits drop. ~2 min.

Scripts:
- none. `build.sh` and `apply.sh` already do this.

CI does not ship this. This repo has no GitHub Actions workflow.
```

That shape is an example for a chart-and-image PR. Do not reuse its commands on another PR.

## Access and onboard scripts

Missing kubectl, docker, a kubeconfig, a registry login, or a token is a requirement. Check the repo before asking.

- An onboard script already collects it: the plan step is to run that script. Do not ask in chat for values the script asks for.
- Nothing collects it: write a script in the repo's existing onboard style. The plan names the path. The human runs the prompts. You commit it in step 4.
- You can do the step yourself with access already on the machine: do that in step 4. Do not write a script for it.

A script that scales, restarts, or applies against a live release has its downtime written in the plan.
