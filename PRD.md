# Franky — Product Requirement Document (V1)

| Field | Value |
|---|---|
| **Product Name** | **Franky** (founder veto, ratified). Play Store *listing title* to carry ASO keywords, e.g. "Franky: Calorie Tracker (Desi Portions)" — bare "Franky" collides with an existing Play Store app and a "Franky Apps" developer |
| **Package name** | `app.franky.fitness` (proposed — permanent once published) |
| **Document Owner** | Harsh (Founder / PM) |
| **Status** | Ready for Review — Rev. 3 |
| **Target Release** | V1 — 2-month calendar: build (wk 1–4) → 12-tester closed beta, 14 days (wk 5–7) → production (wk 8) |
| **Tech Stack** | **Ratified:** Flutter (Android-first) + Supabase free tier (auth, Postgres) + local SQLite via Drift (offline-first) |
| **Repository** | Private GitHub. `/docs` documents, `/app` Flutter source |
| **Evidence Base** | 4 primary user interviews (Jodhpur, campus + rural gyms) + hands-on teardown of 8 competitor apps |

## 1. Product Vision & Problem Statement

Gym-going Indian men (18–25, campus/local gyms) **already have workout guidance** — a trainer, a "bhaiya," a gym partner — bundled free into gym culture. **Nobody guides their food.** They eat mess/home meals served in katoris and rotis, not grams; existing trackers demand gram inputs or offer household units they can't trust ("is my 1 bowl the app's 1 bowl?" — verbatim deletion reason, Interview #2), paywall basics (HealthifyMe: macros locked; Hint: own history locked), and bury tracking inside coaching-upsell bloat. Result: the segment either never starts (Interview: Vicky) or tries once and deletes (Interview #2).

**Franky:** For gym-going Indians who have a trainer for workouts but nobody for food — a free app that tracks khana in real Indian portions (katori, bowl, roti) with protein and calories you can trust, logs the workout your trainer gave you, and never locks your progress behind a paywall.

**Anti-goals:** no workout plan generation (trust belongs to the trainer — 5/5 interviews); no coaching marketplace; no community feed; no e-commerce; no water tracking (evaluated, rejected — zero evidence, completeness-bloat); no food photography in V1 (licensing liability); no micronutrient panel in V1; no paywalls on logged data, ever. **"Complete fitness app" is explicitly not the vision — single-purpose trust is.**

## 2. Core User Persona

"Rohit Bishnoi, 21" — see `persona.md`. Non-targets: mental-math trackers who feel no need (Interview: Prakash); women and metro-corporate users (V1 distribution limits only, not a market judgement).

## 3. Information Architecture

Four tabs, permanent: **Home** (status + shortcuts) · **Food** (day view → search → portion sheet → detail) · **Workout** (routines → active session) · **Progress** (protein chart, weight, measurements, adherence). No fifth tab, no hamburger menu. Home's "Log food" deep-links directly into Food search.

## 4. Functional Requirements

| ID | Component | User Story | Priority | Success Metric |
|---|---|---|---|---|
| FR-1 | **Localized Indian Food Tracker** | As a hosteller, I log "dal" as *1 katori (≈150 g shown)* with S/M/L options so I can log without a scale and trust the number | **P0** | Meal logged ≤ 15 s; ≥ 90% of beta meals logged without "food not found" |
| FR-2 | **Staple Food Database (~150 items)** | As a mess eater, I find my actual foods — rotis, dals, sabzis, rice, chaach, whey, top ~30 branded staples — with every household unit showing its gram assumption | **P0** | Top-15 foods of each tester covered; 100% of units display gram equivalent |
| FR-3 | **Repeat-Log / Recents** | As someone eating the same 15 meals weekly, I re-log yesterday's lunch in one tap | **P0** | ≥ 50% of week-2 beta logs via repeat/recents |
| FR-4 | **Lightweight Workout Notebook** | As a trainer-guided lifter, I pick a skeleton split, edit it to match my trainer, then tick off sets/reps/weights each session — the app never tells me what to train | **P0** | Workout logged ≤ 60 s; routine setup ≤ 2 min; zero plan-generation UI |
| FR-5 | **Daily Progress Loop (Home)** | As a daily user, I open the app and see **calories remaining (hero)** with **protein left highlighted below**, plus today's status nudge | **P0** | Home → first log action ≤ 2 taps; full loop ≤ 60 s |
| FR-6 | **Training-Aware TDEE Onboarding** | As a 6-day lifter, onboarding asks training frequency + intensity — not just my job — so my budget isn't wrong by 600+ kcal (observed MFP failure). **AC-6.1:** ruler pickers for height/weight with tap-to-type fallback. **AC-6.2:** height defaults ft/in (cm toggle), weight defaults kg (lb toggle). **AC-6.3:** custom budget override — toggle, off by default, computed values pre-filled; available in onboarding step 3 and Settings; Home shows a "custom" marker when active | **P0** | Onboarding ≤ 2 min; no account required before first budget shown |
| FR-7 | **Free Progress & History** | As the data's owner, I see all past days, weight log, body measurements, and weekly charts free, forever — the anti-Hint guarantee | **P0** | 100% history accessible; zero paywall surfaces |
| FR-8 | **Session Calorie Estimate** | As a budget-tracker, I get one MET-based estimate per session (duration × body weight × intensity) — never per-exercise burn | P1 | Estimate within published MET reference ranges |
| FR-9 | **Portion Calibration** | As a precision-seeker, I set "my katori = 180 g" once and Franky remembers | P1 | Persists across all foods using that unit |
| FR-10 | **Food Detail Page** | As a curious or first-time logger, I open a food's page for its macros, fibre, computed tags and category illustration — a secondary path, never the default log flow | P1 | Default log path (search → result → add) remains ≤ 15 s |

