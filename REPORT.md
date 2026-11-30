# Solana Ecosystem Pulse

**Generated:** 2026-11-30T04:48:05Z · **Schema:** `1.0.0` · **Collection time:** 15.7s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $71.90 | +2.25% |
| Market cap | $42.60B | rank #7 |
| Total value locked | $4.62B | +1.12% |
| Stablecoin supply | $12.89B | -2.44% |
| DEX volume (24h) | $862.41M | +6.92% |
| Chain fees / REV (24h) | $5.45M | -0.40% |
| Non-vote TPS (1h avg) | 1,385 | peak 1,972 total |
| Active validators | 653 | 20 delinquent |
| Epoch 1101 | 0.23% complete | 431,009 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 137 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 2 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,385; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 17: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 12,885,815,555.00 sits 3.5 sigma below the median of the last 137 runs (15,965,866,149.00, -19.3%). | `zscore` |

## Network performance

- **Non-vote (user) TPS:** 1,384.9 average over the last 60 minutes; 1,095.8 in the latest sample.
- **Total TPS:** 1,384.9 average, 1,972.4 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 213.5 ms average (target 400 ms), worst 1-minute bucket 219.0 ms.
- **Block height:** 453,645,246 at absolute slot 475,632,991.
- **Epoch 1101:** slot 991 of 432,000 (0.23% complete).
- **Client:** agave `4.4.2`, feature set `2681577653`. Inflation 3.533% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 83 ms |
| `solana-rpc.publicnode.com` | yes | 68 ms |
| `api.mainnet.solana.com` | yes | 167 ms |

## Validators & stake

- **653 active** validators, **20 delinquent** (2.97% by count, 0.046% by stake).
- **Total stake:** 424,590,317 SOL ($30.53B); stake rate 66.50% of total supply.
- **Concentration:** Nakamoto coefficient **17**; top 10 hold 25.07% and top 33 hold 46.72% of active stake.
- **Commission:** median 5.0%, mean 13.02%; 218 validators at 0% and 62 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 17,113,555 | 4.032% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 15,968,005 | 3.763% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 12,444,055 | 2.932% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,242,632 | 2.413% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,942,748 | 2.343% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,665,748 | 2.278% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,227,821 | 2.174% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,053,542 | 1.898% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,974,931 | 1.644% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,742,340 | 1.589% | 5% |

## Economics

