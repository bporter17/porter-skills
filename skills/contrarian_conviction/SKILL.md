---
name: contrarian_conviction
description: The conviction process for contrarian marketing bets across all Porter brands. Use whenever someone proposes doing the opposite of what the category does — a channel everyone ignores, a creative stance competitors won't take, stacking instead of replacing, holding a price the market says to cut — and before any real money moves on a bet that disagrees with consensus. Produces the bet write-up (consensus view, our contrary view, the evidence, what would prove us wrong, the kill number), applies the bet-sizing rule, and keeps the conviction ledger graded at 30 and 90 days. This skill does not create conviction — Mr Porter has it or he doesn't. It makes every bet falsifiable, sized, and remembered.
category: marketing
metadata:
  version: 1.0.0
---

# Contrarian Conviction

## The honest limit, stated first

Conviction is a judgment capability. A skill cannot manufacture it, and
this one doesn't try. What a process *can* do — and what this skill does —
is stop conviction from being confused with stubbornness: every contrarian
bet gets written down before money moves, with the evidence, the thing
that would prove it wrong, and the number that kills it. Then the ledger
remembers what actually happened, graded at 30 and 90 days, so the next
bet is placed by someone whose track record is visible — including to
himself. Mr Porter places the bets. This system keeps them honest.

This skill also feeds the `contrarian_register` in each brand.md (the
brand's 3–5 held beliefs, the evidence, the date set, what would change
our mind — reviewed by the Five-Voice Council twice a year). A bet that
wins twice becomes a register belief. A register belief that loses twice
gets re-argued at the council, not quietly dropped.

---

## The bet write-up — required before money moves

Any marketing spend that bets against the consensus view needs this
write-up first. Five parts, no skipping:

```
CONTRARIAN BET — <brand> · <one-line name of the bet> · <date>

1. THE CONSENSUS VIEW: what the category / competitors / standard
   advice says to do, stated fairly — the strongest version of it,
   not a strawman.

2. OUR CONTRARY VIEW: what we believe instead, in one or two
   sentences a stranger could repeat.

3. THE EVIDENCE: why we believe it. Our own records first (ad data,
   order history, customer words), outside evidence second. Name the
   source and date for each piece. "Feels right" is not evidence —
   if the evidence is thin, the write-up says so and the size rule
   below shrinks the bet.

4. WHAT WOULD PROVE US WRONG: the specific, observable result that
   means the consensus was right. Written before the bet runs, in
   numbers where numbers exist.

5. THE KILL NUMBER: the result at which we stop, no debate in the
   moment. A spend figure, a CPA ceiling, a date — something that
   can be checked by someone who wasn't in the room.
```

Approval: the write-up goes to Mr Porter as a board item with all five
parts inside the card (rule 16 — nothing needed to decide lives outside
the card). His yes starts the bet. No write-up, no bet — a contrarian
idea without part 4 is an opinion, and opinions don't get budget.

---

## Bet sizing

- A contrarian bet is a **test**, sized from the brand's existing test
  budget — it never takes money from what's already proven to work.
  Proven winners keep their budget untouched (the SOCKS rule is the
  standing example: stack, never replace).
- First bet on a new contrary view: small — one test cycle at the
  brand's normal test-cell size. Thin evidence (part 3 says so) =
  half size.
- A bet that hits its success mark earns ONE size-up (roughly double),
  with a fresh kill number. Two consecutive hits → propose it as a
  register belief in brand.md.
- A bet that hits its kill number stops the same day. The ledger entry
  is written before any "one more try" conversation — a second try is
  a NEW bet with a NEW write-up that must name what changed.

---

## The conviction ledger

File: `conviction-ledger.md` in this skill folder. One entry per bet:

| Field | Content |
|---|---|
| Date placed | When money first moved |
| Brand | |
| The bet | One line — the contrary view |
| Consensus view | One line |
| Evidence strength | Strong / Thin (from the write-up) |
| Size | Spend committed |
| Kill number | As written, verbatim |
| 30-day grade | WIN / LOSS / OPEN + the number that decided it |
| 90-day grade | WIN / LOSS + the number |
| Register? | Did it become (or break) a brand.md belief? |

