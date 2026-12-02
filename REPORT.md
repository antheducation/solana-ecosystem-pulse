# Solana Ecosystem Pulse

**Generated:** 2026-12-02T09:36:20Z · **Schema:** `1.0.0` · **Collection time:** 49.6s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $72.53 | -1.48% |
| Market cap | $42.99B | rank #7 |
| Total value locked | $4.69B | +0.58% |
| Stablecoin supply | $12.85B | +0.15% |
| DEX volume (24h) | $1.29B | +3.79% |
| Chain fees / REV (24h) | $7.12M | +3.38% |
| Non-vote TPS (1h avg) | 1,609 | peak 10,587 total |
| Active validators | 645 | 28 delinquent |
| Epoch 1103 | 5.65% complete | 407,602 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 139 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 2 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 12,852,487,612.00 sits 3.4 sigma below the median of the last 139 runs (15,963,602,798.00, -19.5%). | `zscore` |
| [INFO] | Throughput spike inside the sample window | Peak TPS 10,587 is 6.6x the window average (1,609) - a burst, not a steady load. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,609.0 average over the last 60 minutes; 1,970.0 in the latest sample.
- **Total TPS:** 1,609.1 average, 10,586.5 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 205.7 ms average (target 400 ms), worst 1-minute bucket 219.0 ms.
- **Block height:** 454,531,916 at absolute slot 476,520,398.
- **Epoch 1103:** slot 24,398 of 432,000 (5.65% complete).
- **Client:** agave `4.4.2`, feature set `2681577653`. Inflation 3.530% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 786 ms |
| `solana-rpc.publicnode.com` | yes | 139 ms |
| `api.mainnet.solana.com` | yes | 1284 ms |

## Validators & stake

- **645 active** validators, **28 delinquent** (4.16% by count, 0.062% by stake).
- **Total stake:** 424,455,995 SOL ($30.79B); stake rate 66.47% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.80% and top 33 hold 46.58% of active stake.
- **Commission:** median 5.0%, mean 13.12%; 214 validators at 0% and 62 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,834,059 | 3.968% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,049,455 | 3.784% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,641,380 | 2.744% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,145,838 | 2.392% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,932,152 | 2.341% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,623,223 | 2.269% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,175,403 | 2.163% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,077,603 | 1.904% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,977,214 | 1.645% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,744,355 | 1.590% | 5% |

## Economics

