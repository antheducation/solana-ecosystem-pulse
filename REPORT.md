# Solana Ecosystem Pulse

**Generated:** 2026-12-17T11:59:18Z · **Schema:** `1.0.0` · **Collection time:** 21.5s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $57.03 | +3.04% |
| Market cap | $33.97B | rank #7 |
| Total value locked | $3.97B | +2.00% |
| Stablecoin supply | $13.09B | -0.73% |
| DEX volume (24h) | $1.14B | +6.26% |
| Chain fees / REV (24h) | $6.01M | +2.76% |
| Non-vote TPS (1h avg) | 1,587 | peak 2,279 total |
| Active validators | 638 | 45 delinquent |
| Epoch 1117 | 12.37% complete | 378,541 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 145 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,587.1 average over the last 60 minutes; 1,748.8 in the latest sample.
- **Total TPS:** 1,587.1 average, 2,279.4 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 215.0 ms average (target 400 ms), worst 1-minute bucket 222.2 ms.
- **Block height:** 460,599,517 at absolute slot 482,597,459.
- **Epoch 1117:** slot 53,459 of 432,000 (12.37% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.508% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 84 ms |
| `solana-rpc.publicnode.com` | yes | 179 ms |
| `api.mainnet.solana.com` | yes | 124 ms |

## Validators & stake

- **638 active** validators, **45 delinquent** (6.59% by count, 0.012% by stake).
- **Total stake:** 413,133,586 SOL ($23.56B); stake rate 64.61% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.14% and top 33 hold 46.26% of active stake.
- **Commission:** median 5.0%, mean 13.40%; 206 validators at 0% and 62 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,516,919 | 3.998% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,375,158 | 3.964% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,059,286 | 2.677% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,366,289 | 2.509% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,980,527 | 2.416% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,151,826 | 2.215% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,907,483 | 2.156% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,073,209 | 1.954% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,932,691 | 1.678% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,498,498 | 1.573% | 5% |

## Economics

- **SOL:** $57.03 (+3.04% 24h, -4.56% 7d, -20.86% 30d). Market cap $33.97B, 24h volume $2.27B (6.69% of cap). Price source: `coingecko`.
- **TVL:** $3.97B across 367 protocols - rank #2 of 427 chains, 6.79% of all tracked chain TVL. -7.42% over 7d, -60.1% from its ATH.
- **Stablecoins:** $13.09B circulating on Solana (-4.57% 7d) - $3.30 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.14B in 24h, $6.74B over 7d across 156 venues. Volume/TVL turnover 0.286x per day.
- **REV (chain fees):** $6.01M in 24h, $213.66M over 30d. Retained chain revenue $2.29M (38.1% of fees). Annualised fees are 6.46% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,652,637 SOL circulating of 639,435,561 total (93.15%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $902.90M | +2.1% | -1.0% |
| 2 | Kamino Lend | Lending | $855.30M | +0.6% | -16.8% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $723.63M | +2.2% | -9.6% |
| 4 | Raydium AMM | Dexs | $643.81M | +2.5% | -5.6% |
| 5 | Jito Liquid Staking | Liquid Staking | $566.22M | +2.4% | -9.4% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $514.98M | +2.4% | -4.4% |
| 7 | Binance Staked SOL | Liquid Staking | $488.50M | +2.8% | -12.9% |
| 8 | Sentora Curator | Risk Curators | $355.52M | +0.9% | +0.9% |
| 9 | CCIP | Bridge | $307.23M | +2.5% | +5.6% |
| 10 | Jupiter Staked SOL | Liquid Staking | $274.01M | +3.2% | -7.1% |
| 11 | Huma | RWA | $246.99M | +3.9% | -6.8% |
| 12 | Orca DEX | Dexs | $198.87M | +3.1% | -1.9% |

The top five protocols hold 40.9% of Solana's tracked TVL. Summed across all 367 protocols the total is $9.03B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.2% · Lending 21.1% · Dexs 15.8% · Derivatives 6.3% · Risk Curators 5.3% · Bridge 5.1%

### Tokenised assets

$485.10M of tokenised real-world assets and equities are locked on Solana - 5.369% of chain TVL.

- Huma (RWA): $246.99M
- Solstice (Basis Trading): $185.12M
- Ethena USDtb (RWA): $30.27M
- BitFi Basis (Basis Trading): $10.22M
- Unitas USDu (Basis Trading): $6.34M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

### Validator client releases (Agave)

| Tag | Published | Channel |
|---|---|---|
| [v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) | 2026-12-16 | pre-release |
| [v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | 2026-12-08 | stable |
| [v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | 2026-12-08 | pre-release |
| [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | 2026-11-27 | stable |
| [v4.4.2](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | 2026-11-27 | stable |

### Open SIMD proposals (live from the SIMD repository)

- [SIMD-0772: SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-17
- [SIMD-0759: SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-16
- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-16
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-16
- [SIMD-0630: SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) - updated 2026-12-15
- [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) - updated 2026-12-14
- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10

### Tracked milestones (curated list, last reviewed 2026-08-06)

| Milestone | Status | What it changes |
|---|---|---|
| **Alpenglow** | Approved (SIMD-0326), rollout in progress | Replaces TowerBFT and Proof-of-History-based consensus with Votor + Rotor, targeting sub-second (~150 ms) finality and moving voting off-chain to cut validator vote costs. |
| **Firedancer** | Frankendancer in production; full client rolling out | Jump Crypto's independent validator client written in C. Client diversity is the point: a bug in one implementation should not stop the chain. |
| **SIMD-0096 / priority fee routing** | Live | 100% of priority fees go to the block producer rather than half being burned, changing validator economics and the shape of the fee market. |
| **SIMD-0228 (market-based emissions)** | Proposed, did not reach supermajority | Would tie SOL issuance to the staking participation rate rather than a fixed disinflation curve. Watch the SIMD queue in this report for successor proposals. |
| **Increased block limits** | Shipping incrementally | Successive raises to the per-block compute unit ceiling, lifting throughput headroom ahead of Alpenglow's consensus changes. |
| **Token Extensions (Token-2022)** | Live and expanding | Confidential transfers, transfer hooks and permanent delegates - the feature set institutional and tokenised-asset issuers ask for. |

## Trend

### Change over 24h (vs run at 2026-12-16T08:12:15Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,562.17 | 1,587.13 | +1.60% |
| Average non-vote TPS | 1,562.16 | 1,587.13 | +1.60% |
| Average slot time (ms) | 216.90 | 215.00 | -0.88% |
| Active validators | 635.00 | 638.00 | +0.47% |
| Delinquent validators | 47.00 | 45.00 | -4.26% |
| Solana TVL | 3,915,593,377.00 | 3,967,651,787.00 | +1.33% |
| SOL price | 55.64 | 57.03 | +2.50% |
| Stablecoin supply | 13,184,720,066.00 | 13,087,762,688.00 | -0.74% |
| 24h DEX volume | 996,633,053.00 | 1,135,754,118.76 | +13.96% |
| 24h chain fees | 5,777,810.93 | 6,013,922.05 | +4.09% |

### Change over 7d (vs run at 2026-12-10T11:47:30Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,174.74 | 1,587.13 | +35.10% |
| Average non-vote TPS | 1,174.74 | 1,587.13 | +35.10% |
| Average slot time (ms) | 214.50 | 215.00 | +0.23% |
| Active validators | 635.00 | 638.00 | +0.47% |
| Delinquent validators | 40.00 | 45.00 | +12.50% |
| Solana TVL | 4,210,219,892.00 | 3,967,651,787.00 | -5.76% |
| SOL price | 59.89 | 57.03 | -4.78% |
| Stablecoin supply | 13,716,900,722.00 | 13,087,762,688.00 | -4.59% |
| 24h DEX volume | 1,244,939,418.38 | 1,135,754,118.76 | -8.77% |
| 24h chain fees | 6,186,821.57 | 6,013,922.05 | -2.79% |

### Change over 30d (vs run at 2026-11-17T15:00:27Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,920.75 | 1,587.13 | -17.37% |
| Average non-vote TPS | 1,920.75 | 1,587.13 | -17.37% |
| Average slot time (ms) | 215.30 | 215.00 | -0.14% |
| Active validators | 661.00 | 638.00 | -3.48% |
| Delinquent validators | 5.00 | 45.00 | +800.00% |
| Solana TVL | 4,802,561,637.00 | 3,967,651,787.00 | -17.38% |
| SOL price | 73.69 | 57.03 | -22.61% |
| Stablecoin supply | 14,334,215,667.00 | 13,087,762,688.00 | -8.70% |
| 24h DEX volume | 1,479,923,822.31 | 1,135,754,118.76 | -23.26% |
| 24h chain fees | 8,328,280.55 | 6,013,922.05 | -27.79% |

## Data sources

| Source | What it provides | Key required |
|---|---|:--:|
| Solana JSON-RPC (public mainnet pool) | epoch, slot, block height, TPS, slot time, validators, stake, supply, priority fees, account probes, sampled blocks | no |
| DeFiLlama | chain TVL + history, per-protocol TVL, categories, tokenised assets | no |
| DeFiLlama stablecoins | stablecoin supply on Solana + history | no |
| DeFiLlama dexs / fees | DEX volume, chain fees, chain revenue | no |
| CoinGecko free API | SOL price, market cap, volume, ATH, 90d chart | no |
| coins.llama.fi | price fallback when CoinGecko rate-limits | no |
| solana.com news RSS | ecosystem and community news | no |
| GitHub API (anza-xyz/agave) | validator client releases | no |
| GitHub API (solana-improvement-documents) | open SIMD proposals | no |

This run made 41 HTTP calls (40 succeeded, 1 failed) in 21.4s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
