# Franky — Competitive Analysis & Market Research (V1)

**Method:** hands-on teardown of 8 apps (one day of use each, one meal logged in each) by the founder, plus public review sentiment. Evidence key: **[tested]** = founder's own teardown · **[interviews]** = the 5-interview study · **[cited]** = public source · **[inference]** = analysis.

*Caveat: several Tier-2 competitor claims come from their own SEO blogs — directionally useful, self-serving on specifics.*

---

## Competitor set

**Tier 1 — incumbents:** HealthifyMe, MyFitnessPal, FITTR, Cronometer
**Tier 2 — AI-first / new attackers:** Hint, NutriScan, FitTrack AI, CalFix
**Tier 3 — workout-only:** Hevy, Strong

## Dimension 1 — Portion-tracking friction and database gaps

Two failure modes. **Grams-only rigidity:** FITTR forces gram entry for everything — unusable without a weighing scale [tested]. **Half-done household units:** Hint offers small/large cup for some foods (boiled chana) but 100 g only for others (banana), and never shows the gram assumption behind a unit, so the user cannot calibrate or trust it [tested]. Hint also lacks branded products (no Amul Taza; only generic "milk", "toned milk") [tested]. HealthifyMe has the deepest Indian database but locks meaningful use behind subscription, and still produced the exact distrust that killed retention for Interview #2 [interviews].

**Gap:** not "more foods" — HealthifyMe wins database size permanently. The gap is **trustworthy household units**: S/M/L + katori/bowl/roti/glass, gram equivalent always visible, adjustable once and remembered. No incumbent does the full chain [inference].

## Dimension 2 — The AI logging paywall landscape

Near-uniform rationing, because everyone shares the same unit economics: NutriScan gives 3 photo scans/week free [tested]; FitTrack AI 3/day free, unlimited at ₹99/month [cited]; HealthifyMe's photo logging sits in paid tiers [tested/cited]; MyFitnessPal has capped even *non-AI* free entries at 5 foods/day [cited].

**Implication for Franky:** AI *text* parsing is far cheaper per log than photo vision, and a ~15-meal repeating diet caches extremely well — so when AI logging enters V1.1, a dramatically more generous free tier is affordable. Competitors' caps have trained users to expect rationing; exceeding that expectation cheaply is a marketing weapon [inference].

## Dimension 3 — Retention drivers vs deletion triggers

Day-10 kill sequence for this segment [interviews + tested]:
1. Portion friction → distrust → "why log at all" (Interview #2's exact path)
2. Effort exceeding payoff for a 15-item repeating mess diet
3. Paywall betrayal at emotional moments — HealthifyMe hiding macros of an already-logged meal; **Hint holding yesterday's own data hostage** [tested]

Public sentiment confirms the trust collapse around monetization: HealthifyMe's review pages are dominated by refund delays, cancellation problems after auto-debit, unclear billing, and coach-upsell pressure [cited].

**Retention driver:** this segment already tracks protein by feel. The first accurate weekly protein chart is a revelation — screenshot-able, shareable to a gym partner. Free history + protein-first framing is the retention bet, tested by the beta's Day-10 metric [inference].

**Non-market:** mental-math estimators (Interview: Prakash) convert for no feature. Do not spend on them.

## Dimension 4 — The feature overload trap

HealthifyMe is a coaching-and-commerce company wearing a tracker (smart scales, coach marketplace, ₹2,400/month Pro tier); review records show operational sprawl — stitched-together workout videos, coaches swapped with no continuity [tested/cited]. FITTR is community + coaching funnel first, tracker second, at ₹13,000 per 12-week plan [tested]. Every added surface is a new way to disappoint — **and their monetization requires the bloat**, which means they structurally cannot copy a lightweight free utility without cannibalizing coach revenue [inference].

**This is the actual moat — not any single feature.**

## Workout-side findings [tested]

- **Hevy:** pre-planned checklist logging, reusable routines, volume tracking (correctly refuses to fake per-exercise calorie burn). Strength to steal: the checklist interaction. Weakness: the user must build every routine from scratch.
- **Strong:** manual logger, dated UI, incomplete exercise list; **body measurements with charts are a paid feature** — Franky ships that free.

## Bottom line

The market has a structural hole shaped like Franky's frozen scope: trustworthy Indian portions (nobody does it), free history (against incumbents' business model), single-purpose lightness (against their roadmaps), and generous free AI logging later (economically possible for us, culturally impossible for coach-revenue incumbents).

**Live risks:** (1) the Prakash segment — mental-math estimators — may be larger in rural distribution than assumed; (2) general AI assistants (ChatGPT) are a free substitute for the whole loop, though current evidence for this is weak (n=1 + founder self-report). Only the beta settles both.