Grading rules:
- Grades come from records (Meta/Triple Whale/Shopify), never from
  memory of how the campaign "felt."
- A LOSS at the kill number is a *good* outcome for the system — the
  process worked. It is logged without blame and without softening.
- Quarterly, Zero reports the ledger plainly: bets placed, win rate,
  total spent on losses, total gained on wins. If losses cost more
  than wins returned two quarters running, bet sizes halve until the
  rate recovers — the rule fires automatically, no meeting needed.

---

## Worked examples (EXAMPLES — illustrations of the format, not live bets)

### Example 1 — KUTFTBL: stack the winners, never replace them

1. **Consensus view:** when an ad wins, scale it by making fresh
   variations and retiring the original before fatigue sets in;
   duplicate ads cannibalize each other.
2. **Contrary view:** a proven winner is an asset, not a draft.
   Duplicate it and stack the copies — the audience is bigger than
   one ad's reach, and "fatigue" is usually a measurement story,
   not a creative one.
3. **Evidence:** our own account history — stacked duplicates of
   winners have held ROAS where variation-and-replace cycles reset
   learning and lost the thread. (In a real write-up: the dated
   campaign reads go here.)
4. **What would prove us wrong:** stacked copies of the same winner
   showing combined CPA worse than the single original's CPA at
   equal spend, over a full test cycle.
5. **Kill number:** combined CPA above the brand's breakeven CPA
   (≈ $32.60, Finaloop basis) for the stacked set across one cycle —
   unstack and retire to a single copy.

*This is the standing SOCKS rule written in bet format — it shows what
a belief that already won looks like on paper.*

### Example 2 — Reindeer Farms: bet on the channel the category ignores

1. **Consensus view:** supplement brands live on Meta and TikTok;
   long-form email storytelling is a legacy channel — send promos,
   keep emails short, put the money in ads.
2. **Contrary view:** Reindeer's customer is an older, routine-driven
   buyer who reads. A weekly long-form letter — the farm, the
   science, one real customer story, product as the quiet answer —
   will out-sell promo blasts on revenue per send within 90 days.
3. **Evidence:** baseline on record — the failed-payment email alone
   (a plain, useful message) recovered orders with almost no sends
   behind it; our list engages with utility, not discounts. Thin on
   direct proof for long-form specifically — so this bet sizes at
   half. (A real write-up attaches the Klaviyo reads, dated.)
4. **What would prove us wrong:** after 8 weekly letters, revenue per
   send at or below the promo-blast average for the same period, and
   unsubscribe rate above the brand's normal blast rate.
5. **Kill number:** two consecutive letters under half the promo
   average revenue-per-send → stop, revert to promo cadence, ledger
   the loss.

---

## Who does what

- **Brand bots / Pixel:** draft write-ups for bets in their brand or
  craft; they propose, they never approve.
- **Zero:** checks the write-up for a strawman consensus (part 1) and
  a kill number that can actually be checked (part 5) — the two places
  conviction quietly cheats.
- **Mr Porter:** approves, sizes up, or kills. The ledger reports to
  him quarterly whether he asks or not.

---

## Feedback loop (standing)

1. **Capture:** every bet's write-up and grades land in the ledger,
   verbatim kill numbers included.
2. **Distill:** quarterly — which kinds of contrary views win for us
   (channel bets? creative bets? price bets?) becomes a note at the
   top of the ledger.
3. **Apply:** new write-ups must state the ledger's current win rate
   for their bet type in part 3. A bet type on a losing streak needs
   stronger evidence to get the same size.
4. **Measure:** ledger win rate + net money (wins gained vs losses
   spent), reported quarterly. The system's success is not a high win
   rate — it's that no loss ever exceeds its kill number and no win
   is ever forgotten.

---

*Porter-os note (2026-11-24): built in-house for the cracked-marketer
Cluster D (judgment support systems). No external code adopted;
nothing read for reference, no sweep needed. Companion file:
`conviction-ledger.md` in this folder. The audit's suggestion of
Haines' `marketing-council` as a second-opinion layer was NOT folded
in — adopting it needs its own sweep and Mr Porter's go; flagged in
the build report.*
