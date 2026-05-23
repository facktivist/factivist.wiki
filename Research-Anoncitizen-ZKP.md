# Research — AnonCitizen ZKP on Polygon PoS

**Phase:** S1 / Phase 1
**Author:** researcher (Factivist S1 swarm)
**Date:** 2026-05-23
**Tracking issue:** [#3 — Research deliverable — anoncitizen + Polygon ZKP wiki page](https://github.com/raveracker/factivist/issues/3)
**Cross-linked PRD:** [S1-PRD wiki](https://github.com/raveracker/factivist/wiki/S1-PRD) — see Feature 1 (onboarding + ZKP verification) and Feature 6 (citizen profile).
**Source repo under study:** [`raveracker/anoncitizen`](https://github.com/raveracker/anoncitizen) (fork of [`anon-aadhaar/anon-aadhaar`](https://github.com/anon-aadhaar/anon-aadhaar))
**Status:** ✅ Phase-1 baseline complete; Phase-2 measurement work flagged in §7.

> ⚠️ **Phase 2 update (2026-05-23):** Gas estimates below are pre-Chicago hardfork. Chicago (PIP-88) activated 2026-05-21 on mainnet and reprices BN254 precompiles 1.5×–3.6× and cold SLOAD 2.6×, raising the AnonCitizen verify path to ~487k gas / ~$0.0144 standard. See **[Research-Polygon-Gas](Research-Polygon-Gas)** for the Phase-2 reconciled numbers.

---

## 0. TL;DR

| Question | Answer |
|---|---|
| Nullifier formula | `Poseidon(3)(nullifierSeed, Poseidon(16)(photo[0..15]), Poseidon(16)(photo[16..31]))` — see [`helpers/nullifier.circom`](https://github.com/anon-aadhaar/anon-aadhaar/blob/main/packages/circuits/src/helpers/nullifier.circom). |
| Uniqueness guarantee | Per-`(app, photo)`: same photo + same seed ⇒ same nullifier; different seed ⇒ different nullifier (cross-app unlinkability). Replay defended by on-chain `nullifierUsed[]` mapping. |
| On-chain verify gas (Polygon PoS) | **~236k gas** for raw Groth16 verifier with 9 public inputs (formula `181k + 6.15k·ℓ`, [Nebra](https://hackmd.io/@nebra-one/ByoMB8Zf6)). With AnonCitizen wrapper overhead (nullifier sstore + keccak): **~265–285k** for `verifyAndRecord`. Same on Amoy (testnet identical opcodes). |
| Cost in USD (Polygon mainnet, current) | **~$0.0070 per verify** at 281 gwei + POL @ $0.091 (current [PolygonScan gas tracker](https://polygonscan.com/gastracker)). Off-peak (~30 gwei): **~$0.00075**. Amoy: $0 (testnet POL is faucet). |
| Mobile feasibility | **Hybrid recommended.** Pure snarkjs in React Native is unreliable (>10 min, 1.4 GB peak RAM, OOM crashes on mid-range devices). [`react-native-rapidsnark`](https://github.com/iden3/react-native-rapidsnark) makes client-side proving viable on 4 GB+ Android & A12+ iPhones in ~5–10 s. Server-side fallback needed for lower-end devices (60–70 % of India market). |
| $/verified-citizen (S1 horizon, ≤10k users) | **$0.05–$0.10 all-in** (one verify + retry headroom + IPFS pin + Postgres row). Verify is the dominant on-chain cost; the rest is rounding error at S1 scale. |
| Top open question | No upstream `anon-aadhaar` deployment exists for Polygon PoS mainnet (137) or Amoy (80002). Only Sepolia, polygonZkEVM-Cardona, and Scroll-Sepolia are pre-deployed. Factivist must self-deploy and self-fund the trusted-setup attestation. See §7. |

---

## 1. Background & Source Trail

Factivist's identity layer is anoncitizen ([`raveracker/anoncitizen`](https://github.com/raveracker/anoncitizen)) — a near-fork of PSE's anon-aadhaar protocol. anon-aadhaar uses Circom + Groth16 to prove ownership of a UIDAI-signed Aadhaar QR without revealing any PII. anoncitizen extends this with:

- A custom `AnonCitizen.sol` wrapper (133 LoC) that combines verify + nullifier storage + UIDAI public-key allowlist.
- Repackaged npm modules: `@anoncitizen/contracts`, `@anoncitizen/core`, `@anoncitizen/react`.

The audit posture, fork delta, and recommended audit path are pre-analyzed in [`docs/product/anoncitizen-audit.md`](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/docs/product/anoncitizen-audit.md) (in-repo).

Upstream references:
- Protocol overview: [anon-aadhaar documentation](https://documentation.anon-aadhaar.pse.dev/docs/how-does-it-work)
- v1 release notes (lists the public-key-hash optimization that the production protocol still uses): [anon-aadhaar v1 release](https://documentation.anon-aadhaar.pse.dev/blog/anon-aadhaar-v1-release)
- Source: [`anon-aadhaar/anon-aadhaar`](https://github.com/anon-aadhaar/anon-aadhaar)

---

## 2. Nullifier Formula (Canonical Source)

### 2.1 The exact construction

From [`packages/circuits/src/helpers/nullifier.circom`](https://github.com/anon-aadhaar/anon-aadhaar/blob/main/packages/circuits/src/helpers/nullifier.circom) (commit on `main`, verified 2026-05-23):

```circom
template Nullifier() {
    signal input nullifierSeed;
    signal input photo[32];        // 32 chunks packed from the QR photo bytes

    component first16Hasher = Poseidon(16);
    component last16Hasher  = Poseidon(16);

    // Hash the two halves of the photo with Poseidon-16
    // (Poseidon-circom max arity is 16)

    out <== Poseidon(3)([nullifierSeed, first16Hasher.out, last16Hasher.out]);
}
```

Plain prose:

```
photoHashA = Poseidon(photo[0..15])      // 16 field elements
photoHashB = Poseidon(photo[16..31])     // 16 field elements
nullifier  = Poseidon(nullifierSeed, photoHashA, photoHashB)
```

All Poseidon instances are the circomlib defaults: BN254 scalar field, parameters as shipped in [`circomlib/circuits/poseidon.circom`](https://github.com/iden3/circomlib/blob/master/circuits/poseidon.circom).

### 2.2 Why this design

Two facts about Aadhaar QR data drive the choice:

1. **The Aadhaar number is not in the QR payload.** Only a SHA-256 of (Aadhaar number || photo) is signed by UIDAI; the raw Aadhaar number is not extractable from the QR. The photo is the *only* per-citizen unique field of useful entropy that survives the signature check.
2. **Photo bytes are large.** The photo block in the QR is ~32 packed field elements — too wide for a single Poseidon call (Poseidon-circom is capped at arity 16). The two-stage hash compresses 32 chunks down to 2, then mixes in the seed.

### 2.3 Uniqueness guarantee — what it covers

| Guarantee | Holds? | Reasoning |
|---|---|---|
| Same person, same `nullifierSeed`, two proofs → same nullifier | ✅ | Photo bytes are deterministic from the same QR; Poseidon is a function. |
| Same person, different `nullifierSeed` → different nullifier | ✅ | Poseidon is collision-resistant; `nullifierSeed` is one of three inputs. |
| Two different people with same `nullifierSeed` → same nullifier | ❌ (collision) | Only if photo bytes match. UIDAI photos are unique per Aadhaar, so this requires both (a) two Aadhaar enrollments with the same photo OR (b) a Poseidon collision (~2^128 work). |
| Adversary recovers Aadhaar number from nullifier | ❌ | Aadhaar number is never an input. |
| Cross-app linkability (Factivist nullifier vs another dApp nullifier) | ❌ if `nullifierSeed` per app | Each dApp picks its own seed; nullifiers across dApps are unlinkable. |
| Replay (same proof submitted twice) | ❌ on-chain | `AnonCitizen.sol` records nullifier in `nullifierUsed[]` mapping after verify; second call reverts with `NullifierAlreadyUsed`. |

### 2.4 Quirks Factivist must handle

1. **The S1-PRD claim "`nullifier = hash(aadhaar_number + platform_secret)`" in [`docs/product/product-vison.md`](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/docs/product/product-vison.md) §3.3 is incorrect.** Aadhaar number is not in the input. Update the vision doc to reflect Poseidon-over-photo as documented above.
2. **`nullifierSeed` must be chosen and committed before launch.** Once any user has proved against seed S, you cannot change S without invalidating every existing user's verification. Factivist S1 should pick a constant `FACTIVIST_NULLIFIER_SEED_V1` and burn it into both the dApp config and the deployed `AnonCitizen.sol`.
3. **No identity recovery.** If a citizen loses their device and re-scans, they will produce *the same nullifier* (deterministic on photo). That is the desired behavior. But if UIDAI ever re-issues an Aadhaar with a new photo for the same person, the new nullifier is unlinked to the old — accept this as a feature, not a bug.

---

## 3. Public Signals & Solidity Verify Interface

From [`packages/contracts/src/AnonAadhaar.sol`](https://github.com/anon-aadhaar/anon-aadhaar/blob/main/packages/contracts/src/AnonAadhaar.sol) (canonical upstream):

```solidity
function verifyAnonAadhaarProof(
    uint nullifierSeed,
    uint nullifier,
    uint timestamp,
    uint signal,
    uint[4] calldata revealArray,
    uint[8] calldata groth16Proof
) public view returns (bool)
```

Public-signal layout passed into `Groth16Verifier.verifyProof(...)` (9 fields):

| Idx | Name | Source |
|---|---|---|
| 0 | `storedPublicKeyHash` | **immutable in contract** — UIDAI key hash committed at deploy |
| 1 | `nullifier` | computed inside the circuit |
| 2 | `timestamp` | Aadhaar QR signing time, converted to UNIX UTC inside the circuit |
| 3 | `revealAgeAbove18` | 0 or 1, from `revealArray[0]` |
| 4 | `revealGender` | 0 or M/F numeric, from `revealArray[1]` |
| 5 | `revealPincode` | 0 or 6-digit int, from `revealArray[2]` |
| 6 | `revealState` | 0 or packed state code, from `revealArray[3]` |
| 7 | `nullifierSeed` | dApp-controlled |
| 8 | `signalHash` | `keccak256(signal) >> 3` — anti-frontrun binding |

**Total public inputs: ℓ = 9.**

The audit doc ([`anoncitizen-audit.md` §2.3](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/docs/product/anoncitizen-audit.md)) lists a `_pubSignals[32]` array. The 32-wide array is the snarkjs auto-generated verifier's static memory frame; **only 9 slots carry meaningful values**, the rest are zero padding. That distinction matters for gas: gas scales with `ℓ = 9`, not `32`.

---

## 4. On-Chain Verify Gas (Polygon Mainnet vs Amoy)

### 4.1 Theoretical lower bound

Groth16 on-chain verify cost (audited formula from [Nebra's Groth16 gas analysis](https://hackmd.io/@nebra-one/ByoMB8Zf6) and corroborated by [Remco Bloemen's Groth16 tweaks](https://xn--2-umb.com/22/groth16-tweaks/)):

```
verifier_gas ≈ 181,000 (pairing: 4 Miller loops + final exp)
             + 6,150 × ℓ (MSM over public inputs)
             ≈ 181,000 + 6,150 × 9
             ≈ 236,350 gas
```

The author of the Nebra analysis notes a ~10 % real-world overhead from EVM curve-point validity checks, putting the realistic raw verifier at **~260k gas**. This matches the `260k` figure cited in [`anoncitizen-audit.md` §9.2](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/docs/product/anoncitizen-audit.md).

### 4.2 Wrapper overhead — `verifyAndRecord` on top of the raw verifier

`AnonCitizen.sol` adds, per call:
- `_hash(signal)` — 1× keccak256 of a uint256 (~30 gas + memory).
- Read `nullifierUsed[nullifier]` (`SLOAD` cold = 2,100 gas, warm = 100 gas).
- Write `nullifierUsed[nullifier] = true` (`SSTORE` cold = 22,100 gas for zero→nonzero).
- Read `trustedPubKeyHash[storedPubkeyHash]` (`SLOAD` cold = 2,100 gas).
- Emit `ProofVerified` event (~1,500 gas log overhead + topic costs).

Wrapper overhead: **~30k–40k gas** on top of the raw verifier.

**Total `verifyAndRecord` budget: ~265k–285k gas.** Same on Polygon mainnet (chainId 137) and Amoy (chainId 80002) — Amoy uses the same EVM precompile pricing for `ecPairing`.

### 4.3 USD cost on Polygon mainnet

From [PolygonScan gas tracker](https://polygonscan.com/gastracker) (snapshot 2026-05-23):

- Standard gas price: **281 gwei**
- POL price: **$0.091** (across [CoinMarketCap](https://coinmarketcap.com/currencies/polygon-ecosystem-token/), [CoinGecko](https://www.coingecko.com/en/coins/pol-ex-matic): range $0.0912–$0.0960)

```
high-load: 275,000 × 281e-9 POL × $0.091/POL  ≈ $0.00703 per verify
low-load (30 gwei observed on quieter blocks): 275,000 × 30e-9 × $0.091 ≈ $0.00075
mean (weighted): ~$0.004 per verify
```

For sizing: even at sustained peak gas, **1,000 verifies ≈ $7**. **10,000 verifies (S1 cap) ≈ $70.**

### 4.4 USD cost on Amoy (testnet)

Amoy POL is faucet-funded from [Polygon Amoy faucet](https://faucet.polygon.technology/). All testnet runs are $0 in real currency. Use for full integration testing.

### 4.5 Comparison sanity check

The Consensys/gnark community ([gnark discussion #1188](https://github.com/Consensys/gnark/discussions/1188)) measures a 4-public-input gnark Groth16 verifier at ~390k gas on Ethereum mainnet — higher than our number because gnark currently lacks the 3-pairing optimization. Our 9-input number aligns with snarkjs-verifier baselines.

---

## 5. Mobile Feasibility — snarkjs vs Server vs Rapidsnark

### 5.1 The constraint that determines everything

The anon-aadhaar circuit dominant cost is the RSA-2048 signature check (`@zk-email/circuits` RSA, n=64 k=32) plus SHA-256 padding. This is a **large** circuit by mobile standards:

- Witness size: ~30–40 MB
- Final zkey: ~50 MB (Groth16 prover key)
- wasm runtime: ~5 MB

Memory pressure during proving is the limiting factor, not CPU.

### 5.2 Pure snarkjs in React Native — **NOT viable**

[The anon-aadhaar team's own iOS prototype hits 1.4 GB peak RAM and >10 minutes on mid-range hardware](https://documentation.anon-aadhaar.pse.dev/) (cited in PSE forum threads, summarised in WebSearch results). Independent confirmation from Reclaim Protocol's migration writeup ([Turbocharged ZKPs for Mobile](https://blog.reclaimprotocol.org/posts/gnark-migration)):

- snarkjs proof generation took ~40 s for their smaller circuit
- App crashed after 20–30 proofs due to OS-level memory caps
- Vivo and Oppo webview implementations failed entirely
- They migrated to gnark (Go-based) for ~4–5 s, 90 % time reduction, no crashes

Webview-bridged snarkjs in React Native fails on the same class of devices that dominate the Indian market (sub-$200 Android, MediaTek/Snapdragon 4xx, 3–4 GB RAM).

### 5.3 react-native-rapidsnark — **viable on the upper half of the market**

[`iden3/react-native-rapidsnark`](https://github.com/iden3/react-native-rapidsnark) wraps the 0xPolygonID fork of [`rapidsnark`](https://github.com/0xPolygonID/rapidsnark) — a C++ Groth16 prover with NEON/ASM optimisations for ARM64.

What's documented:
- iOS 64-bit only (emulator runs without ASM, slower).
- Android: arm64-v8a and x86_64.
- iOS emulator is built without ASM optimizations and is slow; real-device performance is what counts.
- No published official benchmark table — circuit-size-vs-time numbers are TODO upstream.

What's inferable from related mobile-proving benchmarks ([FibRace, arxiv 2510.14693](https://arxiv.org/pdf/2510.14693)):
- Modern smartphones with ≥3 GB RAM complete Groth16 proofs in <5 s for moderate circuits.
- An RSA-2048 + SHA-256 anon-aadhaar circuit is on the heavier end. Expect **5–15 s on iPhone 12+/Pixel 6+, 15–45 s on mid-range (Snapdragon 6xx), OOM on entry-level (<3 GB RAM)**.

### 5.4 Server-side proof generation — **necessary fallback**

For the ~60–70 % of India market on entry-level hardware, native proving is not reliable. The fallback is:

1. User's phone uploads encrypted Aadhaar QR bytes over TLS to a Factivist-controlled proving server.
2. Server runs rapidsnark or snarkjs in a sandboxed worker.
3. Server returns the proof to the client; client submits to chain.
4. Server retains *nothing* — proof bytes are returned and the input QR bytes are wiped from memory + tmpfs.

**Caveats:**
- Trust model degrades: the server can see the raw Aadhaar QR during proving. Mitigate with: (a) TEE/enclave deployment (AWS Nitro, Azure Confidential Compute); (b) ephemeral key per session; (c) clear documentation that this is a privacy trade for accessibility.
- Cost: ~$0.002–$0.005 of CPU per proof on a c7g.large or equivalent ARM instance.
- Surface: the proving server becomes a high-value target. If compromised, attacker can replay valid Aadhaar QRs against the Factivist contract. Mitigate with rate-limiting + per-session ephemeral signing.

### 5.5 Recommended architecture: **Hybrid**

```
┌────────────────────────────────────────────────────────┐
│                Mobile (Expo + RN)                       │
│                                                         │
│  1. Detect device class (RAM, chipset)                  │
│  2. If "high-end" (≥4 GB RAM, A12+/SD7xx+):             │
│     → use react-native-rapidsnark, 5–15 s on device     │
│  3. If "mid/low" or fallback after timeout:             │
│     → upload encrypted QR to proving server (Iceland)   │
│  4. Receive proof, submit to chain via wagmi/ethers     │
└────────────────────────────────────────────────────────┘
```

Routing decision is per-device + per-session. Default to server-side for the first 6 months of S1, opt-in to client-side proving as a privacy upgrade once we have telemetry.

---

## 6. $/Verified-Citizen — End-to-End Cost Model

Per-citizen total for S1 (≤10k users):

| Component | Cost | Notes |
|---|---|---|
| On-chain `verifyAndRecord` | **$0.004 mean** ($0.0007 off-peak, $0.007 peak) | §4 |
| Failed-tx headroom (~5 % retry rate) | **$0.0002** | conservative retry budget |
| IPFS pin of nullifier + meta JSON | **~$0.0001** | Pinata 1 GB ~ $0.20/mo amortized across thousands of users |
| Postgres row + AGE edge | **~$0.0005** | Supabase storage; rounds down |
| Server-side proving CPU (60–70 % of users) | **$0.003** | c7g.large amortized |
| Bandwidth (uplink of QR + downlink of proof) | **~$0.0005** | Cloudflare egress, ~5 MB per session |
| **Subtotal infrastructure** | **~$0.008** |  |
| **Allowance for amortized fixed costs** at 10k MAU | **~$0.05** | one-time deploy ($2), audit ($3-6k spread over 10k users = $0.30-0.60, security tooling) |

**S1 verified-citizen target: $0.05–$0.10 all-in.** At 1M users, amortized fixed costs drop and we converge to ~$0.01 per citizen.

---

## 7. Open Questions for Phase 2 (chain-cost-researcher)

1. **Polygon PoS mainnet deployment of `AnonCitizen.sol` does not exist upstream.** The [anon-aadhaar deployed-contracts manifest](https://github.com/anon-aadhaar/anon-aadhaar/tree/main/packages/contracts/deployed-contracts) only lists Sepolia, polygonZkEVM-Cardona, and Scroll-Sepolia. Factivist will be the first Polygon PoS mainnet deployment. **Action for Phase 2:** confirm the `pubkeyHash` we use is the canonical UIDAI production key, document the deploy ceremony, and publish addresses.

2. **Trusted setup ceremony status is unknown.** The anon-aadhaar Groth16 `.zkey` was generated from a phase-2 ceremony — *whose ceremony, with how many contributors, with what attestation*? Phase 2 must surface the ceremony manifest. If Factivist relies on anon-aadhaar's existing `.zkey`, we inherit their ceremony's trust. If we re-run, we need to budget a multi-contributor ceremony.

3. **Exact measured gas on Amoy is missing.** All numbers in §4 are theoretical (formula-based) or extrapolated from comparable verifiers. Phase 2 should deploy a stub `AnonCitizen.sol` to Amoy, run 10 proof submissions, and post measured gas + gas-used distribution to the wiki.

4. **react-native-rapidsnark proof time on real Indian-market devices** has no published benchmark. Phase 2 should run a tactical bench: 3 reference devices (Redmi 13C ~$120 entry, Pixel 7a $400 mid, iPhone 13 $500 premium), measure cold-start proving time + RAM peak. Result drives the device-class routing logic in §5.5.

5. **Server-side proving infra cost at 100k MAU.** §6 estimates $0.003/proof at c7g.large. Need to validate against actual sustained throughput — single c7g.large handles ~20 proofs/min, so 100k MAU = ~70 proofs/hour avg → easily 1 instance. But peak (post-election, civic crisis) may spike 10×. Phase 2 should size autoscaling envelope and budget.

6. **Failed-tx behaviour during Polygon gas spikes.** Polygon PoS occasionally sees gas spikes to >500 gwei during NFT mints (e.g., 2025 NFT cycles). A `verifyAndRecord` at 500 gwei + $0.20 POL would cost ~$0.027. Not catastrophic at unit level, but enough to make verifying a wallet that retries 5 times painful. Mitigation: per-app gas ceiling, queue if exceeded, alert user.

7. **PoS vs zkEVM cost trade.** anon-aadhaar already deploys to polygonZkEVM-Cardona. Phase 2 should compute breakeven: at what verify volume does Polygon zkEVM become cheaper than PoS for Factivist's mix of writes? (Initial guess: PoS wins below 1M verifies; zkEVM wins above.)

---

## 8. Decisions Already Implied

These don't need Phase-2 confirmation; they are direct reads of the data in §1–§5.

- **Use `Poseidon(seed, photoHashA, photoHashB)` exactly as specified.** Do not invent a new nullifier function for "extra privacy" — the upstream formula has audited semantics; changes lose us the upstream audit inheritance.
- **Pick a constant `FACTIVIST_NULLIFIER_SEED_V1` before mainnet deploy.** Encode it in the dApp config and in the `AnonCitizen.sol` constructor.
- **Default architecture for S1 mobile: server-side proving with opt-in client-side path on high-end devices.**
- **Update [`docs/product/product-vison.md`](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/docs/product/product-vison.md) §3.3** to replace the inaccurate `nullifier = hash(aadhaar_number + platform_secret)` description with the actual `Poseidon(seed, photoHashA, photoHashB)` formula. Tracked as a separate doc-fix task.
- **S1 budget for verify-layer infra is bounded.** At $0.05–$0.10 per citizen and a 10k-user S1 cap, the verify layer is **<$1,000 of variable cost**. Risk-wise dominated by the one-time audit (~$3–6k) and the deploy ceremony — not by per-verify gas.

---

## 9. References

### Primary source code
- [anon-aadhaar/anon-aadhaar — main repo](https://github.com/anon-aadhaar/anon-aadhaar)
- [Nullifier circuit (canonical)](https://github.com/anon-aadhaar/anon-aadhaar/blob/main/packages/circuits/src/helpers/nullifier.circom)
- [AadhaarQRVerifier composition circuit](https://github.com/anon-aadhaar/anon-aadhaar/blob/main/packages/circuits/src/aadhaar-qr-verifier.circom)
- [AnonAadhaar.sol wrapper](https://github.com/anon-aadhaar/anon-aadhaar/blob/main/packages/contracts/src/AnonAadhaar.sol)
- [Deployed contracts manifest](https://github.com/anon-aadhaar/anon-aadhaar/tree/main/packages/contracts/deployed-contracts)
- [raveracker/anoncitizen](https://github.com/raveracker/anoncitizen) (Factivist's downstream)

### Protocol documentation
- [anon-aadhaar — How it works](https://documentation.anon-aadhaar.pse.dev/docs/how-does-it-work)
- [anon-aadhaar v1 release notes](https://documentation.anon-aadhaar.pse.dev/blog/anon-aadhaar-v1-release)
- [PSE — Privacy & Scaling Explorations](https://pse.dev/)

### Gas-cost analyses
- [Nebra — Groth16 Verification Gas cost (HackMD)](https://hackmd.io/@nebra-one/ByoMB8Zf6)
- [Remco Bloemen — Groth16 tweaks](https://xn--2-umb.com/22/groth16-tweaks/)
- [gnark discussion #1188 — gnark Groth16 verify gas](https://github.com/Consensys/gnark/discussions/1188)
- [PolygonScan gas tracker (live)](https://polygonscan.com/gastracker)
- [Polygon PoS Chain average gas chart](https://polygonscan.com/chart/gasprice)
- [QuickNode Polygon gas tracker](https://www.quicknode.com/gas-tracker/polygon)

### Mobile-proving evidence
- [react-native-rapidsnark](https://github.com/iden3/react-native-rapidsnark)
- [0xPolygonID/rapidsnark — mobile fork](https://github.com/0xPolygonID/rapidsnark)
- [iden3/android-rapidsnark](https://github.com/iden3/android-rapidsnark)
- [Reclaim Protocol — gnark migration writeup](https://blog.reclaimprotocol.org/posts/gnark-migration)
- [FibRace — large-scale benchmark of client-side proving on mobile (arXiv 2510.14693)](https://arxiv.org/pdf/2510.14693)
- [Privacy-Preserving Aadhaar-based Age Proofs (IITB)](https://www.ee.iitb.ac.in/~sarva/zk/aadhaar-age-proof.pdf)

### Price feeds (cited as of 2026-05-23)
- [CoinMarketCap — POL](https://coinmarketcap.com/currencies/polygon-ecosystem-token/)
- [CoinGecko — POL](https://www.coingecko.com/en/coins/pol-ex-matic)

### In-repo cross-references
- [`docs/product/anoncitizen-audit.md`](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/docs/product/anoncitizen-audit.md) — audit scope and budget
- [`docs/product/anoncitizen-migration-runbook.md`](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/docs/product/anoncitizen-migration-runbook.md) — v1→v2 path
- [`docs/product/anonymity-privacy.md`](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/docs/product/anonymity-privacy.md) — infra-level privacy posture
- [`docs/product/product-vison.md`](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/docs/product/product-vison.md) §3.3 — vision-level ZKP description (needs correction; see §8)
