---
name: desire_mapping
description: 'How we build and use desire maps for Mr Porter''s brands — the three-layer method (surface desire → hidden desire → identity desire) per audience segment, mined from real customer words, with one living map per brand in this skill''s brands/ folder. Use when planning angles, hooks, offers, launches, or email/SMS calendars for KUTFTBL, Stampede, Reindeer Farms, or Super Supps; when an angle can''t say which desire it serves; or when refreshing a map from new reviews/comments. Core law: every angle traces to a line on the map, and every line on the map traces to real customer language. Pairs with buyer_psychology (the lever that delivers the desire) and status_and_identity (the identity layer at full depth).'
category: marketing
metadata:
  version: 1.0.0
---

# Desire Mapping — what the buyer actually wants

Built 2026-11-24 (Cluster A of the cracked-marketer build program). Original build; method informed by the audit's desire-mapping spec and the review-mining practice already in our stack. **Before angle work starts on any brand, this skill reminds the operator: open the brand's map first.**

## 1. The three layers

Every purchase sits on three desires. Creative that only speaks to layer 1 competes on features and price; layers 2 and 3 are where brands win.

- **Layer 1 — Surface desire.** The stated want. What they'd type into search or say out loud. ("Compression gear that doesn't ride up." "A supplement that isn't full of junk.")
- **Layer 2 — Hidden desire.** The outcome under the want — usually about performance, relief, or how a specific moment goes. Rarely said plainly; shows up in reviews as the *story around* the product. ("So I stop thinking about my gear in the fourth quarter." "So I trust what I'm putting in my body every morning.")
- **Layer 3 — Identity desire.** Who they become / are seen as. ("I'm a serious player." "I'm someone who reads labels and doesn't get fooled.") This layer is owned jointly with status_and_identity — the map names it; that skill works it.

## 2. The method — building or refreshing a map

1. **Mine, don't invent.** Sources, in order: product reviews (counted — frequency matters), post-purchase surveys, support tickets and CS chats, social comments and DMs, creator/athlete feedback, return/exchange reasons. Minimum useful pass: 100+ reviews or comments per brand; note the actual count and date range on the map.
2. **Extract verbatim.** Pull the exact phrases customers use for wants, frustrations, and outcomes. The map quotes customers; it never paraphrases them into marketing-speak.
3. **Cluster into desires.** Group phrases by the want underneath. A cluster needs 3+ independent mentions to earn a line; one loud customer is an anecdote, not a desire.
4. **Layer each cluster.** For each: write the surface line (their words), infer the hidden line (the moment/outcome it serves), infer the identity line (who it makes them). Mark inferences as inferences — layers 2 and 3 are hypotheses until creative proves them.
5. **Rank.** Order by frequency × purchase intent (phrases near "bought it because," "finally," "worth it" weigh more than browsing complaints). Top 5 per segment get worked first.
6. **Segment.** One map per brand, sections per segment where the desires genuinely differ (KUT: player vs. parent vs. coach buy for different reasons — same product, three maps in one file).
7. **Date and source everything.** Every map carries: sources used, counts, date range, last refresh date. An undated map is treated as expired.

## 3. Using the map

- **Angles:** every ad angle, hook batch, and email theme names its map line (`Brand / segment / layer / line #`). An angle that traces to no line doesn't ship — it gets tested only as a deliberate map-probe with a capped budget.
- **Hooks:** layer 1 lines write themselves into hooks almost verbatim (customer words outperform our words). Layer 2 lines become story/situation hooks. Layer 3 lines become identity creative — see status_and_identity before writing them.
- **Offers:** the offer answers the top hidden desire, not the top surface one. (The surface want is what they buy; the hidden desire is why they chose *us*.)
- **Product input:** a surface desire that recurs with no product answer is a product-gap note for the brand bot — file it, don't just advertise around it.

## 4. The maps

One file per brand in `brands/`:
- `brands/kutftbl.md` — fullest starter map (players, parents, coaches).
- `brands/reindeer-farms.md` — full starter map (ingredient-trust buyers, routine builders, skeptics).
- `brands/stampede-network.md` — starter map (honey/bee-bread buyers, network fans, athletes).
- `brands/super-supps.md` — **PRE-LAUNCH DRAFT** — hypotheses from category language, no customer data yet; rebuild from real reviews after first sales.

Starter maps are built from the audit, banked brand knowledge, and known customer patterns. They are **starting hypotheses with a refresh debt**: each carries the mining pass that must replace its inferred lines with verbatim ones. Until that pass runs, treat layers 2–3 as unproven.

## 5. Refresh cadence

- Quarterly refresh per live brand from the newest reviews/comments/CS themes (brand bot drafts, Zero reviews).
- Immediate partial refresh after: a launch, a viral moment, a new segment appearing in comments, or a product change.
- A desire line that produced **two winning ads** gets marked **PROVEN** (dated, ad names kept). A line whose angles lost three straight tests gets marked **WEAK** and drops in rank — it is not deleted; the record of what didn't work is value.

## 6. Feedback loop (house law — capture → distill → apply → measure)

- **Capture:** every creative result (win/loss) tagged with its map line in the weekly pull; every new verbatim phrase spotted in reviews/comments/CS gets dropped into the map file's "raw phrases" section by whoever saw it.
- **Distill:** quarterly refresh promotes/demotes lines (PROVEN / WEAK), folds raw phrases into clusters, and re-ranks.
- **Apply:** angle work opens the current map first — no map open, no brief (same discipline as buyer_psychology §0).
- **Measure:** track % of shipped angles with a map line (target 100%), number of PROVEN lines per brand, and correction trend — if Mr Porter's corrections to desire reads shrink quarter over quarter, the maps are getting truer. Report in the quarterly brand review.

## Provenance & sweep footer

- Original build by Zero, 2026-11-24. No external code or text adopted; method synthesized from the internal audit (`~/workspace/marketing-skills/cracked-marketer-10-10-plan-2026-11-24.md`) and existing in-house review-mining practice. Motion's `review-audit` skill was named in the audit as a possible method donor but was **not** fetched for this build — if a later pass adopts it, it goes through the standing security sweep first.
- Sweep: N/A — no external source read for this skill.
