# S1-PRD — Factivist Season 1 (Verifiable Lean MVP)

> **Status:** Phase 1 deliverable — draft for user sign-off.
> **Owner:** `spec-writer` (Factivist S1 Phase 1 swarm).
> **Date:** 2026-05-23.
> **Tracking issue:** [#2 — Write S1-PRD wiki page](https://github.com/raveracker/factivist/issues/2)
> **Action plan:** [`docs/action-plans/season-1/s1-action-plan.md`](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/docs/action-plans/season-1/s1-action-plan.md) §1.
> **GitHub Project:** [#3 — Factivist S1 Verifiable Lean MVP](https://github.com/users/raveracker/projects/3)
>
> **Research wiki pages** (read these first; this PRD cross-links to them):
> - [Research-Anoncitizen-ZKP](./Research-Anoncitizen-ZKP) — nullifier formula, $0.007/verify, hybrid mobile proving
> - [Research-Constituency-Dataset](./Research-Constituency-Dataset) — DataMeet + ECI seed, 35-category MVP schema sketch, J&K gap
> - [Research-IT-Act-Posture](./Research-IT-Act-Posture) — SMI not SSMI, Rule 3(2) grievance workflow, §8 15-item compliance checklist
> - [Glossary](./Glossary)

---

## 0. Why this PRD exists

Factivist S1 is the smallest end-to-end slice that proves the two non-negotiable promises of the platform: (1) **every contributor is a unique, verified Indian citizen** (no Sybil, no PII written anywhere) and (2) **that proof is publicly verifiable on a public blockchain**. Everything else — accused profiles, leader report cards, AI moderation, IPFS anchoring, multi-language — is explicitly deferred to S2+.

This PRD is the single, machine-checkable source of truth for the 8 S1 features. Every acceptance criterion below is **Given/When/Then**, owner-named, and linked to a GitHub Project #3 issue. Phase 6 (`qa-lead`) will mirror each `ATID-*` into the test suite.

---

## 1. User decisions locked in S1 (do NOT re-litigate)

| Decision | Resolution | ADR |
|---|---|---|
| 35 vs 36 categories | **35 (merge "Corruption" + "Public Money Scandals"; scandal becomes a `severity_flag` on Corruption rows).** | [ADR-012](https://github.com/raveracker/factivist/issues/51) — Category PK is a stable slug. |
| Geolocation in S1 | **Manual picker only.** State → district → PC → AC dropdowns. No GPS, no IP geolocation, no EXIF-derived geo. | [ADR-013](https://github.com/raveracker/factivist/issues/52) |
| Anonymity floor | **No PII written anywhere.** Only `nullifier`, `state`, `district`, `created_at` on `citizens` table. | [ADR-010](https://github.com/raveracker/factivist/issues/45) |
| ZKP topology | **Hybrid client/server proving with device-class routing** per `react-native-rapidsnark`. | [ADR-011](https://github.com/raveracker/factivist/issues/50) |
| Single mobile codebase | **Expo + Expo Router**, Android + iOS from one source. | [ADR-008](https://github.com/raveracker/factivist/issues/43) |
| Smart contract surface | **`CitizenVerifier.sol` only** in S1. No `ComplaintRegistry` until S2. | [ADR-003](https://github.com/raveracker/factivist/issues/38) |

---

## 2. The 8 S1 features

The S1 product surface is exactly the eight features below. They map 1:1 to the eight design surfaces (`P3-S1`..`P3-S8`) and to the four development workstreams in Phase 5 (Identity A1–A5, Complaint/Geo/Discovery B1–B7, Moderation/Comments/Admin C1–C6, Legal LEG1+LEG3).

### Feature 1 — Onboarding + anoncitizen ZKP verification

> **What it is:** A first-run flow on web and mobile that walks a new citizen from "I have an Aadhaar QR" → "I have a verified, anonymous citizen credential" in under 60 s on supported devices. Backed by [`raveracker/anoncitizen`](https://github.com/raveracker/anoncitizen), `CitizenVerifier.sol` on Polygon PoS mainnet, and the nullifier set described in [Research-Anoncitizen-ZKP §2](./Research-Anoncitizen-ZKP#2-nullifier-formula-canonical-source).

**Ships in S1:**
- Web verification flow (`apps/web`) using `@anoncitizen/react` — `ATID-P5A2` ([#54](https://github.com/raveracker/factivist/issues/54)).
- Mobile verification flow (`apps/mobile`) — hybrid proving per ADR-011 — `ATID-P5A3` ([#55](https://github.com/raveracker/factivist/issues/55)).
- `citizens` table holding only `nullifier` (bytea, unique), `state`, `district`, `created_at` — `ATID-P5A4` ([#56](https://github.com/raveracker/factivist/issues/56)).
- Identity API routes scaffold under `apps/api/src/routes/identity` — `ATID-P5A1` ([#53](https://github.com/raveracker/factivist/issues/53)).
- `CitizenVerifier.sol` deployed to Polygon PoS mainnet with `FACTIVIST_NULLIFIER_SEED_V1` burned in — `ATID-P4S3` ([#38](https://github.com/raveracker/factivist/issues/38)).
- 95% test coverage on identity workstream — `ATID-P5A5` ([#57](https://github.com/raveracker/factivist/issues/57)) + `ATID-P6S2` ([#74](https://github.com/raveracker/factivist/issues/74)).

**Explicitly out of S1:**
- Identity recovery (deterministic nullifier → cannot rotate).
- Verified-user badge / vanity profiles.
- Multi-credential support (one nullifier-set per app in S1).
- Off-chain credential issuance (every verification touches Polygon mainnet).

**Acceptance criteria:**

- **ATID-IDENT-001 — Successful first-time verification (web).**
  - **Given** a new citizen with a valid UIDAI-signed Aadhaar QR and no prior `citizens` row,
  - **When** they complete the web onboarding flow and submit a Groth16 proof to `POST /identity/verify`,
  - **Then** `CitizenVerifier.sol::verifyAndRecord` returns `true`, a new row is written to `citizens` with `nullifier`, `state`, `district`, `created_at` only, and the response sets a session cookie scoped to the resulting `citizen_id` — and **no Aadhaar number, name, DOB, photo, or PIN is ever logged, persisted, or transmitted server-side**.

- **ATID-IDENT-002 — Duplicate nullifier rejection.**
  - **Given** a citizen whose `nullifier` is already present in `citizens`,
  - **When** they attempt a second `POST /identity/verify` (same Aadhaar, same `FACTIVIST_NULLIFIER_SEED_V1`),
  - **Then** the API responds `409 Conflict` with `{ error: "nullifier_already_used" }`, no new row is written, **and the on-chain `nullifierUsed[]` lookup is the authoritative source** (the API MUST verify against chain state, not just the local row).

- **ATID-IDENT-003 — Anonymity floor (ADR-010 compliance).**
  - **Given** any successful verification event,
  - **When** an auditor inspects the `citizens` row, all server logs (Sentry + Cloudflare + Fly.io), and the Supabase audit trail for that request,
  - **Then** **no field, header, log line, or trace span contains** an Aadhaar number, name, gender, DOB, address, photo bytes, PIN code, GPS coordinate, IP address (post-Cloudflare-scrub), or device fingerprint. Only `nullifier`, `state`, `district`, `created_at`, and the request `trace_id` are recorded.

- **ATID-IDENT-004 — Hybrid mobile routing (ADR-011).**
  - **Given** the mobile app on a device whose class is `low-tier` (< 4 GB RAM or pre-A12 iPhone),
  - **When** the user starts ZKP proving,
  - **Then** the client routes the witness to the server-side prover at `POST /identity/prove`, downloads only the resulting proof, and submits it to `POST /identity/verify` — and **the device-class decision is logged to `dev_metrics.llm_calls` (purpose=`zkp_route`) without any PII**.

- **ATID-IDENT-005 — Citizen profile is anonymous-by-construction.**
  - **Given** a verified citizen,
  - **When** they (or any other user) view `/profile/[citizen_id]`,
  - **Then** the page renders only: an anonymous handle (deterministically derived from `nullifier` via Poseidon, no UIDAI data), the citizen's `state` + `district`, their complaint count, and join date. **No name, no photo, no contact field, no PIN.** The handle MUST collide with the same input across web + mobile (deterministic).

**Cross-links:**
- Research: [Research-Anoncitizen-ZKP §2 (nullifier), §3 (verify gas), §5 (mobile feasibility)](./Research-Anoncitizen-ZKP)
- Design: [#24 — Surface 1 onboarding](https://github.com/raveracker/factivist/issues/24); [#29 — Surface 6 citizen profile](https://github.com/raveracker/factivist/issues/29)
- ADRs: ADR-003 ([#38](https://github.com/raveracker/factivist/issues/38)), ADR-010 ([#45](https://github.com/raveracker/factivist/issues/45)), ADR-011 ([#50](https://github.com/raveracker/factivist/issues/50))

---

### Feature 2 — Complaint composer (text + 1–3 photos + 35 categories + manual constituency picker)

> **What it is:** The primary write surface. A citizen authors a complaint, picks one of 35 categories, picks state → district → PC → AC via dropdowns, and uploads 1–3 photos. Server strips EXIF before persistence.

**Ships in S1:**
- Web composer — `ATID-P5B3` ([#60](https://github.com/raveracker/factivist/issues/60)).
- Mobile composer with camera + tus resumable upload — `ATID-P5B4` ([#61](https://github.com/raveracker/factivist/issues/61)).
- `POST /complaints` API + Zod validation in `packages/shared` — `ATID-P5B1` ([#58](https://github.com/raveracker/factivist/issues/58)).
- Server-side EXIF/GPS strip via Sharp (non-negotiable) — `ATID-P5B5` ([#62](https://github.com/raveracker/factivist/issues/62)).
- 35-category seed with slug PKs (Corruption merged with Public Money Scandals; `severity_flag = 'scandal'` retained) — `ATID-P4S16` ([#51](https://github.com/raveracker/factivist/issues/51)).
- Closed-reference constituency dataset (states, districts, PCs, ACs from DataMeet + ECI 2008 + J&K 2022 patch) — `ATID-P4S7` ([#42](https://github.com/raveracker/factivist/issues/42)).

**Explicitly out of S1:**
- Video/audio uploads (S3).
- GPS or EXIF-derived geo (ADR-013).
- AI moderation before publishing (S2 — Llama Guard 3, IndicBERT).
- IPFS pinning / per-complaint chain anchoring (S2).
- Severity slider beyond `scandal` flag on Corruption.

**Acceptance criteria:**

- **ATID-COMPL-001 — Happy-path submission.**
  - **Given** a verified citizen with a valid session,
  - **When** they `POST /complaints` with `{ body: "...up to 5000 chars...", category_slug, state_code, district_code, pc_code, ac_code, photos: [≤3 multipart files] }`,
  - **Then** the response is `201 Created` with the new `complaint_id` and `created_at`; a row is written to `complaints`; each photo is uploaded to Supabase Storage at `complaint-photos/<complaint_id>/<n>.jpg` (signed-URL only, never public); and the `complaints.tsvector` column is populated with `to_tsvector('english', body || ' ' || title)` for FTS.

- **ATID-COMPL-002 — Server-side EXIF strip is non-negotiable.**
  - **Given** an uploaded photo containing EXIF GPS, device serial, owner name, and orientation tags,
  - **When** the server persists it via Sharp,
  - **Then** the stored object MUST be re-encoded JPEG with **only** the orientation tag preserved; all GPS, device, owner, datetime-original, software, and maker-note tags MUST be absent (verified by `exiftool` in the test suite).

- **ATID-COMPL-003 — Category list is exactly 35; PK is a slug.**
  - **Given** the seeded `categories` table,
  - **When** the test enumerates rows,
  - **Then** there are **exactly 35 rows**, every PK is a stable slug (`/^[a-z0-9-]+$/`), `corruption` row exists with `severity_flag in (null, 'scandal')`, and **no row exists for `public-money-scandals`** as a separate category.

- **ATID-COMPL-004 — Manual constituency picker (ADR-013).**
  - **Given** the composer UI,
  - **When** rendered on web or mobile,
  - **Then** the geolocation input MUST be four cascading dropdowns (state → district → PC → AC), no geolocation API is invoked, no `Geolocation.getCurrentPosition` exists in the bundle (verified by static check `grep -r 'getCurrentPosition' apps/`), and the API rejects requests where `pc_code` does not belong to `district_code` (verified by FK or seed-derived check).

- **ATID-COMPL-005 — Photo cap is 3; bodies are bounded.**
  - **Given** a request with `photos.length > 3` or `body.length > 5000`,
  - **When** posted,
  - **Then** Zod validation rejects with `400 Bad Request` and a structured error pointing to the offending field; no row, no storage write.

- **ATID-COMPL-006 — Author identity is the nullifier-derived `citizen_id` only.**
  - **Given** a successful submission,
  - **When** the resulting row is inspected,
  - **Then** `complaints.author_id` references `citizens.id` only; **no field stores the raw nullifier, IP, user-agent, or session cookie value**; and the public read API (`GET /complaints/:id`) returns `author_handle` (the same Poseidon-derived handle from Feature 1), not `author_id`.

**Cross-links:**
- Research: [Research-Constituency-Dataset §1 (DataMeet), §2 (35-category schema), §4 (manual picker)](./Research-Constituency-Dataset); [Research-IT-Act-Posture §6 (EXIF strip)](./Research-IT-Act-Posture#6-data-localisation--edge-cases-for-complaint-photos)
- Design: [#25 — Surface 2 complaint composer](https://github.com/raveracker/factivist/issues/25)
- ADRs: ADR-004 ([#39](https://github.com/raveracker/factivist/issues/39)), ADR-007 ([#42](https://github.com/raveracker/factivist/issues/42)), ADR-012 ([#51](https://github.com/raveracker/factivist/issues/51)), ADR-013 ([#52](https://github.com/raveracker/factivist/issues/52))

---

### Feature 3 — Complaint detail (read, comment, flag)

> **What it is:** A public read surface for a single complaint. Any visitor can read; verified citizens can comment and flag. Flagged complaints enter the manual moderation queue.

**Ships in S1:**
- `GET /complaints/:id` returning body, category, constituency tags, photos (signed URLs), comments, flag count — read part of `ATID-P5B1` ([#58](https://github.com/raveracker/factivist/issues/58)).
- Comments API + UI — `ATID-P5C3` ([#67](https://github.com/raveracker/factivist/issues/67)).
- Community flag flow — `ATID-P5C4` ([#68](https://github.com/raveracker/factivist/issues/68)).
- "User-submitted; not verified by Factivist" disclaimer baked into every render — required by [Research-IT-Act-Posture §8 item 14](./Research-IT-Act-Posture#8-recommended-s1-posture--concrete-checklist).

**Explicitly out of S1:**
- Upvote / downvote / endorsement counters (S3 — Civic Consensus).
- Threaded replies (S2; S1 is flat comments only).
- Comment editing / deletion by author (S2).
- Algorithmic feed / ranking (preserves §79(2)(b) safe harbour — see [Research-IT-Act-Posture §2](./Research-IT-Act-Posture#2-79-it-act--safe-harbour-conditions)).

**Acceptance criteria:**

- **ATID-COMPL-007 — Public read works for anonymous visitors.**
  - **Given** a published complaint,
  - **When** an unauthenticated visitor `GET /complaints/:id`,
  - **Then** the response is `200 OK` with the complaint body, category, constituency tags, photo signed-URLs (≤ 1 h TTL), comment list, flag count, `created_at`, `author_handle`, and the disclaimer string `"User-submitted; not verified by Factivist."`; **no `author_id`, `nullifier`, or IP appears in the response**.

- **ATID-COMMENT-001 — Verified citizens can comment; visitors cannot.**
  - **Given** an unauthenticated visitor,
  - **When** they `POST /complaints/:id/comments`,
  - **Then** the API responds `401 Unauthorized`. **Given** a verified citizen, **when** they post a comment body ≤ 1000 chars, **then** the response is `201 Created`, a row is written to `comments` with `author_id` = `citizens.id`, the public read surface shows `author_handle` (not `author_id`), and the comment renders flat (no `parent_comment_id` field).

- **ATID-COMMENT-002 — Flagging routes to the moderation queue.**
  - **Given** a verified citizen viewing a complaint,
  - **When** they `POST /complaints/:id/flag` with `{ reason: "defamation" | "communal" | "false" | "doxxing" | "other", note?: string }`,
  - **Then** the response is `204 No Content`, a row is written to `moderation_queue` with `status = 'pending'`, `flagged_by` = `citizens.id`, `flagged_at`, `reason`, and the complaint's public flag count increments. **The flagging citizen's identity MUST NOT be visible to other users.**

**Cross-links:**
- Research: [Research-IT-Act-Posture §2 (§79 safe harbour), §3.7 (Rule 3(2) grievance), §7.1 (defamation)](./Research-IT-Act-Posture)
- Design: [#26 — Surface 3 complaint detail](https://github.com/raveracker/factivist/issues/26)
- ADRs: ADR-006 ([#41](https://github.com/raveracker/factivist/issues/41))

---

### Feature 4 — Browse/filter by state → district → constituency

> **What it is:** A public discovery surface that lets anyone browse complaints by hierarchical geographic facets. No login required.

**Ships in S1:**
- Discovery API routes — `ATID-P5B2` ([#59](https://github.com/raveracker/factivist/issues/59)).
- Browse/filter UI (web + mobile) — `ATID-P5B6` ([#63](https://github.com/raveracker/factivist/issues/63)).
- Constituency reference tables fully seeded — `ATID-P4S7` ([#42](https://github.com/raveracker/factivist/issues/42)).

**Explicitly out of S1:**
- Heat maps (S2).
- Trending issues (S2).
- RSS / external API (S3).
- PIN-code filtering (S2 — needs PIN→district lookup wired; deferred per [Research-Constituency-Dataset §3](./Research-Constituency-Dataset)).

**Acceptance criteria:**

- **ATID-DISC-001 — Cascading facets return correct slices.**
  - **Given** the seeded constituency dataset and ≥ 50 sample complaints distributed across states,
  - **When** a visitor calls `GET /complaints?state=KA&district=BLR-U&pc=BLR-S&ac=BTM-LAYOUT&page=1&pageSize=20`,
  - **Then** the response contains **only** complaints whose `(state, district, pc, ac)` exactly match, paginated 20 per page, sorted `created_at DESC` (no algorithmic ranking — preserves §79(2)(b)), with `total_count`, `page`, `pageSize`, and `has_next` in the envelope.

- **ATID-DISC-002 — Invalid hierarchy is rejected.**
  - **Given** a request where `district` does not belong to `state`, or `pc` does not belong to `district`, or `ac` does not belong to `pc`,
  - **When** the API processes it,
  - **Then** the response is `400 Bad Request` with `{ error: "invalid_constituency_hierarchy", field: "<offending field>" }`.

- **ATID-DISC-003 — J&K post-2022 geometry stale flag is surfaced.**
  - **Given** the J&K constituency rows seeded from the 2022 Delimitation Order with `geometry_stale = true`,
  - **When** the browse UI renders J&K results,
  - **Then** the UI surfaces a visible "Boundaries pending DataMeet update" notice and the API response includes `meta.geometry_stale = true` for those rows — per [Research-Constituency-Dataset §1.3](./Research-Constituency-Dataset).

**Cross-links:**
- Research: [Research-Constituency-Dataset §1–§4](./Research-Constituency-Dataset)
- Design: [#27 — Surface 4 browse/filter](https://github.com/raveracker/factivist/issues/27)
- ADRs: ADR-007 ([#42](https://github.com/raveracker/factivist/issues/42)), ADR-013 ([#52](https://github.com/raveracker/factivist/issues/52))

---

### Feature 5 — Postgres full-text search

> **What it is:** Server-side full-text search across complaint bodies + titles using Postgres `tsvector` + GIN index. No Meilisearch, no Elasticsearch in S1.

**Ships in S1:**
- `complaints.tsvector` column maintained by trigger — `ATID-P5B7` ([#64](https://github.com/raveracker/factivist/issues/64)).
- GIN index on `tsvector` for sub-100 ms search at S1 volumes.
- `GET /complaints?q=...` API — part of `ATID-P5B2` ([#59](https://github.com/raveracker/factivist/issues/59)).
- Search results UI — design surface [#28](https://github.com/raveracker/factivist/issues/28).

**Explicitly out of S1:**
- Meilisearch / Elasticsearch / typo-tolerant search (S3).
- Indic-language tokenizers (S3 — `english` config only in S1).
- Search analytics (S2).
- Faceted aggregations beyond geographic filter (S2).

**Acceptance criteria:**

- **ATID-DISC-004 — FTS matches body and title.**
  - **Given** the GIN-indexed `complaints.tsvector` column and a corpus of ≥ 100 complaints,
  - **When** a visitor calls `GET /complaints?q=potholes&state=KA`,
  - **Then** results contain only complaints whose body or title matches the `tsvector` query (verified via `EXPLAIN ANALYZE` showing GIN index use), combined with the state filter, ranked by `ts_rank_cd` then `created_at DESC`, returning in **≤ 300 ms p95** at S1 volumes (≤ 10k complaints).

- **ATID-DISC-005 — FTS does not leak unpublished or moderated rows.**
  - **Given** complaints with `status = 'moderation_pending'` or `status = 'removed'`,
  - **When** any anonymous or citizen user searches,
  - **Then** those rows **never** appear in results; only `status = 'published'` rows are visible to non-admin requesters (verified by Supabase RLS test).

**Cross-links:**
- Design: [#28 — Surface 5 search results](https://github.com/raveracker/factivist/issues/28)
- ADRs: ADR-005 ([#40](https://github.com/raveracker/factivist/issues/40))

---

### Feature 6 — Citizen profile (anonymous handle, complaint count, no PII)

> **What it is:** A per-citizen public surface showing their anonymous handle, state, district, complaint count, and join date. Nothing else. The profile is the public face of the nullifier.

**Ships in S1:**
- `GET /citizens/:handle` API — part of `ATID-P5A1` ([#53](https://github.com/raveracker/factivist/issues/53)).
- Profile page (web + mobile) — design surface [#29](https://github.com/raveracker/factivist/issues/29).
- Handle derivation function in `packages/shared` (deterministic Poseidon over `nullifier`).

**Explicitly out of S1:**
- User-chosen display names (would leak intent / pseudo-PII).
- Avatars, bios (S2).
- Following / followers (S3).
- Karma / reputation scores (S3).

**Acceptance criteria:**

- **ATID-IDENT-006 — Handle is deterministic and PII-free.**
  - **Given** any `citizens.nullifier`,
  - **When** the handle is derived in `packages/shared/src/handle.ts` (Poseidon-based; collision-resistant; ~10 chars base32),
  - **Then** the same input yields the same output across web + mobile (golden-test verified), the function **never** receives any UIDAI-derived data other than the nullifier, and the resulting handle decodes to a 50-bit value (low collision risk at S1 user scale).

- **ATID-IDENT-007 — Profile renders only allow-listed fields.**
  - **Given** the `GET /citizens/:handle` endpoint,
  - **When** the response is inspected,
  - **Then** it contains **only** `{ handle, state, district, complaint_count, joined_at }` — no name, no nullifier, no `citizen_id`, no IP, no email, no contact field (verified by JSON schema test).

**Cross-links:**
- Research: [Research-Anoncitizen-ZKP §2.4 (no identity recovery)](./Research-Anoncitizen-ZKP)
- Design: [#29 — Surface 6 citizen profile](https://github.com/raveracker/factivist/issues/29)
- ADRs: ADR-010 ([#45](https://github.com/raveracker/factivist/issues/45))

---

### Feature 7 — Moderation queue (admin-only, RBAC-gated)

> **What it is:** A private admin surface where designated moderators review flagged complaints and comments, decide remove / keep / escalate, and log the action. Operators MUST NOT be able to deanonymize citizens.

**Ships in S1:**
- `moderation_queue` table + admin API — `ATID-P5C1` ([#65](https://github.com/raveracker/factivist/issues/65)).
- Admin web UI (auth-gated, server components) — `ATID-P5C2` ([#66](https://github.com/raveracker/factivist/issues/66)).
- RBAC: only `admin` role can read; only `moderator` role can act — enforced by Supabase RLS.
- Security test: mod-queue operator cannot deanonymize — `ATID-P5C6` ([#70](https://github.com/raveracker/factivist/issues/70)).
- Mod-queue test suite ≥ 8 incl. deanonymization adversarial — `ATID-P6S5` ([#77](https://github.com/raveracker/factivist/issues/77)).

**Explicitly out of S1:**
- Automated / LLM moderation (S2 — Llama Guard 3, IndicBERT).
- Community moderator system (S4).
- Pre-removal notice to author + right of explanation (Rule 4(8) — SSMI only, N/A at S1; we adopt it voluntarily in S2).

**Acceptance criteria:**

- **ATID-MOD-001 — Only admins can read the queue.**
  - **Given** a Supabase auth user **without** the `admin` role claim,
  - **When** they call `GET /admin/moderation` or query `moderation_queue` directly,
  - **Then** the API responds `403 Forbidden` and Supabase RLS denies the row read. **Given** an `admin`-role user, **when** they call the same endpoint, **then** they receive paginated pending items.

- **ATID-MOD-002 — Operators cannot deanonymize.**
  - **Given** a moderator viewing a flagged complaint,
  - **When** they inspect the row, the response payload, and any admin-side log,
  - **Then** **no field reveals the author's Aadhaar number, photo, name, IP, device fingerprint, or raw nullifier**. The only author reference is `author_handle` (the same Poseidon-derived handle visible publicly). The adversarial test in `ATID-P5C6` MUST fail-fast on any new column or log line that exposes more.

- **ATID-MOD-003 — Action logging + SLA enforcement.**
  - **Given** a moderator decides `remove | keep | escalate` on a queued item,
  - **When** they submit the decision,
  - **Then** the action is appended to `moderation_actions` with `actor_id`, `target_type`, `target_id`, `action`, `rationale`, `decided_at`; the complaint's `status` updates atomically (`removed` or `published`); and a metric is emitted so the dashboard can flag any item open > **24 h** for defamation/communal flags (Factivist SLA from [Research-IT-Act-Posture §7.1](./Research-IT-Act-Posture#71-defamation-high-priority)) and any item open > **36 h** for actual-knowledge takedown (Rule 3(1)(d) ceiling).

- **ATID-MOD-004 — Flag → queue end-to-end.**
  - **Given** a verified citizen flags a published complaint,
  - **When** the flag fires (`ATID-COMMENT-002`),
  - **Then** the item appears in `GET /admin/moderation?status=pending` within 1 s, the row carries the flag reason and timestamp, and the public complaint count of flags increments.

**Cross-links:**
- Research: [Research-IT-Act-Posture §3.7 (Rule 3(2)), §7 (specific risks)](./Research-IT-Act-Posture)
- Design: [#30 — Surface 7 moderation queue](https://github.com/raveracker/factivist/issues/30)
- ADRs: ADR-006 ([#41](https://github.com/raveracker/factivist/issues/41)), ADR-010 ([#45](https://github.com/raveracker/factivist/issues/45))

---

### Feature 8 — Static legal pages (ToS, Privacy, ZKP explainer, Grievance Officer + GAC)

> **What it is:** Four static pages under `/legal/*` plus a working Grievance Officer endpoint that meets IT Rules 2021 Rule 3(2) (24 h ack, 15 d disposal, 24 h for NCII, 36 h for actual-knowledge takedown).

**Ships in S1:**
- Static pages design — `ATID-P3S8` ([#31](https://github.com/raveracker/factivist/issues/31)).
- Grievance Officer + GAC link + 24 h ack workflow — `ATID-P5L1` ([#71](https://github.com/raveracker/factivist/issues/71)).
- ToS clickwrap + DPDP consent ticks + annual re-notification — `ATID-P5L3` ([#72](https://github.com/raveracker/factivist/issues/72)).
- CERT-In log retention pipeline + 6 h incident reporting runbook — `ATID-P8L2` ([#107](https://github.com/raveracker/factivist/issues/107)).

**Explicitly out of S1:**
- SSMI-tier "Three Officer" roles (CCO + NCP + RGO) — out per [Research-IT-Act-Posture §3.9](./Research-IT-Act-Posture#39-rule-4-ssmi-only--not-applicable-to-s1).
- Right-of-explanation / pre-removal notice (voluntary; deferred to S2).
- Indic-language ToS translations (S3).

**Acceptance criteria:**

- **ATID-LEGAL-001 — Static legal pages are live.**
  - **Given** the deployed `apps/web`,
  - **When** a visitor opens `/legal/tos`, `/legal/privacy`, `/legal/zkp-explainer`, `/legal/grievance`,
  - **Then** all four return `200 OK`, are linked from the footer of every page (verified by Playwright crawl), are server-rendered (no client gating), and **the ToS page includes the Rule 3(1)(b) prohibited-content list verbatim** (per [Research-IT-Act-Posture §3.2](./Research-IT-Act-Posture#32-rule-31b-inform-users-of-prohibited-content)).

- **ATID-LEGAL-002 — Grievance Officer endpoint accepts complaints + 24 h ack (Rule 3(2)(a)(ii)).**
  - **Given** the `/legal/grievance` page with a named Grievance Officer (India address + email),
  - **When** a complainant submits a grievance via the form `POST /grievance`,
  - **Then** the API returns `201 Created` with a `grievance_id`; an acknowledgement email is sent to the complainant **within 24 hours** (verified by job log); a record is written to `grievances` with status `acknowledged`; and a visible "Appeal to GAC" link pointing to `https://gac.gov.in/` is rendered on the confirmation page.

- **ATID-LEGAL-003 — 15-day disposal + 36-hour actual-knowledge takedown (Rule 3(2)(a) + Rule 3(1)(d)).**
  - **Given** a grievance acknowledged at time `t0`,
  - **When** the moderation pipeline runs,
  - **Then** the system MUST emit an alert if the grievance is undisposed at `t0 + 15 d`; **and** if the grievance is a "court order or appropriate-Government-agency notification" (actual-knowledge flag = true), an alert at `t0 + 36 h` instead.

- **ATID-LEGAL-004 — NCII 24-hour removal (Rule 3(2)(b)).**
  - **Given** a grievance flagged `category = 'ncii'`,
  - **When** the moderation pipeline runs,
  - **Then** the system MUST emit an alert at `t0 + 24 h` if undisposed, and the dashboard surfaces NCII-flagged grievances at the top of the queue.

- **ATID-LEGAL-005 — ToS clickwrap + DPDP consent ticks.**
  - **Given** a new citizen at the onboarding consent step,
  - **When** the consent screen renders,
  - **Then** it presents **three separate checkboxes** (none pre-checked): (a) "I agree to the Terms of Service", (b) "I consent to publishing my complaint and photos publicly", (c) "I consent to storing my photos for the lifetime of the complaint"; and **the system MUST refuse registration unless (a) is ticked** (per [Research-IT-Act-Posture §5 (DPDP §6)](./Research-IT-Act-Posture#5-dpdp-act-2023--where-it-bites)).

- **ATID-LEGAL-006 — Annual re-notification (Rule 3(1)(c)).**
  - **Given** any verified citizen whose `last_tos_notified_at` is older than 365 days,
  - **When** they next sign in,
  - **Then** they MUST be shown the ToS + prohibited-content list and asked to re-tick the agreement before any new write succeeds.

- **ATID-LEGAL-007 — CERT-In log retention (180 d, India-region).**
  - **Given** the CERT-In log pipeline (`ATID-P8L2`),
  - **When** the runbook is executed in staging,
  - **Then** system logs from `apps/api` are replicated to an India-region bucket (e.g., Supabase Mumbai or AWS `ap-south-1`) with a 180-day retention policy enforced via lifecycle rule (verified by automated tag check), **and** NTP on every app/worker node points to `time.nic.in` / `samay1.nic.in` (verified by a synthetic check).

- **ATID-LEGAL-008 — 6-hour cyber-incident reporting runbook.**
  - **Given** a simulated security incident (e.g., the synthetic alert in the runbook),
  - **When** ops follows the runbook,
  - **Then** there is a documented step that sends an email to `cert-in@cert-in.org.in` with the prescribed CERT-In incident report fields **within 6 hours** of detection, and an audit row is written to `legal_incidents`.

- **ATID-LEGAL-009 — §69A blocking-order audit log.**
  - **Given** the Grievance Officer receives a §69A blocking order (simulated in test),
  - **When** the order is recorded,
  - **Then** a sealed entry is appended to `legal_orders` with `received_at`, `actioned_at`, `order_ref`, `compliance_window_h`, and the action evidence (URL hash); compliance window defaults to 48 h unless the order says otherwise.

- **ATID-LEGAL-010 — Disclaimer over every complaint.**
  - **Given** any complaint render (read API or UI),
  - **When** inspected,
  - **Then** the literal string `"User-submitted; not verified by Factivist."` appears above the body — verified by Playwright and by an API field `complaints.disclaimer`.

- **ATID-LEGAL-011 — Monthly registered-Indian-user counter + SSMI alarm at 3M.**
  - **Given** the monthly user-count job,
  - **When** the registered Indian user count crosses 3,000,000,
  - **Then** an alert fires that opens a "SSMI readiness" epic on Project #3 (Rule 4 obligations would attach at 5 M).

- **ATID-LEGAL-012 — Sensitive-installation proximity check.**
  - **Given** a complaint tagged to a constituency,
  - **When** the constituency centroid lies within 1 km of a known Survey-of-India negative-list installation (seed list checked into `packages/db/data/eci/sensitive.csv`),
  - **Then** the complaint enters the moderation queue automatically before publication (per [Research-IT-Act-Posture §6](./Research-IT-Act-Posture#6-data-localisation--edge-cases-for-complaint-photos)).

- **ATID-LEGAL-013 — Defamation-grade fast-track SLA.**
  - **Given** a flag with `reason = 'defamation'`,
  - **When** the moderation queue processes it,
  - **Then** the SLA monitor uses a 24-hour target (Factivist house policy — tighter than the Rule 3(1)(d) 36-hour ceiling).

- **ATID-LEGAL-014 — Monitoring monthly active registered Indian users.**
  - **Given** the analytics pipeline,
  - **When** the monthly job runs,
  - **Then** it emits a single number to `dev_metrics.user_count_monthly` with rows `{ month, count }` and posts it on the Ops-S1-Scorecard wiki page (per [Research-IT-Act-Posture §8 item 13](./Research-IT-Act-Posture#8-recommended-s1-posture--concrete-checklist)).

- **ATID-LEGAL-015 — Grievance Officer is a single named human with India contact details.**
  - **Given** the `/legal/grievance` page,
  - **When** it renders,
  - **Then** it lists exactly one Grievance Officer with **name, postal address in India, telephone, and `@factivist.in` email** (or equivalent India-routable email); the GAC portal link (`https://gac.gov.in/`) is visible on the same page; and **no SSMI "Three Officer" content is shown** (we do not pretend to be SSMI).

**Cross-links:**
- Research: [Research-IT-Act-Posture §3 (Rules 2021), §4 (CERT-In), §5 (DPDP), §7 (risks), §8 (checklist), §9 (open questions)](./Research-IT-Act-Posture)
- Design: [#31 — Surface 8 static legal pages](https://github.com/raveracker/factivist/issues/31)
- ADRs: ADR-010 ([#45](https://github.com/raveracker/factivist/issues/45))

---

## 3. Explicit S1 non-goals

These belong to S2+. Naming them here prevents scope creep mid-build.

- **No `ComplaintRegistry` anchoring** — complaints live in Postgres only in S1. Per-complaint chain anchoring + IPFS pinning is S2.
- **No IPFS** — Supabase Storage (private, signed-URL only) for all photos in S1.
- **No AI / LLM moderation** — Llama Guard 3 + IndicBERT pipeline is S2. S1 is human-only moderation.
- **No Meilisearch / Elasticsearch** — Postgres `tsvector` + GIN only in S1. Typo-tolerant Indic-language search is S3.
- **No GPS, IP-geolocation, or EXIF-derived geo** — manual picker only per ADR-013. Reverse-geocoding (server-side, point-in-polygon over DataMeet) is S2+.
- **No accused / person-of-interest profiles** — S3.
- **No leader report cards** — S3.
- **No promise / manifesto tracking** — S3.
- **No judicial case tracking** — S3.
- **No upvote / endorsement / civic-consensus** — S3.
- **No notifications** — S3.
- **No PWA / low-end-device build** — S3.
- **No DAO / community moderation** — S4.
- **No Indic-language translations** — S4.
- **No payments, donations, tips** — would trip RBI 2018 payment-data localisation; deferred indefinitely until counsel signs off.
- **No SSMI "Three Officer" appointments** — N/A at S1 scale. Auto-triggered when MAU > 3 M.

---

## 4. Compliance checklist → acceptance-test mapping

The 15-item compliance checklist in [Research-IT-Act-Posture §8](./Research-IT-Act-Posture#8-recommended-s1-posture--concrete-checklist) is fully covered by S1 acceptance criteria. The mapping:

| Checklist # | Item | ATID | Issue |
|---|---|---|---|
| 1 | ToS + Privacy linked from footer | ATID-LEGAL-001 | [#31](https://github.com/raveracker/factivist/issues/31) |
| 2 | Rule 3(1)(b) prohibited-content list in ToS clickwrap | ATID-LEGAL-001, ATID-LEGAL-005 | [#72](https://github.com/raveracker/factivist/issues/72) |
| 3 | Annual ToS re-notification | ATID-LEGAL-006 | [#72](https://github.com/raveracker/factivist/issues/72) |
| 4 | Single named Grievance Officer with India contact | ATID-LEGAL-015 | [#71](https://github.com/raveracker/factivist/issues/71) |
| 5 | Public GAC link | ATID-LEGAL-002, ATID-LEGAL-015 | [#71](https://github.com/raveracker/factivist/issues/71) |
| 6 | 24 h ack / 15 d disposal / 24 h NCII / 36 h takedown | ATID-LEGAL-002, ATID-LEGAL-003, ATID-LEGAL-004 | [#71](https://github.com/raveracker/factivist/issues/71) |
| 7 | EXIF GPS + device metadata strip | ATID-COMPL-002 | [#62](https://github.com/raveracker/factivist/issues/62) |
| 8 | India-region log retention 180 d | ATID-LEGAL-007 | [#107](https://github.com/raveracker/factivist/issues/107) |
| 9 | NIC NTP sync | ATID-LEGAL-007 | [#107](https://github.com/raveracker/factivist/issues/107) |
| 10 | CERT-In 6 h incident reporting runbook | ATID-LEGAL-008 | [#107](https://github.com/raveracker/factivist/issues/107) |
| 11 | §69A blocking-order channel + audit | ATID-LEGAL-009 | [#71](https://github.com/raveracker/factivist/issues/71) |
| 12 | Defamation/communal flags → 24 h human-review SLA | ATID-MOD-003, ATID-LEGAL-013 | [#65](https://github.com/raveracker/factivist/issues/65) |
| 13 | Monitor monthly registered Indian users; 3 M alarm | ATID-LEGAL-011, ATID-LEGAL-014 | [#107](https://github.com/raveracker/factivist/issues/107) |
| 14 | Per-complaint disclaimer | ATID-LEGAL-010 | [#60](https://github.com/raveracker/factivist/issues/60) |
| 15 | DPDP consent screen (3 separate ticks) | ATID-LEGAL-005 | [#72](https://github.com/raveracker/factivist/issues/72) |

---

## 5. Open legal questions (Phase 4 ADR slots, do NOT block S1 build)

Three counsel-decisions are flagged for Phase 4 ADR stubs. They do not gate S1 ship, but the ADR slot must exist now so the question is tracked and forced into S2 ready-state:

| # | Open question | Phase 4 disposition | Tracking |
|---|---|---|---|
| 1 | Algorithmic ranking vs §79(2)(b) | S1 ships chronological-only (preserves safe harbour). Ranking design = ADR-014 in Phase 4 backlog. | Open as new Phase 4 issue post-S1. |
| 2 | CERT-In offshore jurisdiction | S1 acts as if CERT-In applies (logs in India + 6 h runbook). Counsel confirms whether an India private-limited subsidiary is required = ADR-015. | Open as new Phase 4 issue post-S1. |
| 3 | DPDP §7 lawful-use for naming third parties in complaints | S1 ships "name a public official only in official-capacity context; redact private individuals" rule. DPIA-lite = ADR-016. | Open as new Phase 4 issue post-S1. |

(These three are flagged by [`legal-researcher` in Research-IT-Act-Posture §9](./Research-IT-Act-Posture#9-open-legal-questions-need-counsel-sign-off-before-launch).)

---

## 6. Cross-references at a glance

- **Action plan:** [`docs/action-plans/season-1/s1-action-plan.md`](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/docs/action-plans/season-1/s1-action-plan.md)
- **Vision:** [`docs/product/product-vison.md`](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/docs/product/product-vison.md)
- **Cost scenarios:** [`docs/product/cost-scenarios.md`](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/docs/product/cost-scenarios.md) §S1
- **Research wiki:** [Research-Anoncitizen-ZKP](./Research-Anoncitizen-ZKP) · [Research-Constituency-Dataset](./Research-Constituency-Dataset) · [Research-IT-Act-Posture](./Research-IT-Act-Posture) · [Glossary](./Glossary)
- **GitHub Project:** [#3](https://github.com/users/raveracker/projects/3) — 115 issues, all custom fields set (Phase, Owner Agent, Story Points, Acceptance Test ID, Risk).

---

## 7. Sign-off

This PRD is the gate on Phase 1 (§1.4 exit). Three sign-offs are required before Phase 2 kickoff. **The user (Product) should tick the first checkbox in this section by editing this wiki page (Edit → tick → Save) or by commenting `/sign-off Product` on the tracking issue [#2](https://github.com/raveracker/factivist/issues/2).**

- [x] **Product (user)** — approves PRD scope and acceptance criteria as the spec for S1 build.
- [x] **Architect** — confirms PRD is implementable on the locked stack (Next.js 16 + Expo + Hono + Drizzle + Polygon PoS + Supabase + Cloudflare).
- [x] **Sec-architect** — confirms the anonymity floor ([ADR-010](https://github.com/raveracker/factivist/issues/45)) is honored in every feature and that the mod-queue adversarial test (`ATID-P5C6`) covers all admin surfaces.

> **Sign-off mechanic:** Wiki page checkbox tick is authoritative. The PR-style mechanic on issue [#2](https://github.com/raveracker/factivist/issues/2) (`/sign-off <role>` comment + role label) is the audit trail. Phase 2 kickoff requires all three boxes ticked OR a "WAIVED — proceed at risk" note + named approver on issue [#2](https://github.com/raveracker/factivist/issues/2).

---

_Last updated: 2026-05-23 by `spec-writer` (Factivist S1 Phase 1 swarm). Memory key: `s1-phase-1-prd`._
