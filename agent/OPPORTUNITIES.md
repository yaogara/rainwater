# Rainwater SEO opportunities

`data/seo/opportunities.csv` is the single executable queue. This page explains how to select its next item; update the CSV status, evidence, and outcome after each four-day cycle.

## 2026-12-30 cycle record
- **Selection evidence (GSC, Dec 1–28):** 19 impressions, 0 clicks, avg position 46.26; all 6 query/page rows target `/blog/rainwater-vs-tap-water/` — `does rain water contain minerals` (1, pos 65), `does rainwater have minerals` (1, pos 77), `is rain water hard or soft` (2, pos 88), `is rain water hard or soft water` (1, pos 91), `is rain water hard water` (2, pos 85), `rain water vs tap water` (1, pos 59). Sole URL with real GSC impressions in the window.
- **Change shipped:** FAQ section + `FAQPage` schema matching the exact query formulations, commit `11af1f8`, release gates passed, production verified (HTTP 200 on `/`, `/calculator/`, `/robots.txt`, `/sitemap-index.xml`; remote SHA matches local HEAD).
- **Not acted on (no GSC evidence in window):** calculator/tank-sizing intent (`/calculator/`), legality queries (`/blog/is-it-illegal-to-collect-rainwater-state-by-state/`). RW-001 (`/calculator/`, `rainwater collection calculator`) remains priority 1 in the CSV but awaits impression evidence before expansion per the evidence-only rule.
- **Plausible intent events:** implementation verified by code inspection (`calculator_completion`, `calculator_print`, `calculator_installer_next_step`, `equipment_guide_visit`); zero events in the 3-visit window reflect no usage, not an implementation gap. No code fix required.

## Measured baseline, September 12–October 9, 2026

- Finalized GSC **byProperty** totals: **94 impressions, 1 click, 1.0638% CTR, average position 39.2872**. The one click appears on the page-only `/states/illinois/` row (one impression, position 12), consistent with Plausible's one Google visitor.
- Query/page detail contains **39 rows, 53 summed row impressions, and zero clicks**. These partial rows are useful for discovering specific queries, but their sums are not property totals.
- Page-only detail: legality guide 10 impressions at position 19.4; Tucson 13 impressions across slash variants; Austin 8 at position 38.75. The Puerto Rico query has 6 impressions at position 10.33. These are sparse observations, not stable rankings or grounds for mass expansion.
- Plausible's rolling 30-day summary: 37 visitors, 53 views, one Google visitor.
- Current inventory: **164 contractor records, 122 city hubs, 31 represented states**. Texas has 50 records in 27 hubs; California has 41 in 30 hubs. **28 source-verified records (4 Austin, 7 Tucson, 3 Boerne, 2 Amarillo, 2 Bulverde, 6 Dripping Springs, 2 Fort Worth, 1 Arlington, 1 Fredericksburg)**; 136 pending. Source-review verification (`RW-011`–`RW-020`) is the primary active backlog.

## Four-day selection and release

1. Refresh finalized property totals and query/page detail separately, plus Plausible and official-source changes. Record the exact date windows and provider errors.
2. Prioritize clearing `"Source review pending"` items from `RW-011`–`RW-020` in `data/seo/opportunities.csv`: either verify 5–10 contractor records per cycle via `scripts/contractor_tool.py verify` (start with `scripts/contractor_tool.py audit --list-unverified 10`) against official business sites and state licensing, or verify 1–2 state official-guidance records in `data/sources/incentives.json` + `src/content/states/` markdown guides.
3. Verify each factual claim against primary sources. Keep unsupported legal, rebate, and contractor claims in source-review status until verified.
4. Run the release gate in `agent/OPERATIONS.md`, record a receipt and the CSV outcome, then distinguish local commit, remote push, CI, and public proof.

`RW-001`–`RW-010` are shipped. `RW-011`–`RW-020` are queued in `data/seo/opportunities.csv` to eliminate pending source notices across Texas, California, Arizona, and remaining directory hubs. Do not treat dated SEMrush volumes as current traffic.