- **SOL:** $72.53 (-1.48% 24h, +6.60% 7d, -23.31% 30d). Market cap $42.99B, 24h volume $2.18B (5.07% of cap). Price source: `coingecko`.
- **TVL:** $4.69B across 348 protocols - rank #2 of 426 chains, 6.92% of all tracked chain TVL. +3.17% over 7d, -59.7% from its ATH.
- **Stablecoins:** $12.85B circulating on Solana (-4.93% 7d) - $2.74 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.29B in 24h, $7.13B over 7d across 149 venues. Volume/TVL turnover 0.274x per day.
- **REV (chain fees):** $7.12M in 24h, $248.55M over 30d. Retained chain revenue $2.65M (37.3% of fees). Annualised fees are 6.05% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 592,650,547 SOL circulating of 638,589,541 total (92.81%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Sanctum Validator LSTs | Liquid Staking | $1.29B | -0.1% | +0.1% |
| 2 | Kamino Lend | Lending | $1.11B | -1.5% | +0.9% |
| 3 | Jupiter Lend | Lending | $1.01B | +2.2% | +7.4% |
| 4 | Raydium AMM | Dexs | $791.60M | -0.4% | +2.9% |
| 5 | Jito Liquid Staking | Liquid Staking | $736.68M | -0.2% | +4.8% |
| 6 | Binance Staked SOL | Liquid Staking | $694.20M | -0.6% | -2.9% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $587.01M | -0.3% | +4.0% |
| 8 | Jupiter Staked SOL | Liquid Staking | $384.93M | +0.1% | +5.5% |
| 9 | Sentora Curator | Risk Curators | $359.38M | +0.2% | +1.2% |
| 10 | CCIP | Bridge | $305.10M | +3.8% | +14.2% |
| 11 | OnRe | RWA | $295.91M | +1.1% | +2.1% |
| 12 | Forward Industries SOL | Liquid Staking | $288.88M | +0.3% | +5.4% |

The top five protocols hold 41.3% of Solana's tracked TVL. Summed across all 348 protocols the total is $11.95B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 39.9% · Lending 19.3% · Dexs 14.4% · Derivatives 5.4% · RWA 4.9% · Risk Curators 4.1%

### Tokenised assets

$830.87M of tokenised real-world assets and equities are locked on Solana - 6.954% of chain TVL.

- OnRe (RWA): $295.91M
- Huma (RWA): $283.78M
- Solstice (Basis Trading): $187.43M
- JupUSD (Basis Trading): $38.79M
- Solomon USDv (Basis Trading): $8.87M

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

- [SIMD-0676: SIMD-0676: On-Chain Epoch Stakes](https://github.com/solana-foundation/solana-improvement-documents/pull/676) - updated 2026-12-02
- [Bump picomatch from 2.3.1 to 2.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/679) - updated 2026-12-02
- [Bump js-yaml from 4.1.0 to 4.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/680) - updated 2026-12-02
- [Bump uuid and @actions/core](https://github.com/solana-foundation/solana-improvement-documents/pull/681) - updated 2026-12-02
- [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) - updated 2026-12-01
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-01
- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-01
- [SIMD-0326: Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-11-30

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

### Change over 24h (vs run at 2026-12-01T07:59:36Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,111.05 | 1,609.06 | +44.82% |
| Average non-vote TPS | 1,111.05 | 1,609.05 | +44.82% |
| Average slot time (ms) | 214.10 | 205.70 | -3.92% |
| Active validators | 648.00 | 645.00 | -0.46% |
| Delinquent validators | 25.00 | 28.00 | +12.00% |
| Solana TVL | 4,697,394,447.00 | 4,692,638,677.00 | -0.10% |
| SOL price | 73.01 | 72.53 | -0.66% |
| Stablecoin supply | 12,864,235,035.00 | 12,852,487,612.00 | -0.09% |
| 24h DEX volume | 1,082,846,669.74 | 1,285,849,267.34 | +18.75% |
| 24h chain fees | 6,632,324.15 | 7,120,895.31 | +7.37% |

### Change over 7d (vs run at 2026-11-25T16:18:44Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,791.23 | 1,609.06 | -42.35% |
| Average non-vote TPS | 2,791.23 | 1,609.05 | -42.35% |
| Average slot time (ms) | 214.80 | 205.70 | -4.24% |
| Active validators | 659.00 | 645.00 | -2.12% |
| Delinquent validators | 28.00 | 28.00 | +0.00% |
| Solana TVL | 4,442,324,165.00 | 4,692,638,677.00 | +5.63% |
| SOL price | 67.77 | 72.53 | +7.02% |
| Stablecoin supply | 13,517,716,588.00 | 12,852,487,612.00 | -4.92% |
| 24h DEX volume | 1,456,787,101.44 | 1,285,849,267.34 | -11.73% |
| 24h chain fees | 7,153,686.50 | 7,120,895.31 | -0.46% |

### Change over 30d (vs run at 2026-11-02T13:58:36Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,735.94 | 1,609.06 | -7.31% |
| Average non-vote TPS | 1,735.94 | 1,609.05 | -7.31% |
| Average slot time (ms) | 215.10 | 205.70 | -4.37% |
| Active validators | 666.00 | 645.00 | -3.15% |
| Delinquent validators | 28.00 | 28.00 | +0.00% |
| Solana TVL | 5,468,197,763.00 | 4,692,638,677.00 | -14.18% |
| SOL price | 94.34 | 72.53 | -23.12% |
| Stablecoin supply | 15,442,364,185.00 | 12,852,487,612.00 | -16.77% |
| 24h DEX volume | 905,602,298.19 | 1,285,849,267.34 | +41.99% |
| 24h chain fees | 8,395,340.05 | 7,120,895.31 | -15.18% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 49.6s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
