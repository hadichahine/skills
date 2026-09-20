---
name: to-tickets
description: Break a completed plan-issue (phase:done) GitHub issue into tracer-bullet child issues with the four plan-issue sections, native blocked-by edges, and a sequenced graph the user must confirm. Use when the user asks to split, break down, or to-tickets a planned issue, or when a planned change is too large to verify and finish in one go (high file-change surface).
disable-model-invocation: true
---

# To Tickets

Split a **plan-issue** parent that is `phase:done` into GitHub **child issues**. Each child is a tracer-bullet vertical slice: end-to-end verifiable, small enough to finish and prove, with the same four sections as the parent.

Do not implement. The deliverable is the child issues, not code.

## Input

Require an issue number (current repo) or a GitHub issue URL. If neither is given, stop and ask. Do not infer a parent from chat history, open issues, or branch names.

Optional volume threshold **T** (positive integer, files per child). Default **20**. Parse from this invocation only (`/to-tickets 12 15`, `--threshold 15`, "threshold 15"). If omitted or not a positive integer, T = 20. Do not guess T from chat history.

Use `gh` for all GitHub work. Internet access is required (not sandboxed).

## Granularity

Agents can implement large features. **Do not split because the work looks big to write.** Split because a large change is hard to **verify** and hard to **finish**.

The unit is **one independently demoable behavior** that lands at **volume ≤ T files**. Not a layer. Not an atomic edit. Merge small related demos until that cap.

Exploration, scoring, and *how many* tickets come from the estimate subagent ([estimate.md](estimate.md)). Honor its **Tickets** count. Draft those slices here.

**Target child:** volume ≤ T, a coherent demo. Prefer merge when the estimate says `none`.

**Never split by layer** (schema, then API, then UI). If one behavior is over T, thin the demo path. A ticket that cannot be demoed until a sibling lands is a horizontal slice — merge it or give it a real blocker and a demo of its own.

**Refactoring is not its own ticket.** Do it piece-meal in the slice that needs the new or changed behavior.

**Wide mechanical change** follows the estimate's expand → migrate batches → contract counts.

**How to verify on a child must be red** at the commit that session starts from. A criterion already true, owned by another ticket, or restating the title is a defect.

## Estimate subagent

Run exploration as a subagent (Task tool, `generalPurpose`). It cannot talk to the user.

- On `QUESTIONS`: present the round verbatim (❓/➡️), collect answers, resume the same subagent with the answers.
- On `DONE`: take the Change surface / Demos / Decomposition block as the scorecard. Do not re-score it yourself.

Every prompt must include: the repo's full path, the issue number and URL, the current issue body, the issue comments, **T**, and the instruction to first read [estimate.md](estimate.md) and follow it exactly. Use T as the finish-line cap.

If Decomposition is **none**, stop. Tell the user to implement the parent. Do not invent a breakdown.

## Child issue shape

Same template as plan-issue. Slice the parent; do not copy it wholesale. A fresh `/work-on-issue` session reads only this issue — it must stand alone. No "see parent." No file paths or line numbers (exception: a prototype snippet that encodes a decision, noted as such).

```markdown
## What should be done

## How should it be done

## What shouldn't be done

## How to verify
```

| Section | What to put |
| --- | --- |
| What should be done | Only the outcomes this slice delivers. Verifiable. No implementation detail. |
| How should it be done | The subset of the parent's approach that this slice needs (approach, diagrams if they still apply, shape of change, order of work, reuse). |
| What shouldn't be done | Parent non-goals that still apply, plus work owned by sibling tickets. |
| How to verify | Parent scenarios (Gherkin / named proofs) that this slice first makes true. They must fail before this ticket's work. |

Label every child `phase:done` (create the label with `gh label create` if missing). Do not add other labels. Do not run `/plan-issue` on children.

## Tracker edges

Native GitHub relationships only. Do not leave blockers as body text.

Need `gh` with `gh issue create --help` listing `--parent` and `--blocked-by` (v2.94+). If missing, stop and tell the user to upgrade. Do not invent a fallback.

```bash
gh issue create \
  --title "…" \
  --body-file /tmp/to-tickets-<n>.md \
  --parent <parent> \
  --blocked-by 12,15 \
  --label phase:done
```

- `--parent <parent>` — child is a sub-issue of the planned issue.
- `--blocked-by <n>[,<n>…]` — omit when the ticket can start immediately.
- Create **blockers first** so their numbers exist.
- If `--parent` on create fails, `gh issue edit <child> --parent <parent>` (or `gh issue edit <parent> --add-sub-issue <child>`).
- If `--blocked-by` on create fails, `gh issue edit <child> --add-blocked-by <n>`.
- Body "Blocked by" is not a substitute. Do not write it.

Do not close the parent. Do not rewrite its body or labels.

## Workflow

```
To tickets:
- [ ] 1. Fetch parent; require phase:done and all four sections
- [ ] 2. Estimate subagent (surface + how many tickets)
- [ ] 3. Draft that many slices; show list + sequence graph
- [ ] 4. Quiz; iterate until the user confirms
- [ ] 5. Publish in dependency order
- [ ] 6. Comment on the parent; report with the numbered graph
```

### 1. Fetch and gate

```bash
gh issue view <n> --json number,title,body,comments,url,state,labels
```

`--repo owner/repo` when the URL is another repo.

Stop if any of these fail:

- Issue is closed
- No `phase:done` label (finish `/plan-issue` first)
- Any of the four sections is missing or empty

### 2. Estimate

Launch the estimate subagent. Relay `QUESTIONS` until `DONE`. If tickets = none, stop (implement parent).

### 3. Draft and present

Present **before creating anything**. Number tickets from 1 in a proposed order (blockers before dependents).

**Sequence graph** (mermaid `flowchart`, GitHub-renderable). Nodes are proposed tickets. Arrows mean "must finish before":

```mermaid
flowchart TD
  T1["1. Title"] --> T2["2. Title"]
  T1 --> T3["3. Title"]
  T2 --> T4["4. Title"]
  T3 --> T4
```

The ticket with no incoming arrows can start immediately. Keep the graph as wide as the real blockers allow — do not linearize independent slices.

Show the estimate scorecard first (parent table, **T**, ticket count, why). Then a numbered list with **exactly** that many tickets (or the named residual paths). For each ticket:

- **Title**
- **Blocked by:** none, or proposed numbers
- **What it delivers:** end-to-end behavior
- **Demo:** one sentence of what is observable when it lands
- **Change surface:** volume band, homes, fan-out — from the scorecard
- **How to verify:** which parent scenarios / proofs it owns

### 4. Quiz — nothing is published yet

Ask:

- Does the granularity feel right (too coarse / too fine)?
- Does the change-surface estimate look right, or is a slice still too big to verify?
- Are the blocking edges real — does each ticket only wait on work that actually gates it?
- Should any tickets be merged or split?
- For each ticket: what can I demo when this is done? No answer → horizontal slice; fix it.

Iterate until the user **confirms**. Silence is not confirmation. On requested changes, revise the list and graph and present again.

### 5. Publish

Only after confirmation. Write each child's four sections, then create in dependency order (blockers first), passing real issue numbers to `--blocked-by`.

### 6. Report

Comment once on the **parent** (do not edit its body) with the child numbers, titles, URLs, and the sequence graph now using `#<issue>` node labels.

In chat: the same graph, each child URL, and which tickets are currently unblocked (no open blockers).
