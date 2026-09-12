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
| `phase:tighten` | Solution signed off; ready to tighten |
| `phase:acceptance` | Tighten done; ready for acceptance |
| `phase:done` | All phases complete |

After each phase finishes, set the label to the next state (remove the previous `phase:*` label). Create labels with `gh label create` if missing.

## Phases

Order is fixed: **grooming → solution → tighten → acceptance**. Phase files own the behavior; this skill only orchestrates (launch, relay, write issue, advance label).

1. [grooming.md](grooming.md)
2. [solution.md](solution.md)
3. [tighten.md](tighten.md)
4. [acceptance.md](acceptance.md)

## Subagent protocol

Every phase runs as a subagent (Task tool, `generalPurpose`). Task subagents cannot talk to the user directly, so grilling phases use this relay:

- The subagent ends with `QUESTIONS` followed by a round of questions, `SIGNOFF` followed by proposed section content, or `DONE` followed by final section content.
- On `QUESTIONS`: present the round to the user verbatim (keep the ❓/➡️ format), collect answers, resume the same subagent (Task `resume`) with the answers. Repeat until `SIGNOFF` or `DONE`.
- On `SIGNOFF`: write the proposed sections into the issue body (do not advance the phase label). Present the architecture to the user. Needs signoff before moving forward. On requested changes, resume the same subagent. On signoff, advance the phase label.
- On `DONE`: write the returned sections into the issue body with `gh issue edit <n> --body-file`, advance the phase label.

Every subagent prompt must include: the repo's full path, the issue number and URL, the current issue body, the issue comments, and the instruction to first read its phase file and follow it exactly.

## Workflow

1. **Resolve the issue**
   - With input: `gh issue view <n> --json number,title,body,comments,url,state,labels`. Stop if closed.
   - Without input: ask the user what should be done. Create the issue with that text under `## What should be done` (other sections empty headings). Add `phase:grooming`.
2. **Normalize the body** into the template if needed. Seed **What should be done** from the original description or the user's answer. Push with `gh issue edit`.
3. **Read the phase label** and jump to that phase (skip completed ones). If no `phase:*` label, treat as `phase:grooming` when What should be done is set; otherwise ask the user first. If the current phase is solution and **How should it be done** is already populated, present the existing architecture and ask for signoff instead of relaunching, unless the user wants it redone.
4. **Run the current phase** (and each following phase) per the phase files and subagent protocol. After each `DONE` or signed-off `SIGNOFF`, update the issue body as needed and set the next phase label. Do not start tighten until solution has signoff.
5. **Report.** Link the issue URL and summarize the final plan briefly. Final label is `phase:done`.

## Hard rules

- Do not implement anything. The deliverable is the populated issue, not code.
- Phases run strictly in order; each builds on the previous one's output.
- Do not edit the issue title unless asked.
- Do update `phase:*` labels as specified; do not add unrelated labels.
- Do not skip the relay loop by answering grilling questions yourself; decisions belong to the user.
- Do not skip solution signoff or treat silence as approval; needs signoff before moving forward.
