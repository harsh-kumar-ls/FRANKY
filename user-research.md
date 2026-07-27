# Franky — User Research

**Method:** 5 semi-structured interviews, Jodhpur (IIT campus gym + local/rural gym), July 2026. Script: gym history → how workouts are decided → food tracking history → apps installed and deleted (and why) → willingness to pay → awareness of own protein/calorie intake → reaction to concept.

**Evidence standard:** 4 interviews count as user evidence. Interview #3 was the founder's own self-report and is retained separately as founder-hypothesis, not data — the founder had spent a month forming product hypotheses and cannot be treated as a naive user.

---

## Interview #1 — campus, 4 months training

Workouts decided by trainer (included in gym fee). Never tracked food — "itni jaldi track karne ki zarurat nahi padi." No fitness apps installed. Never paid an app or coach.

**Signal:** workout guidance solved by a human; no felt need for food tracking yet.

## Interview #2 — campus, training since Oct 2024

Own warm-up and split; first month copied his gym partner. Tracked calories briefly; **tracks protein continuously by feel** — estimated 100–120 g for the previous day, but did not know calories. Yesterday: 2 scoops whey + 500 ml milk, dal, salad, 4 roti, rajma, 1–1.5 L chaach, ghewar.

Installed **HealthifyMe, deleted it quickly** — verbatim: *"a lot of hustle to find the dish and appropriate amount according to the app… is my 1 bowl measurement same as the 1 bowl considered by app?"* Prefers asking an AI chatbot because macros and vitamins can be answered in one prompt. Never paid anyone.

**Unprompted recommendation:** injury logging — lower back and left shoulder pain is common and ignored until it worsens. (Backlogged, V2.)

**Signal:** the deletion trigger is **portion distrust**, not entry speed. Protein-first mental model. Free is expected.

## Interview #3 — FOUNDER SELF-REPORT (not user evidence)

Trains ~1 year with breaks; trainer-made schedule. Tried tracking, blocked by portion estimation without a weighing scale. Tried MyFitnessPal and HealthifyMe; found subscriptions unaffordable as a student. Built a personal GPT wired to Google Sheets that logs meals, tracks macros, logs workouts and states the next session.

**Status:** demoted to founder-hypothesis. The ChatGPT-as-competitor thesis rests almost entirely on this and must be validated with real users before it drives scope.

## Interview #4 — Prakash, rural gym, 2 years training

Guided by his brother (10 years' experience). Never tracked food formally; estimates intake mentally and is roughly aware of protein and calories. Never paid an app or coach. On the concept: *"itne efforts kaun dale jab main dimaagh mein calculate kar leta hoon."*

**Signal:** a real **non-market**. Some experienced gym-goers estimate well enough that no tracker is wanted. Do not build for him; do not assume rural = latent demand.

## Interview #5 — Vicky, 1.5 months training

Took guidance from the gym staff in month one. Never tracked food. No fitness apps installed. Never paid anyone. Does not know his protein intake. On the concept: *"ha ek free app hona chahiye aisa jo ye sab kare."*

*(Directional only — the yes came right after the concept was described and may reflect politeness.)*

---

## Synthesis

| Finding | Strength |
|---|---|
| Workout guidance is already solved by humans (trainer, bhaiya, gym partner) | 5/5 — strongest finding in the study |
| Nobody has diet/food guidance | 5/5 |
| Nobody pays for apps or coaches | 5/5 |
| Portion measurement is the tracking blocker | 2 independent (#2, and founder self-report) |
| Protein is the emotionally tracked metric; calories are not | #2 strongly, #4 partially |
| A segment exists that needs nothing (mental-math estimators) | #4 — explicit non-target |
| AI/chat logging preference | n=1 (#2) + founder self-report — **insufficient**, gated to V1.1 |

## Known gaps

All five are men, student-age, one city, mostly campus-adjacent. Women, working professionals and metro users are untested. Retention cannot be tested by interview at all — the 12-tester closed beta is the real experiment.
