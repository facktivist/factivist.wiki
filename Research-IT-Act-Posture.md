# Research-IT-Act-Posture

> **Memory key:** `[[reference_s1_it_act_posture]]`
> **Tracking issue:** [#5 — Research deliverable — IT Act 2000 + IT Rules 2021 posture wiki page](https://github.com/raveracker/factivist/issues/5)
> **Cross-linked PRD:** [S1-PRD wiki](https://github.com/raveracker/factivist/wiki/S1-PRD) — see Feature 8 (legal pages + Rule 3(2) workflow).
> **Status:** Phase 1 brief — non-binding. Final go-live posture must be re-validated by counsel before public launch.
> **Scope:** IT Act 2000 §79 intermediary safe-harbour + IT Rules 2021 obligations for **Factivist S1** — an offshore-hosted citizen-complaints platform expected to remain **under 5,000,000 registered Indian users** for the S1 window.

---

## 1. TL;DR — Recommended S1 Posture

| Question | S1 Answer |
|---|---|
| Is Factivist an "intermediary"? | **Yes** — it stores user-generated complaints/photos on behalf of users. (IT Act §2(1)(w)) |
| Is Factivist a Social Media Intermediary (SMI)? | **Yes** — it "primarily or solely enables online interaction between two or more users". (Rule 2(1)(w), IT Rules 2021) |
| Is Factivist a **Significant** Social Media Intermediary (SSMI)? | **No** — registered users in India are projected `< 5,000,000` at S1. The MeitY notification dated 25 Feb 2021 fixes the SSMI threshold at **5 million registered users in India**. |
| Grievance officer required? | **Yes** — all intermediaries (Rule 3(2)) — single named officer with India address & email, published on the site. |
| Chief Compliance Officer + Nodal Contact Person + Resident Grievance Officer (the "Three Officer" rule)? | **No** for S1 — these are SSMI-only obligations under Rule 4(1)(a)/(b)/(c). |
| Takedown SLA | **24h** acknowledgement of grievance, **15 days** disposal, **72h** for orders from Govt/court (Rule 3(2)(a)), **36h** removal of unlawful content on actual knowledge / court order (Rule 3(1)(d)), **24h** for non-consensual intimate imagery (Rule 3(2)(b)). |
| CERT-In log retention | **180 days** of system logs to be maintained inside India (Apr 2022 CERT-In direction) — applies to "service providers" reachable from India. |
| Data localisation for complaint photos? | **No general mandate** under IT Act. Localisation only kicks in for (a) payment data — RBI 2018 (N/A to S1, no payments), (b) sensitive personal data under the DPDP Act once the Central Government issues a "negative list" of countries (no list issued as of May 2026). |
| OSP / DoT licence? | **Not required.** Text + photo civic-complaints publishing is not a "telecom service" — the 2020 OSP guidelines (and 2022 revision) cover IT/ITeS BPO operations, not consumer publishing platforms. |
| Biggest legal risk | **Defamation** (IPC §499/500 → BNS §356) by complaint authors naming officials/businesses → exposure to Factivist if §79 safe-harbour conditions are not met. |

**Bottom line:** S1 is a non-SSMI intermediary. With a single named Grievance Officer in India, a clear ToS that codifies the Rule 3(1)(b) prohibited-content list, a documented & published takedown SLA, India-side log retention, and a no-edit/no-promote stance on user content, Factivist qualifies for §79 safe-harbour at S1 scale.

---

## 2. §79 IT Act — Safe-Harbour Conditions

§79 of the Information Technology Act, 2000 is the conditional immunity that lets a platform host third-party content without being treated as the publisher. The conditions are:

1. **§79(2)(a)** — the function is limited to providing access to a communication system over which the third-party content is transmitted/stored/hosted; **or**
2. **§79(2)(b)** — the intermediary does **not** (i) initiate the transmission, (ii) select the receiver, or (iii) select/modify the information contained in the transmission; **and**
3. **§79(2)(c)** — the intermediary observes the **"due diligence"** prescribed by the Central Government (this is what the IT Rules 2021 spell out).

Immunity is **lost** under §79(3) if:

- The intermediary has **conspired, abetted, aided or induced** the unlawful act (§79(3)(a)); or
- Upon receiving **"actual knowledge"** (post-*Shreya Singhal v. Union of India* (2015) — only via a court order or a notification by an appropriate Government agency) the intermediary fails to **expeditiously remove or disable access** to the impugned material (§79(3)(b)).

**Source — Bare Act:** India Code — IT Act 2000 §79 → <https://www.indiacode.nic.in/handle/123456789/1999>
**Source — Shreya Singhal (2015) 5 SCC 1**, reading down §79(3)(b) — <https://main.sci.gov.in/judgment/judis/41184.pdf>

### S1 implications

- Factivist must **not edit** user-submitted complaints (other than format/redaction permitted by ToS).
- Factivist must **not "recommend" or boost** specific complaints algorithmically in a way that could be argued to be "selection". A neutral, chronological / facet-filtered feed preserves the §79(2)(b) defence; a personalised ranking is a *gray zone* (see *T-Series v. Triller* / *MySpace v. Super Cassettes* line of cases on "active vs passive" intermediaries).
- A **clear, public takedown channel** (the Grievance Officer) is mandatory for "actual knowledge" mechanics to work.

---

## 3. IT Rules 2021 — Obligations That Apply at S1 (All Intermediaries)

Formal title: **Information Technology (Intermediary Guidelines and Digital Media Ethics Code) Rules, 2021**, notified 25 Feb 2021, amended 28 Oct 2022 and 6 Apr 2023.

**Source — Notified Rules (G.S.R. 139(E), 25 Feb 2021):** <https://www.meity.gov.in/static/uploads/2024/02/Information-Technology-Intermediary-Guidelines-and-Digital-Media-Ethics-Code-Rules-2021.pdf>
**Source — 2022 Amendment (G.S.R. 794(E), 28 Oct 2022):** <https://www.meity.gov.in/writereaddata/files/IT(Intermediary_Guidelines_and_Digital_Media_Ethics_Code)_Rules%2C_2021_(updated_06.04.2023).pdf>
**Source — 2023 Amendment (G.S.R. 275(E), 6 Apr 2023)** — added "fact check unit" provision (currently stayed in part by *Kunal Kamra v. Union of India*, Bombay HC, 20 Sep 2024 — <https://bombayhighcourt.nic.in/generatenewauth.php?bhcpar=cGF0aD0uL2RhdGEvanVkZ2VtZW50cy8yMDI0LyZmbmFtZT1XUExEMjkzMTIzLnBkZiZzbWZsYWc9TiZyanVkZGF0ZT0mdXBsb2FkZHQ9MjAvMDkvMjAyNCZzcGFzc3BocmFzZT0xOTA5MjQxMjI3MDM=>).

### 3.1 Rule 3(1)(a) — Publish Rules & Privacy Policy

Must "prominently publish" Rules & Regulations, Privacy Policy, and User Agreement on the website/app. Factivist's ToS + Privacy Policy must each be linked from every page.

### 3.2 Rule 3(1)(b) — Inform users of prohibited content

The intermediary must inform users **at registration and at least once a year** that they must not host/upload/share content that:

- belongs to another person,
- is obscene, defamatory, harmful to minors, or sexually explicit,
- is **patently false / misleading** and likely to mislead/harass,
- infringes IP,
- violates any Indian law,
- impersonates,
- threatens India's unity, integrity, defence, sovereignty, security, friendly relations with foreign states, or public order,
- contains software viruses,
- is a "deepfake" (post-2023 amendment language).

This must be in the **ToS clickwrap**. Factivist civic-complaint authors are most likely to trip the **defamation** and **patently false** prongs.

### 3.3 Rule 3(1)(c) — Periodic intimation

The intermediary must, at least once a year, intimate users that non-compliance can lead to termination of access and removal of content.

### 3.4 Rule 3(1)(d) — 36-hour takedown on actual knowledge

On **actual knowledge** (court order or notification by an "appropriate Government agency" — post-*Shreya Singhal*) of unlawful content, the intermediary must remove/disable access **as soon as possible but not later than 36 hours**.

### 3.5 Rule 3(1)(g) — User information retention

User registration information to be retained for **180 days after withdrawal/cancellation** of registration. Information collected for a user must be retained for **180 days** for investigation purposes.

### 3.6 Rule 3(1)(j) — Government information requests

The intermediary must provide information/assistance to an authorised Government agency within **72 hours** of a written order under §69/§69A/§69B IT Act read with the underlying Rules.

### 3.7 Rule 3(2) — Grievance redressal (THE BIG ONE FOR S1)

Every intermediary (regardless of size) must:

- **Rule 3(2)(a)(i)**: publish on its website the **name and contact details of the Grievance Officer** and a mechanism by which a complainant may make a complaint.
- **Rule 3(2)(a)(ii)**: acknowledge any complaint **within 24 hours**.
- **Rule 3(2)(a)**: dispose of the complaint **within 15 days** of receipt.
- **Rule 3(2)(b)**: remove **non-consensual intimate imagery** within **24 hours** of complaint.

### 3.8 Rule 3A — Grievance Appellate Committee (GAC)

Added by the 28 Oct 2022 amendment. A user dissatisfied with the intermediary's grievance decision can appeal to one of three GACs notified by MeitY (operational since Mar 2023 — <https://gac.gov.in/>). Factivist must:

- carry a visible link to the GAC portal alongside the Grievance Officer details,
- comply with GAC orders within the timeframe in the order (typically 30 days).

### 3.9 Rule 4 (SSMI-ONLY) — **NOT APPLICABLE TO S1**

Listed here so the team knows what triggers if Factivist crosses 5M:

| Rule | SSMI obligation that S1 does **not** have |
|---|---|
| 4(1)(a) | **Chief Compliance Officer (CCO)** — resident in India, "key managerial personnel" or senior employee, personally liable. |
| 4(1)(b) | **Nodal Contact Person** — 24×7 reachable for law-enforcement coordination. |
| 4(1)(c) | **Resident Grievance Officer (RGO)** — distinct from the CCO/NCP, resident in India. |
| 4(2) | Traceability of "first originator" of a message (messaging services only). |
| 4(4) | "Proactive identification" of CSAM/rape/non-consensual intimate imagery using automated tools (best-efforts; can be reasonable AI/ML measures). |
| 4(7) | Voluntary verified-user badge mechanism. |
| 4(8) | Pre-removal notice + right of explanation to the user before take-down (with carve-outs). |

**S1 obligation: monitor monthly active registered Indian users.** When MAU crosses ~3M, kick off the SSMI readiness epic in S2/S3 backlog.

**Source — SSMI threshold (5M):** MeitY notification S.O. 942(E), 25 Feb 2021 → <https://egazette.gov.in/WriteReadData/2021/225497.pdf>

---

## 4. CERT-In Direction (28 Apr 2022) — Mandatory Log Retention

CERT-In issued **Direction No. 20(3)/2022-CERT-In dated 28 Apr 2022** under §70B(6) IT Act, in force from **27 Jun 2022**. Headline obligations:

- **Synchronise system clocks to NIC/NPL NTP** (`time.nic.in`, `samay1.nic.in`, `samay2.nic.in`).
- **Report cyber incidents to CERT-In within 6 hours** of noticing/being notified — wide definition including data breaches, identity theft, server compromise, DoS attacks, malicious code.
- **Maintain ICT system logs for 180 days within Indian jurisdiction** and produce them on order.
- KYC + 5-year retention for VPS/cloud/VPN providers (N/A to Factivist — we are a consumer of cloud, not a provider).

**Applicability to Factivist (offshore-hosted but serving Indian users):** CERT-In's directions are addressed to "service providers, intermediaries, data centres, body corporate and Government organisations". Read with §70B(7) penalty (up to ₹1 crore for non-compliance), the cautious reading is that an **intermediary serving Indian users falls within scope regardless of where it is hosted**. CERT-In's FAQ of 18 May 2022 (Q4) confirms applicability "to any entity whatsoever in the matter of cyber incidents and cyber security incidents".

**S1 design implication:**

- We will host application servers outside India (cost reasons) but must replicate **system logs and incident audit trail to an India-region S3/object store (e.g., AWS `ap-south-1` Mumbai or Supabase Mumbai region) for 180 days**.
- Stand up an **incident-reporting runbook**: cert-in@cert-in.org.in, 6-hour clock starts at "noticing".
- Sync app servers + worker nodes to NIC NTP.

**Sources:**
- CERT-In Direction 28 Apr 2022 → <https://www.cert-in.org.in/Directions70B.jsp> (PDF: <https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf>)
- CERT-In FAQ 18 May 2022 → <https://www.cert-in.org.in/PDF/FAQs_on_Cyber_Security_Directions_May2022.pdf>

---

## 5. DPDP Act 2023 — Where It Bites

The **Digital Personal Data Protection Act, 2023** (DPDP Act) was notified 11 Aug 2023; **Draft DPDP Rules 2025** were released for consultation on 3 Jan 2025. As of **May 2026**, the operational rules are still in the final-notification stage — confirm before launch.

Relevant clauses for Factivist S1:

- **§5 Notice + §6 Consent**: explicit, informed, free consent — granular per purpose. Our ToS clickwrap is not enough on its own; we need a separate, itemised consent screen for "publishing your complaint publicly" and "storing your photos".
- **§9 Children's data**: parental consent for users under 18. Citizen-complaints platform may attract minors — gate registration to 18+ via ZKP citizen credential (anoncitizen).
- **§16 Cross-border transfer**: the Central Government may by notification **restrict transfer of personal data to specified countries** ("negative list"). No list issued as of May 2026 — i.e., **transfer-by-default is permitted** subject to existing sectoral restrictions (RBI 2018 for payments, MoH for health, ISP licence for telecom).
- **§17 Significant Data Fiduciary (SDF)**: separate designation by the Government; higher obligations (DPO, DPIA, audits). Factivist is unlikely to be designated SDF at S1 scale.
- **§33 Penalties**: up to ₹250 crore per breach.

**Source — DPDP Act 2023:** <https://www.meity.gov.in/static/uploads/2024/06/2bf1f0e9f04e6fb4f8fef35e82c42aa5.pdf>
**Source — Draft DPDP Rules 2025:** <https://www.meity.gov.in/writereaddata/files/Draft%20DPDP%20Rules%2C%202025.pdf>

---

## 6. Data Localisation — Edge Cases for Complaint Photos

There is **no horizontal data-localisation mandate** that applies to user-generated text + photo complaints. The narrow cases that *could* matter:

| Regime | Status for Factivist S1 |
|---|---|
| **RBI Payment Data Storage (6 Apr 2018)** — all payment-system data must be stored only in India. | **N/A** — S1 has no payments. If/when we add tips/donations in S2, re-evaluate. |
| **DPDP §16 country negative list** | **N/A** — no list notified yet (May 2026). |
| **DPDP §17 SDF additional localisation** | **N/A** — Factivist unlikely to be designated SDF at S1. |
| **CERT-In 180-day logs in India** | **Yes** — see §4 above. |
| **Geospatial data — National Geospatial Policy 2022** | **Watch** — if a complaint photo contains GPS EXIF that is later overlaid on a map of "sensitive defence installations / vital installations", §1.5 of the 2021 Geospatial Guidelines and the Survey of India "negative-list of attributes" could apply. Mitigation: strip EXIF GPS on ingestion (we already plan to for privacy reasons); do not surface coordinates within 1 km of facilities in the SoI negative list. |
| **Surveillance / mass-monitoring photo content** | **Watch** — citizen-complaint photos of public officials performing duties are generally fair use; photos of private individuals in distress are risky (defamation + DPDP). |

**Source — RBI Storage of Payment System Data 2018:** <https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=11244>
**Source — Geospatial Guidelines 2021:** <https://dst.gov.in/sites/default/files/Final%20Approved%20Guidelines%20on%20Geospatial%20Data.pdf>

**S1 design implication:** Strip EXIF (GPS, device IDs) at upload time before persisting to object storage. Resize/recompress to break embedded metadata. Run an internal "sensitive-installation proximity check" on submitted constituency tags before public listing.

---

## 7. Specific Legal Risks for a Citizen-Complaints Platform

### 7.1 Defamation (HIGH priority)

Complaints by definition allege wrong-doing — often by named officials, businesses, or neighbours. India has both **civil defamation** (tort law / Specific Relief) and **criminal defamation** (IPC §499–500, now **BNS §356** under Bharatiya Nyaya Sanhita 2023, w.e.f. 1 Jul 2024).

- **Truth + public good** is a defence under BNS §356(2) Exception 1, but the burden is on the defendant.
- Indian SC in *Subramanian Swamy v. Union of India* (2016) 7 SCC 221 upheld the constitutionality of criminal defamation → <https://main.sci.gov.in/judgment/judis/43568.pdf>.
- For intermediaries, the **§79 safe-harbour** is the shield — but only if the conditions in §2 of this document are met (esp. no editorial selection + expeditious takedown on court order).

**Mitigations baked into S1:**
- ToS clickwrap explicitly forbids: (a) false statements of fact, (b) impersonation of officials, (c) doxxing private individuals.
- ToS requires the complaint author to attest truthfulness; preserves Factivist's *bona fide* posture.
- Defamation-grade complaints are routed to a **takedown-eligible category** in the moderation queue with a documented SLA shorter than the 36-hour Rule 3(1)(d) ceiling (target: **24 hours**).
- Standard "Disclaimer: complaints are user statements; not verified by Factivist" served above every complaint.

### 7.2 Privacy / DPDP exposure for third parties named in complaints

Even if the author consents, **third parties named in a complaint** (the doctor, the contractor, the official) **have not consented**. The DPDP Act treats their personal data as protected. Factivist's defences:

- **§7(b) "legitimate use" — for compliance with judgment/order** — narrow, unlikely to cover us.
- **§7(i) "public interest"** — argued through the journalistic/civic-grievance lens; untested in 2026.
- **Anonymisation by default**: redact names of private individuals unless complaint is against a public official acting in official capacity.

### 7.3 Hate speech / public order

Rule 3(1)(b) prohibits content that "threatens the unity, integrity, defence, sovereignty… of India". Communal complaints, especially around election cycles, are a flashpoint.

**Mitigation:** moderation queue surfaces religious/caste/communal complaints to a human reviewer with a 24-hour SLA; option to publish a redacted summary; cool-off period during MCC (Model Code of Conduct) windows.

### 7.4 §69A blocking orders

The Central Government can order an intermediary to block specific URLs under §69A IT Act + the 2009 Blocking Rules. Orders are confidential. Compliance window: typically 24–48 hours; non-compliance is a §69A(3) offence (up to 7 years imprisonment + fine).

**S1 readiness:** designate Grievance Officer as the recipient point; create a sealed `legal-orders` channel; keep audit trail of every order received + action taken (Blocking Rules require it).

**Source — §69A and Blocking Rules 2009:** <https://www.meity.gov.in/static/uploads/2024/02/Information-Technology-Procedure-and-Safeguards-for-Blocking-for-Access-of-Information-by-Public-Rules-2009.pdf>

### 7.5 OSP / DoT licence — confirmed **N/A**

The 2020 OSP Guidelines (revised Nov 2020 + Jun 2022) regulate "Other Service Providers" providing **voice-based applications** using telecom resources (BPO/ITeS call-centres). A text + photo civic-complaints publishing platform is **not** an OSP. **No DoT registration is required.**

**Source — DoT OSP Guidelines (revised Jun 2022):** <https://dot.gov.in/sites/default/files/OSP%20Guidelines%202022.pdf>

### 7.6 No ISP / Unified Licence implications

Factivist is a content/application layer, not a telecom carrier — Unified Licence and ISP licensing under §4 Indian Telegraph Act 1885 / Telecommunications Act 2023 are **not** required.

---

## 8. Recommended S1 Posture — Concrete Checklist

| # | Item | Owner | Status |
|---|---|---|---|
| 1 | Publish ToS + Privacy Policy linked from footer of every page | spec-writer / web team | TODO (S1 P3) |
| 2 | Include Rule 3(1)(b) prohibited-content list in ToS clickwrap | spec-writer | TODO |
| 3 | Annual user re-notification job (cron) of ToS + prohibited-content list | backend-dev | TODO (S1 P5) |
| 4 | Designate a **single** Grievance Officer with India address + email; publish on `/legal/grievance` page | founder / legal counsel | TODO (must be live at launch) |
| 5 | Public link to **GAC portal** (`gac.gov.in`) alongside Grievance Officer details | spec-writer | TODO |
| 6 | Grievance workflow: 24h ack, 15d disposal, 24h NCII removal, 36h actual-knowledge takedown | backend-dev + ops | TODO (S1 P5) |
| 7 | Strip EXIF GPS + device metadata from every uploaded photo at ingestion | backend-dev | TODO (S1 P4) |
| 8 | India-region (Mumbai `ap-south-1`) S3 bucket replicating system logs for 180 days | infra | TODO (S1 P2) |
| 9 | Sync app servers to NIC NTP (`time.nic.in`) | infra | TODO |
| 10 | Incident-reporting runbook for CERT-In 6h clock; `security@factivist.in` distro to founder + ops | ops | TODO |
| 11 | Standing legal-order channel + audit log (Blocking Rules §69A + §69) | Grievance Officer | TODO |
| 12 | Moderation queue: defamation/communal flags → 24h human-review SLA | ops + future ML | TODO (S1 P6) |
| 13 | Monitor monthly registered Indian users; alert at 3M (60% of SSMI threshold) for SSMI-readiness epic | analytics | TODO (S1 P7) |
| 14 | Disclaimer over every complaint: "User-submitted; not verified by Factivist" | web team | TODO |
| 15 | DPDP consent screen: separate ticks for (a) publish my complaint publicly, (b) store my photos, (c) optional contactability | spec-writer | TODO |

---

## 9. Open Legal Questions (need counsel sign-off before launch)

1. **Algorithmic ranking vs §79(2)(b)**: how far can the feed be ranked/personalised before Factivist is treated as "selecting" content and loses §79(2)(b)? Need counsel opinion on the *Christian Louboutin* / *MySpace v. Super Cassettes* spectrum.
2. **CERT-In scope on an offshore-hosted entity with no India incorporation**: if Factivist OpCo is offshore (e.g., a US LLC or Singapore Pte Ltd), does CERT-In jurisdiction attach? CERT-In FAQ Q4 says "any entity whatsoever" — but enforcement reach over a no-India-presence entity is untested. Need counsel view on whether an **India private limited subsidiary** is required at S1.
3. **DPDP §7 lawful-use grounds for naming third parties in complaints**: which clause does our civic-grievance use case fit under, and does it survive the upcoming DPDP Rules notification? Need a DPIA-lite.
4. **Election-period MCC obligations**: do we proactively freeze constituency-specific complaints during the MCC notification window? ECI's *Social Media Voluntary Code of Ethics* (2019, refreshed 2024) suggests yes for "violative content" — confirm scope.
5. **Pre-amendment-2023 vs post-amendment-2023 status of the "fact-check unit"** rule: the Bombay HC's *Kunal Kamra* judgment (20 Sep 2024) struck down Rule 3(1)(b)(v) inserted by the 2023 amendment. Confirm current operative text used by Factivist's ToS.

---

## 10. Primary Sources (Master List)

| # | Source | URL |
|---|---|---|
| 1 | IT Act 2000 — full text on India Code | <https://www.indiacode.nic.in/handle/123456789/1999> |
| 2 | IT Act §79 (bare provision) | <https://www.indiacode.nic.in/show-data?actid=AC_CEN_45_76_00001_200021_1517807324077&sectionId=44104&sectionno=79&orderno=86> |
| 3 | IT Rules 2021 (consolidated, updated 6 Apr 2023) | <https://www.meity.gov.in/writereaddata/files/IT(Intermediary_Guidelines_and_Digital_Media_Ethics_Code)_Rules%2C_2021_(updated_06.04.2023).pdf> |
| 4 | MeitY 25 Feb 2021 notification of IT Rules 2021 | <https://www.meity.gov.in/static/uploads/2024/02/Information-Technology-Intermediary-Guidelines-and-Digital-Media-Ethics-Code-Rules-2021.pdf> |
| 5 | MeitY 25 Feb 2021 notification fixing SSMI threshold at 5M | <https://egazette.gov.in/WriteReadData/2021/225497.pdf> |
| 6 | *Shreya Singhal v. Union of India* (2015) — Supreme Court | <https://main.sci.gov.in/judgment/judis/41184.pdf> |
| 7 | CERT-In Direction 28 Apr 2022 | <https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf> |
| 8 | CERT-In FAQ 18 May 2022 | <https://www.cert-in.org.in/PDF/FAQs_on_Cyber_Security_Directions_May2022.pdf> |
| 9 | DPDP Act 2023 | <https://www.meity.gov.in/static/uploads/2024/06/2bf1f0e9f04e6fb4f8fef35e82c42aa5.pdf> |
| 10 | Draft DPDP Rules 2025 | <https://www.meity.gov.in/writereaddata/files/Draft%20DPDP%20Rules%2C%202025.pdf> |
| 11 | RBI Storage of Payment System Data circular 2018 | <https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=11244> |
| 12 | Geospatial Guidelines 2021 (DST) | <https://dst.gov.in/sites/default/files/Final%20Approved%20Guidelines%20on%20Geospatial%20Data.pdf> |
| 13 | §69A Blocking Rules 2009 | <https://www.meity.gov.in/static/uploads/2024/02/Information-Technology-Procedure-and-Safeguards-for-Blocking-for-Access-of-Information-by-Public-Rules-2009.pdf> |
| 14 | *Subramanian Swamy v. Union of India* (2016) — criminal defamation upheld | <https://main.sci.gov.in/judgment/judis/43568.pdf> |
| 15 | *Kunal Kamra v. Union of India* (Bombay HC, 20 Sep 2024) — Rule 3(1)(b)(v) fact-check unit struck | <https://bombayhighcourt.nic.in/index.php> |
| 16 | DoT OSP Guidelines (revised Jun 2022) | <https://dot.gov.in/sites/default/files/OSP%20Guidelines%202022.pdf> |
| 17 | Grievance Appellate Committee portal | <https://gac.gov.in/> |
| 18 | Bharatiya Nyaya Sanhita 2023 (defamation = §356) | <https://www.indiacode.nic.in/handle/123456789/20062> |

---

_Last updated: 2026-05-23 by `legal-researcher` (Factivist S1 Phase 1 swarm). Re-validate before public launch; legal landscape (DPDP Rules notification, GAC orders, ongoing *Kunal Kamra* appeal) is moving fast._
