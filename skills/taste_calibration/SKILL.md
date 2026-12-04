---
name: taste_calibration
description: The support system for Mr Porter's taste — blind side-by-side reviews of marketing creative, a calibration log that tracks where his picks and the bots' picks diverge per brand, and the monthly review that turns divergences into written creative rules. Use whenever creative is being selected (ad batches, email designs, landing pages, organic concepts), whenever a duel or A/B of creative judgment happens, and at the monthly calibration review. This skill SUPPORTS his judgment; it does not replace it, score it, or argue with it. Pairs with design_polish_impeccable (the anti-slop rulebook), the 10/10 design delivery standard (Zero self-iterates before presenting), Pixel (creative production), and the brand bots (who apply the distilled rules).
category: marketing
metadata:
  version: 1.0.0
---

# Taste Calibration

## The honest premise, stated plainly

- Taste is Mr Porter's judgment, built over 15+ years of running these brands. **No skill, model, or bot on this team has it, and this file does not pretend otherwise.**
- What a system *can* do: stop wasting his judgment on work that should never have reached him, record what his judgment actually chose so the bots stop re-litigating settled questions, and surface the patterns in his picks so the first drafts start closer to his standard.
- This skill is that system. It supports the judge; it never grades him, never overrides a pick, and never presents a bot's preference as a verdict. When his pick and a bot's pick disagree, his pick wins and the disagreement becomes data — that is the entire design.

## What already exists (this skill wires it together)

- The 10/10 design delivery standard: Zero self-iterates builds against his checklist before he ever sees them — he is never the QA loop.
- design_polish_impeccable: the 59-rule anti-slop rulebook for design work.
- The Figma duel system: two versions are built, the version carrying his comments is chosen, the version he crosses off is rejected — winner/loser signals already exist there.
- The gap this skill closes: those signals were never logged as *calibration data* for marketing creative (ads, emails, pages, concepts), and the lessons lived in the moment instead of becoming written rules.

## The blind side-by-side protocol

Use for: ad creative batches, email/SMS designs, landing page directions, organic concepts, format lab proposals (format_invention) — any place a bot is about to present "the best one."

1. **Bot commits first.** Before showing Mr Porter anything, the bot (Pixel, brand bot, or Zero) records its own ranked pick and a one-line reason per option, in the calibration log. Sealed before his pick is known — a bot pick written after seeing his is worthless as calibration data.
2. **Blind presentation.** Options are shown without labels: no "the bot's favorite," no order steering (rotate order; never always put the bot pick first), no performance predictions attached. He picks on sight and feel, the way taste actually works.
3. **His pick is final and is recorded as the winner.** No re-pitch in the moment. If a bot believes a pick has a *factual* problem (a compliance line, a wrong price, a broken claim), that is raised as a fact, separately — never as a taste argument.
4. **Divergence is logged, not debated.** Where his winner differs from the bot's sealed pick, the log entry names what differed in observable terms (bolder headline, real photo over render, quieter layout, funnier, more premium, less text) — observable traits, not interpretations of his psychology.
5. **Volume rule:** calibration rides on selections that were already happening. It never manufactures extra review rounds for him — batch picks into the reviews already on his plate.

## The calibration log

- One log per brand (personal brand included), kept with the brand's creative preferences: `calibration-log.md`.
- Entry shape:

```
## <YYYY-MM-DD> — <what was being picked: e.g., 6 BFCM ad statics>
- Options: <count + one-line description or asset links each>
- Bot pick (sealed first): <option + one-line reason + which bot>
- His pick: <option>
- Match: yes / no
- Observable difference (if no): <the trait that separated his pick from the bot's>
- Rule distilled (filled at monthly review, or "none"): <the written rule this produced>
```

- The log is append-only. A wrong bot reason stays in the record — the trend is the value, and a cleaned-up log lies.

## Reading the log (what calibration actually measures)

- **Match rate per brand, per bot**, rolling quarter: how often the sealed bot pick equals his pick. Rising is good; the target is drafts that need fewer of his rounds, not 100% — a 100% match rate would mean the choices got too safe.
- **Divergence traits**: the recurring observable traits in the "difference" lines. Three or more entries sharing a trait is a pattern, and patterns become rules at the monthly review.
- **Per-category splits**: taste diverges differently by surface (he may match the bots on email and diverge on ad statics). Rules are written per brand *and* per surface, never as one global taste law.

## The monthly review (where divergences become rules)

1. Zero (with Pixel for creative surfaces) re-reads the month's logs for all brands.
2. Patterns (3+ shared traits) are drafted as plain written rules: "For KUT statics, he picks the version with the athlete's face visible over the product-only shot — 4 of 5 this month."
3. Drafted rules go to Mr Porter in the monthly batch for a yes/no — **he approves every rule before it binds**; a rule he rejects is deleted, and the rejection is logged (it is calibration data too).
4. Approved rules are written into the brand's creative/design preferences file (the same home the Figma playbook distills into — DESIGN-PREFERENCES for graphics, the brand's creative preferences for marketing surfaces) and into the brand's context pack voice section (context_pack, section 4).
5. From then on, bots apply the rules at draft time — the rule's first use is checked at the next review: did drafts actually change?

## Guardrails

- His pick is never re-argued, in the moment or later, by pointing at the log. The log teaches bots; it is not ammunition.
- Performance data does not retroactively "correct" a taste pick. If his pick later underperforms on the scoreboard, that is creative-testing data for the ad system — it does not change the calibration record, and it is never presented to him as "the bot was right."
- Equally: a bot pick that wins on the scoreboard after losing the duel is logged as a divergence with a performance note — over time this is how we learn where his taste and the market's taste differ, which is his information to use as he chooses.
- No psychobabble in the log or the rules. Observable traits and plain words only.

## Feedback loop (this skill improves itself)

1. **Capture:** every sealed bot pick, his pick, and every correction he makes during creative review is captured in the calibration log the same day — verbatim where he explains himself.
2. **Distill:** the monthly review turns recurring divergences into drafted rules (above); a correction made twice becomes a rule candidate automatically.
3. **Apply:** approved rules load with the brand's context pack at the start of the next creative run — bots re-read them as part of the job, not from memory.
4. **Measure:** match rate trend and his correction rounds per deliverable, reported when they move. The system is working when correction rounds shrink while his pick quality (his own assessment) holds — if match rate rises but he reports the work feels safer/blander, that is a failure signal, and it is reported as one.

## Provenance & security sweep

- Original build, 2026-11-24, from the audit's finding (no blind-test calibration loop for marketing creative) and Mr Porter's standing feedback-loop law (capture → distill → apply → measure, first applied to the Figma Graphics Playbook's duel system). No external source was adopted for this skill, so no sweep applies.