- **SOL:** $71.90 (+2.25% 24h, +0.82% 7d, -25.19% 30d). Market cap $42.60B, 24h volume $2.36B (5.55% of cap). Price source: `coingecko`.
- **TVL:** $4.62B across 345 protocols - rank #3 of 426 chains, 6.76% of all tracked chain TVL. -0.32% over 7d, -61.1% from its ATH.
- **Stablecoins:** $12.89B circulating on Solana (-3.89% 7d) - $2.79 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $862.41M in 24h, $8.02B over 7d across 147 venues. Volume/TVL turnover 0.187x per day.
- **REV (chain fees):** $5.45M in 24h, $249.75M over 30d. Retained chain revenue $1.92M (35.2% of fees). Annualised fees are 4.67% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 592,540,809 SOL circulating of 638,468,202 total (92.81%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Sanctum Validator LSTs | Liquid Staking | $1.28B | +2.3% | -1.9% |
| 2 | Kamino Lend | Lending | $1.12B | -0.5% | -1.9% |
| 3 | Jupiter Lend | Lending | $959.57M | +1.1% | +0.1% |
| 4 | Raydium AMM | Dexs | $785.75M | +1.4% | +0.1% |
| 5 | Binance Staked SOL | Liquid Staking | $738.69M | +1.9% | +1.6% |
| 6 | Jito Liquid Staking | Liquid Staking | $725.56M | +2.4% | +2.2% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $574.44M | +2.1% | +0.6% |
| 8 | Jupiter Staked SOL | Liquid Staking | $379.98M | +2.4% | +4.8% |
| 9 | Sentora Curator | Risk Curators | $359.14M | -0.2% | +1.6% |
| 10 | OnRe | RWA | $292.62M | +0.0% | +1.8% |
| 11 | Forward Industries SOL | Liquid Staking | $282.83M | +2.0% | +2.0% |
| 12 | CCIP | Bridge | $276.56M | +0.3% | +3.6% |

The top five protocols hold 41.4% of Solana's tracked TVL. Summed across all 345 protocols the total is $11.78B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 40.3% · Lending 19.2% · Dexs 14.5% · Derivatives 5.4% · RWA 4.5% · Risk Curators 4.2%

### Tokenised assets

$786.54M of tokenised real-world assets and equities are locked on Solana - 6.678% of chain TVL.

- OnRe (RWA): $292.62M
- Huma (RWA): $227.49M
- Solstice (Basis Trading): $201.07M
- JupUSD (Basis Trading): $40.48M
- Solomon USDv (Basis Trading): $8.80M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

### Validator client releases (Agave)

| Tag | Published | Channel |
|---|---|---|
| [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | 2026-11-27 | stable |
| [v4.4.2](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | 2026-11-27 | stable |
| [v4.5.0-rc.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) | 2026-11-25 | pre-release |
| [v5.0.0-alpha.1](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.1) | 2026-11-19 | pre-release |
| [v4.5.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-beta.0) | 2026-11-06 | pre-release |

### Open SIMD proposals (live from the SIMD repository)

- [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) - updated 2026-11-29
- [SIMD-0709: SIMD-0709: Process for SIMDs that add cryptographic syscalls](https://github.com/solana-foundation/solana-improvement-documents/pull/709) - updated 2026-11-26
- [template: encourage authors to drill into details](https://github.com/solana-foundation/solana-improvement-documents/pull/737) - updated 2026-11-25
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-11-25
- [SIMD-0646: SIMD-0646: Disable legacy and v0 transaction formats](https://github.com/solana-foundation/solana-improvement-documents/pull/646) - updated 2026-11-25
- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-11-24
- [rewards: Use live block commission collector](https://github.com/solana-foundation/solana-improvement-documents/pull/700) - updated 2026-11-24
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-11-24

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

### Change over 24h (vs run at 2026-11-29T04:14:25Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,281.49 | 1,384.92 | +8.07% |
| Average non-vote TPS | 1,281.49 | 1,384.92 | +8.07% |
| Average slot time (ms) | 213.20 | 213.50 | +0.14% |
| Active validators | 651.00 | 653.00 | +0.31% |
| Delinquent validators | 19.00 | 20.00 | +5.26% |
| Solana TVL | 4,577,259,320.00 | 4,620,450,300.00 | +0.94% |
| SOL price | 70.28 | 71.90 | +2.31% |
| Stablecoin supply | 13,207,932,999.00 | 12,885,815,555.00 | -2.44% |
| 24h DEX volume | 1,011,052,010.78 | 862,408,213.16 | -14.70% |
| 24h chain fees | 5,519,571.68 | 5,446,151.67 | -1.33% |

### Change over 7d (vs run at 2026-11-23T04:22:19Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,592.63 | 1,384.92 | -13.04% |
| Average non-vote TPS | 1,592.63 | 1,384.92 | -13.04% |
| Average slot time (ms) | 215.20 | 213.50 | -0.79% |
| Active validators | 662.00 | 653.00 | -1.36% |
| Delinquent validators | 23.00 | 20.00 | -13.04% |
| Solana TVL | 4,633,186,578.00 | 4,620,450,300.00 | -0.27% |
| SOL price | 71.26 | 71.90 | +0.90% |
| Stablecoin supply | 13,406,423,988.00 | 12,885,815,555.00 | -3.88% |
| 24h DEX volume | 1,186,396,653.97 | 862,408,213.16 | -27.31% |
| 24h chain fees | 6,008,758.23 | 5,446,151.67 | -9.36% |

### Change over 30d (vs run at 2026-10-30T21:44:22Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,609.94 | 1,384.92 | -13.98% |
| Average non-vote TPS | 1,609.94 | 1,384.92 | -13.98% |
| Average slot time (ms) | 214.70 | 213.50 | -0.56% |
| Active validators | 666.00 | 653.00 | -1.95% |
| Delinquent validators | 25.00 | 20.00 | -20.00% |
| Solana TVL | 5,346,984,781.00 | 4,620,450,300.00 | -13.59% |
| SOL price | 95.38 | 71.90 | -24.62% |
| Stablecoin supply | 15,450,891,906.00 | 12,885,815,555.00 | -16.60% |
| 24h DEX volume | 2,295,364,281.70 | 862,408,213.16 | -62.43% |
| 24h chain fees | 12,329,690.27 | 5,446,151.67 | -55.83% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 15.6s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
