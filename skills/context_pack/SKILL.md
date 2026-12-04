---
name: context_pack
description: 'The governed standard for marketing context packs — what context any agent loads before doing marketing work for Mr Porter''s brands, in two sizes. Use whenever starting a marketing job (strategy, campaigns, launches, creative direction, email/SMS planning, loop design), whenever a brand fact seems missing or stale mid-job, and whenever brand knowledge changes and the packs must be updated. Core laws: brand.md is the single source of truth and the pack points at it, never forks it; strategy work loads the FULL pack; ad writing loads the MINIMAL pack (2–3 proven reference ads plus a one-pager — the Georgi rule, see ad_scriptwriting). Pairs with every marketing skill; buyer_psychology, desire_mapping, and status_and_identity feed sections of the pack.'
category: marketing
metadata:
  version: 1.0.0
---

# Context Pack — the marketing context standard

- Context decides output quality more than prompting does. Too little and the work is generic; too much and buried lines sabotage it (the Georgi lesson: a forgotten tone rule restrains every ad forever).
- This standard governs **what loads, in which size, from where, and how fresh it must be** for every marketing job across KUTFTBL, The Stampede Network, Reindeer Farms, Super Supps, and Mr Porter's personal brand.
- The pack is a **pointer sheet plus the loaded excerpts**, never a copy of the sources. brand.md (Porter-os repo, `brands/<slug>/brand.md`) is the one source of truth per brand; when a fact changes, it changes in brand.md and the pack re-points. Two homes for one fact is a defect.

## The two sizes

### FULL pack — for strategy work

Load for: campaign and launch planning, offer design, loop design, channel planning, creative *direction* (what to make and why), quarterly reviews, anything that sets direction for other work.

Contents (all eight sections, in this order):

