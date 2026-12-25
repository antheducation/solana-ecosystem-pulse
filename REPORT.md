# Solana Ecosystem Pulse

**Generated:** 2026-12-25T22:15:26Z · **Schema:** `1.0.0` · **Collection time:** 20.9s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $61.60 | +1.74% |
| Market cap | $36.75B | rank #7 |
| Total value locked | $4.11B | +1.54% |
| Stablecoin supply | $12.91B | +1.14% |
| DEX volume (24h) | $1.42B | +13.75% |
| Chain fees / REV (24h) | $5.68M | -11.17% |
| Non-vote TPS (1h avg) | 1,827 | peak 3,082 total |
| Active validators | 637 | 53 delinquent |
| Epoch 1124 | 90.76% complete | 39,903 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 166 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,827.0 average over the last 60 minutes; 1,417.6 in the latest sample.
- **Total TPS:** 1,827.0 average, 3,081.5 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.2 ms average (target 400 ms), worst 1-minute bucket 221.4 ms.
- **Block height:** 463,960,246 at absolute slot 485,960,097.
- **Epoch 1124:** slot 392,097 of 432,000 (90.76% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.497% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 141 ms |
| `solana-rpc.publicnode.com` | yes | 223 ms |
| `api.mainnet.solana.com` | yes | 159 ms |

## Validators & stake

- **637 active** validators, **53 delinquent** (7.68% by count, 0.075% by stake).
- **Total stake:** 416,606,916 SOL ($25.66B); stake rate 65.11% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.18% and top 33 hold 46.57% of active stake.
- **Commission:** median 5.0%, mean 13.77%; 203 validators at 0% and 65 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,203,129 | 4.132% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,288,387 | 3.913% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,112,926 | 2.669% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,463,897 | 2.514% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,881,856 | 2.374% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,248,954 | 2.222% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,931,338 | 2.145% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,139,604 | 1.955% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,743 | 1.670% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,587,477 | 1.582% | 5% |

## Economics

- **SOL:** $61.60 (+1.74% 24h, +5.94% 7d, -12.74% 30d). Market cap $36.75B, 24h volume $2.10B (5.72% of cap). Price source: `coingecko`.
- **TVL:** $4.11B across 370 protocols - rank #3 of 426 chains, 6.72% of all tracked chain TVL. +4.46% over 7d, -55.7% from its ATH.
- **Stablecoins:** $12.91B circulating on Solana (-1.59% 7d) - $3.14 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.42B in 24h, $7.79B over 7d across 161 venues. Volume/TVL turnover 0.344x per day.
- **REV (chain fees):** $5.68M in 24h, $192.70M over 30d. Retained chain revenue $2.21M (38.9% of fees). Annualised fees are 5.64% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,582,125 SOL circulating of 639,857,449 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $906.11M | +1.2% | +3.1% |
| 2 | Kamino Lend | Lending | $865.91M | +0.4% | +0.1% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $776.07M | +1.4% | +8.9% |
| 4 | Raydium AMM | Dexs | $683.55M | +1.1% | +7.2% |
| 5 | Jito Liquid Staking | Liquid Staking | $594.07M | +0.9% | +7.7% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $560.98M | +1.1% | +8.8% |
| 7 | Binance Staked SOL | Liquid Staking | $525.76M | +1.5% | +8.0% |
| 8 | Sentora Curator | Risk Curators | $358.26M | +0.1% | +0.7% |
| 9 | CCIP | Bridge | $318.59M | -0.0% | +3.2% |
| 10 | Jupiter Staked SOL | Liquid Staking | $294.18M | +1.3% | +7.6% |
| 11 | Huma | RWA | $286.66M | +3.7% | +16.1% |
| 12 | PumpSwap | Dexs | $218.03M | +2.4% | +18.5% |

The top five protocols hold 40.3% of Solana's tracked TVL. Summed across all 370 protocols the total is $9.50B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.7% · Lending 20.3% · Dexs 15.8% · Derivatives 6.5% · Risk Curators 5.1% · Bridge 5.0%

### Tokenised assets

$525.92M of tokenised real-world assets and equities are locked on Solana - 5.535% of chain TVL.

- Huma (RWA): $286.66M
- Solstice (Basis Trading): $185.11M
- Ethena USDtb (RWA): $30.30M
- BitFi Basis (Basis Trading): $11.04M
- Unitas USDu (Basis Trading): $6.35M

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

- [SIMD-0385: SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) - updated 2026-12-25
- [SIMD-0433: Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) - updated 2026-12-25
- [SIMD-0791: SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-25
- [SIMD-0792: SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) - updated 2026-12-25
- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-21
- [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) - updated 2026-12-19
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

### Change over 24h (vs run at 2026-12-24T22:16:28Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,722.47 | 1,827.04 | +6.07% |
| Average non-vote TPS | 1,722.47 | 1,827.04 | +6.07% |
| Average slot time (ms) | 216.00 | 216.20 | +0.09% |
| Active validators | 640.00 | 637.00 | -0.47% |
| Delinquent validators | 50.00 | 53.00 | +6.00% |
| Solana TVL | 4,072,937,130.00 | 4,109,792,904.00 | +0.90% |
| SOL price | 60.48 | 61.60 | +1.85% |
| Stablecoin supply | 12,760,499,389.00 | 12,905,738,833.00 | +1.14% |
| 24h DEX volume | 1,244,080,667.71 | 1,415,097,489.10 | +13.75% |
| 24h chain fees | 6,402,646.13 | 5,678,371.93 | -11.31% |

### Change over 7d (vs run at 2026-12-18T21:22:21Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,000.08 | 1,827.04 | -8.65% |
| Average non-vote TPS | 2,000.08 | 1,827.04 | -8.65% |
| Average slot time (ms) | 217.00 | 216.20 | -0.37% |
| Active validators | 640.00 | 637.00 | -0.47% |
| Delinquent validators | 44.00 | 53.00 | +20.45% |
| Solana TVL | 3,960,158,476.00 | 4,109,792,904.00 | +3.78% |
| SOL price | 57.13 | 61.60 | +7.82% |
| Stablecoin supply | 13,102,337,166.00 | 12,905,738,833.00 | -1.50% |
| 24h DEX volume | 1,067,263,875.59 | 1,415,097,489.10 | +32.59% |
| 24h chain fees | 6,127,752.33 | 5,678,371.93 | -7.33% |

### Change over 30d (vs run at 2026-11-25T16:18:44Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,791.23 | 1,827.04 | -34.54% |
| Average non-vote TPS | 2,791.23 | 1,827.04 | -34.54% |
| Average slot time (ms) | 214.80 | 216.20 | +0.65% |
| Active validators | 659.00 | 637.00 | -3.34% |
| Delinquent validators | 28.00 | 53.00 | +89.29% |
| Solana TVL | 4,442,324,165.00 | 4,109,792,904.00 | -7.49% |
| SOL price | 67.77 | 61.60 | -9.10% |
| Stablecoin supply | 13,517,716,588.00 | 12,905,738,833.00 | -4.53% |
| 24h DEX volume | 1,456,787,101.44 | 1,415,097,489.10 | -2.86% |
| 24h chain fees | 7,153,686.50 | 5,678,371.93 | -20.62% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 20.8s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
