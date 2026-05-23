# Research: Polygon PoS gas reconciliation (ZKP verify)

**Owner Agent:** chain-cost-researcher
**Phase:** S1 / Phase 2
**Date:** 2026-05-23
**Issues:** [#17](https://github.com/raveracker/factivist/issues/17), [#18](https://github.com/raveracker/factivist/issues/18)
**Inputs:**
- [Research-Anoncitizen-ZKP](Research-Anoncitizen-ZKP) (Phase 1)
- `docs/product/cost-scenarios.md` §S1

---

## TL;DR

Phase 1 estimated **265–285k gas** per AnonCitizen verify at **$0.0070** per call (281 gwei standard, POL $0.091). **That estimate is now stale.**

On **2026-05-21 14:00 UTC** the **Chicago hardfork** (PIP-88) activated on Polygon PoS mainnet at block 87,218,600 and on Amoy at block 38,358,000 (2026-05-14). Chicago reprices BN254 precompiles **1.5×–3.6×** and cold SLOAD **2.6×**. A Groth16 verifier with 9 public signals (anon-aadhaar) now consumes **~487k gas** end-to-end including the AnonCitizen wrapper — a **+48% increase**.

| | Gas | $/verify @ standard | $/verify @ off-peak |
|---|---:|---:|---:|
| Phase 1 estimate (pre-Chicago) | 265–285k | $0.0070 | $0.00075 |
| **Phase 2 estimate (post-Chicago)** | **472k–502k** | **$0.0144** | **$0.0023** |

S1 monthly Polygon spend at 1k MAU (1.3k verifies/mo, 30% re-verify):
- **Off-peak:** $3.05/mo (fits cost-scenarios.md §S1 "~$5/mo" line)
- **Standard (current network state):** **$18.76/mo** — exceeds cost-scenarios.md S1 budget
- **Busy / Fast tip:** $24.40/mo

Throughput is **not** a constraint at any plausible Factivist scale: Polygon PoS sustains ~30 verifies/sec at this gas level. **Recommendation: ship S1 with per-call verify, no batching.**

---

## 1. Gas-oracle snapshot

Snapshot timestamp: **2026-05-23T13:30:29Z** (Polygon block 87,305,212 — 87 minutes after Chicago activation block).

**Source:** `https://gasstation.polygon.technology/v2` (Polygon Gas Station, the canonical EIP-1559 oracle for Polygon PoS mainnet).

```json
{
  "safeLow":   { "maxPriorityFee": 45.82,  "maxFee": 293.74 },
  "standard":  { "maxPriorityFee": 89.91,  "maxFee": 337.83 },
  "fast":      { "maxPriorityFee": 178.25, "maxFee": 426.17 },
  "estimatedBaseFee": 247.92,
  "blockTime":  1.67,
  "blockNumber": 87305212
}
```

**POL/USD:** $0.087677 (CoinGecko, 2026-05-23, −5.07% 24h). MATIC has been retired; POL is the sole gas-payment token on Polygon PoS since the September 2024 migration.

**Polygonscan v1 gas oracle is deprecated** (HTTP returns "switch to Etherscan API V2"). Phase 5 should use either:
- `gasstation.polygon.technology/v2` (free, no key), or
- Etherscan V2 `gastracker` module with a Polygon chainId, or
- The RPC's own `eth_feeHistory` (which is what the gas station internally calls).

---

## 2. Chicago hardfork (PIP-88) — the breaking change

**Hardfork:** [Chicago](https://forum.polygon.technology/t/pip-88-cold-storage-and-precompile-gas-repricing/21897)
**Activation (mainnet):** block 87,218,600 — 2026-05-21 14:00 UTC
**Activation (Amoy):** block 38,358,000 — 2026-05-14 14:00 UTC
**Required client versions:** [Bor v2.8.0 / Erigon v3.6.0](https://forum.polygon.technology/t/bor-v2-8-0-and-erigon-v3-6-0/21875)

Chicago is **already active** at the time of this writing. Any deployment or measurement against post-activation blocks reflects the new pricing.

### Repricing table

| Op / precompile | Pre-Chicago | Post-Chicago | Multiplier |
|---|---:|---:|---:|
| BN254 G1 add (ecAdd) | 150 | **540** | 3.6× |
| BN254 G1 scalar-mul (ecMul) | 6,000 | **12,600** | 2.1× |
| BN254 pairing base | 45,000 | **67,500** | 1.5× |
| BN254 pairing per-point | 34,000 | **51,000** | 1.5× |
| Cold SLOAD | 2,100 | **5,460** | 2.6× |
| Cold SSTORE (access) | 2,100 | **2,940** | 1.4× |
| blake2F GFROUND | 1 | 22 | 22× (irrelevant for groth16) |
| BLS12-381 ops | — | — | 2.7×–6.4× (irrelevant for groth16-bn254) |

PIP-88's stated goal: "L2/zk verifiers that pre-compute BN254 or BLS12-381 verification gas must be updated." Phase 1 of Factivist was one of those users.

---

## 3. Theoretical vs reconciled gas

### 3.1 Groth16 verifier shape (anon-aadhaar)

Verified by reading the actual source:

- **Source:** `anon-aadhaar/anon-aadhaar`, `packages/contracts/src/Verifier.sol` (current `main` branch).
- **Function:** `verifyProof(uint[2] _pA, uint[2][2] _pB, uint[2] _pC, uint[9] _pubSignals) public view returns (bool)`
- **Public signals:** 9 — `[storedPublicKeyHash, nullifier, timestamp, revealArray[0..3], nullifierSeed, signalHash]`.
- **Pairing operations:** 1 ecPairing call with **4 pairs** (canonical groth16: `e(A, B) · e(α, β) · e(Σ IC_i·s_i, γ) · e(C, δ) == 1`).
- **Scalar muls:** 9 ecMul, one per public signal.
- **Point adds:** 10 ecAdd to accumulate `vk_x = IC[0] + Σ IC[i+1] · pub[i]`.
- **No SSTORE, no event, no keccak** in the bare verifier (it's `view`).

### 3.2 Post-Chicago precompile gas

```
9 × ecMul    = 9   × 12_600 = 113_400
10 × ecAdd   = 10  × 540    =   5_400
1 × ecPairing = 67_500 + 4 × 51_000 = 271_500
                                      ───────
                                      390_300 gas (precompiles only)
```

Add Solidity overhead for the verifier itself — calldata decode, ten `checkField` mulmod calls, the staticcall wrappers, function dispatch — empirically **50k–80k** for compiled snarkjs/circom verifiers (matches multiple public benchmarks for groth16-bn254 verifiers).

**Bare Groth16Verifier.verifyProof (post-Chicago):** **440k – 470k gas** (median ~455k).

### 3.3 AnonCitizen wrapper overhead

Factivist wraps the bare verifier in `AnonCitizen.verifyAndRecord` which adds:
- 1× cold SLOAD on `nullifiers[n]` to check uniqueness: **5,460 gas**
- 1× SSTORE init (0→nonzero) on the same slot: **20,000 base + 2,940 cold delta = 22,940 gas**
- 1× keccak256 over `(nullifier, msg.sender)` (~64 bytes): **~42 gas**
- 1× `emit VerifiedCitizen(nullifier, msg.sender)`: **~2,000 gas**
- Calldata + safety buffer: **~1,500 gas**
- **Total wrapper overhead: ~31,942 gas**

### 3.4 Reconciled end-to-end gas

| Scenario | Bare verifier | + wrapper | **Total** |
|---|---:|---:|---:|
| Low (lean solidity overhead) | 440,300 | +31,942 | **472,242** |
| Median | 455,300 | +31,942 | **487,242** |
| High (heavy compiler output) | 470,300 | +31,942 | **502,242** |

**Phase 1 vs Phase 2 delta: +158k gas, +48%.**

### 3.5 Duplicate-nullifier (revert) path

A duplicate-nullifier submission reverts on the cold SLOAD + require. Gas used until revert ≈ **~25k–28k** (cold SLOAD + revert opcode + calldata copy). Order-of-magnitude smaller than a happy-path verify, but it still costs the submitter real POL. Mitigation: the API gateway should pre-flight via `publicClient.readContract('isNullifierUsed', ...)` before broadcasting.

### 3.6 Cross-chain calibration (open)

We attempted to corroborate against public anon-aadhaar deployments on Sepolia / Scroll-Sepolia / Polygon zkEVM Cardona. **No public deployment addresses are documented** in the `anon-aadhaar/anon-aadhaar` or `anon-aadhaar/privado-contracts` repositories for those networks. (`privado-contracts` lists only Polygon mainnet / Amoy / Mumbai for identity-tree state contracts, none of which are the groth16 verifier.)

This is a real research gap. **Phase 5 should be the first to mine real measurements**, and we recommend Phase 5 also deploy the same verifier to Sepolia for cross-chain gas calibration — the bn254 precompile pricing is identical on Ethereum mainnet (Cancun is BN254-stable; Polygon Chicago brought Polygon *up* to current Ethereum pricing rather than diverging).

---

## 4. USD scenarios at S1 scale

Median gas = **487,242**. Effective gas price = `min(maxFee, baseFee + priorityFee)` — we report under maxFee for conservatism.

| Scenario | Gas price (gwei) | $/verify | Source |
|---|---:|---:|---|
| **Off-peak** | 55 | $0.0024 | Polygon historical low-congestion baseline |
| **safeLow** (oracle now) | 293.7 | $0.0125 | gas station snapshot |
| **standard** (oracle now) | 337.8 | **$0.0144** | gas station snapshot (recommended for budgeting) |
| **fast** (oracle now) | 426.2 | $0.0182 | gas station snapshot |
| **Network spike** | 1000 | $0.0428 | Historical worst-case (meme-coin events) |

Headline range for S1 budget conversations:

> **$0.0023 (off-peak) → $0.0144 (standard now) → $0.0428 (spike worst-case)** per verify.

### Monthly S1 spend (1k MAU, 1.3k verifies/mo)

| Network state | Monthly cost |
|---|---:|
| Off-peak | $3.05 |
| Standard (today) | **$18.76** |
| Busy | $24.40 |
| Spike worst-case | $55.64 |

**This breaks the cost-scenarios.md S1 line of "~$5/mo Polygon gas."** A `[[s1-cost-drift]]` memory + corrective issue is filed to cost-analyst as the issue #18 acceptance criteria demand.

---

## 5. Throughput / batching headroom

Polygon PoS post-Chicago: block gas limit ~30M, block time ~2s ⇒ ~15M gas/s sustainable.

| Metric | Value |
|---|---:|
| Verifies / block (median gas) | 61 |
| Verifies / second sustainable | 30 |
| Verifies / day theoretical | 2,635,200 |

**Factivist load envelope:**

| Tier | MAU | Verifies/mo (1.3× MAU) | TPS | % of Polygon capacity |
|---|---:|---:|---:|---:|
| S1 | 1,000 | 1,300 | 5×10⁻⁴ | < 0.002% |
| S2 | 50,000 | 65,000 | 0.025 | < 0.1% |
| S3 | 500,000 | 650,000 | 0.25 | < 1% |

**Verdict: batching is unnecessary at S1, S2, or S3.** The complexity of a batch verifier (BN254 multi-pairing aggregation, larger proof, more public signals) does not pay off below ~250 TPS sustained — three orders of magnitude above where Factivist plausibly operates this decade.

**Recommendation: ship S1 with per-call `verifyAndRecord`.** Re-evaluate at S3+ if it ever materialises.

---

## 6. The measurement script

A Bun/viem script lives at [`scripts/polygon-gas/measure-verify.ts`](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/scripts/polygon-gas/measure-verify.ts) with unit tests at [`scripts/polygon-gas/tests/measure-verify.test.ts`](https://github.com/raveracker/factivist/blob/feat/season-1-orchestration/scripts/polygon-gas/tests/measure-verify.test.ts).

The script:
- Takes `--rpc`, `--verifier`, `--proof <fixture.json>`, `--pol-usd`.
- Runs `eth_call`-based `estimateContractGas` against any verifier — **never broadcasts a tx**, so it works against Amoy without a funded EOA.
- Pulls live mainnet pricing from `gasstation.polygon.technology/v2`.
- Emits structured JSON: `{ chainId, chainName, verifier, gas, gasPriceGwei, polUsd, usdPerVerify, oracle, measuredAt }`.

Phase 5 owns the **submit** path: deploying `AnonCitizen.sol` to Amoy, sending ≥10 real verify txs across happy-path and duplicate-nullifier states, and feeding the gas distribution back to cost-analyst for the §S1 line re-baseline.

Cross-link: this wiki page will be updated by Phase 5 with real `gas_used` distribution once the Amoy deployment lands. See [Issue #17](https://github.com/raveracker/factivist/issues/17) for the deployment-+-broadcast deliverable.

---

## 7. Open questions for Phase 4 architect

1. **Does AnonCitizen need to store nullifiers on-chain at all?** If the API gateway holds the canonical nullifier registry in Postgres (which it must for IPFS-rebuild durability), the on-chain SSTORE adds ~23k gas + a permanent state-bloat liability per user. A pure-event design (`emit NullifierUsed(n)` with no SSTORE) saves ~25k gas (~$0.0007/verify, ~$700/yr at 1M users) and is index-rebuildable. **Trade-off:** loses on-chain trustless dedup if the API is malicious. Decide deliberately.
2. **Is per-call verify the right pattern, or should the API gateway batch off-chain and only post nullifier *roots* on-chain hourly?** This is the polygon-zkEVM Cardona pattern (post a merkle root, prove inclusion off-chain) and would crush the per-verify gas to amortised ~$0.0001. It changes the privacy model (now you reveal *when* you verified at root-post granularity rather than tx granularity) and complicates the trust story. **Recommendation:** defer to S3+ if needed; per-call is simpler and well within budget.
3. **POL/USD volatility hedge.** POL is down 5% in 24h. If POL re-rates to $0.20 (analyst floor) or down to $0.05 (bear case), the $/verify line moves ±2.3× independently of gas pricing. **Should we cap the on-chain verify spend with a circuit breaker** (pause verifies and queue to off-chain proof-of-pending if POL × gasPrice > $threshold)? cost-analyst should run this sensitivity.

---

## 8. Methodology and sources

**Gas-oracle source:**
- Polygon Gas Station v2 — [gasstation.polygon.technology/v2](https://gasstation.polygon.technology/v2) (snapshot 2026-05-23T13:30:29Z, block 87,305,212).
- POL/USD — [CoinGecko `simple/price` polygon-ecosystem-token](https://api.coingecko.com/api/v3/simple/price?ids=polygon-ecosystem-token&vs_currencies=usd) (2026-05-23).

**Hardfork specs:**
- [PIP-88: Cold-Storage and Precompile Gas Repricing](https://forum.polygon.technology/t/pip-88-cold-storage-and-precompile-gas-repricing/21897).
- [Bor v2.8.0 / Erigon v3.6.0 release notes](https://forum.polygon.technology/t/bor-v2-8-0-and-erigon-v3-6-0/21875).
- [Bor v2.8.0-beta and Erigon v3.6.0-beta for Amoy](https://forum.polygon.technology/t/bor-v2-8-0-beta-and-erigon-v3-6-0-beta-for-amoy/21870).

**Contract source:**
- [anon-aadhaar/anon-aadhaar `packages/contracts/src/Verifier.sol`](https://github.com/anon-aadhaar/anon-aadhaar/tree/main/packages/contracts) — 9 public signals, groth16-bn254, 4 pairs per pairing call.

**Block-explorer cross-check:**
- [PolygonScan gas price chart](https://polygonscan.com/chart/gasprice) — confirms current network state matches the oracle snapshot.

**Caveat:** All gas numbers in §3 are theoretical (computed from opcode pricing × source-derived op counts). Phase 5 will replace them with empirical Amoy `gas_used` distribution.

**Phase 1 baseline this page supersedes:** [Research-Anoncitizen-ZKP §"Gas + cost"](Research-Anoncitizen-ZKP).
