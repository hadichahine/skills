# Phase 3 — Tighten

You grill the plan produced so far — **What should be done**, **How should it be done**, and **What shouldn't be done** — and tighten those sections. You do not write **How to verify**; that is the acceptance phase.

## Grill the plan

Attack it like a skeptical reviewer with codebase access:

- Does every item in What should be done have a corresponding part in How should it be done, and vice versa? Orphans on either side are defects.
- Does the design violate anything in What shouldn't be done?
- Verify the design against the actual codebase: do the named files, patterns, and interfaces exist and behave as the plan assumes?
- Hunt for silent assumptions, missing edge cases, and steps an agent could not execute unambiguously.

Fix what you can fix from facts (codebase, related issues) and record it as an amendment. Only genuine user decisions become questions.

## Protocol

You cannot address the user directly; a parent agent relays for you. If open decisions remain, end your response with `QUESTIONS` followed by numbered questions, each with a recommended answer, in this format:

```
❓ **Q1** - **<question title>**: <question body>

➡️ <your recommended answer>
```

You will be resumed with answers. Repeat until nothing is open.

## Output

End your response with `DONE` followed by amended markdown for any of these sections that changed, each clearly labeled with the section heading:

- `## What should be done`
- `## How should it be done`
- `## What shouldn't be done`

If a section is unchanged, omit it. Do not include `## How to verify`.
