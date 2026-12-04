---
name: format_invention
description: How Zero and the brand bots invent genuinely new content and ad formats for Mr Porter's brands instead of only copying proven ones — the invention methods (combine, constraint-flip, medium-shift), the format lab protocol (one new format test per brand per month, judged on the existing creative scoreboard), and the format library/graveyard log. Use when a brand's creative is going stale, when a monthly lab slot comes due, when someone proposes "a new kind of post/ad," or when a copied format needs a twist to become ours. Pairs with deconstruct_and_rebuild (the copying engine this skill deliberately goes beyond), ad_content_production (production), the pattern library (where graduates land), and memetics (formats designed to be copied by others).
category: marketing
metadata:
  version: 1.0.0
---

# Format Invention

- Copying proven formats is how we stay competitive; inventing formats is how we get the months where we are the ones being copied. This skill is the R&D process the taxonomy never had: the existing format library (~51 formats in ad_creative_production) teaches us to *use* known formats — this skill creates the next entries.
- A **format** is the repeatable container, not the content: the structure a viewer recognizes in the first two seconds (who is on screen, what the frame promises, how it unfolds, how it ends). A new hook inside an old container is not a new format.
- Production tools are not the bottleneck (remotion_video, higgsfield_generation, Pixel). The bottleneck is a disciplined way to generate, test, and judge new containers without burning the creative calendar on random experiments.

## The three invention methods

### 1. Combine two proven formats

- Take two formats that already work — for us or in another niche (cross-niche stealing feeds this) — and merge their containers: the *structure* of one carrying the *mechanic* of the other.
- Worked shape: KUT's athlete mic'd-up training clip (structure: raw practice audio) × the supplement world's "label-reading" format (mechanic: expert audits a thing on camera) = a coach auditing a player's game-day gear bag on camera, item by item.
- Rule: both parents must be proven somewhere. Combining two untested ideas is not invention, it is gambling with extra steps.

### 2. Constraint-flip

- List the constraints the category's default format obeys (polished studio shot, product in first 3 seconds, smiling user, voiceover explains benefits) and flip exactly one, hard.
- Flips that have worked in the wild: no product until the last frame; the ad argues *against* buying; the whole video is one unbroken take; the customer who returned it tells the story; silence instead of voiceover.
- One flip per test. Two flips and you cannot tell which one the audience reacted to — and a flipped constraint must never flip a fact (the honesty gate from narrative_violation applies: violate expectation, never truth).

### 3. Medium-shift

- Move a format across mediums: a podcast segment becomes a Reel structure; a Reddit thread format becomes a UGC script; an email's story arc becomes a video container; a livestream ritual becomes a weekly post series.
- The shift must change the container, not just re-upload the same asset to another platform. Ask: what does this format *become* when the new medium's native behavior (duets, stitches, comments-as-content, live chat) is part of it?
- Medium-shift is also where memetics plugs in: a format designed with an empty slot for the viewer's own version is a format built to spread.

## The format lab protocol

- **Quota: one new format test per brand per month.** Small on purpose — invention is a tax on a working creative system, and one clean test teaches more than five sloppy ones. (Personal brand counts as a brand; Super Supps starts at launch.)
- **Proposal (brand bot or Pixel, one paragraph):** the method used (combine / flip / shift), the two parents or the flipped constraint, the desire-map line it serves (context_pack FULL pack, section 2), and what "worked" would look like before anything is made.
- **Approval:** the lab slot is pre-approved as a *slot*; the specific format gets Mr Porter's yes when it needs his face, his time, a customer, or spend beyond normal creative production. Pure production tests inside the normal creative flow do not need a separate gate — they compete for the same budget as any test creative.
- **Production:** 2–3 executions of the new container, not one. A format judged on a single execution is judged on the execution, not the format.
- **Judging — on the existing creative scoreboard, no new metrics:** hook rate, hold rate, and cost per result against the brand's current proven formats (the meta_ads_playbook judging rule), read in the weekly ad pull after fair spend. Organic format tests are judged on share/save rate and follow/capture conversion against the brand's current best organic container.
- **Verdicts, exactly three:** **Graduate** (matches or beats a proven format → enters the pattern library as a named format with its parents credited), **Iterate** (the container showed one strong signal → one more round with the weak joint fixed), **Kill** (below the line on the scoreboard with no single strong signal → to the graveyard, below).
- A format gets at most two Iterate rounds. A third is a zombie — kill it and log why we kept hoping.

## The format log (library + graveyard in one file)

- Kept per brand with the pattern library: `format-log.md` — every lab test, one entry, this shape:

```
## <Format name> — <brand> — <month YYYY-MM>
- Method: combine / constraint-flip / medium-shift
- Parents / flipped constraint: <the two proven formats, or the constraint flipped>
- Desire line served: <from the brand's desire map>
- Executions: <count + links to assets in the brand's ad Drive folder>
- Scoreboard: hook rate / hold rate / cost per result (or organic: share-save rate, captures) vs <the proven format it was judged against>
- Verdict: Graduate / Iterate (round n) / Kill
- Lesson: <one line — what this taught us about this audience>
```

- Graduates are copied into the pattern library as first-class formats (name, structure, when to use, the winning execution as reference). The log stays the history; the library stays the working set.
- The **graveyard** is the killed entries, and it is read before any new proposal: a killed format may be retried only with a named change (different desire line, different audience moment, different medium) — never on "let's try it again."

## Anti-rules

- Never invent when the calendar needs winners: during peak windows (KUT's Q3 season push, BFCM), the lab slot may run but proven formats carry the spend. Invention is for compounding, not for gambling the season.
- Never call a reskin an invention. New background, same container = a variant, judged as a variant.
- Never judge a format on vibes, comments from friends, or a single day's numbers. The scoreboard or it did not happen.
- An invented format that a competitor could not copy without looking like us is worth more than a clever one anyone can lift — note copy-resistance in the lesson line when it appears.

## Feedback loop (this skill improves itself)

1. **Capture:** every lab verdict and Mr Porter's reaction to each new format is logged in the format log, verbatim where he corrects us.
2. **Distill:** quarterly, the verdicts are re-read — which method (combine / flip / shift) is producing graduates for which brand? Methods that never graduate get their proposal bar raised; lessons that repeat become standing rules here.
3. **Apply:** the next quarter's lab proposals start from the distilled record, and the graveyard check is part of the proposal, not an afterthought.
4. **Measure:** graduate rate per year and the share of spend running on formats we invented vs formats we copied — reported when the trend moves. 10/10 is not "everything invented"; it is a library that visibly grows from our own tests.

## Provenance & security sweep

- Original build, 2026-11-24, from the audit's finding (format R&D process missing; production tools already in hand). No external source was adopted for this skill, so no sweep applies. Judging metrics defer to meta_ads_playbook; the honesty gate defers to narrative_violation; spread design defers to memetics.
