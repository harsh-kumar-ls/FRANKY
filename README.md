# Franky

**For gym-going Indians who have a trainer for workouts but nobody for food** — a free app that tracks khana in real Indian portions (katori, bowl, roti) with protein and calories you can trust, logs the workout your trainer gave you, and never locks your progress behind a paywall.

Private repository. Pre-launch.

## Status

| | |
|---|---|
| Phase | Design (wireframes complete, hi-fi pending) |
| PRD | Rev. 3 — `docs/PRD.md` |
| Stack | Flutter (Android-first) · Supabase free tier · Drift/SQLite (offline-first) |
| Play Console | Registered |
| Target | Build (wk 1–4) → 12-tester closed beta, 14 days (wk 5–7) → production (wk 8) |

## Repo layout

```
docs/
  PRD.md                    product requirements, Rev. 3
  persona.md                primary persona — "Rohit Bishnoi"
  market-research.md        competitive analysis, 4 dimensions
  design-language-brief.md  input document for Claude Design
  decisions.md              ratified decision log
  user-research.md          raw interview notes
  wireframes/               screen specs + screenshots
app/                        Flutter source (not started)
```

## Non-negotiables

1. No paywalls on logged data, ever.
2. No workout plan generation — the trainer is the authority.
3. Gram equivalents always visible behind every household portion.
4. Nothing enters scope without something of equal size leaving.
5. ₹0/month operating cost at V1.