**Content rules:** food descriptions are **computed from data**, never hand-written (protein ≥ 8 g/serving → "Good protein source"; fibre ≥ 4 g → "High fibre"). No health claims, ever. Food imagery is **category illustrations** (~12 types), not photography.

**Language:** English UI by default; strings externalized for i18n from day one. Nudge/status lines may carry light Hinglish as brand voice ("Protein 58 g left — cover it at dinner"); labels, buttons and navigation stay English.

## 5. Deferred to V1.1 — with Entry Gates

| Feature | Gate |
|---|---|
| **AI Text Logging** ("2 roti 1 katori dal" → macros) | ≥ 4 of 12 beta testers independently cite manual-logging friction, AND cost model ≤ ₹1.5/user/month at a 10-parse/day cap with cached top-150 staples |
| **Steps via Health Connect** | ≥ 4 of 12 testers ask why activity isn't counted, OR budget-accuracy complaints traceable to activity variance. **Health Connect only — never per-OEM.** V1 data model reserves `daily_activity` |
| Hindi / Hinglish language switcher | Tester demand; strings already externalized |
| Micronutrient panel | User demand; IFCT data already available |
| Food photography | Post-launch, only with a licensing budget |
| Body-map muscle browser | Exercise DB ships muscle-tagged in V1; UI on demand signal |
| Barcode, streaks, injury log, community | Post-launch, data-justified only |

## 6. Technical Constraints & Cost Architecture

- **Hard constraint: ₹0/month operating cost at V1.** No per-use API calls in scope. Supabase free tier; breach (~tens of thousands MAU) is a post-success problem.
- **Food DB:** NIN-ICMR IFCT tables (public) + Open Food Facts for ~30 branded staples; household-unit→gram mapping is founder-curated — **the long pole of V1**.
- **Offline-first:** logs write to local SQLite (Drift), sync to Supabase when connected. No account required to start; account attaches later.
- **Performance:** cold start ≤ 3 s on low-end Android; food search ≤ 500 ms; APK ≤ 30 MB.
- **Monetization:** ads deferred until 10k+ live users; no monetization code in V1.

## 7. Success & Guardrail Metrics — Closed Beta (12 testers × 14 days)

| Metric | Type | Pass | Stretch |
|---|---|---|---|
| **Day-10 loop retention** (≥ 1 meal + workout logged on day 10) | **Primary pass-fail** | ≥ 6 / 12 | ≥ 8 / 12 |
| Daily logging completion (days with ≥ 2 meals) | Leading | ≥ 60% tester-days | ≥ 75% |
| Median time-to-log a meal | Leading | ≤ 15 s | ≤ 10 s |
| "Food not found" rate | Guardrail | ≤ 10% | ≤ 5% |
| Portion-trust exit survey | Guardrail | ≥ 9 / 12 yes | 12 / 12 |
| Crash-free sessions | Guardrail | ≥ 99% | 99.5% |

**Kill/pivot criterion:** Day-10 loop retention < 4/12 → V1 does not ship unchanged; findings route back to scope review.

## 8. Open Questions

| # | Question | Owner | Status |
|---|---|---|---|
| OQ-1 | Tech stack | — | **Resolved:** Flutter + Supabase + Drift |
| OQ-2 | App name | — | **Resolved:** Franky (founder veto), ASO keywords in listing title |
| OQ-3 | Katori/bowl default gram values per food category | Founder | Open — resolve during DB build |
| OQ-4 | 12 named beta testers (campus + rural mix) | Founder | Open — needed by week 4 |
| OQ-5 | Accent color ratification | Founder | **Blocking Claude Design** |

## Revision Log

| Rev | Date | Changes |
|---|---|---|
| 1 | 19 Jul 2026 | Initial PRD |
| 2 | 19 Jul 2026 | Name → Sqora; OQ-1/2 resolved; AC-6.3 override; steps gate; water rejected; repo policy |
| 3 | 19 Jul 2026 | Name reverted to **Franky** (founder veto); 4-tab IA ratified; FR-10 food detail page added; English-default language policy + i18n gate; food photography rejected → category illustrations; computed nutrition tags replace written descriptions; micronutrients gated to V1.1; FR-6 expanded with AC-6.1/6.2/6.3 (ruler pickers, ft-in & kg defaults, custom budget control); FR-4 expanded with skeleton-split setup; OQ-5 accent color added |
