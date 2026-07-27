# Franky — Wireframe Specifications (V1)

Text specification of every V1 screen. This is the structural contract for Claude Design and Claude Code. Where this document and the design language brief conflict: **this governs structure, the brief governs style.** Screenshots of the rendered wireframes belong alongside this file.

---

## 1. Home

**Job:** answer "where do I stand, what do I do next" in one glance.

- Header: date (small, muted) + "Namaste, [name]" · right: weight chip `72.4 kg ↓` (tap → Progress)
- Hero block, centred: label "Calories left today" → **hero number ~44px** (`1,240`) → sub-line `of 2,680 budget · 1,440 eaten`
- Protein pill directly below hero, accent-tinted: `Protein left: 58 g of 130 g`
- Status line: coloured dot + nudge, e.g. `On track — protein 58 g left, cover it at dinner`
- Primary button, full width: **Log food** (deep-links into Food search)
- Repeat-log chips, horizontal row: `↺ Yesterday's lunch` · `2 roti + dal` · `Whey + milk` — each logs a complete meal in one tap
- Collapsed meals row: `3 meals logged today ›` → Food tab
- Workout card: label "Today's workout" · routine name · `5 exercises · last time 42 min` · **Start** button
- Reserved slot (dashed, not built in V1): steps card, V1.1 Health Connect
- Bottom nav: Home · Food · Workout · Progress

**Rules:** hero + primary action above the fold, no scroll to log. If budget is custom-overridden, show a small "custom" marker near the hero.

## 2. Food tab

**Job:** the day's complete food record, and the entry point to logging.

- Date row with `‹ Today · Sat, 19 Jul ›` — any past day reachable, free (FR-7)
- Summary card: `Eaten 1,440 / 2,680 kcal` + `1,240 left`, progress bar, then three macro columns — **Protein first and accent-coloured** (`72 / 130 g`), Carbs, Fat
- Four meal sections: Breakfast · Lunch · Snacks · Dinner. Each has a header (`Lunch · 680 kcal`) with a `+` that opens search **pre-scoped to that meal**
- Item rows: `3 roti (M ≈ 40 g each)` … `312` — gram assumption always visible in muted text
- Unlogged meal section shows the nudge instead of items: `Protein 58 g left — cover it at dinner`
- Bottom nav

## 3. Food search

- Back arrow + search field (autofocus)
- Meal-slot chips: Breakfast / Lunch / Snacks / Dinner — **auto-selected by clock**, one tap to change
- Results list: name + `1 katori (≈150 g) · 158 kcal · 9 g protein` per row
- Below results (and on empty state): **recents / frequently eaten** chips — repeat-log lives here (FR-3)
- Tapping a result opens the portion sheet. Tapping the food *name* opens the detail page.

## 4. Portion sheet (bottom sheet)

**Job:** trust, in under 15 seconds.

- Food name + source line `Source: IFCT (NIN-ICMR)`
- Unit chips: `Katori` · `Bowl` · `Grams` (unit set varies by food category)
- Size tiles S / M / L, each showing its gram value (`≈100 g` / `≈150 g` / `≈220 g`) — **M preselected by default**
- Calibration link: `Your katori is different? Set it once` (FR-9)
- Quantity stepper `− 1 +`
- Live preview strip: `158 kcal` · `9 g protein` (protein accent-coloured)
- Primary button: `Add to lunch`

**Rule:** the sheet opens with a valid default selection, so happy path is *tap result → tap Add*.

## 5. Food detail page (secondary path, FR-10)

- Category illustration tile (one of ~12 types) + food name + source line
- Computed tag pills: `Good protein source` · `High fibre` · `Low fat` — thresholds from data, never hand-written, never health claims
- Portion tiles (same component as sheet) + calibration link
- Nutrition card: `158 kcal` per selected portion, then rows — Protein (accent) · Carbs · — of which fibre · Fat
- Quantity stepper + `Add to [meal]`

**Rule:** must never become the default logging path.

## 6. Workout tab

- "Today" card: routine name · `5 exercises · last done Wed, 42 min` · **Start workout**
- "Your routines" list: name + first exercises preview + overflow menu
- `+ New routine` → **skeleton splits** (Push/Pull/Legs, Bro split, Full body, Custom) which the user then edits to match his trainer. Helper line: *"Start from a template, then edit it to match your trainer."*
- Week summary row: `3 sessions · 12,400 kg volume`

## 7. Active session

- Header: routine name · `2 of 5 done · 18:24` · **Finish** pill
- Expanded exercise card: name + `last: 40 kg × 8` reference line; set rows numbered, each with weight field, reps field, and a tick circle. **Fields are pre-filled from last session and greyed until ticked** — the user taps a circle, and only types when something changed
- `+ Add set` inline
- Collapsed exercise cards below: name + `3 sets · last: 16 kg × 10` + chevron
- Footer strip: `Session so far — 3,240 kg · ~180 kcal` (volume primary, MET estimate secondary)

**Rules:** no rest timer in V1. Exercise search inside a routine is filterable by muscle (uses the muscle-tagged DB; no body-map UI).

## 8. Progress tab

**Order is deliberate: protein first, weight second.**

- Header + Week / Month toggle
- **Protein card:** `avg 104 g · 2 of 7 days on target`, bar chart of 7 days with a dashed target line, then an instruction — `You're averaging 26 g under. Two extra katoris of dal a day closes it.`
- **Weight card:** current + delta (`72.4 kg · −0.6 in 4 wks`), sparkline trend, `Log today's weight` button (reuses the ruler picker)
- **Measurements card:** chest / arms / waist with deltas, `+ Add`, and the expectation-setting line — *"Scale barely moves in month one — these usually do. Free, forever."*
- **Adherence card:** `Workouts this week 3 of 5` · `Days logged food 6 of 7`

**Rule:** every chart ends in an instruction, not a judgement. No PR badges, no streak flames.

## 9. Onboarding (3 steps, ≤ 2 min, no account wall)

**Step 1 — about you:** goal cards (Build muscle / Lose fat / Stay lean, get stronger) with one-line explanations · age · **height ruler, ft/in default** (cm toggle) · **weight ruler, kg default** (lb toggle). Every ruler has tap-the-number-to-type fallback.

**Step 2 — your training:** frequency tiles `2–3 / 4–5 / 6+` with the honesty line *"Most apps only ask about your job. That's how they get your budget wrong by 600 kcal."* · intensity options (Light / Solid / Brutal) · daily activity level row.

**Step 3 — your numbers:** budget reveal (`2,680`, hero) + `maintenance 2,430 + surplus` so the math is inspectable · protein target pill · explanation card of the inputs used · **"Set my own numbers" card — toggle off by default, calorie and protein fields pre-filled with computed values** (AC-6.3) · `Start logging` · account offered *after* value: "Save progress with an account — later".

## 10. Empty states

- **Food tab, first run:** teach the katori→gram mapping, not "No meals logged."
- **Workout tab, first run:** invite skeleton-split selection.
- **Progress, week 1:** explain that charts fill as days are logged; show what the day-8 protein chart will look like.