1. **Brand facts** — from brand.md: what the brand sells, hero products, price points, margins/COGS basis where known (every number dated; UNKNOWN stays UNKNOWN, never filled by guessing).
2. **Desire map** — the brand's layered desires in the customer's words (surface want → deeper desire → identity desire), with proven lines marked (desire_mapping skill owns the method; the map lives in brand.md).
3. **Status ladder + identity card** — the rungs the buyer climbs, the "I'm the kind of person who…" statement, and the proof assets that back it (status_and_identity skill; Locked in brand.md after Mr Porter's approval).
4. **Voice** — how the brand talks: the do/don't lines, example sentences that sound right, example sentences that sound wrong, and the no-AI-tells rules from copywriting.
5. **Proof bank** — verified claims only: sales/order counts, review counts and ratings, athlete/creator names cleared for use, before/after or result claims with their evidence, press and milestones. Every entry carries its source and date. A claim with no evidence does not enter the bank.
6. **Compliance lines** — the hard lines for this brand: supplement claim limits (no disease claims, no invented results), the SEO standing rule (never change visible on-site copy for SEO), platform policy notes, trademark flags (Super Supps name is uncleared — treat as a live warning), and any claim Mr Porter has personally barred.
7. **Current offers** — live prices, bundles, discounts, subscription terms, guarantees, and their end dates. Dated on load; an offer past its date is removed, not assumed extended.
8. **Winning angles + graveyard** — the angles and levers currently winning (from the weekly ad pull, tagged by lever per buyer_psychology), the formats in the pattern library that fit this brand, and the angles that lost and must not be re-proposed as new.

### MINIMAL pack — for ad writing

Load for: writing or revising ad scripts, hooks, and ad copy. Governed by ad_scriptwriting (the Georgi method), which this standard points to rather than restating:

- **2–3 proven reference ads per format** ("two of each animal" when mixing formats), named per script.
- **At most a one-pager**: product, what it does, offer, price, what's in the box, guarantee.
- Nothing else. No brand bible, no avatar doc, no hook bank dump. If the model asks for more context, that is the model wanting completeness, not a real gap.
- The one exception: the **compliance lines** (section 6) always ride along, in short form — a supplement claim error costs more than a flat ad.

## Who updates what, and when

| Pack section | Owner | Update trigger |
|---|---|---|
| Brand facts | Brand bot (Vision / Leonidas / Ragnar / Super / Shadow) | Any verified change — product, price, margin — lands in brand.md the same session it is confirmed |
| Desire map | Brand bot drafts, Zero verifies | Quarterly refresh from new reviews/comments; a desire that produces two winning ads is marked proven on the spot |
| Status ladder + identity card | Brand bot drafts, **Mr Porter approves** before Locked | His approval; twice-yearly customer-language check |
| Voice | Pixel (creative) with brand bot | Every correction Mr Porter makes to creative wording, distilled the same day |
| Proof bank | Brand bot | New verified proof lands when verified; stale proof (old counts) is re-dated or removed at the monthly check |
| Compliance lines | Zero | Immediately when a rule, ruling, or platform policy changes |
| Current offers | Brand bot | At every offer launch/end; offers are re-dated on every load |
| Winning angles + graveyard | Zero (from the Monday ad pull) | Weekly, with the ad-data pack to each brand bot |

- Zero owns the standard itself and the freshness check. ONE may audit packs during reviews. No other seat edits the standard.

## The freshness check (run before any FULL pack load, and monthly per brand)

1. brand.md exists for the brand and its newest dated fact is inside its review window (facts older than 90 days are re-verified or re-dated before use in strategy).
2. Current offers are inside their dates **today** — check the calendar, not the memory.
3. Winning angles reflect the latest weekly pull (no more than 8 days old during active spend).
4. Proof bank entries all carry source + date; any entry that cannot be re-verified is pulled from the pack until it can.
5. Compliance lines include every standing ruling that touches this brand (SEO rule, trademark flags, barred claims).
6. UNKNOWNs are still marked UNKNOWN. A pack with a silently filled gap fails the check.

- A failed check is fixed before the job starts, or the gap is named to Mr Porter in the delivery ("this plan was built without verified COGS for Reindeer — that number is UNKNOWN in brand.md"). Never paper over it.

## How a job loads the pack

1. Name the job type: strategy → FULL; ad writing → MINIMAL; anything mixed → FULL for the planning pass, MINIMAL for the writing pass.
2. Pull the brand's filled template (templates/ in this skill) — it points at the live sources; load from the sources, not from a cached copy.
3. Run the freshness check (FULL) or confirm the reference ads are still proven winners (MINIMAL).
4. State, in the work product or its cover note, which pack size was loaded and any gaps found. This is the level-of-claim discipline applied to context.

## Feedback loop (this standard improves itself)

1. **Capture:** every time work goes wrong because context was missing, stale, or bloated, the miss is logged (job, brand, what the pack should have held) in the monthly pack review notes.
2. **Distill:** a miss that happens twice becomes a standard change — a new required section, a freshness rule, or a removal (bloat is a defect too; sections that never change an output get cut).
3. **Apply:** the next pack build starts from the updated standard and the updated templates.
4. **Measure:** count context-caused rework per quarter; the standard is working when it trends down while output quality (Mr Porter's correction rounds) also trends down.

## Provenance & security sweep

- Original build, 2026-11-24. Structure informed by the product-marketing context pattern used across coreyhaines31/marketingskills (MIT) — the idea that one governed context file feeds every marketing skill — rebuilt here as a two-size, pointer-based standard over our brand.md system.
- **Sweep (2026-11-24):** the source pattern came from SKILL.md files read in full during the distribution_loops build (plain markdown instruction content; no scripts, install hooks, credential requests, exfiltration endpoints, or obfuscated payloads in the files read). No source text was copied into this standard; nothing from GitHub was installed, cloned, or run.
- The MINIMAL size defers to ad_scriptwriting (the Georgi method, banked 2026-11-17 from a live training) — no external source.
