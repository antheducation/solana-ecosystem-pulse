# Solana Ecosystem Pulse

**Generated:** 2026-11-29T14:39:45Z · **Schema:** `1.0.0` · **Collection time:** 22.9s · **Sources OK:** 38/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $71.93 | +1.87% |
| Market cap | $42.59B | rank #7 |
| Total value locked | $4.57B | -1.40% |
| Stablecoin supply | $13.21B | -1.35% |
| DEX volume (24h) | $806.62M | -21.80% |
| Chain fees / REV (24h) | $5.49M | -5.03% |
| Non-vote TPS (1h avg) | 1,575 | peak 2,270 total |
| Active validators | 651 | 19 delinquent |
| Epoch 1100 | 45.15% complete | 236,959 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 137 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 2 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 13,208,359,934.00 sits 3.1 sigma below the median of the last 137 runs (15,965,866,149.00, -17.3%). | `zscore` |

## Network performance

- **Non-vote (user) TPS:** 1,574.5 average over the last 60 minutes; 1,701.2 in the latest sample.
- **Total TPS:** 1,574.5 average, 2,270.4 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 214.5 ms average (target 400 ms), worst 1-minute bucket 221.4 ms.
- **Block height:** 453,407,364 at absolute slot 475,395,041.
- **Epoch 1100:** slot 195,041 of 432,000 (45.15% complete).
- **Client:** agave `4.4.2`, feature set `2681577653`. Inflation 3.535% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 157 ms |
| `solana-rpc.publicnode.com` | yes | 31 ms |
| `api.mainnet.solana.com` | yes | 58 ms |

## Validators & stake

- **651 active** validators, **19 delinquent** (2.84% by count, 0.041% by stake).
- **Total stake:** 424,119,684 SOL ($30.51B); stake rate 66.43% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.93% and top 33 hold 46.60% of active stake.
- **Commission:** median 5.0%, mean 12.91%; 216 validators at 0% and 61 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,823,496 | 3.968% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 15,950,856 | 3.762% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 12,438,404 | 2.934% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,241,092 | 2.416% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,932,550 | 2.343% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,634,649 | 2.273% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,309,263 | 2.196% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,050,098 | 1.899% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,973,945 | 1.645% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,347,251 | 1.497% | 5% |

## Economics

- **SOL:** $71.93 (+1.87% 24h, +2.76% 7d, -24.29% 30d). Market cap $42.59B, 24h volume $1.66B (3.90% of cap). Price source: `coingecko`.
- **TVL:** $4.57B across 345 protocols - rank #3 of 426 chains, 6.80% of all tracked chain TVL. -1.05% over 7d, -61.6% from its ATH.
- **Stablecoins:** $13.21B circulating on Solana (-1.17% 7d) - $2.89 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $806.62M in 24h, $8.46B over 7d across 147 venues. Volume/TVL turnover 0.176x per day.
- **REV (chain fees):** $5.49M in 24h, $258.05M over 30d. Retained chain revenue $1.94M (35.3% of fees). Annualised fees are 4.70% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 592,485,478 SOL circulating of 638,407,231 total (92.81%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Sanctum Validator LSTs | Liquid Staking | $1.25B | +0.5% | -3.3% |
| 2 | Kamino Lend | Lending | $1.12B | -0.4% | -1.2% |
| 3 | Jupiter Lend | Lending | $947.38M | -0.2% | -0.7% |
| 4 | Raydium AMM | Dexs | $772.55M | -0.1% | -1.0% |
| 5 | Binance Staked SOL | Liquid Staking | $736.05M | +1.9% | +1.8% |
| 6 | Jito Liquid Staking | Liquid Staking | $711.63M | +0.6% | -0.0% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $567.44M | +1.1% | -0.1% |
| 8 | Jupiter Staked SOL | Liquid Staking | $373.13M | +0.8% | +3.2% |
| 9 | Sentora Curator | Risk Curators | $360.80M | +0.4% | +1.3% |
| 10 | OnRe | RWA | $292.64M | +0.1% | +1.8% |
| 11 | Forward Industries SOL | Liquid Staking | $277.65M | +0.2% | +0.4% |
| 12 | CCIP | Bridge | $275.73M | -0.0% | +3.1% |

The top five protocols hold 41.5% of Solana's tracked TVL. Summed across all 345 protocols the total is $11.65B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 40.1% · Lending 19.3% · Dexs 14.4% · Derivatives 5.4% · RWA 4.5% · Risk Curators 4.3%

### Tokenised assets

$785.65M of tokenised real-world assets and equities are locked on Solana - 6.742% of chain TVL.

- OnRe (RWA): $292.64M
- Huma (RWA): $226.57M
- Solstice (Basis Trading): $201.10M
- JupUSD (Basis Trading): $40.49M
- Solomon USDv (Basis Trading): $8.78M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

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

### Change over 24h (vs run at 2026-11-28T14:38:47Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,477.27 | 1,574.53 | +6.58% |
| Average non-vote TPS | 1,477.27 | 1,574.53 | +6.58% |
| Average slot time (ms) | 212.80 | 214.50 | +0.80% |
| Active validators | 653.00 | 651.00 | -0.31% |
| Delinquent validators | 12.00 | 19.00 | +58.33% |
| Solana TVL | 4,583,323,748.00 | 4,574,288,418.00 | -0.20% |
| SOL price | 70.58 | 71.93 | +1.91% |
| Stablecoin supply | 13,387,896,130.00 | 13,208,359,934.00 | -1.34% |
| 24h DEX volume | 1,031,504,044.38 | 806,617,725.78 | -21.80% |
| 24h chain fees | 5,583,174.67 | 5,486,309.60 | -1.73% |

### Change over 7d (vs run at 2026-11-22T13:41:14Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,279.20 | 1,574.53 | +23.09% |
| Average non-vote TPS | 1,279.20 | 1,574.53 | +23.09% |
| Average slot time (ms) | 215.20 | 214.50 | -0.33% |
| Active validators | 661.00 | 651.00 | -1.51% |
| Delinquent validators | 24.00 | 19.00 | -20.83% |
| Solana TVL | 4,650,170,865.00 | 4,574,288,418.00 | -1.63% |
| SOL price | 70.12 | 71.93 | +2.58% |
| Stablecoin supply | 13,366,255,308.00 | 13,208,359,934.00 | -1.18% |
| 24h DEX volume | 1,345,931,988.87 | 806,617,725.78 | -40.07% |
| 24h chain fees | 7,568,696.38 | 5,486,309.60 | -27.51% |

### Change over 30d (vs run at 2026-10-30T21:44:22Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,609.94 | 1,574.53 | -2.20% |
| Average non-vote TPS | 1,609.94 | 1,574.53 | -2.20% |
| Average slot time (ms) | 214.70 | 214.50 | -0.09% |
| Active validators | 666.00 | 651.00 | -2.25% |
| Delinquent validators | 25.00 | 19.00 | -24.00% |
| Solana TVL | 5,346,984,781.00 | 4,574,288,418.00 | -14.45% |
| SOL price | 95.38 | 71.93 | -24.59% |
| Stablecoin supply | 15,450,891,906.00 | 13,208,359,934.00 | -14.51% |
| 24h DEX volume | 2,295,364,281.70 | 806,617,725.78 | -64.86% |
| 24h chain fees | 12,329,690.27 | 5,486,309.60 | -55.50% |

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

This run made 41 HTTP calls (38 succeeded, 3 failed) in 22.8s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)
- `github:agave_releases` - HTTP 403 (1 attempts)
- `github:simd_prs` - HTTP 403 (1 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
