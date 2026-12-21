# Solana Ecosystem Pulse

**Generated:** 2026-12-21T13:40:45Z · **Schema:** `1.0.0` · **Collection time:** 20.8s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $57.59 | -5.86% |
| Market cap | $34.32B | rank #7 |
| Total value locked | $4.00B | -2.32% |
| Stablecoin supply | $12.85B | -0.95% |
| DEX volume (24h) | $860.48M | +0.62% |
| Chain fees / REV (24h) | $5.22M | +4.47% |
| Non-vote TPS (1h avg) | 1,397 | peak 1,944 total |
| Active validators | 642 | 45 delinquent |
| Epoch 1120 | 88.15% complete | 51,189 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 156 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,397; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,396.8 average over the last 60 minutes; 1,366.1 in the latest sample.
- **Total TPS:** 1,396.8 average, 1,944.2 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.7 ms average (target 400 ms), worst 1-minute bucket 222.2 ms.
- **Block height:** 462,222,365 at absolute slot 484,220,811.
- **Epoch 1120:** slot 380,811 of 432,000 (88.15% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.504% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 131 ms |
| `solana-rpc.publicnode.com` | yes | 89 ms |
| `api.mainnet.solana.com` | yes | 120 ms |

## Validators & stake

- **642 active** validators, **45 delinquent** (6.55% by count, 0.056% by stake).
- **Total stake:** 413,469,221 SOL ($23.81B); stake rate 64.64% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.22% and top 33 hold 46.37% of active stake.
- **Commission:** median 5.0%, mean 13.97%; 204 validators at 0% and 67 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,693,080 | 4.040% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,293,916 | 3.943% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,080,303 | 2.681% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,425,377 | 2.523% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,986,984 | 2.417% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,214,016 | 2.230% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,955,737 | 2.167% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,065,415 | 1.952% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,935,059 | 1.678% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,553,987 | 1.586% | 5% |

## Economics

- **SOL:** $57.59 (-5.86% 24h, +0.73% 7d, -16.70% 30d). Market cap $34.32B, 24h volume $1.83B (5.33% of cap). Price source: `coingecko`.
- **TVL:** $4.00B across 364 protocols - rank #2 of 426 chains, 6.79% of all tracked chain TVL. -0.91% over 7d, -57.8% from its ATH.
- **Stablecoins:** $12.85B circulating on Solana (-3.78% 7d) - $3.22 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $860.48M in 24h, $7.02B over 7d across 159 venues. Volume/TVL turnover 0.215x per day.
- **REV (chain fees):** $5.22M in 24h, $197.72M over 30d. Retained chain revenue $2.06M (39.5% of fees). Annualised fees are 5.55% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,913,081 SOL circulating of 639,616,398 total (93.17%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $901.66M | -1.3% | +0.6% |
| 2 | Kamino Lend | Lending | $857.46M | -1.6% | -5.2% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $745.75M | -3.7% | -0.3% |
| 4 | Raydium AMM | Dexs | $649.46M | -3.3% | -0.1% |
| 5 | Jito Liquid Staking | Liquid Staking | $563.55M | -3.5% | -1.9% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $529.77M | -2.7% | +3.2% |
| 7 | Binance Staked SOL | Liquid Staking | $498.11M | -3.3% | +0.2% |
| 8 | Sentora Curator | Risk Curators | $355.87M | -0.1% | +1.0% |
| 9 | CCIP | Bridge | $310.75M | +0.1% | +3.5% |
| 10 | Jupiter Staked SOL | Liquid Staking | $279.93M | -3.5% | +1.7% |
| 11 | Huma | RWA | $247.25M | -0.7% | +0.1% |
| 12 | PumpSwap | Dexs | $205.79M | -2.9% | +0.7% |

The top five protocols hold 40.7% of Solana's tracked TVL. Summed across all 364 protocols the total is $9.14B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.5% · Lending 20.9% · Dexs 15.7% · Derivatives 6.4% · Risk Curators 5.2% · Bridge 5.1%

### Tokenised assets

$485.51M of tokenised real-world assets and equities are locked on Solana - 5.313% of chain TVL.

- Huma (RWA): $247.25M
- Solstice (Basis Trading): $185.11M
- Ethena USDtb (RWA): $30.27M
- BitFi Basis (Basis Trading): $10.10M
- Unitas USDu (Basis Trading): $6.35M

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

- [SIMD-0782: SIMD-0782: Q-Day Cutover and Two-Stage Recovery Verify](https://github.com/solana-foundation/solana-improvement-documents/pull/782) - updated 2026-12-21
- [SIMD-0772: SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-21
- [SIMD-0788: SIMD-0788: SHAKE256 Syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/788) - updated 2026-12-21
- [SIMD-0781: SIMD-0781: PQ Witness Separation and Byte-Weighted Fees](https://github.com/solana-foundation/solana-improvement-documents/pull/781) - updated 2026-12-20
- [SIMD-0784: SIMD-0784: Increase TxV1/TxV2 Size Limit to 12288 Bytes](https://github.com/solana-foundation/solana-improvement-documents/pull/784) - updated 2026-12-20
- [SIMD-0759: Revert "SIMD-0759: Typed Transaction Signers (#759)"](https://github.com/solana-foundation/solana-improvement-documents/pull/778) - updated 2026-12-20
- [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) - updated 2026-12-19
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-18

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

### Change over 24h (vs run at 2026-12-20T11:17:10Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 909.82 | 1,396.84 | +53.53% |
| Average non-vote TPS | 909.82 | 1,396.84 | +53.53% |
| Average slot time (ms) | 215.70 | 216.70 | +0.46% |
| Active validators | 637.00 | 642.00 | +0.78% |
| Delinquent validators | 48.00 | 45.00 | -6.25% |
| Solana TVL | 4,074,361,501.00 | 3,997,529,118.00 | -1.89% |
| SOL price | 59.71 | 57.59 | -3.55% |
| Stablecoin supply | 12,977,520,969.00 | 12,854,509,326.00 | -0.95% |
| 24h DEX volume | 915,496,950.72 | 860,482,504.53 | -6.01% |
| 24h chain fees | 5,224,786.44 | 5,216,147.13 | -0.17% |

### Change over 7d (vs run at 2026-12-14T23:42:36Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,131.57 | 1,396.84 | -34.47% |
| Average non-vote TPS | 2,131.57 | 1,396.84 | -34.47% |
| Average slot time (ms) | 217.10 | 216.70 | -0.18% |
| Active validators | 635.00 | 642.00 | +1.10% |
| Delinquent validators | 47.00 | 45.00 | -4.26% |
| Solana TVL | 3,976,330,795.00 | 3,997,529,118.00 | +0.53% |
| SOL price | 55.59 | 57.59 | +3.60% |
| Stablecoin supply | 13,359,628,497.00 | 12,854,509,326.00 | -3.78% |
| 24h DEX volume | 663,931,111.58 | 860,482,504.53 | +29.60% |
| 24h chain fees | 5,003,719.72 | 5,216,147.13 | +4.25% |

### Change over 30d (vs run at 2026-11-21T22:30:14Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,844.50 | 1,396.84 | -24.27% |
| Average non-vote TPS | 1,844.50 | 1,396.84 | -24.27% |
| Average slot time (ms) | 215.40 | 216.70 | +0.60% |
| Active validators | 661.00 | 642.00 | -2.87% |
| Delinquent validators | 24.00 | 45.00 | +87.50% |
| Solana TVL | 4,634,019,893.00 | 3,997,529,118.00 | -13.74% |
| SOL price | 70.20 | 57.59 | -17.96% |
| Stablecoin supply | 13,256,078,315.00 | 12,854,509,326.00 | -3.03% |
| 24h DEX volume | 1,884,688,072.35 | 860,482,504.53 | -54.34% |
| 24h chain fees | 8,298,729.06 | 5,216,147.13 | -37.15% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 20.7s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
