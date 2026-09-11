---
name: plan-issue
description: Orchestrate planning of a GitHub issue into a fully specified, agent-implementable plan. Runs three subagent phases — grooming (what should/shouldn't be done), architecture and design (how it should be done), and a final review that defines how to verify the work with proofs. Use when the user asks to plan, groom, spec, or refine a GitHub issue.
disable-model-invocation: true
---

# Plan Issue

Turn a GitHub issue into a plan complete enough for an agent to implement it. The issue body ends up with four sections, populated across three phases. Each phase runs in its own subagent.

## Input

The issue number (current repo) or a full GitHub issue URL must be given by the user. Do not infer it. If neither is given, stop and ask.

Use `gh` for all GitHub work.

## Issue template

The issue body is rewritten into exactly these sections:

```markdown
## What should be done

## How should it be done

## What shouldn't be done

## How to verify
```

Seed **What should be done** with the issue's original description before phase 1. Never lose original content.

## Subagent protocol

Every phase runs as a subagent (Task tool, `generalPurpose`). Subagents cannot talk to the user, so phases that grill follow this protocol:

- The subagent ends its response with either `QUESTIONS` followed by a round of questions, or `DONE` followed by final section content.
- On `QUESTIONS`: present the round to the user verbatim (keep the ❓/➡️ format), collect answers, resume the same subagent (Task `resume`) with the answers. Repeat until `DONE`.
- On `DONE`: write the returned sections into the issue body with `gh issue edit <n> --body-file`.

Every subagent prompt must include: the repo's full path, the issue number and URL, the current issue body, the issue comments, and the instruction to first read its phase file and follow it exactly.

## Workflow

1. **Fetch the issue**

   ```bash
   gh issue view <n> --json number,title,body,comments,url,state
   ```

   For a URL in another repo, pass `--repo owner/repo`. If the issue is closed, stop and say so.

2. **Restructure the body** into the template above, seeding What should be done with the original description. Push with `gh issue edit`.

3. **Phase 1 — Grooming.** Launch a subagent instructed to read and follow [grooming.md](grooming.md). Run the question-relay loop. It returns final content for **What should be done** and **What shouldn't be done**. Update the issue.

4. **Phase 2 — Architecture and design.** Launch a subagent instructed to read and follow [architecture.md](architecture.md). It runs autonomously (no questions) and returns **How should it be done**. Update the issue.

5. **Phase 3 — Final review.** Launch a subagent instructed to read and follow [review.md](review.md), passing the full four-section plan. Run the question-relay loop if it raises questions. It returns **How to verify** plus any amendments to the other sections. Update the issue.

6. **Report.** Link the issue URL and summarize the final plan briefly.

## Hard rules

- Do not implement anything. The deliverable is the populated issue, not code.
- Phases run strictly in order; each builds on the previous one's output.
- Do not edit the issue title or labels unless asked.
- Do not skip the relay loop by answering grilling questions yourself; decisions belong to the user.
