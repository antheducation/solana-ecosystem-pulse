# Solana Ecosystem Pulse

**Generated:** 2026-11-30T17:36:04Z · **Schema:** `1.0.0` · **Collection time:** 22.8s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $70.95 | -1.29% |
| Market cap | $42.04B | rank #7 |
| Total value locked | $4.59B | +0.35% |
| Stablecoin supply | $12.89B | -2.44% |
| DEX volume (24h) | $955.00M | +18.40% |
| Chain fees / REV (24h) | $5.82M | +6.08% |
| Non-vote TPS (1h avg) | 2,775 | peak 4,275 total |
| Active validators | 650 | 23 delinquent |
| Epoch 1101 | 50.04% complete | 215,842 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 138 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 2 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 17: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 12,885,247,542.00 sits 3.5 sigma below the median of the last 138 runs (15,964,734,473.50, -19.3%). | `zscore` |

## Network performance

- **Non-vote (user) TPS:** 2,774.9 average over the last 60 minutes; 1,792.5 in the latest sample.
- **Total TPS:** 2,774.9 average, 4,274.9 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 214.8 ms average (target 400 ms), worst 1-minute bucket 221.4 ms.
- **Block height:** 453,860,289 at absolute slot 475,848,158.
- **Epoch 1101:** slot 216,158 of 432,000 (50.04% complete).
- **Client:** agave `4.4.2`, feature set `2681577653`. Inflation 3.533% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 170 ms |
| `solana-rpc.publicnode.com` | yes | 27 ms |
| `api.mainnet.solana.com` | yes | 45 ms |

## Validators & stake

- **650 active** validators, **23 delinquent** (3.42% by count, 0.104% by stake).
- **Total stake:** 424,590,317 SOL ($30.12B); stake rate 66.50% of total supply.
- **Concentration:** Nakamoto coefficient **17**; top 10 hold 25.08% and top 33 hold 46.74% of active stake.
- **Commission:** median 5.0%, mean 13.24%; 214 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 17,113,555 | 4.035% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 15,968,005 | 3.765% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 12,444,055 | 2.934% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,242,632 | 2.415% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,942,748 | 2.344% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,665,748 | 2.279% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,227,821 | 2.176% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,053,542 | 1.899% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,974,931 | 1.644% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,742,340 | 1.590% | 5% |

## Economics

