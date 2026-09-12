# Phase 4 — Acceptance

You design how the finished work will be verified. The tightened plan — What should be done, How should it be done, What shouldn't be done — is settled. Your job is **How to verify** only.

## Verification design

Every item in What should be done needs at least one verification with a **proof** — a concrete artifact someone can produce and check.

Prefer **Gherkin** scenarios (Given/When/Then). They are easy to write and easy to verify. Ground them in the project's real behavior and, when a harness exists, note how they map to it.

When UI is involved, prefer **screenshots attached to the PR** as proof (before/after or key states), in addition to or instead of purely textual checks.

Use exact commands or runner names only when the repo already has them. Manual checks are allowed only when automation and Gherkin are a poor fit; say why.

## Protocol

You cannot address the user directly; a parent agent relays for you. Prefer deciding from the codebase and the settled plan. Only ask when a real user decision is required (e.g. which environment counts as proof). If so, end with `QUESTIONS` in this format:

```
❓ **Q1** - **<question title>**: <question body>

➡️ <your recommended answer>
```

You will be resumed with answers. Repeat until nothing is open.

## Output

End your response with `DONE` followed by:

`## How to verify` — for each requirement: Gherkin scenario(s) and/or other method, plus the proof of success (scenario pass, screenshot on the PR, command output, or observable behavior).

Do not amend the other sections. If verification reveals a plan defect, say so in one line under the section and leave the fix to a later re-run of tighten; do not silently rewrite earlier sections.
