# Collapse dataset

Two-goal-lead collapse data ("led by 2 goals, failed to win") for football betting analysis.

## Files
- `world_matches.csv.gz` — 59,613 matches, 44 competitions (Europe + Americas, leagues and cups), Jul 2021 – Aug 2026. Per match: goal-timeline-derived 2-up lead facts (minute, scoreline), collapse flags per side, final score, `recon_ok` = goal sequence reproduces the official final score (89% pass; use only verified rows for analysis).
- `master_2seasons.csv` — big-5 leagues 2024-25 & 2025-26 with Pinnacle closing 1X2 + O/U 2.5 odds and Polymarket closing where listed; fully verified.
- `harvest_raw.tgz` — raw ESPN event feeds (93 competitions incl. tiers excluded from world_matches; timelines, team ids) for reprocessing.
- `fd_odds.tgz` — football-data.co.uk odds archives: 20 European leagues × 5 seasons + 16 worldwide league files (closing 1X2, O/U 2.5 where available).
- `keep_comps.json` / `espn_comps.json` — competition filter and full harvested list.

- `world_matches_odds.csv.gz` - world dataset joined with de-vigged Pinnacle/average closing 1X2 (38,694 matches) and closing O/U 2.5 (22,595 matches) - football-data closing plus Polymarket closing fills for 2025-26 UEFA comps, major cups and South American leagues. Empty odds fields = no odds source for that competition (cups, minor South American leagues, UEFA comps).

## Sources
ESPN public event feeds (timelines), football-data.co.uk (odds), Polymarket Gamma/CLOB (closing prices). Collected 2026-08-29.

## Key aggregate (verified rows)
3.33% of matches contain a collapse; 1.67% per team-side. Fitted pricer: q = sigmoid(-4.754 - 0.130p - 0.471p² + 1.983·pOver); fair-with-promo = x/(1+qx) — see session analysis.
