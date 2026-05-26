# Glossary

> Source of truth for project-specific vocabulary. Cross-link liberally
> from PRD + research pages instead of redefining inline.

## Identity + ZKP

**anon-aadhaar.** Zero-knowledge identity protocol that proves a holder
is a unique Indian citizen without revealing the underlying Aadhaar
number, name, photo, address, gender, or date of birth. v3 is the S1
target. Verification key + circuits ship from the upstream
[anon-aadhaar repo](https://github.com/anon-aadhaar). See
[Research-Anoncitizen-ZKP](./Research-Anoncitizen-ZKP).

**Nullifier.** One-way value derived from the Aadhaar holder's
identity, used to prevent the same citizen from registering twice.
Formula per ADR-010 + the AnonCitizen v3 spec:
`Poseidon(seed, Poseidon(photo[0..15]), Poseidon(photo[16..31]))`.
The Aadhaar number itself is **not** an input. Rendered to operators +
in the UI only as the **first 8 characters**.

**Handle.** Random suffix-keyed anonymous identifier issued to a
verified citizen at registration (e.g. `anon_alpha`). Stable across
sessions, scoped to the platform — never linkable back to the
Aadhaar without re-running proof generation locally.

**Session cookie.** Signed `factivist-session` cookie (HMAC-SHA256)
carrying `{nullifier, handle, stateCode, districtCode, sessionNonce,
issuedAt}`. The nullifier in the cookie is opaque to the holder; the
**response body never** carries it (ADR-010).

**ZKP prover routes.** Two paths to compute the proof: client-side on
device (rapidsnark on high-end, snarkjs fallback) or server-side
fallback when device fails. Observability via
`dev_metrics.zkp_route_events`.

## Action / phase tracking

**ATID.** Acceptance-Test Identifier — every shippable feature in the
S1 PRD carries one (e.g. `ATID-COMPL-001`). Registry lives at
`packages/shared/src/data/atid-registry.ts`. Used in commit messages
+ test names so a future reader can trace a deliverable from PRD
through to its proving test.

**ADR.** Architecture Decision Record. 21 ratified in Phase 4
(`docs/adr/0001..0021`); ADRs 0022–0030 planned for S2. Each ADR
carries Status / Context / Decision / Consequences sections per the
Michael Nygard format.

**Phase X done memory.** `~/.claude/projects/-Users-allan-Projects-factivist/memory/pattern_s1_phase_<N>_done.md`
— the canonical exit note for each S1 phase. Referenced from commits
+ this wiki via `[[pattern_s1_phase_<N>_done]]`.

**Phase 9.** S1's user-testing + production-validation phase. Four
groups (A activation, B user-side provisioning, C long-lead audit +
legal, D post-launch ops gates) tracked in
[`phase-9-checklist.md`](https://github.com/facktivist/factivist/blob/main/docs/action-plans/season-1/phase-9-checklist.md).

## Design

**Compound.** Dot-notation React/RN namespace exporting related slots
(e.g. `Complaint.Composer`, `Complaint.PhotoTray`, `Complaint.FlagAction`).
Lives at `packages/ui/{web,native}/src/<surface>/<Surface>.tsx`. The
single source of truth for visual surface — apps consume the compound,
never inline primitives.

**Surface.** A user-facing screen / page (S01..S09 in S1). Each
surface has: a Phase 3 spec at `docs/design/s1/surfaces/0X-name.md`,
a JSX prototype at `docs/design/s1/handoff/.../screens/<name>.jsx`, a
compound implementation, and an app-level consumer route.

**Token.** Semantic design token (e.g. `--color-card`, `--space-4`,
`--radius-md`). Tracked in three locations that must stay byte-
identical: `packages/ui/theme/src/tokens/colors.ts`,
`tooling/tailwind-config/index.css`, and the Claude Design handoff
CSS. Brand 500 pinned at `oklch(0.55 0.20 250)`.

## Compliance

**DPDP Act 2023 §6(4).** Consent withdrawal must work per-purpose.
Implemented via `Legal.ConsentBox` slot with per-row toggles.

**DPDP §8(7).** Erase PII once the purpose is served. Implemented
for grievance contact PII via the daily
`grievance-contacts-sweep.yml` cron (30-day post-resolve window).

**DPDP §8(3).** Retention floor. Audit-log entries retained 365 days
(CERT-In + DPDP joint floor), swept by the daily
`audit-log-sweep.yml` cron.

**DPDP §11(2).** Data portability. S2 ships the export wizard
(F-screen in S2 plan §3.2 L1); S1 has no portability surface.

**IT Rules 2021 §3(2).** Grievance officer SLA — 24h acknowledgement,
36h general takedown, 24h NCII takedown. Officer card mounted at
`/legal/grievance`.

**IT Rules 2021 §3(2) right of reply.** Accused / official portal for
contesting a complaint within a 14-day anchored window. **S2 surface**
(see [`s2-action-plan.md`](https://github.com/facktivist/factivist/blob/main/docs/action-plans/season-2/s2-action-plan.md)
§3.2 L2).

**CERT-In 180-day India log retention.** Hard floor for cyber-
incident reporting logs. Inherits into audit-log retention via the
joint 365-day floor with DPDP §8(3).

**Intermediary safe harbour.** Factivist is the host, not the
publisher, of user-generated content (IT Act 2000 + IT Rules 2021).
Reflected in ToS at `/legal/tos`.

**SMI.** Significant Social Media Intermediary. Threshold 5M users
in India. Factivist is **SMI but not SSMI** at S1 scale. Triggers a
single Grievance Officer requirement (already satisfied).

## Cost

**Cost drift bands.** Green ≤ $105 / Amber $105–$115 / Red > $115 per
month at S1 (1k MAU). Volatility band: $95 off-peak → $113 standard
→ $151 spike. Tracked in `[[reference_s1_cost_drift]]` memory and
the [Ops-S1-Scorecard](./Ops-S1-Scorecard).

**Chicago hardfork (PIP-88).** Polygon PoS upgrade activated
2026-05-21 that re-priced BN254 +1.5–3.6× and cold SLOAD +2.6×.
AnonCitizen verify went from ~265–285k gas pre-Chicago to ~487k post.
Source: [Research-Polygon-Gas](./Research-Polygon-Gas).

## Operational vocabulary

**`bun run check`.** Top-level command that runs lint → coverage →
build across the Turborepo. Gate is 95% lines / 95% functions / 95%
statements / 90% branches enforced per package. Must show **38/38**
green before any commit lands.

**Anonymity grep guard.** Pre-commit + CI script
(`scripts/anonymity-grep-guard.sh`) that fails closed if any non-
comment file under the moderator-visible surfaces contains
`nullifier|aadhaar|ip_address|user_agent`. Closes the wave-1
mod-auditor regression vector.

**Argent.** Mobile-device automation toolkit used by Detox specs.
The `discover()→tapDiscovered()` helper at
`apps/mobile/e2e/support/argent.ts` enforces the argent.md
never-tap-from-screenshot rule at author level.

**SendMessage-first swarm.** Coordination model where named agents
message each other directly instead of polling shared state. The
lead spawns all agents in one message with `run_in_background: true`,
then waits. Detailed in `CLAUDE.md` § "Agent Comms".
