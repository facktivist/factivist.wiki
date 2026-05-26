# Factivist — Wiki

Verifiable, citizen-anonymous civic-complaint platform for India. ZKP
identity (anon-aadhaar), Postgres-anchored S1 / Polygon-anchored S2,
manual moderation, IT Rules 2021 + DPDP Act 2023 compliant.

- **Repo:** [`facktivist/factivist`](https://github.com/facktivist/factivist)
- **Project board:** [Project #4](https://github.com/users/facktivist/projects/4)
  — mirrors every issue in the repo (116 as of 2026-05-26: 9 open
  Phase-9-tagged + 107 closed). Re-populate from a fresh clone via
  `scripts/project/bootstrap.sh` then `scripts/project/sync-status.sh`.
- **Action plan:** [`docs/action-plans/season-1/s1-action-plan.md`](https://github.com/facktivist/factivist/blob/main/docs/action-plans/season-1/s1-action-plan.md)
- **Sister doc:** [`docs/action-plans/season-2/s2-action-plan.md`](https://github.com/facktivist/factivist/blob/main/docs/action-plans/season-2/s2-action-plan.md)

---

## S1 status (last refreshed 2026-05-26)

| Phase | Status | Memory note |
|---|---|---|
| 1 — Research | ✅ closed | `pattern_s1_phase_1_done` |
| 2 — Cost analysis | ✅ closed | `pattern_s1_phase_2_done` |
| 3 — Design (9 surfaces) | ✅ closed | `pattern_s1_phase_3_done` |
| 4 — Architecture (21 ADRs) | ✅ closed | `pattern_s1_phase_4_done` |
| 5 — Development | ✅ closed | `pattern_s1_phase_5_done` |
| 6 — Testing (TDD) | ✅ closed | `pattern_s1_phase_6_done` |
| 7 — CI/CD | ✅ closed | `pattern_s1_phase_7_done` |
| 8 — Infra + deploy artefacts | ✅ closed | `pattern_s1_phase_8_done` |
| Design wave (Claude Design handoff) | ✅ closed | `pattern_s1_design_wave_done` |
| 9 — User testing + production validation | ⏳ open | [`phase-9-checklist.md`](https://github.com/facktivist/factivist/blob/main/docs/action-plans/season-1/phase-9-checklist.md) |

Live ops scorecard: [Ops-S1-Scorecard](./Ops-S1-Scorecard).

---

## Research deliverables (Phase 1)

- [Research-Anoncitizen-ZKP](./Research-Anoncitizen-ZKP) — anon-aadhaar
  v3, Poseidon nullifier formula, mobile prover strategy, 7 OQs
- [Research-Constituency-Dataset](./Research-Constituency-Dataset) —
  4-table reference dataset (ECI Order + DataMeet + India Post),
  15 taxonomy ambiguities flagged
- [Research-IT-Act-Posture](./Research-IT-Act-Posture) — intermediary +
  SMI gates, IT Rules 2021 §3(2) right-of-reply, single Grievance
  Officer + 24h ack / 36h takedown / 24h NCII
- [Research-Polygon-Gas](./Research-Polygon-Gas) — post-Chicago hardfork
  baseline, AnonCitizen verify ≈ 487k gas / $0.0144 standard, S1
  Polygon spend $3–19 / mo
- [S1-PRD](./S1-PRD) — Product Requirements Doc, 8 features × G/W/T
  acceptance criteria, ATID registry

---

## Reference + supporting pages

- [Glossary](./Glossary) — S1 vocabulary (ATIDs, ADRs, compounds, etc.)
- [Ops-S1-Scorecard](./Ops-S1-Scorecard) — weekly recurring scorecard
  (issue [#116](https://github.com/facktivist/factivist/issues/116))

---

## Open work (Phase 9 only)

Eight stories carry into Phase 9; all are user-side ops or
upstream-blocked (no Claude-actionable code path). Tracked under
the `phase-9` label:

- [#81](https://github.com/facktivist/factivist/issues/81) Hardhat
  contract glue (blocked on AnonCitizen upstream)
- [#86](https://github.com/facktivist/factivist/issues/86)
  `contracts.yml` workflow (same upstream blocker)
- [#95](https://github.com/facktivist/factivist/issues/95) Supabase
  custom domain — Phase 9 Group B4
- [#98](https://github.com/facktivist/factivist/issues/98) Cloudflare
  proxy + Under Attack — Phase 9 Group B5
- [#102](https://github.com/facktivist/factivist/issues/102) Polygon
  3/5 Safe — Phase 9 §6 / Group C1
- [#103](https://github.com/facktivist/factivist/issues/103) Sentry
  DSN wiring — Phase 9 Group B7
- [#105](https://github.com/facktivist/factivist/issues/105) DR drill
  execution — Phase 9 Group D1
- [#106](https://github.com/facktivist/factivist/issues/106) Audit
  engagement — Phase 9 §6 / Group C2

Plus recurring ops: [#116](https://github.com/facktivist/factivist/issues/116)
weekly scorecard update.

---

## Conventions

- ADRs live in `docs/adr/`; 21 ratified in Phase 4 (`0001..0021`).
- Memory notes live outside the repo at
  `~/.claude/projects/-Users-allan-Projects-factivist/memory/`; cross-
  referenced as `[[memory-key]]` in commit messages and wiki copy.
- Surfaces (S01..S09) are documented at `docs/design/s1/surfaces/`;
  compound implementations live at `packages/ui/{web,native}/src/<surface>/`.
- Anonymity invariants (ADR-010): no citizen PII anywhere — nullifier
  rendered only as the first 8 characters, no IPs / user-agents /
  Aadhaar numbers stored. CI enforces a grep guard
  (`scripts/anonymity-grep-guard.sh`) on every pre-commit.
