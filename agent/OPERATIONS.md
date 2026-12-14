# Autonomous Operations & Release Runbook

## Release gate

Before any push, acquire the repository write lock with a unique run ID:

```bash
/opt/hermes/.venv/bin/python3 scripts/repo_lock.py acquire --run-id "$RUN_ID"
```

Then run:

```bash
npm test
/opt/hermes/.venv/bin/python3 -m unittest discover -s tests -p "test_*.py"
/opt/hermes/.venv/bin/python3 scripts/contractor_tool.py validate
node scripts/updateRainfall.js
npm run build
/opt/hermes/.venv/bin/python3 scripts/verify_release.py > release-receipt.json
```

Stage all modified files (including rebuilt `docs/` pages and `release-receipt.json`), commit, and push only after every command passes. Use only the Rainwater repository deploy key in `/opt/data/state/rainwater/ssh` (`ssh -F /opt/data/state/rainwater/ssh/config`); a failed non-interactive authentication is a publication blocker. Record the remote SHA and distinguish CI success from public proof. After GitHub Pages deploys, run `/opt/hermes/.venv/bin/python3 scripts/verify_release.py --production` and save the receipt. A model response cannot substitute for these checks. Release the lock with the same run ID even when work fails.

## Scheduled responsibilities

- **Daily, 12:30 UTC:** run `scripts/hermes_daily_audit.sh` as a no-agent job. It writes dated HTTP, sitemap, GSC, sampled indexation, and Plausible evidence. It reports only baselines, meaningful changes, or failures.
- **Every 5760 minutes, anchored at 13:17 UTC:** select one opportunity supported by the persistent queue, current GSC evidence when available, and required sources. Prefer improving an existing useful page. Keep `agent/CURRENT_STATE.md` structured (never overwrite it with a single line), start by fast-forwarding `origin/main`, and run the full release gate.
- **Wednesday, 15:00 UTC:** run `scripts/hermes_contractor_audit.sh` as a no-agent job. It acquires the shared repository lock, runs `scripts/source_monitor.py` (which exits `2` as a non-fatal warning on temporary government-site outages while preserving `last_good`, and `1` on permanent 404/410 or `--strict`), audits existing listings, and always releases the lock. Review changed sources before any editorial work; add a contractor only when primary evidence and relevant demand justify it.
- **Monthly, day 1 at 13:00 UTC:** evaluate experiments, 28-day metrics, intent events, provider usage, source freshness, and monetization readiness. Run `scripts/hermes_usage_report.py`.

All writing jobs run in `/opt/data/projects/rainwater` with the container Node runtime (currently Node 26), share the `/opt/data/state/rainwater/repo-write.lock` lock, and write their run ID to the changelog. Local delivery remains the default. A decision summary after each four-day operating cycle should state evidence, the change, the receipt, outcome status, cost, and any failure.

## Hermes host bootstrap

The container includes `/etc/cont-init.d/99-rainwater-bootstrap` (mounted from `/root/hermes-stack/99-rainwater-bootstrap`), which checks for `ddgs` on startup and runs `hermes tools post-setup ddgs` automatically after Watchtower image updates. To repair manually:

```bash
hermes tools post-setup ddgs
```

Set `web.search_backend` to `ddgs`. Use `nvidia/nemotron-3.5-super-vl-120b-a12b` as the primary model and `nvidia/nemotron-3-ultra-550b-a55b` as the only `fallback_providers` entry; do not add paid or cross-provider fallbacks without separate authorization. After deliberately changing the global model, update any stale `model_snapshot` entries in `cron/jobs.json` (`hermes cron resnap` was removed in Hermes 1.0.3) and restart the `hermes` container. Run `hermes doctor` plus one read-only terminal and search benchmark. Direct known-source monitoring does not depend on search.

## Evidence rules

- Never treat an empty API response as an API failure, or a failure as a zero.
- Never label an entity, credential, review, incentive, climate value, or regulatory claim verified without its claim-level source record.
- Preserve the last valid rainfall dataset when an update fails.
- Preserve existing contractor fields and article text during updates; names are case-insensitive duplicate keys within a city.
- Treat SEMrush volume and difficulty as dated research inputs. Do not infer current demand or revenue from them.
- Draft outreach may be prepared from a small, relevant monthly prospect list. Sending requires separate authorization.

## Redirect limitation

Astro’s static output creates HTML meta-refresh pages for configured redirects on GitHub Pages. Record them accurately as HTTP 200 redirect pages. A true HTTP 301 requires an edge or hosting change and is outside autonomous DNS/infrastructure scope.