- **SOL:** $70.95 (-1.29% 24h, -4.77% 7d, -25.97% 30d). Market cap $42.04B, 24h volume $2.07B (4.93% of cap). Price source: `coingecko`.
- **TVL:** $4.59B across 345 protocols - rank #2 of 426 chains, 6.86% of all tracked chain TVL. -1.22% over 7d, -61.4% from its ATH.
- **Stablecoins:** $12.89B circulating on Solana (-3.89% 7d) - $2.81 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $955.00M in 24h, $8.44B over 7d across 147 venues. Volume/TVL turnover 0.208x per day.
- **REV (chain fees):** $5.82M in 24h, $252.90M over 30d. Retained chain revenue $2.01M (34.6% of fees). Annualised fees are 5.05% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 592,540,464 SOL circulating of 638,467,998 total (92.81%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Sanctum Validator LSTs | Liquid Staking | $1.25B | -2.1% | -3.6% |
| 2 | Kamino Lend | Lending | $1.11B | -1.9% | -2.2% |
| 3 | Jupiter Lend | Lending | $954.07M | -0.6% | -0.5% |
| 4 | Raydium AMM | Dexs | $773.88M | +0.2% | -1.4% |
| 5 | Binance Staked SOL | Liquid Staking | $727.88M | -1.9% | +0.2% |
| 6 | Jito Liquid Staking | Liquid Staking | $713.32M | -1.9% | +0.5% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $573.63M | +0.3% | +0.5% |
| 8 | Jupiter Staked SOL | Liquid Staking | $373.87M | -2.1% | +3.1% |
| 9 | Sentora Curator | Risk Curators | $359.36M | -0.5% | +1.7% |
| 10 | OnRe | RWA | $292.51M | -0.1% | +1.7% |
| 11 | Forward Industries SOL | Liquid Staking | $278.15M | -2.1% | +0.3% |
| 12 | CCIP | Bridge | $276.57M | +0.3% | +3.6% |

The top five protocols hold 41.3% of Solana's tracked TVL. Summed across all 345 protocols the total is $11.66B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 40.0% · Lending 19.3% · Dexs 14.4% · Derivatives 5.4% · RWA 4.5% · Risk Curators 4.2%

### Tokenised assets

$787.93M of tokenised real-world assets and equities are locked on Solana - 6.755% of chain TVL.

- OnRe (RWA): $292.51M
- Huma (RWA): $229.48M
- Solstice (Basis Trading): $200.62M
- JupUSD (Basis Trading): $40.50M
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

- [SIMD-0326: Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-11-30
- [SIMD-0083: amend SIMD-0083: Update feature identifier in relax entry constraints proposal](https://github.com/solana-foundation/solana-improvement-documents/pull/691) - updated 2026-11-30
- [SIMD-0741: SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-11-30
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-11-30
- [SIMD-0674: VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - updated 2026-11-30
- [SIMD-0645: SIMD-0645: SVM JIT intrinsics sol_multi3](https://github.com/solana-foundation/solana-improvement-documents/pull/645) - updated 2026-11-30
- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-11-30
- [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) - updated 2026-11-29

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

### Change over 24h (vs run at 2026-11-29T14:39:45Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,574.53 | 2,774.92 | +76.24% |
| Average non-vote TPS | 1,574.53 | 2,774.92 | +76.24% |
| Average slot time (ms) | 214.50 | 214.80 | +0.14% |
| Active validators | 651.00 | 650.00 | -0.15% |
| Delinquent validators | 19.00 | 23.00 | +21.05% |
| Solana TVL | 4,574,288,418.00 | 4,587,929,760.00 | +0.30% |
| SOL price | 71.93 | 70.95 | -1.36% |
| Stablecoin supply | 13,208,359,934.00 | 12,885,247,542.00 | -2.45% |
| 24h DEX volume | 806,617,725.78 | 955,000,583.16 | +18.40% |
| 24h chain fees | 5,486,309.60 | 5,815,225.66 | +6.00% |

### Change over 7d (vs run at 2026-11-23T16:40:16Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,781.90 | 2,774.92 | -0.25% |
| Average non-vote TPS | 2,781.90 | 2,774.92 | -0.25% |
| Average slot time (ms) | 215.10 | 214.80 | -0.14% |
| Active validators | 659.00 | 650.00 | -1.37% |
| Delinquent validators | 26.00 | 23.00 | -11.54% |
| Solana TVL | 4,802,924,182.00 | 4,587,929,760.00 | -4.48% |
| SOL price | 74.68 | 70.95 | -4.99% |
| Stablecoin supply | 13,408,007,454.00 | 12,885,247,542.00 | -3.90% |
| 24h DEX volume | 975,738,121.97 | 955,000,583.16 | -2.13% |
| 24h chain fees | 5,919,028.93 | 5,815,225.66 | -1.75% |

### Change over 30d (vs run at 2026-10-31T20:43:49Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,655.68 | 2,774.92 | +67.60% |
| Average non-vote TPS | 1,655.68 | 2,774.92 | +67.60% |
| Average slot time (ms) | 214.00 | 214.80 | +0.37% |
| Active validators | 665.00 | 650.00 | -2.26% |
| Delinquent validators | 27.00 | 23.00 | -14.81% |
| Solana TVL | 5,449,917,859.00 | 4,587,929,760.00 | -15.82% |
| SOL price | 95.56 | 70.95 | -25.75% |
| Stablecoin supply | 15,493,312,766.00 | 12,885,247,542.00 | -16.83% |
| 24h DEX volume | 2,117,396,479.19 | 955,000,583.16 | -54.90% |
| 24h chain fees | 11,233,221.43 | 5,815,225.66 | -48.23% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 22.7s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
