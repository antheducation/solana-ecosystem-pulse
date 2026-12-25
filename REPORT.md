# Solana Ecosystem Pulse

**Generated:** 2026-12-25T03:39:02Z · **Schema:** `1.0.0` · **Collection time:** 20.1s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $61.24 | +3.97% |
| Market cap | $36.54B | rank #7 |
| Total value locked | $4.13B | +1.38% |
| Stablecoin supply | $12.91B | +1.14% |
| DEX volume (24h) | $1.39B | +11.40% |
| Chain fees / REV (24h) | $5.81M | -7.64% |
| Non-vote TPS (1h avg) | 1,487 | peak 2,129 total |
| Active validators | 642 | 48 delinquent |
| Epoch 1124 | 19.06% complete | 349,667 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 164 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,487; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,487.1 average over the last 60 minutes; 1,494.6 in the latest sample.
- **Total TPS:** 1,487.1 average, 2,129.3 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 215.1 ms average (target 400 ms), worst 1-minute bucket 221.4 ms.
- **Block height:** 463,650,818 at absolute slot 485,650,333.
- **Epoch 1124:** slot 82,333 of 432,000 (19.06% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.497% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 145 ms |
| `solana-rpc.publicnode.com` | yes | 143 ms |
| `api.mainnet.solana.com` | yes | 377 ms |

## Validators & stake

- **642 active** validators, **48 delinquent** (6.96% by count, 0.016% by stake).
- **Total stake:** 416,606,916 SOL ($25.51B); stake rate 65.11% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.16% and top 33 hold 46.54% of active stake.
- **Commission:** median 5.0%, mean 14.09%; 204 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,203,129 | 4.130% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,288,387 | 3.910% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,112,926 | 2.668% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,463,897 | 2.512% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,881,856 | 2.372% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,248,954 | 2.220% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,931,338 | 2.144% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,139,604 | 1.954% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,743 | 1.669% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,587,477 | 1.581% | 5% |

## Economics

- **SOL:** $61.24 (+3.97% 24h, +10.73% 7d, -10.86% 30d). Market cap $36.54B, 24h volume $2.97B (8.13% of cap). Price source: `coingecko`.
- **TVL:** $4.13B across 370 protocols - rank #3 of 426 chains, 6.76% of all tracked chain TVL. +4.88% over 7d, -55.5% from its ATH.
- **Stablecoins:** $12.91B circulating on Solana (-1.59% 7d) - $3.13 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.39B in 24h, $7.23B over 7d across 161 venues. Volume/TVL turnover 0.336x per day.
- **REV (chain fees):** $5.81M in 24h, $191.82M over 30d. Retained chain revenue $2.15M (37.0% of fees). Annualised fees are 5.81% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,582,423 SOL circulating of 639,857,746 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $908.96M | +1.5% | +3.4% |
| 2 | Kamino Lend | Lending | $869.05M | +0.3% | +0.4% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $782.82M | +2.0% | +9.9% |
| 4 | Raydium AMM | Dexs | $686.69M | +3.2% | +7.7% |
| 5 | Jito Liquid Staking | Liquid Staking | $601.06M | +4.1% | +8.9% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $563.65M | +3.3% | +9.3% |
| 7 | Binance Staked SOL | Liquid Staking | $531.77M | +4.5% | +9.2% |
| 8 | Sentora Curator | Risk Curators | $357.80M | +0.0% | +0.6% |
| 9 | CCIP | Bridge | $318.62M | +0.4% | +3.3% |
| 10 | Jupiter Staked SOL | Liquid Staking | $297.15M | +4.2% | +8.6% |
| 11 | Huma | RWA | $276.32M | -0.5% | +11.9% |
| 12 | PumpSwap | Dexs | $218.88M | +4.3% | +18.9% |

The top five protocols hold 40.3% of Solana's tracked TVL. Summed across all 370 protocols the total is $9.55B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.9% · Lending 20.3% · Dexs 15.7% · Derivatives 6.5% · Bridge 5.0% · Risk Curators 5.0%

### Tokenised assets

$515.69M of tokenised real-world assets and equities are locked on Solana - 5.402% of chain TVL.

- Huma (RWA): $276.32M
- Solstice (Basis Trading): $185.16M
- Ethena USDtb (RWA): $30.29M
- BitFi Basis (Basis Trading): $11.10M
- Unitas USDu (Basis Trading): $6.34M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

### Validator client releases (Agave)

| Tag | Published | Channel |
|---|---|---|
| [v5.0.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0) | 2026-12-23 | pre-release |
| [v4.5.2](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) | 2026-12-22 | stable |
| [v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) | 2026-12-16 | stable |
| [v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | 2026-12-08 | stable |
| [v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | 2026-12-08 | pre-release |

### Open SIMD proposals (live from the SIMD repository)

- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24
- [SIMD-0791: SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-23
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-21
- [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) - updated 2026-12-19
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10
- [SIMD-0568: SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) - updated 2026-12-08
- [SIMD-0714: SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) - updated 2026-12-01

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

### Change over 24h (vs run at 2026-12-24T03:53:39Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,525.49 | 1,487.12 | -2.52% |
| Average non-vote TPS | 1,525.49 | 1,487.12 | -2.52% |
| Average slot time (ms) | 216.20 | 215.10 | -0.51% |
| Active validators | 640.00 | 642.00 | +0.31% |
| Delinquent validators | 50.00 | 48.00 | -4.00% |
| Solana TVL | 4,049,954,951.00 | 4,126,525,645.00 | +1.89% |
| SOL price | 58.97 | 61.24 | +3.85% |
| Stablecoin supply | 12,777,056,506.00 | 12,905,720,749.00 | +1.01% |
| 24h DEX volume | 1,329,963,068.71 | 1,385,873,471.10 | +4.20% |
| 24h chain fees | 6,353,050.17 | 5,813,578.53 | -8.49% |

### Change over 7d (vs run at 2026-12-18T02:56:10Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,598.73 | 1,487.12 | -6.98% |
| Average non-vote TPS | 1,598.73 | 1,487.12 | -6.98% |
| Average slot time (ms) | 217.60 | 215.10 | -1.15% |
| Active validators | 639.00 | 642.00 | +0.47% |
| Delinquent validators | 44.00 | 48.00 | +9.09% |
| Solana TVL | 3,961,557,491.00 | 4,126,525,645.00 | +4.16% |
| SOL price | 55.28 | 61.24 | +10.78% |
| Stablecoin supply | 13,102,038,549.00 | 12,905,720,749.00 | -1.50% |
| 24h DEX volume | 1,080,375,400.59 | 1,385,873,471.10 | +28.28% |
| 24h chain fees | 6,223,826.30 | 5,813,578.53 | -6.59% |

### Change over 30d (vs run at 2026-11-24T16:36:28Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,985.71 | 1,487.12 | -50.19% |
| Average non-vote TPS | 2,985.71 | 1,487.12 | -50.19% |
| Average slot time (ms) | 205.30 | 215.10 | +4.77% |
| Active validators | 661.00 | 642.00 | -2.87% |
| Delinquent validators | 25.00 | 48.00 | +92.00% |
| Solana TVL | 4,565,087,427.00 | 4,126,525,645.00 | -9.61% |
| SOL price | 68.97 | 61.24 | -11.21% |
| Stablecoin supply | 13,889,158,688.00 | 12,905,720,749.00 | -7.08% |
| 24h DEX volume | 1,805,966,413.26 | 1,385,873,471.10 | -23.26% |
| 24h chain fees | 8,461,387.38 | 5,813,578.53 | -31.29% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 20.0s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
