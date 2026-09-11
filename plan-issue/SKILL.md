---
name: plan-issue
description: Orchestrate planning into a fully specified, agent-implementable GitHub issue. Asks what should be done, creates or resumes an issue via phase labels, and runs four subagent phases — grooming, solution, tighten, acceptance. Use when the user asks to plan, groom, spec, or refine work into an implementable issue.
disable-model-invocation: true
---

# Plan Issue

Turn intent into a GitHub issue plan complete enough for an agent to implement. The issue body ends up with four sections, populated across four phases. Each phase runs in its own subagent. Progress is tracked with a phase label on the issue so the skill can resume from wherever it left off.

## Input

Optional: an issue number (current repo) or a full GitHub issue URL, when continuing an existing plan.

- If given: fetch the issue, read its phase label, and resume at that phase. Do not re-ask what should be done unless the first section is empty.
- If not given: ask the user what should be done, create a new issue with `gh`, seed the first section, label it `phase:grooming`, and start phase 1.

Do not infer an issue from chat history or open issues. Use `gh` for all GitHub work. Internet access is required (not sandboxed).

## Issue template

The issue body uses exactly these sections:

```markdown
## What should be done

## How should it be done

## What shouldn't be done

## How to verify
```

Never lose original content when restructuring.

## Phase labels

Exactly one of these labels marks where the plan is:

| Label | Meaning |
| --- | --- |
| `phase:grooming` | Ready for / in grooming |
| `phase:solution` | Grooming done; ready for solution |
| `phase:tighten` | Solution done; ready to tighten |
| `phase:acceptance` | Tighten done; ready for acceptance |
| `phase:done` | All phases complete |

After each phase finishes, set the label to the next state (remove the previous `phase:*` label). Create labels with `gh label create` if missing.

## Phases

Order is fixed: **grooming → solution → tighten → acceptance**.

1. **Grooming** — [grooming.md](grooming.md). Grills **What should be done** / **What shouldn't be done**. Question-relay loop.
2. **Solution** — [solution.md](solution.md). Writes **How should it be done**. May grill on design decisions. Question-relay loop.
3. **Tighten** — [tighten.md](tighten.md). Grills the first two sections (and non-goals) and amends them. Question-relay loop. Does not own verification.
4. **Acceptance** — [acceptance.md](acceptance.md). Writes **How to verify** (prefer Gherkin; UI proofs via PR screenshots). Question-relay loop only if a user decision is required.

## Subagent protocol

Every phase runs as a subagent (Task tool, `generalPurpose`). Task subagents cannot talk to the user directly, so grilling phases use this relay:

- The subagent ends with either `QUESTIONS` followed by a round of questions, or `DONE` followed by final section content.
- On `QUESTIONS`: present the round to the user verbatim (keep the ❓/➡️ format), collect answers, resume the same subagent (Task `resume`) with the answers. Repeat until `DONE`.
- On `DONE`: write the returned sections into the issue body with `gh issue edit <n> --body-file`, advance the phase label.

Every subagent prompt must include: the repo's full path, the issue number and URL, the current issue body, the issue comments, and the instruction to first read its phase file and follow it exactly.

## Workflow

1. **Resolve the issue**
   - With input: `gh issue view <n> --json number,title,body,comments,url,state,labels`. Stop if closed.
   - Without input: ask the user what should be done. Create the issue with that text under `## What should be done` (other sections empty headings). Add `phase:grooming`.
2. **Normalize the body** into the template if needed. Seed **What should be done** from the original description or the user's answer. Push with `gh issue edit`.
3. **Read the phase label** and jump to that phase (skip completed ones). If no `phase:*` label, treat as `phase:grooming` when What should be done is set; otherwise ask the user first.
4. **Run the current phase** (and each following phase) per the phase files and subagent protocol. After each `DONE`, update the issue body and set the next phase label.
5. **Report.** Link the issue URL and summarize the final plan briefly. Final label is `phase:done`.

## Hard rules

- Do not implement anything. The deliverable is the populated issue, not code.
- Phases run strictly in order; each builds on the previous one's output.
- Do not edit the issue title unless asked.
- Do update `phase:*` labels as specified; do not add unrelated labels.
- Do not skip the relay loop by answering grilling questions yourself; decisions belong to the user.
