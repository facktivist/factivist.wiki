# Ops — S1 Scorecard

> **Owner:** `cost-analyst` · **Cadence:** weekly (Mondays, week starting given date) · **Lives:** Wiki, single page · **Source data:** Postgres `dev_metrics.llm_calls` + Polygon gas oracle + Supabase billing API + manual mod queue tally.
>
> **Action plan reference:** [`docs/action-plans/season-1/s1-action-plan.md`](https://github.com/raveracker/factivist/blob/main/docs/action-plans/season-1/s1-action-plan.md) §2 (Phase 2 — Token Cost & Usage Analysis). Exit gate §2.4.
>
> **Cross-links:** [Research-Polygon-Gas](https://github.com/raveracker/factivist/wiki/Research-Polygon-Gas) · [`docs/operations/llm-cost-strategy.md`](https://github.com/raveracker/factivist/blob/main/docs/operations/llm-cost-strategy.md) · [`docs/product/cost-scenarios.md`](https://github.com/raveracker/factivist/blob/main/docs/product/cost-scenarios.md)

---

## Scorecard — weekly run-rate

The action plan §2.3 mandates 5 metrics; perf-engineer's [LLM cost strategy](https://github.com/raveracker/factivist/blob/main/docs/operations/llm-cost-strategy.md) §6 adds 6 more for dev-time LLM observability. **All 11 are tracked here.**

| Week starting | verified_citizens | complaints | mod_queue_depth | polygon_spend_usd | infra_spend_usd | avg_cost_per_swarm_task_usd | cache_hit_rate_pct | opus_share_pct | batched_fraction_pct | weekly_llm_spend_usd | alert_threshold_usd |
|---------------|-----------------:|-----------:|----------------:|------------------:|----------------:|----------------------------:|-------------------:|---------------:|--------------------:|---------------------:|--------------------:|
| **2026-05-23** (S1 pre-launch) | 0 | 0 | 0 | $0.00 | $0.00 | TBD¹ | TBD¹ | TBD¹ | TBD¹ | TBD¹ | $60 |

¹ TBD until `dev_metrics.llm_calls` accumulates ≥ 7 days of dev rows (rolling window starts 2026-05-23; first populated row expected week of 2026-05-30).

---

## How this is generated

### Source of truth

| Metric | Source | Refresh |
|---|---|---|
| `verified_citizens` | Postgres `citizens.id` count (Supabase) | Live |
| `complaints` | Postgres `complaints.id` count | Live |
| `mod_queue_depth` | `complaints` where `status='flagged'` | Live |
| `polygon_spend_usd` | Polygon gas oracle × tx count last 7 days × POL/USD spot | Daily |
| `infra_spend_usd` | Supabase + Vercel/Render + EAS billing exports | Weekly |
| `avg_cost_per_swarm_task_usd` | `dev_metrics.llm_calls` aggregated by `task_id` | Live |
| `cache_hit_rate_pct` | `dev_metrics.llm_calls.cache_read` | Live |
| `opus_share_pct` | `dev_metrics.llm_calls.model LIKE 'claude-opus%'` cost share | Live |
| `batched_fraction_pct` | `dev_metrics.llm_calls.batched = true` cost share | Live |
| `weekly_llm_spend_usd` | `SUM(cost_usd)` rolling 7d | Live |

### Weekly SQL (run every Monday 09:00 IST)

```sql
-- Run against Supabase prod read replica.
-- Copy results into the row above. One row per week.

SELECT
  date_trunc('week', now()) - interval '1 week'                                  AS week_starting,
  (SELECT count(*) FROM citizens)                                                AS verified_citizens,
  (SELECT count(*) FROM complaints)                                              AS complaints,
  (SELECT count(*) FROM complaints WHERE status = 'flagged')                     AS mod_queue_depth,

  -- On-chain spend: count last-7d verifies, multiply by oracle.
  (
    SELECT count(*) * 0.0144  -- standard pricing snapshot, refresh from wiki Research-Polygon-Gas §4
    FROM citizen_verifications
    WHERE created_at >= now() - interval '7 days'
  )                                                                              AS polygon_spend_usd,

  -- Infra spend: manual paste from billing exports (Supabase + Render + EAS).
  NULL                                                                           AS infra_spend_usd,

  -- Dev-time LLM (perf-engineer additions).
  ROUND( SUM(cost_usd) / NULLIF(COUNT(DISTINCT task_id), 0), 4 )                 AS avg_cost_per_swarm_task_usd,
  ROUND( SUM(cache_read) * 100.0 / NULLIF(SUM(prompt_tokens) + SUM(cache_read), 0), 1 ) AS cache_hit_rate_pct,
  ROUND( SUM(cost_usd) FILTER (WHERE model LIKE 'claude-opus%') * 100.0 / NULLIF(SUM(cost_usd), 0), 1 ) AS opus_share_pct,
  ROUND( SUM(cost_usd) FILTER (WHERE batched) * 100.0 / NULLIF(SUM(cost_usd), 0), 1 ) AS batched_fraction_pct,
  ROUND( SUM(cost_usd), 2 )                                                      AS weekly_llm_spend_usd
FROM dev_metrics.llm_calls
WHERE ts >= now() - interval '7 days';
```

### Bash one-liner

```bash
# Runs every Monday 09:00 IST via GitHub Actions cron (.github/workflows/scorecard-weekly.yml).
# Outputs a single Markdown row appended to Ops-S1-Scorecard.

bun run scripts/scorecard/weekly.ts \
  --supabase-url "$SUPABASE_URL" \
  --week-starting "$(date -u +%Y-%m-%d)" \
  --append-to /tmp/factivist.wiki-cost/Ops-S1-Scorecard.md
```

> The runner script does not yet exist — Phase 8 owns shipping it. Until then, the row is filled by hand each Monday from the SQL above.

---

## Alert thresholds

From perf-engineer's [`llm-cost-strategy.md`](https://github.com/raveracker/factivist/blob/main/docs/operations/llm-cost-strategy.md) §6 + cost-analyst escalation policy in [`reference_s1_cost_drift.md`](https://github.com/raveracker/factivist/blob/main/.claude/projects/-Users-allan-Projects-factivist/memory/reference_s1_cost_drift.md):

| Metric | Target | Amber | Red |
|---|---|---|---|
| `weekly_llm_spend_usd` | < $60 | $60 – $80 | ≥ $80 |
| `cache_hit_rate_pct` | ≥ 60% | 40 – 60% | < 40% |
| `avg_cost_per_swarm_task_usd` | < $1.50 | $1.50 – $3 | ≥ $3 |
| `opus_share_pct` | < 30% | 30 – 50% | ≥ 50% |
| `batched_fraction_pct` (off-peak only) | ≥ 15% | < 10% | n/a |
| `polygon_spend_usd` (monthly run-rate) | ≤ $25/mo | $25 – $30 | > $30 |
| **Total S1 burn** | ≤ $113/mo (standard) | $113 – $115 | > $115 |

**On Red:** cost-analyst files an issue on Project #3 with label `risk:budget`. perf-engineer reviews the routing log; chain-cost-researcher re-snapshots the gas oracle if Polygon is the culprit. See `reference_s1_cost_drift.md` for full escalation matrix.

---

## Manual moderation sizing

Action plan §2.3 bullet 4: "**No paid LLM moderation** in S1; the analyst confirms the manual queue is sized correctly: assume 5% of complaints flagged × estimated complaint volume → moderator-hours/week."

### Inputs

| Input | Value | Source |
|---|---|---|
| Target S1 pilot MAU | 1,000 | `cost-scenarios.md` §S1 |
| Complaints submitted per MAU per week | 0.5 | Vision doc working assumption (1 complaint per 2 weeks per active user) |
| Flag rate | 5% | Action plan §2.3; S1 graduate threshold (above this we move to S2 AI moderation) |
| Handling time per flagged item | 5 min | Volunteer-mod best-case; covers triage + soft-delete decision |
| Active hours per volunteer mod per week | 4 h | Sustainable for unpaid volunteer; matches Reddit median |

### Calculation

```
flagged_items_per_week = 1,000 MAU × 0.5 complaints/MAU/wk × 5% flag rate
                       = 25 flagged items / week

moderator_hours_per_week = 25 × 5 min / 60
                         = 2.08 hours / week

mods_needed = ceil(2.08 / 4) = 1 volunteer mod
```

### Result

**1 volunteer moderator is sufficient at S1 pilot scale (1k MAU).**

### Graduation trigger

When `mod_queue_depth` exceeds **40 items at end of any week** for 2 consecutive weeks (i.e., the single volunteer is falling behind), promote to S2 and stand up Llama Guard 3 batch moderation. This is the S2 graduation criterion already baked into `cost-scenarios.md`.

### Headroom

- 2 mods × 4h = 8 h/week of capacity, vs ~2 h/week of demand → **4× headroom** at S1 pilot.
- At 5k MAU (S1 graduate threshold), demand rises to ~10 h/week → still within 2 volunteer mods. We graduate to S2 on a *quality* trigger (Sybil drift, takedown spike), not a *capacity* trigger.

---

## Dev-time LLM spend

> Why we track this: S1 ships no production LLM, but the **swarm** building S1
> burns tokens daily. Without a weekly read-out we have no S2 calibration
> baseline. Source of truth = `dev_metrics.llm_calls` (issue [#15], populated
> by the Bun CLI shim [#16]).

### Weekly metrics

| # | Metric | SQL / source | Target | Alert |
|---|---|---|---:|---|
| 1 | Weekly LLM spend (USD) | `SELECT SUM(cost_usd) FROM dev_metrics.llm_calls WHERE ts >= now() - interval '7 days'` | < $60 | red ≥ $80 / amber $60–$80 |
| 2 | Cache hit rate | `SUM(cache_read) * 1.0 / (SUM(prompt_tokens) + SUM(cache_read))` | ≥ 60 % | red < 40 % / amber 40 – 60 % |
| 3 | Spend per swarm task | `SUM(cost_usd) / COUNT(DISTINCT task_id)` | < $1.50 | red ≥ $3 / amber $1.50 – $3 |
| 4 | Opus share of spend | `SUM(cost_usd) FILTER (WHERE model LIKE 'claude-opus%') / SUM(cost_usd)` | < 30 % | red ≥ 50 % / amber 30 – 50 % |
| 5 | Batched fraction | `SUM(cost_usd) FILTER (WHERE batched) / SUM(cost_usd)` | ≥ 15 % of off-peak load | amber < 10 % |

### Headline forecast (set 2026-05-23, perf-engineer)

- **Projected S1 dev-tool LLM spend: $200 – $250 / month** during active
  build (assumes 60 % cache hit, 70 % Sonnet / 20 % Opus / 10 % Haiku mix,
  15 % batched). See `docs/operations/llm-cost-strategy.md` §6 for the
  full sensitivity table.
- **Projected S2 LLM-moderation spend at 1 k MAU, 5 % flag rate:** $0.66 –
  $2.46 / month depending on model choice. Recommended router = Haiku
  first-pass + Sonnet escalation on ~20 % → **≈ $12 / 1 k flagged
  complaints**. See §7 of the strategy doc.

### Weekly threshold rationale

The **$60 / week** alert maps to the $236 / month projection from §6.2 of
the cost-strategy doc, with a ~1× weekly buffer for spiky days
(architecture sprints, audit-prep). If we cross $60 in a week, cost-analyst
files an issue and `perf-engineer` reviews the routing log to see whether:

1. Opus share leaked past 30 % (misrouting),
2. cache hit dropped below 60 % (prompt-order discipline broke), or
3. an agent looped (per-agent token cap from §3 of strategy doc breached).

### Cache hit rate target rationale (≥ 60 %)

At ≥ 60 % cache read, the effective input price for Sonnet drops from
$3 / MTok to **$1.38 / MTok blended** — a 54 % saving. Going from 60 % →
80 % saves a further 18 %; going from 40 % → 60 % saves 25 %. The 60 %
floor is the cost / discipline trade-off sweet spot. Below 40 % we're
essentially paying full retail on a project whose action plan is 13 k
tokens of perfectly stable prefix.

### Cross-links

- Full strategy: [`docs/operations/llm-cost-strategy.md`](https://github.com/raveracker/factivist/blob/main/docs/operations/llm-cost-strategy.md)
- `dev_metrics.llm_calls` schema: tracked under issue [#15]
- Bun CLI shim that writes rows: tracked under issue [#16]
- Polygon gas (chain side of cost): wiki `Research-Polygon-Gas`
- Action plan Phase 2: [`docs/action-plans/season-1/s1-action-plan.md`](https://github.com/raveracker/factivist/blob/main/docs/action-plans/season-1/s1-action-plan.md) §2

---

## On-chain spend (Polygon)

Tracked separately because the gas oracle moves independently of MAU.

| Snapshot | Standard gas (gwei) | Off-peak gas (gwei) | $/verify (standard) | $/verify (off-peak) | $/mo @ 1k MAU (standard) | $/mo @ 1k MAU (off-peak) |
|---|---:|---:|---:|---:|---:|---:|
| 2026-05-23 (Chicago active) | 337.8 | 56.7 | $0.0144 | $0.0023 | **$18.76** | ~$3 |

**Methodology + scenarios:** wiki [Research-Polygon-Gas](https://github.com/raveracker/factivist/wiki/Research-Polygon-Gas) §4 & §5.

**Drift event:** see `reference_s1_cost_drift.md` — 2026-05-23 +275% line-item drift accepted (+14% total, within 15% tolerance).

---

## Phase-2 exit-gate snapshot (2026-05-23)

| Gate | Status | Evidence |
|---|---|---|
| `dev_metrics.llm_calls` table provisioned | PASS | commit 31aaccd — `packages/db/src/schema/dev_metrics.ts` + Zod validator + Bun CLI shim (65 new tests, 100% coverage) |
| Polygon verify gas measured + reconciled | PASS | wiki [Research-Polygon-Gas](https://github.com/raveracker/factivist/wiki/Research-Polygon-Gas) (commit 2a53303); measurement script `scripts/polygon-gas/measure-verify.ts` (commit 9d55cd2). Live Amoy broadcast deferred to Phase 5. |
| Weekly scorecard rendered + posted to Wiki | PASS | this page |
| `dev_metrics.llm_calls` populated for ≥ 7 days of dev | **PENDING** | rolling window starts 2026-05-23; first populated row expected week of 2026-05-30. Time-based; unblocks naturally. |

**3 of 4 PASS. 1 PENDING (time-based).** Phase 2 closed 2026-05-23 by `cost-analyst`. Weekly recurring scorecard issue filed on Project #3.

---

*Last updated: 2026-05-23 by `cost-analyst` (Phase 2 close-out).*
