# Estimate — change surface

You explore the repo and score the parent issue. You do not draft tickets, quiz the user, or publish. Facts only: a scored surface and how much to decompose.

You cannot address the user directly; a parent agent relays if you must ask.

**T** is the file-count cap for one ticket, passed in by the parent agent. If missing or not a positive integer, T = 20.

## Process

1. Read the parent body and comments. List candidate **demos**: independently shippable, independently verifiable behaviors (from What should be done + How to verify groups). A Given/When/Then group that is a variant of the same behavior is one demo, not two.
2. From How should it be done (shape of change, order of work), list **areas** this work would touch, including tests.
3. **Inventory** — for each area, search what exists. Count files this behavior would likely **edit or add** (impl, tests, types). Not every file in a directory. Report a range.
4. **Fan-out** — if a shared symbol (type, column, helper) would change, `rg` its references. Count hits **outside** the feature home.
5. Score the **parent** and **each demo** with the scale below. Apply the decomposition formula. Do not guess bands.

Finding facts is your job. Prefer deciding from the repo. Only `QUESTIONS` when two demo-cuts would change the band and you cannot tell from the code.

## Criteria

Four measurements. **Volume** and **demos** drive how much to cut. Spread and fan-out tell you whether volume is concentrated (safer) or scattered (harder to finish).

| Criterion | What | How to count |
| --- | --- | --- |
| **Volume** | Files a slice would edit or add | Inventory + fan-out. Include tests. Range, then midpoint for the band. |
| **Spread** | Independent **homes**, not layers | One tracer through schema + API + UI + tests of the same feature = **1 home**. Another package/app/feature folder = +1. |
| **Fan-out** | Shared-core refs that must move | `rg` hits outside the feature home. 0 if the slice does not change a shared symbol. |
| **Demos** | Independently shippable behaviors | Count. Variants of one behavior = 1. |

Do not treat agent coding capacity as a criterion. Large is fine if it still verifies and finishes.

## Scale

Band every measurement. Order: XS < S < M < L < XL. Bands are diagnostic. **T is the finish-line cap** for one ticket (passed in by the parent agent; default 20 files). Do not treat band M as the cap unless T happens to match.

### Volume (files)

| Band | Files (midpoint of your range) |
| --- | --- |
| XS | 1–10 |
| S | 11–20 |
| M | 21–30 |
| L | 31–50 |
| XL | 51+ |

### Spread (homes)

| Band | Homes |
| --- | --- |
| XS | 1 |
| S | 2 |
| M | 3 |
| L | 4–5 |
| XL | 6+ |

### Fan-out (shared refs outside home)

| Band | Refs |
| --- | --- |
| XS | 0–2 |
| S | 3–8 |
| M | 9–20 |
| L | 21–50 |
| XL | 51+ |

### Demos

| Band | Independent behaviors |
| --- | --- |
| XS | 1 |
| S | 2 |
| M | 3 |
| L | 4–5 |
| XL | 6+ |

**Parent band** = worst of volume, spread, fan-out (not demos). Diagnostic only — ticket count comes from the steps below, not from parent band.

## How much to decompose

**Target child:** volume ≤ T files, a coherent demo (one behavior, or tightly related variants). Prefer fan-out ≤ S. Never split by layer to hit the target — thin the demo path or use expand–contract.

**Wide mechanical** = one rename/retype whose blast radius is the fan-out (cannot land green inside a behavior slice).

Ticket count:

1. If wide mechanical: `1 expand + ceil(fan-out / 25) migrate batches + 1 contract`.
2. Else, **thin** any single demo with volume > T into `max(2, ceil(volume / T))` distinct vertical paths. If you cannot name that many paths, use the paths you can and set `residual`.
3. **Pack** the remaining demos/paths into the **fewest** groups whose combined volume is still ≤ T. Merge by default; do not keep two small related demos as two tickets.
4. `parent tickets` = number of groups. If that is **1**, decompose = **none** (implement the parent).

Do not invent tickets to satisfy `ceil` when no path exists.

## Protocol

If a fact fork remains, end with `QUESTIONS` and numbered items (❓ / ➡️ recommended). You will be resumed with answers.

Otherwise end with `DONE` followed by exactly this:

```markdown
## Change surface

| | Volume | Spread | Fan-out | Demos | Band |
| --- | --- | --- | --- | --- | --- |
| Parent | ~N–M files (band) | H homes (band) | R refs (band) | D (band) | **parent band** |

**Evidence:** <areas searched, rg queries, what you counted>

## Demos

1. <behavior> — volume ~N (band), homes H, fan-out R <wide mechanical?>
2. …

## Groups

1. <which demos/paths> — combined volume ~N (band)
2. …

## Decomposition

- **T:** N files
- **Tickets:** N (or none — implement parent)
- **Why:** formula in one or two lines
- **Residual:** none | leftover volume band and why paths ran out
```

No file paths in a form meant for issue bodies. Paths may appear under Evidence for the parent agent.
