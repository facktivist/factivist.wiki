# Research — Constituency Dataset, 36-Category Taxonomy & PIN→Constituency Mapping

> **Phase:** S1 / Phase 1
> **Owner agent:** `civic-researcher`
> **Memory key:** `[[s1-constituency-source]]` →
> `/Users/allan/.claude/projects/-Users-allan-Projects-factivist/memory/reference_s1_constituency_source.md`
> **Tracking issue:** [#4 — Research deliverable — constituency dataset + 36-category taxonomy wiki page](https://github.com/raveracker/factivist/issues/4)
> **Cross-linked PRD:** [S1-PRD wiki](https://github.com/raveracker/factivist/wiki/S1-PRD) — see Feature 2 (complaint composer) and Feature 4 (browse/filter).
> **Cross-refs:**
> - [`docs/product/product-vison.md`](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/docs/product/product-vison.md) §1 (the 36 categories) and §2.1 (constituency auto-mapping)
> - [`docs/action-plans/season-1/s1-action-plan.md`](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/docs/action-plans/season-1/s1-action-plan.md) §1 (Phase 1 deliverables), §4.3 ADR-007 (constituencies = closed reference dataset)
> - `packages/db/` (Drizzle root; **no schema files yet** — sketch lives here)

---

## 0. TL;DR

| Question | Recommendation |
|---|---|
| Delimitation source | **DataMeet `parliamentary-constituencies` + `assembly-constituencies` shapefiles** (CC BY 4.0) as the primary geometry source; **ECI 2008 Delimitation Order PDF** as the **canonical authoritative reference** for codes, names, and reservation status. |
| PIN→constituency | **NOT 1:1, do not pretend it is.** Ship **PIN→district** at S1 (deterministic via India Post directory), and force the user to **manually pick** PC + AC from a constituency picker filtered by district. Reverse-geocoding via point-in-polygon against DataMeet shapefiles is a **server-side enrichment**, not a user-trusted authority. |
| Refresh cadence | **Annual review** in March (post-Budget session) + **event-driven re-load** when (a) a new Delimitation Order is gazetted, (b) a state/UT is reorganised (J&K 2019 precedent), or (c) a new state holds its first delimited election. |
| Schema | Four read-only reference tables: `states`, `districts`, `parliamentary_constituencies`, `assembly_constituencies`. Seeded via Drizzle migration. **No user writes.** |
| License risk | Low. DataMeet is CC BY 4.0, India Post PIN data is **Government Open Data License — India** (NDSAP, commercial use allowed with attribution). Both are redistributable. |

---

## 1. Delimitation Dataset — Source Selection

### 1.1 Candidate sources

| Source | URL | License | Format | Covers J&K post-2022? | Notes |
|---|---|---|---|---|---|
| **ECI Delimitation Order 2008 (PDF)** | https://www.eci.gov.in/files/file/3931-delimitation-of-parliamentary-assembly-constituencies-order-2008/ ; full PDF https://www.eci.gov.in/Documents/Delimitation/DelimitationofParliamentaryAssemblyConstituenciesOrder-2008(English).pdf | Government of India work, no explicit open licence; **factual content (constituency codes, names, reservation status) is not copyrightable** | PDF (state-wise volumes) | No — predates J&K 2019 reorganisation | **Authoritative** for codes/names. Parseable but laborious. |
| **ECI Delimitation portal** | https://www.eci.gov.in/delimitation-website/index/ ; https://www.eci.gov.in/delimitation | Government, no licence | HTML, PDFs | Partial (J&K 2022 order linked) | Index of all gazetted delimitation orders incl. J&K 2022. |
| **DataMeet `maps/parliamentary-constituencies`** | https://github.com/datameet/maps/tree/master/parliamentary-constituencies ; http://projects.datameet.org/maps/parliamentary-constituencies/ | **CC BY-SA 2.5 IN** (project page) / **CC BY 4.0** (umbrella repo README) — see §1.4 | Shapefile (.shp); convertible to GeoJSON via `ogr2ogr` / `mapshaper` | **No — pre-2019 J&K boundaries.** Community thread (Sep 2024) requested updated J&K post-delimitation shapes; not yet merged. | Active community, 81+ commits. Primary source for actual *geometry* (polygons), which the PDF does not give. |
| **DataMeet `maps/assembly-constituencies`** | https://github.com/datameet/maps/tree/master/assembly-constituencies ; https://projects.datameet.org/maps/assembly-constituencies/ | **CC BY 2.5 IN** | Shapefile | Same J&K gap | Per-state ZIPs. |
| **King's College London — 2014 GIS shapefiles** | https://kclpure.kcl.ac.uk/portal/en/publications/gis-shapefiles-for-indias-parliamentary-and-assembly-constituenci/ | Open licence (paper-stated) | Shapefile | No (2014 snapshot) | Generated from ECI polling-booth points via heatmap algorithm — useful cross-check; not primary. |
| **data.gov.in — All India Pincode Directory** | https://www.data.gov.in/resource/all-india-pincode-directory-till-last-month ; AIKosh mirror https://aikosh.indiaai.gov.in/home/datasets/details/all_india_pincode_directory_till_last_month_1.html ; CSV https://www.data.gov.in/files/ogdpv2dms/s3fs-public/dataurl03122020/pincode.csv | **Government Open Data License — India** (NDSAP, 2017 Gazette) — commercial use allowed with attribution | CSV | N/A (PIN data, not delimitation) | See §3. |
| **ML Infomap** (commercial) | https://www.mlinfomap.com/map-data.php | Commercial per-seat licence | Shapefile + PIN-to-PC/AC join table | Yes (updated SKUs) | 20,300 PIN boundaries linked to PCs/ACs. **Only commercial option** with a maintained PIN↔constituency join. Cost not public; quote-driven. **Not free; license forbids redistribution.** |
| **indiastatpublications Constituency Factbook** | https://www.indiastatpublications.com/Constituency_Factbook | Commercial / institutional subscription | PDF + spreadsheets | Yes | Demographic enrichment for report cards (S3, not S1). |
| **Dataful curated collection** | https://dataful.in/collections/813/ | Mixed (per dataset) | CSV | Per dataset | Useful for cross-referencing canonical names ↔ ECI codes (saves a parsing pass on the 2008 PDF). |

### 1.2 Recommendation

**Use a layered approach:**

1. **ECI 2008 Order PDF + ECI Delimitation portal (J&K 2022 supplemental order)** = canonical text source for **codes, names, reservation status (SC/ST/UR), and AC↔PC mapping**. Parsed once into a CSV checked into the repo at `packages/db/data/eci/`.
2. **DataMeet shapefiles** = geometry source for **point-in-polygon reverse geocoding** (server-side enrichment from GPS coordinates if the user attaches geolocation to a complaint). Stored as GeoJSON in Supabase Storage or shipped as a Postgres `geography` column behind PostGIS (PostGIS is a Supabase-supported extension — **not added in S1** to keep schema lean; defer to S2 if reverse-geocoding becomes a requirement).
3. **India Post PIN directory** = PIN→district lookup (deterministic, see §3).

ML Infomap is the only **off-the-shelf** PIN→constituency join, but it costs money and forbids redistribution, which is incompatible with Factivist's open-data posture. We **explicitly do not buy it for S1.** If it becomes necessary in S2 (post-graduation), revisit.

### 1.3 Known gaps & risks

- **Jammu & Kashmir post-2022 delimitation:** DataMeet shapefiles still show pre-2019 boundaries (90 ACs across J&K + Ladakh now; 5 PCs reorganised to 18 ACs each). For S1 we **manually patch** by parsing the J&K 2022 Delimitation Order PDF (https://www.eci.gov.in/files/category/145-delimitation/) into the seed CSV. Geometry stays pre-2019 with a `geometry_stale: true` flag until DataMeet ships an update or we draw it ourselves.
- **Future 2026 nationwide delimitation:** The next census-based delimitation is constitutionally due after the first census post-2026. This **will renumber many constituencies.** ADR-007 must be amended to support a `delimitation_order_id` foreign key so multiple delimitation generations can coexist. **For S1, single generation only; flagged for S2 schema migration.**
- **Telangana / AP bifurcation (2014):** Already reflected in DataMeet and the 2008 + supplementary orders.
- **Name spelling drift:** ECI vs. state ECs vs. Wikipedia vs. census use different transliterations (e.g., "Tiruchirapalli" vs. "Tiruchirappalli"). Canonical = ECI 2008 PDF spelling, with `aliases` JSONB column for fuzzy match.

### 1.4 Licence compatibility check

| Source | Licence | Redistribute in our DB? | Attribution required? |
|---|---|---|---|
| ECI 2008 Order | Government work; factual data not copyrightable | Yes (factual data only — codes, names, status) | Cite ECI in `README` + UI footer |
| DataMeet PC | CC BY-SA 2.5 IN (project page wording) | Yes, but **ShareAlike** means any derivative dataset we publish must use the same licence. We do **not** publish derivative shapefiles in S1 — we only consume them server-side for reverse geocoding. **Safe.** | Yes (footer + `LICENSES/DATAMEET.md`) |
| DataMeet AC | CC BY 2.5 IN (no ShareAlike) | Yes | Yes |
| Govt Open Data Licence — India (NDSAP, data.gov.in) | Commercial use + redistribution allowed | Yes | Yes (footer) |
| ML Infomap | Commercial per-seat | **No** | N/A |

> **Decision:** Treat DataMeet PC shapefile (CC BY-SA) as a **side-loaded** asset (not embedded in our DB, not redistributed). Only the *derived* polygon-membership decision (i.e., "this lat/lng falls in PC code 24") goes into our DB. This is consistent with CC BY-SA's "share-alike applies to derivatives" reading — a database column storing a foreign key to a constituency is not a derivative of the geometry.

### 1.5 Refresh strategy

| Event | Action | Cadence |
|---|---|---|
| Default | Re-pull DataMeet `master`, re-diff against our seed CSV | **Annual, every March** |
| New gazetted Delimitation Order | `civic-researcher` agent re-parses the PDF, opens PR with new migration | **Event-driven** (rare; last full nationwide was 2008) |
| State reorganisation | New state row + remap districts/PCs/ACs as needed | **Event-driven** |
| Spelling correction PR from community | Update `name` or push to `aliases[]` | **Continuous** |
| 2026+ census-based delimitation | **Schema change** to support multi-generation (ADR amendment) | One-time |

Implementation: a `seeds/constituencies/` folder with version-stamped CSVs (`2008-order.csv`, `2022-jk-supplement.csv`) and a Drizzle migration per version. **No live API calls to ECI at runtime** — the seed is a build-time artefact.

### 1.6 Embedded dataset — India Assembly Constituencies (TopoJSON)

A working snapshot of the AC-level geometry is checked into the wiki repo for browsing and reproducibility. This is the dataset the schema in §2 is sized against, and what Phase 5 will load into Supabase Storage for the Drizzle seed.

**File:** [`data/india-assembly-constituencies.topo.json`](https://raw.githubusercontent.com/wiki/raveracker/factivist/data/india-assembly-constituencies.topo.json)

| | |
|---|---|
| Size | 5.9 MB |
| Format | TopoJSON (Topology v1.0) — single object `India_AC`, type `GeometryCollection` |
| Geometries | **4,182** assembly constituencies (includes pre/post-delimitation overlap rows; deduped to ~4,123 in the seed) |
| States covered | **30** (28 states + 2 UTs with assemblies; J&K post-2022 boundaries flagged `STATUS=Pre delimitation`) |
| Source | DataMeet `maps/assembly-constituencies` (per §1.1) |
| Licence | CC BY 2.5 IN — attribution required in app footer + `LICENSES/DATAMEET.md` |
| SHA-256 | `8b7e953761166fbc69bbc8b9a93bc9e7b8e5894c234f80d866f94928d132d144` |

**Feature properties (per geometry):**

| Field | Type | Notes |
|---|---|---|
| `OBJECTID` | int | DataMeet local id (NOT stable across releases — do not use as PK) |
| `ST_CODE` | int | State code (DataMeet numbering — map to ISO 3166-2:IN in seed) |
| `ST_NAME` | string | State name in upper-case |
| `DT_CODE` | int | District code within state |
| `DIST_NAME` | string | District name in upper-case |
| `AC_NO` | int | Assembly Constituency number within state |
| `AC_NAME` | string | AC name (DataMeet spelling — may diverge from ECI 2008 PDF; resolve via `aliases` JSONB in seed) |
| `PC_NO` | int | Parliamentary Constituency number within state |
| `PC_NAME` | string | PC name |
| `PC_ID` | int | Composite `ST_CODE * 100 + PC_NO` |
| `STATUS` | enum | `"Pre delimitation"` (pre-2026 geometry) or post-delim flag |
| `Shape_Leng` | float | Perimeter (degrees) — diagnostic only |
| `Shape_Area` | float | Area (sq. degrees) — diagnostic only |

**Top 10 states by AC count** (validates against ECI 2008 totals):

| State | ACs |
|---|---:|
| Uttar Pradesh | 403 |
| Maharashtra | 302 |
| Andhra Pradesh (pre-bifurcation snapshot) | 296 |
| West Bengal | 294 |
| Bihar | 243 |
| Tamil Nadu | 234 |
| Madhya Pradesh | 226 |
| Karnataka | 225 |
| Rajasthan | 201 |
| Gujarat | 172 |

**View interactively:**

GitHub Wiki does not render TopoJSON in-page (no inline JS allowed). To inspect the geometry:

1. **Mapshaper** — open <https://mapshaper.org/>, then drag the [raw URL](https://raw.githubusercontent.com/wiki/raveracker/factivist/data/india-assembly-constituencies.topo.json) into the drop zone. You get an interactive map + tabular feature inspector + simplification slider.
2. **`geojson.io`** — paste the raw URL into the "Open" → "From URL" dialog. Heavier load (no TopoJSON-native handling; you'll see arc-encoded shapes).
3. **Local CLI** — `bunx mapshaper data/india-assembly-constituencies.topo.json -info` for a structured summary; add `-o format=geojson` to convert.

**Integrity check:**

```bash
curl -sL https://raw.githubusercontent.com/wiki/raveracker/factivist/data/india-assembly-constituencies.topo.json \
  | shasum -a 256
# Expected: 8b7e953761166fbc69bbc8b9a93bc9e7b8e5894c234f80d866f94928d132d144
```

If the hash drifts, DataMeet has shipped an update — open the Phase 5 seed-refresh issue rather than overwriting in place.

**Why the wiki and not the main repo:** the file is 5.9 MB, refreshes on a different cadence than code, and lives behind a side-load licence (CC BY-SA implications — see §1.4). The main repo only carries the *derived* `parliamentary_constituencies` / `assembly_constituencies` reference tables; the geometry is consumed server-side at request time, not redistributed.

---

## 2. Proposed Drizzle Schema (Sketch Only)

> **ADR-007** says constituencies are a **closed reference dataset** loaded via Drizzle migration seed. All four tables are **read-only at runtime** (no user/API writes), enforced by Supabase RLS (`USING (false)` for `INSERT/UPDATE/DELETE` to non-service roles).
>
> **This is a sketch.** No implementation in S1 Phase 1; this becomes the input to Phase 4 (architecture) and Phase 5 (development).

### 2.1 Entity-relationship overview

```
                                ┌──────────────┐
                                │   states     │
                                │  (37 rows:   │
                                │  28 + 8 UT + │
                                │  1 sentinel) │
                                └──────┬───────┘
                                       │ 1
                                       │
                                       │ N
                                ┌──────▼───────┐
                                │  districts   │
                                │  (~785 rows) │
                                └──────┬───────┘
                                       │ N
                ┌──────────────────────┼──────────────────────┐
                │                                             │
              N ▼                                             ▼ N
       ┌──────────────────────────┐         ┌──────────────────────────┐
       │ parliamentary_           │1───────N│ assembly_                │
       │   constituencies (543)   │         │   constituencies (~4,123)│
       └──────────────────────────┘         └──────────────────────────┘

       Note: AC↔District is many-to-many in practice (some ACs span
       district boundaries). Modelled via junction table
       `assembly_constituency_districts`.
       PC↔AC is one-to-many (each AC belongs to exactly one PC).
       PC↔District is many-to-many (large PCs span districts).
```

### 2.2 Schema sketch (Drizzle/TypeScript)

```ts
// packages/db/schema/geo/states.ts
export const stateTypeEnum = pgEnum('state_type', ['state', 'union_territory']);

export const states = pgTable('states', {
  // 2-letter ISO 3166-2:IN code (e.g., 'MH', 'KL', 'DL'); ECI numeric code in eciCode
  code: varchar('code', { length: 4 }).primaryKey(),
  name: text('name').notNull(),                       // 'Maharashtra'
  nameHi: text('name_hi'),                            // Hindi name where available
  eciCode: integer('eci_code').notNull().unique(),    // ECI internal state code (1..36)
  type: stateTypeEnum('type').notNull(),
  hasLegislature: boolean('has_legislature').notNull(), // false for some UTs (Chandigarh, Lakshadweep, etc.)
  aliases: jsonb('aliases').$type<string[]>().default([]),
  delimitationOrderId: text('delimitation_order_id').notNull(), // 'eci-2008' | 'jk-2022' (see §1.5)
  createdAt: timestamp('created_at').defaultNow(),
});

// packages/db/schema/geo/districts.ts
export const districts = pgTable('districts', {
  id: varchar('id', { length: 16 }).primaryKey(),    // '{state_code}-{lgd_district_code}', e.g. 'MH-027'
  stateCode: varchar('state_code', { length: 4 }).notNull().references(() => states.code),
  name: text('name').notNull(),
  lgdCode: integer('lgd_code').notNull().unique(),   // Local Government Directory district code
  aliases: jsonb('aliases').$type<string[]>().default([]),
  createdAt: timestamp('created_at').defaultNow(),
}, (t) => ({
  byState: index('districts_by_state').on(t.stateCode),
  byName: index('districts_by_name').on(t.name),
}));

// packages/db/schema/geo/parliamentary_constituencies.ts
export const pcReservationEnum = pgEnum('pc_reservation', ['UR', 'SC', 'ST']);

export const parliamentaryConstituencies = pgTable('parliamentary_constituencies', {
  // ECI PC number is unique only within a state; PK is composite-encoded
  id: varchar('id', { length: 8 }).primaryKey(),     // '{state_code}-PC-{pc_number}', e.g. 'MH-PC-24'
  stateCode: varchar('state_code', { length: 4 }).notNull().references(() => states.code),
  pcNumber: integer('pc_number').notNull(),          // ECI-assigned PC number within the state (1..N)
  name: text('name').notNull(),                      // 'Mumbai North'
  reservation: pcReservationEnum('reservation').notNull(),
  aliases: jsonb('aliases').$type<string[]>().default([]),
  delimitationOrderId: text('delimitation_order_id').notNull(),
  createdAt: timestamp('created_at').defaultNow(),
}, (t) => ({
  byState: index('pcs_by_state').on(t.stateCode),
  uniqStatePc: unique('pcs_state_pc').on(t.stateCode, t.pcNumber),
}));

// packages/db/schema/geo/assembly_constituencies.ts
export const acReservationEnum = pgEnum('ac_reservation', ['UR', 'SC', 'ST']);

export const assemblyConstituencies = pgTable('assembly_constituencies', {
  id: varchar('id', { length: 12 }).primaryKey(),    // '{state_code}-AC-{ac_number}'
  stateCode: varchar('state_code', { length: 4 }).notNull().references(() => states.code),
  pcId: varchar('pc_id', { length: 8 }).notNull().references(() => parliamentaryConstituencies.id),
  acNumber: integer('ac_number').notNull(),          // ECI-assigned AC number within the state
  name: text('name').notNull(),
  reservation: acReservationEnum('reservation').notNull(),
  aliases: jsonb('aliases').$type<string[]>().default([]),
  delimitationOrderId: text('delimitation_order_id').notNull(),
  createdAt: timestamp('created_at').defaultNow(),
}, (t) => ({
  byState: index('acs_by_state').on(t.stateCode),
  byPc: index('acs_by_pc').on(t.pcId),
  uniqStateAc: unique('acs_state_ac').on(t.stateCode, t.acNumber),
}));

// packages/db/schema/geo/ac_districts.ts  (M:N junction — ACs that span district lines)
export const assemblyConstituencyDistricts = pgTable('assembly_constituency_districts', {
  acId: varchar('ac_id', { length: 12 }).notNull().references(() => assemblyConstituencies.id),
  districtId: varchar('district_id', { length: 16 }).notNull().references(() => districts.id),
  isPrimary: boolean('is_primary').notNull().default(false),  // 'home' district for display
}, (t) => ({
  pk: primaryKey({ columns: [t.acId, t.districtId] }),
}));

// packages/db/schema/geo/pin_districts.ts  (PIN → district[] lookup; see §3)
export const pinDistricts = pgTable('pin_districts', {
  pincode: varchar('pincode', { length: 6 }).notNull(),
  districtId: varchar('district_id', { length: 16 }).notNull().references(() => districts.id),
  postOfficeCount: integer('post_office_count').notNull(),    // tiebreaker for ranking
}, (t) => ({
  pk: primaryKey({ columns: [t.pincode, t.districtId] }),
  byPin: index('pin_districts_by_pin').on(t.pincode),
}));
```

### 2.3 Why composite-string IDs (not bare integers)

- **Stability across delimitations.** When the 2026+ delimitation renumbers Maharashtra PC 24 → PC 27, the *old* `MH-PC-24` row stays addressable for historical complaints; the new row is `MH-PC-24@2026` (or we move to versioned IDs at that point).
- **Human-readable in URLs.** `/constituency/MH-PC-24` is greppable in logs and shareable in support tickets without joining anything.
- **Anonymity floor (ADR-010):** A complaint stores `(stateCode, pcId, acId)` as opaque strings; no PII is leaked by the FK.

### 2.4 Row count expectations (post-2008 order + J&K 2022 supplement)

| Table | Expected rows | Source |
|---|---|---|
| `states` | 37 (28 states + 8 UTs + 1 `XX` "Unknown / outside India" sentinel for diaspora flows) | Constitutionally fixed |
| `districts` | ~785 (varies; aligned to LGD) | LGD codes via NIC |
| `parliamentary_constituencies` | **543** | ECI |
| `assembly_constituencies` | **~4,123** (4,120 per the latest count; J&K 2022 adds 7) | ECI + state ECs |
| `assembly_constituency_districts` | ~5,500 (avg. 1.3 districts per AC) | Derived during seeding |
| `pin_districts` | ~155,000–160,000 (one row per (pincode, district) pair) | India Post directory (~19,300 unique pincodes × avg 8 post offices) |

---

## 3. PIN → Constituency Mapping

### 3.1 The honest problem statement

**A pincode is not a constituency.** India Post pincodes are postal-delivery groupings; constituencies are voter-delimitation groupings. The two cartographies were drawn by different agencies for different purposes and **do not align**:

- A single pincode can cover **multiple ACs** (urban pincodes typically straddle 2–4 AC boundaries; rural pincodes can cover several villages in different ACs).
- A single AC contains **many pincodes**.
- Therefore there is **no deterministic 1:1 PIN→AC function.** Any tool that claims this is either:
  (a) using a "majority post-office" heuristic (good enough for analytics, **wrong** for civic accountability), or
  (b) reverse-geocoding from a lat/long inside the pincode, which only works if a coordinate is supplied.

(See DataMeet thread: https://groups.google.com/g/datameet/c/ZeVGiwzG9w4 — multiple practitioners confirm this.)

### 3.2 What we actually ship in S1

> **Constituency picker UX (per `product-vison.md` §2.1):** geolocation-first, PIN-as-fallback, manual override always available.

**Flow:**

1. **Geolocation path (preferred):** Client requests GPS permission. If granted, send `(lat, lng)` to API. API does **server-side point-in-polygon** against DataMeet AC GeoJSON and resolves `(state, district, pc, ac)`. Pre-fills the picker; user confirms.
2. **PIN path (fallback):** User types pincode. API uses `pin_districts` to return candidate districts; user picks district; client filters PC/AC list to that district; user picks PC and AC.
3. **Manual path (always available):** State → District → PC → AC cascading select. No PIN, no GPS, just three taps.

The picker writes `(stateCode, pcId, acId)` to the complaint. **The PIN itself is NOT stored on the complaint** (privacy floor — see ADR-010); the user's location precision is constrained to AC level by design.

### 3.3 Source comparison

| Option | Coverage | Cost | License compatible? | Accuracy floor | Use in S1? |
|---|---|---|---|---|---|
| **India Post All-India Pincode Directory** (data.gov.in / AIKosh) | ~19,300 pincodes, 155k+ post offices, **lat/lng included** in current CSV | Free | Yes (GODL-India / NDSAP) | PIN→district: **high** (postal-authority truth). PIN→PC/AC: **N/A** (not in this dataset). | **Yes** (PIN→district lookup) |
| **DataMeet AC shapefiles + PostGIS point-in-polygon** | 100% national (minus J&K post-2019 geometry) | Free | CC BY 2.5 IN, used server-side, derived foreign key only — safe | Reverse-geocode from GPS: ~5–20m. Reverse-geocode from PIN centroid: **misleading**, do not do this. | **Yes** (GPS-based path); **No PIN centroid heuristic.** |
| **ECI mapped polling-booth localities** | 100% (every booth has a lat/lng in ECI reports) | Free | Government work | Booth-level (gold standard) | Defer to S2 — parsing booth PDFs is heavy lift |
| **ML Infomap PIN↔PC/AC join** | All 20,300 PIN boundaries | Commercial (quote) | **No** (proprietary, no redistribution) | Per-PIN majority assignment | **No** in S1 |
| **Google Maps Geocoding API** | Global | $5 per 1k req after free tier | TOS forbids storing results > 30 days | Address-level | **No** — privacy hostile, India-ISP unreliable, TOS-incompatible |
| **Mapbox / OpenCage / HERE** | Global | $0.50–$5 per 1k req | Varies; OpenCage permits storage | Address-level | **No** in S1 (cost + dep risk); reconsider in S2 |
| **OpenStreetMap Nominatim** | Global | Free (self-host or 1 req/s limit) | ODbL — share-alike on database; OK to consume | Address-level | Optional fallback only (not on hot path) |
| **Pincode Maps (data.opencity.in)** | India pincode boundaries 2025 | Free | CC BY (per CKAN entry) | Polygon-level | **Yes for analytics**, not for write-path mapping |
| **GitHub `india-local-government-directory`** | LGD-aligned | Free, open | Per repo | Village/block level | Useful for §2 district seeding |

### 3.4 Cost model for S1

| Component | One-time | Per-month |
|---|---|---|
| India Post CSV ingest (manual download + Drizzle seed) | 1 engineer-day | $0 |
| DataMeet shapefile ingest + server-side PIP (without PostGIS, via `@turf/turf` in Hono route) | 2 engineer-days | $0 |
| Optional: add PostGIS extension to Supabase (defer to S2 if PIP latency > 200ms) | 0.5 day | $0 incremental (Supabase includes PostGIS) |
| Per-request reverse geocode | — | $0 (in-process; no third-party calls) |

S1 stays at **$0/month** for geocoding. No vendor lock-in.

### 3.5 If we needed a commercial fallback (we don't, but document for S2)

| Vendor | Estimated price | Why we'd consider |
|---|---|---|
| ML Infomap one-time PIN↔PC/AC join | Likely $1k–$5k one-time (quote-based) | Skip the geometry-build entirely if reverse-geocoding latency at scale becomes a problem |
| Mapbox Reverse Geocode | $0.50/1k req → ~$50/mo at 100k req | Only if our own PIP is unreliable |
| Google Geocoding | $5/1k req | **Never.** TOS-incompatible with our 30-day-retention plus India ISP risk. |

---

## 4. 36-Category Complaint Taxonomy — Checklist & Ambiguity Audit

Source: `docs/product/product-vison.md` §1. The document is titled "35 Categories" but lists **36** (the original 8 + 27 expanded = 35 numbered, plus #36 "Public Money Scandals" appended). **The action plan and this brief use 36** — flagged as ambiguity AMB-01 below.

### 4.1 Checklist (each row → exactly one row in `complaint_categories` seed table)

- [ ] 01 — **Infrastructure** — roads, bridges, drainage, electricity, public buildings
- [ ] 02 — **Women Safety** — harassment, assault, stalking, dowry, domestic violence
- [ ] 03 — **Police Incompetence, Intimidation & Brutality** — FIR refusal, custodial torture, encounter killings, police corruption
- [ ] 04 — **Mob Lynching** — vigilante violence, communal attacks
- [ ] 05 — **Customer Grievance (Private & Government Orgs)** — service denial, fraud, exploitation
- [ ] 06 — **Environmental Issues** — pollution, illegal mining, deforestation, waste dumping
- [ ] 07 — **Bad Civic Behaviour** — public nuisance, encroachment, noise pollution
- [ ] 08 — **Inter-Organization Employee Issues** — workplace harassment, exploitation, unsafe conditions
- [ ] 09 — **Healthcare System Failures** — negligence, overcharging, denial of emergency care, ambulance delays
- [ ] 10 — **Education System Problems** — paper leaks, teacher absenteeism, commercialization, digital divide
- [ ] 11 — **Land & Property Disputes** — land grabbing, title fraud, builder delays, encroachment
- [ ] 12 — **Caste-Based Discrimination** — untouchability, atrocities against Dalits, manual scavenging
- [ ] 13 — **Religious & Communal Discrimination** — anti-minority violence, hate speech, unlawful demolitions
- [ ] 14 — **Child Labor & Exploitation** — trafficking, child marriage, juvenile justice failures
- [ ] 15 — **Digital Rights & Privacy Violations** — surveillance, internet shutdowns, Aadhaar exclusion, cybercrime
- [ ] 16 — **RTI Obstruction** — delayed responses, attacks on RTI activists, commission vacancies
- [ ] 17 — **Electoral Malpractice** — vote buying, EVM concerns, criminal candidates, booth capturing
- [ ] 18 — **Public Transport & Road Safety** — accidents, overcrowding, accessibility gaps
- [ ] 19 — **Water, Sanitation & Hygiene** — water scarcity, contamination, open defecation, water mafia
- [ ] 20 — **Food Safety & Adulteration** — milk adulteration, pesticide residues, fake products
- [ ] 21 — **Labor Rights Violations** — bonded labor, gig worker exploitation, migrant worker abuse
- [ ] 22 — **Housing & Homelessness** — slum demolitions, builder fraud, rental discrimination
- [ ] 23 — **Media Censorship & Press Freedom** — journalist arrests, paid news, social media crackdowns
- [ ] 24 — **Corruption (Systemic & Everyday)** — bribery, nepotism, tender rigging, welfare leakage
- [ ] 25 — **Judicial System Failures** — case pendency, under-trial prisoners, access to justice
- [ ] 26 — **Elderly Abuse & Senior Citizen Issues** — abandonment, property fraud, pension delays
- [ ] 27 — **Persons with Disabilities Rights** — accessibility barriers, employment discrimination, education exclusion
- [ ] 28 — **Migrant & Refugee Issues** — inter-state discrimination, loss of entitlements, internal displacement
- [ ] 29 — **Animal Cruelty & Stray Animal Menace** — stray dog attacks, human-animal conflict
- [ ] 30 — **Noise Pollution & Public Nuisance** — loudspeakers, firecrackers, construction noise
- [ ] 31 — **Government Bureaucracy & Red Tape** — multiple approvals, dysfunctional e-governance, Aadhaar nightmares
- [ ] 32 — **Mental Health & Substance Abuse** — stigma, inadequate infrastructure, farmer/student suicides
- [ ] 33 — **Shrinking Civic Space & Civil Liberties** — NGO crackdowns, UAPA misuse, protest restrictions
- [ ] 34 — **Farmer Issues** — agricultural distress, middlemen exploitation, crop insurance failures
- [ ] 35 — **Consumer Financial Exploitation** — predatory lending apps, banking fraud, Ponzi schemes
- [ ] 36 — **Public Money Scandals** — government officials taking bribes, tenders awarded to bribers, public scandals

### 4.2 Ambiguities flagged for user decision

| ID | Category pair | Issue | Recommendation |
|---|---|---|---|
| **AMB-01** | Title vs body | Section header says "35 Categories" but list contains 36 items | **Rename §1 heading to "36 Categories"**; align action plan, S1-PRD, and this brief. |
| **AMB-02** | 02 Women Safety **vs** 13 Religious Discrimination | Targeted communal violence against women (e.g., honour-based attacks framed religiously) | Allow **multi-category tagging** (1 primary + up to 2 secondary), modelled as `complaint_categories` junction. Single-primary preserves report-card math. |
| **AMB-03** | 02 Women Safety **vs** 08 Inter-Org Employee | Workplace sexual harassment overlaps both | Primary = 02 (impact on victim); secondary = 08 (institutional setting). Add UI hint. |
| **AMB-04** | 07 Bad Civic Behaviour **vs** 30 Noise Pollution | "Noise pollution" appears in both 07 and 30 verbatim | **Move noise to 30 exclusively.** Remove from 07 body. |
| **AMB-05** | 24 Corruption **vs** 36 Public Money Scandals | "Bribery, tender rigging, welfare leakage" (24) vs "officials taking bribes, tenders to bribers" (36) — near-duplicate | **Merge 36 into 24** OR keep 36 as a higher-severity *tagged* variant (scandal = systemic + media attention). User to decide. **Default recommendation: merge** → 35-category MVP, with 36 reserved as a `severity_flag` on 24. |
| **AMB-06** | 05 Customer Grievance (Private & Govt) **vs** 31 Govt Bureaucracy | Public-sector service denial fits both | Primary = 31 if the friction is procedural/red-tape; primary = 05 if the friction is rude/fraudulent service. Add explicit examples in seed `description`. |
| **AMB-07** | 13 Religious Discrimination **vs** 04 Mob Lynching | Communal lynchings overlap | Primary = 04 (act); secondary = 13 (motivation). |
| **AMB-08** | 17 Electoral Malpractice **vs** 24 Corruption | Vote-buying is both. Vote-buying = electoral (17) per ECI taxonomy. | Primary = 17; secondary = 24. |
| **AMB-09** | 14 Child Labor **vs** 21 Labor Rights | Children in bonded/migrant labour | Primary = 14 (age-based protection); secondary = 21. |
| **AMB-10** | 06 Environmental **vs** 19 Water/Sanitation | Industrial water contamination | Primary = 19 (impact on people); secondary = 06 (cause). |
| **AMB-11** | 32 Mental Health **vs** 02 Women Safety / 34 Farmer / 10 Education | Suicide-related complaints span all four (farmer suicide, student suicide, dowry suicide) | Allow secondary tagging; **do not duplicate categories**. |
| **AMB-12** | 25 Judicial Failures **vs** 03 Police | Under-trial prisoner held without bail → both | Primary = 25; secondary = 03. |
| **AMB-13** | 28 Migrant & Refugee **vs** 21 Labor | Internal migrant workers | If complaint is about *movement/identity*, use 28. If about *work conditions*, use 21. |
| **AMB-14** | 33 Civil Liberties **vs** 23 Media Freedom | Journalist arrested under UAPA → both | Primary = 33; secondary = 23. |
| **AMB-15** | Slug stability | Categories are referenced by **number** in product-vison.md. If we ever insert/reorder, numbers drift. | Persist a **stable slug** (`women-safety`, `mob-lynching`, etc.) as primary key; show the number only in admin UI. |

### 4.3 Recommended seed table (Drizzle sketch)

```ts
// packages/db/schema/complaints/complaint_categories.ts
export const complaintCategories = pgTable('complaint_categories', {
  slug: varchar('slug', { length: 64 }).primaryKey(),  // 'women-safety', 'mob-lynching', …
  displayNumber: integer('display_number').notNull().unique(), // 1..36 (or 1..35 if AMB-05 merged)
  nameEn: text('name_en').notNull(),
  description: text('description').notNull(),
  examples: jsonb('examples').$type<string[]>().notNull(),
  // Aggregation hint for report cards: which body of govt is typically accountable
  defaultAccountabilityScope: text('default_accountability_scope').notNull(), // 'state' | 'centre' | 'local' | 'mixed'
  isActive: boolean('is_active').notNull().default(true),
  createdAt: timestamp('created_at').defaultNow(),
});

export const complaintCategoryAssignments = pgTable('complaint_category_assignments', {
  complaintId: uuid('complaint_id').notNull(),  // FK to complaints (not in this sketch)
  categorySlug: varchar('category_slug', { length: 64 }).notNull().references(() => complaintCategories.slug),
  isPrimary: boolean('is_primary').notNull(),   // exactly one primary per complaint (enforced via partial unique index)
}, (t) => ({
  pk: primaryKey({ columns: [t.complaintId, t.categorySlug] }),
  // Partial unique index: only one (complaint_id) where is_primary = true
  uniqPrimary: uniqueIndex('one_primary_per_complaint').on(t.complaintId).where(sql`is_primary = true`),
}));
```

---

## 5. Open Questions (Top 3 for `planner`)

1. **AMB-05 resolution — merge 36 into 24 (default), or keep separate?** Decision affects PRD wording, seed migration, and the home-screen category grid (5×7 vs 6×6). Recommend **merge** for S1 cleanliness; keep "Public Money Scandals" as a UI-surfaced severity badge on Corruption complaints. *(Default if no answer: merge.)*

2. **Geolocation in S1 — collected and used, or rejected at the gate?** `product-vison.md` §2.1 says complaints may include geolocation. **Anonymity floor (ADR-010)** says nothing identifying about the citizen leaves the device. Geolocation is identifying. Two consistent answers:
   - **(A) S1 picker = state→district→PC→AC only** (no GPS, no PIN-on-complaint). Cleanest, defers all geocoding infra. *(Recommended.)*
   - **(B) Accept GPS for reverse-geocode only, immediately discard, store only the resolved AC.** Acceptable but requires explicit consent UX + threat model section.

3. **Jammu & Kashmir post-2022 geometry — block S1 launch or accept stale polygons with a flag?** DataMeet has not shipped post-2022 J&K shapes. Three options:
   - **(A)** Ship S1 with `geometry_stale: true` flag on J&K and Ladakh ACs; warn users; manually digitise post-S2.
   - **(B)** Block S1 launch until we draw the post-2022 polygons (≈1 engineer-week).
   - **(C)** Use ECI's 2022 J&K Delimitation Order PDF for codes/names only; do not offer GPS-based picker in J&K/Ladakh until polygons are ready.

   *Recommend **(C)*** — keeps schedule, respects accuracy.

---

## 6. References

- ECI — Delimitation of Parliamentary and Assembly Constituencies Order, 2008 (PDF): https://www.eci.gov.in/Documents/Delimitation/DelimitationofParliamentaryAssemblyConstituenciesOrder-2008(English).pdf
- ECI — Delimitation portal index: https://www.eci.gov.in/delimitation-website/index/
- ECI — Delimitation archive (incl. J&K 2022): https://www.eci.gov.in/files/category/145-delimitation/
- ECI — Delimitation FAQ: https://www.eci.gov.in/faqs/elections/delimitation-of-constituencies/faqs-delimitation-of-constituencies-r6/
- DataMeet — parliamentary constituencies: http://projects.datameet.org/maps/parliamentary-constituencies/
- DataMeet — assembly constituencies: https://projects.datameet.org/maps/assembly-constituencies/
- DataMeet — GitHub `maps` repo: https://github.com/datameet/maps
- DataMeet — districts: https://projects.datameet.org/maps/districts/
- DataMeet — PIN↔constituency thread: https://groups.google.com/g/datameet/c/ZeVGiwzG9w4
- DataMeet — J&K post-delimitation thread: https://groups.google.com/g/datameet/c/ilUHyklYO5s
- DataMeet — 2024 PC shapefiles thread: https://www.mail-archive.com/datameet@googlegroups.com/msg09054.html
- King's College London — 2014 GIS shapefiles paper: https://kclpure.kcl.ac.uk/portal/en/publications/gis-shapefiles-for-indias-parliamentary-and-assembly-constituenci/
- data.gov.in — All India Pincode Directory: https://www.data.gov.in/resource/all-india-pincode-directory-till-last-month
- data.gov.in — Pincode CSV: https://www.data.gov.in/files/ogdpv2dms/s3fs-public/dataurl03122020/pincode.csv
- AIKosh — All India Pincode Directory mirror: https://aikosh.indiaai.gov.in/home/datasets/details/all_india_pincode_directory_till_last_month_1.html
- data.opencity.in — India Pincode Maps 2025: https://data.opencity.in/dataset/india-pincode-maps-2025
- NDSAP / GODL-India — license text: https://www.india.gov.in/national-data-sharing-and-accessibility-policy
- NDSAP 2012 PDF: https://transdev.assam.gov.in/sites/default/files/menu/document/pndd_medhassu_in/ndsap-30jan2012.pdf
- NDSAP Implementation Guidelines: https://www.data.gov.in/sites/default/files/NDSAP%20Implementation%20Guidelines%202.4.pdf
- ML Infomap (commercial comparator): https://www.mlinfomap.com/map-data.php
- Wikipedia — List of Lok Sabha constituencies (cross-reference for 543 count): https://en.wikipedia.org/wiki/List_of_constituencies_of_the_Lok_Sabha
- Penn Libraries — India Elections GIS guide: https://guides.library.upenn.edu/IndiaGISdatasets/IndiaElectionsGIS
- Dataful — ECI constituency naming: https://dataful.in/collections/813/
- PIB — J&K delimitation order finalised (PRID 1822939): https://www.pib.gov.in/PressReleasePage.aspx?PRID=1822939
- Cross-reference — `docs/product/product-vison.md` §1 (categories) and §2.1 (constituency auto-mapping)
- Cross-reference — `docs/action-plans/season-1/s1-action-plan.md` §1, ADR-007, ADR-010

---

*Page status: draft v1 — produced by `civic-researcher` agent, Phase 1.
SendMessage to `planner` for review.*
