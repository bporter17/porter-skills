---
name: winner-iteration-loop
description: Iterate a labelled winner one variable at a time, in the fixed priority order (hook/visual → headline/messaging → hold/benefits → persona), preserving the winning Post ID and full lineage, until the label stops improving. Use after the Creative Testing playbook assigns a winner label.
---

# Winner Iteration Loop

Portable team skill — any seat can run a round; Zero calls labels. Source: Sean Eng course (fixed iteration order, Post-ID promotion, hook-bank discipline); Evolve Playbook (four-label system, diagnosis by failure class); Ads That Scale (iterate winners over constant net-new creative). Governed by: Creative Testing & Iteration Playbook and Ad Naming & Lineage Playbook.

## Purpose

Winners are assets with a half-life. This loop extends the half-life methodically — changing the layer the diagnosis names, one variable per round — instead of remaking the whole ad or guessing.

## When to use

- An ad carries a Breakthrough, Spend Winner, or KPI Winner label after its 7-day read.
- A winner's performance starts decaying (the time problem).
- A scale push needs supporting variations of a proven concept.

## Inputs

- The labelled winner: Post ID, canonical name, full lineage (`ITER#[N]_BATCH#[ORIG#]`).
- Its label and diagnosis (which variable is missing: KPI, spend, or time).
- The original test record: cells used, winning copy/headline pair, avatar, desire, angle.
- Hook bank and Phrase Bank for replacement material.
- The iteration priority for this round (see Procedure — do not skip ahead without a diagnosis reason).

## Procedure

1. **Confirm the label and the diagnosis first.** No iteration without a named problem: KPI problem (converts poorly), spend problem (won't distribute), or time problem (dies fast). The diagnosis picks the layer; preference does not.
2. **Follow the fixed priority.** Work the layers in order — **hook/visual first, then headline/messaging, then hold/benefits, then persona** — unless the diagnosis clearly indicts a later layer (e.g. a pure page problem is not a hook iteration at all; route it to the page).
3. **Change exactly one variable.** New hook on the same body, or new headline on the same hook/body, or a tightened hold on the same opening. If two things changed, the round teaches nothing — redo the brief.
4. **Source replacements from evidence.** New hooks come from the hook bank, Phrase Bank, and the Hook Batch Production skill — not from a blank brainstorm.
5. **Name and log the iteration.** `ITER#[N+1]_BATCH#[ORIG#]`, variation number incremented, changed variable recorded in the test log before launch.
6. **Keep the champion running.** Iterations test against the current winner (Post ID preserved in the Champions structure); the winner is not paused to make room for its own children.
7. **Read on the standard window.** Assign the four-label outcome at the 7-day read; check again in weeks 2–3 for boundary cases. Record label history — never overwrite the previous label.
8. **Promote, hold, or stop.** A child that beats the parent becomes the new champion (lineage updated). A child that ties is a supporting variation. Two consecutive rounds with no improvement at the current layer: move to the next layer in the priority, or close the loop and record the winner's final state.
9. **Feed the bank.** Every tested hook — win or lose — goes into the hook bank with its result, so future batches start from evidence. (Source practice: hooks accumulate into a multi-year bank; treat the bank as a permanent asset.)

## Output format

```
ITERATION ROUND — [concept] — ITER#[N]_BATCH#[ORIG#]
Parent: [name / Post ID] — label: [label] — diagnosis: [KPI / spend / time]
Layer this round: [hook-visual / headline / hold / persona] — variable changed: [one line]
Child: [canonical name] — cells: C# / H#
Read (day 7): [label] — weeks 2–3 check: [moved / held]
Decision: [new champion / supporting variation / next layer / loop closed]
Bank update: [hooks added with results]
```

## QA bar

- Exactly one variable changed, and it is the layer the diagnosis named.
- Lineage is unbroken: every child traces to the original batch in its name.
- The parent champion kept running during the test.
- Labels are assigned on the standard window with click-based attribution, and label changes are recorded as history.
- The loop has an exit: rounds stop on the two-no-improvement rule or a Zero decision — endless variation without a label change fails QA.
