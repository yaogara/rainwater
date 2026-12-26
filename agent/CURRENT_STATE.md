# Current Project State — Rainwater Directory
**Last Updated**: December 22, 2026
**Production Domain**: [https://rainwaterdirectory.com/](https://rainwaterdirectory.com/)

## Production and measurement

- Latest deployment `2bfcb0a` (Dec 6, contractor verification) is live on production. All release gates passed; public verification confirms HTTP 200 on `/`, `/calculator/`, `/sitemap-index.xml`, and `/robots.txt`. A 2026-12-14 contractor-verification commit, the 2026-12-18 contractor-verification commit, and this 2026-12-22 contractor-verification commit all pass all pre-deploy gates locally and await push via the registered deploy key.
- Finalized GSC **byProperty** data for November 23–December 20, 2026: **13 impressions, 0 clicks, 0% CTR, average position 38.31**; 3 query/page detail rows. Property totals are reported separately from partial query/page rows, which are not extrapolated as traffic.
- Plausible latest 30-day summary (Dec 22 snapshot): **3 visitors, 3 pageviews, 100% bounce rate, 0s average visit duration**. Zero custom intent events (installer clicks, calculator completions, equipment guide visits) recorded in current window.
- Eight Astro redirect routes (2 legacy blog redirects + 6 cleaned-up malformed city redirects) are static HTTP 200 pages with meta refresh and `noindex` canonicals. They must not be reported as server-side 301 redirects.

## Data and publication safety

- Inventory: **164 contractor records across 122 city hubs and 31 states** (76 claim-level source-verified contractor records, up from 72; **88 remaining with source-review-pending status**). This cycle (2026-12-26) verified 4 additional California contractors across 4 city hubs via `scripts/contractor_tool.py verify` against official business websites: **Paso Robles (1)**: A-1 Tank LLC — galvanized water storage tanks since 1984 (a1tank.com); **Rancho Cucamonga (1)**: Superior Tank — bolted & welded steel storage tanks since 1984, NSF 61/372 certified (superiortank.com); **Sacramento (1)**: Steel Core Tank — rainwater & stormwater tanks, NSF 61/NFPA22 liners (steelcoretank.com); **San Jose (1)**: Ambience Garden Design Inc — landscape & rainwater harvesting services (gardendezine.com). Source review pending badges were removed and `LocalBusiness` schema emitted for all 76 verified records.
- Blog articles: **11 / 11** guides carry verified primary-source backing (`sourceStatus: "verified"` in frontmatter), replacing the previous hardcoded `"Source review in progress"` banner; all 7 previously thin articles (~227–417 words) and `/calculator/` were upgraded on November 22, 2026.
- State legal summaries render only when a verified official-guidance record is attached; unsupported state pages disclose that source review is pending.
- `data/sources/incentives.json` tracks 5 verified primary sources: Austin Water rebate, Texas TWDB guidance, SoCal Water$mart, Puerto Rico Ley 91-2024, and Tucson Water Rainwater Harvesting Rebate.
- Rainfall data contains 50 states and identifies the source period as 1971–2000. It is a statewide planning input, not a local measurement. The updater validates and writes atomically, preserving the last valid file on failure.
- Dated SEMrush originals are preserved under `data/seo/raw/`; `data/seo/opportunities.csv` holds shipped `RW-001`–`RW-010` and prioritized verification/authority queue `RW-011`–`RW-020`. Draft contractor/utility outreach templates live in `agent/OUTREACH_KIT_DRAFT.md` (not authorized for sending). `npm run build` preserves untracked `docs/seo/` files across Astro output cleanup.

## Release and operator controls

- CI runs unit tests, contractor source validation, rainfall validation, the Astro build, and built-site verification before deployment. It saves pre-deploy and public verification receipts tied to the commit.
- Canonical Hermes operator repository is unified at `/opt/data/projects/rainwater` (cron `workdir` and wrapper scripts `/opt/data/scripts/rainwater-*.sh` point here; `/opt/data/state/rainwater/operator-repo` is synced cleanly).
- Non-interactive publication uses the registered Rainwater SSH deploy key in `/opt/data/state/rainwater/ssh/rainwater_deploy` (`core.sshCommand = ssh -F /opt/data/state/rainwater/ssh/config`, pushurl `git@github.com:yaogara/rainwater.git`).
- `scripts/source_monitor.py` uses a `curl` fallback for HTTP 403 WAF responses (e.g., `tucsonaz.gov`), retries transient errors once, tracks `consecutive_failures`, preserves `last_good`, and exits `2` on transient outages (vs `1` on permanent 404/410 or `--strict`). `scripts/hermes_contractor_audit.sh` treats exit `2` as a non-fatal warning so Wednesday audits complete without failing the job.
- `scripts/gsc_client.py` retries transient network/HTTP errors once and wraps `OSError`/`TimeoutError`/`http.client.HTTPException` into `GSCError`.
- Hermes container runs on `nvidia/nemotron-3.5-super-vl-120b-a12b` with `nvidia/nemotron-3-ultra-550b-a55b` fallback, `ddgs` search backend restored automatically at container startup via `/etc/cont-init.d/99-rainwater-bootstrap` across Watchtower updates, `approvals.timeout: 300`, and heredoc execution allowlisted.
- Repository Python clients use `/opt/hermes/.venv/bin/python3`; Node 26 runs inside the Hermes container.

## Active work

- Execute `RW-011`–`RW-020` in `data/seo/opportunities.csv` across Hermes cycles to clear `\\\\\"Source review pending\\\\\"` contractor records and state legal notices via primary sources. RW-015 (Texas multi-hub verification) verified 32 contractors across 11 hubs in prior cycles; the 2026-12-14 cycle added 10 more Texas contractors across 7 hubs; the 2026-12-18 cycle added 4 more Texas contractors (Tye, Uvalde x2, Willow Park) and 6 California contractors (Alpine, Anza, Big Bear Lake, Encinitas, Grass Valley, Half Moon Bay); the 2026-12-22 cycle added 9 California contractors (Julian: Permasystems; Lancaster: Wright Tank; Lemon Grove: San Diego Drums & Totes; Los Angeles: Fire Protection Tanks; Napa: Napa Sonoma Water Tanks; Napa County: Napa Sonoma Water Tanks; Oak View: The ECO Store; Oakland: Dig Cooperative Inc.; Ontario: Pumps by Design Inc.), and the 2026-12-26 cycle added 4 more California contractors (Paso Robles: A-1 Tank LLC — a1tank.com; Rancho Cucamonga: Superior Tank — superiortank.com; Sacramento: Steel Core Tank — steelcoretank.com; San Jose: Ambience Garden Design Inc — gardendezine.com), bringing overall verified contractor records to 76/164 with 88 remaining pending. State-side `Source review pending` notices (RW-011 CO/UT, RW-012 CA/AZ, RW-013 FL/PA/NC/MI/TN, RW-014 WA/OR/NM/OH/GA/VA, RW-018 remaining states, RW-020 NY) remain for future cycles.
- Measure post-release performance of upgraded blog guides (`11/11` verified), `/calculator/`, and state pages via daily GSC and Plausible snapshots, and monitor `pr-ley91-2024-rainwater-harvesting` (`bvirtualogp.pr.gov` currently returning connection refused from Hetzner).

## Monetization decision gate

Review the first pilot only after two consecutive 28-day periods each reach at least 300 non-branded clicks and 30 relevant intent actions. Choose between consent-based installer introductions and disclosed equipment referrals using observed demand and available partners. Organic contractor ordering remains independent of payment. **Gate status (Dec 14): NOT MET — two consecutive periods at 0 clicks, 0 intent actions each.**
