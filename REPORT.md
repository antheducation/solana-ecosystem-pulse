# Solana Ecosystem Pulse

**Generated:** 2026-12-03T13:59:23Z · **Schema:** `1.0.0` · **Collection time:** 19.5s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $65.17 | -10.01% |
| Market cap | $38.64B | rank #7 |
| Total value locked | $4.33B | -7.43% |
| Stablecoin supply | $12.80B | -0.44% |
| DEX volume (24h) | $1.16B | -11.46% |
| Chain fees / REV (24h) | $7.21M | -2.76% |
| Non-vote TPS (1h avg) | 2,199 | peak 3,099 total |
| Active validators | 642 | 31 delinquent |
| Epoch 1104 | 15.83% complete | 363,630 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 139 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 4 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | SOL price moved sharply (down 10.0% in 24h) | SOL price changed -10.0% over the last day, past the 8% alert band. | `threshold` |
| [WARNING] | Solana TVL moved sharply (down 7.4% in 24h) | Solana TVL changed -7.4% over the last day, past the 6% alert band. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 12,795,384,560.00 sits 3.5 sigma below the median of the last 139 runs (15,963,602,798.00, -19.8%). | `zscore` |

## Network performance

- **Non-vote (user) TPS:** 2,198.5 average over the last 60 minutes; 1,754.1 in the latest sample.
- **Total TPS:** 2,198.5 average, 3,099.2 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 214.2 ms average (target 400 ms), worst 1-minute bucket 220.6 ms.
- **Block height:** 455,007,445 at absolute slot 476,996,370.
- **Epoch 1104:** slot 68,370 of 432,000 (15.83% complete).
- **Client:** agave `4.4.2`, feature set `2681577653`. Inflation 3.529% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 152 ms |
| `solana-rpc.publicnode.com` | yes | 121 ms |
| `api.mainnet.solana.com` | yes | 110 ms |

## Validators & stake

- **642 active** validators, **31 delinquent** (4.61% by count, 0.075% by stake).
- **Total stake:** 422,585,461 SOL ($27.54B); stake rate 66.17% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.95% and top 33 hold 46.82% of active stake.
- **Commission:** median 5.0%, mean 13.16%; 213 validators at 0% and 62 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,786,177 | 3.975% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,323,681 | 3.866% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,610,276 | 2.750% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,147,349 | 2.403% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,942,453 | 2.355% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,623,623 | 2.279% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,125,958 | 2.161% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,081,405 | 1.914% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,320 | 1.646% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,745,202 | 1.597% | 5% |

## Economics

- **SOL:** $65.17 (-10.01% 24h, -8.09% 7d, -29.91% 30d). Market cap $38.64B, 24h volume $5.87B (15.20% of cap). Price source: `coingecko`.
- **TVL:** $4.33B across 348 protocols - rank #2 of 426 chains, 7.00% of all tracked chain TVL. -5.95% over 7d, -62.6% from its ATH.
- **Stablecoins:** $12.80B circulating on Solana (-4.05% 7d) - $2.95 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.16B in 24h, $7.38B over 7d across 150 venues. Volume/TVL turnover 0.268x per day.
- **REV (chain fees):** $7.21M in 24h, $246.43M over 30d. Retained chain revenue $2.54M (35.2% of fees). Annualised fees are 6.81% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 592,946,180 SOL circulating of 638,650,155 total (92.84%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Sanctum Validator LSTs | Liquid Staking | $1.11B | -12.9% | -11.9% |
| 2 | Kamino Lend | Lending | $1.04B | -5.5% | -6.0% |
| 3 | Jupiter Lend | Lending | $942.76M | -6.7% | -0.3% |
| 4 | Raydium AMM | Dexs | $723.70M | -8.0% | -8.0% |
| 5 | Jito Liquid Staking | Liquid Staking | $631.62M | -13.2% | -11.0% |
| 6 | Binance Staked SOL | Liquid Staking | $595.65M | -12.8% | -17.7% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $522.24M | -10.1% | -8.6% |
| 8 | Sentora Curator | Risk Curators | $359.62M | -0.1% | +0.8% |
| 9 | Jupiter Staked SOL | Liquid Staking | $343.33M | -9.4% | -7.7% |
| 10 | CCIP | Bridge | $303.50M | -0.5% | +13.3% |
| 11 | OnRe | RWA | $293.14M | -0.9% | +1.1% |
| 12 | Huma | RWA | $283.84M | -0.0% | +25.1% |

The top five protocols hold 41.0% of Solana's tracked TVL. Summed across all 348 protocols the total is $10.84B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 38.0% · Lending 19.9% · Dexs 14.6% · RWA 5.4% · Derivatives 5.3% · Risk Curators 4.4%

### Tokenised assets

$826.16M of tokenised real-world assets and equities are locked on Solana - 7.619% of chain TVL.

- OnRe (RWA): $293.14M
- Huma (RWA): $283.84M
- Solstice (Basis Trading): $187.41M
- JupUSD (Basis Trading): $36.92M
- Solomon USDv (Basis Trading): $9.08M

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

- [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) - updated 2026-12-03
- [SIMD-0676: SIMD-0676: On-Chain Epoch Stakes](https://github.com/solana-foundation/solana-improvement-documents/pull/676) - updated 2026-12-02
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-02
- [SIMD-0714: SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Bump picomatch from 2.3.1 to 2.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/679) - updated 2026-12-02
- [Bump js-yaml from 4.1.0 to 4.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/680) - updated 2026-12-02
- [Bump uuid and @actions/core](https://github.com/solana-foundation/solana-improvement-documents/pull/681) - updated 2026-12-02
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

### Change over 24h (vs run at 2026-12-02T09:36:20Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,609.06 | 2,198.52 | +36.63% |
| Average non-vote TPS | 1,609.05 | 2,198.52 | +36.63% |
| Average slot time (ms) | 205.70 | 214.20 | +4.13% |
| Active validators | 645.00 | 642.00 | -0.47% |
| Delinquent validators | 28.00 | 31.00 | +10.71% |
| Solana TVL | 4,692,638,677.00 | 4,334,752,953.00 | -7.63% |
| SOL price | 72.53 | 65.17 | -10.15% |
| Stablecoin supply | 12,852,487,612.00 | 12,795,384,560.00 | -0.44% |
| 24h DEX volume | 1,285,849,267.34 | 1,163,749,300.96 | -9.50% |
| 24h chain fees | 7,120,895.31 | 7,207,513.62 | +1.22% |

### Change over 7d (vs run at 2026-11-26T15:54:33Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,996.59 | 2,198.52 | +10.11% |
| Average non-vote TPS | 1,996.59 | 2,198.52 | +10.11% |
| Average slot time (ms) | 216.00 | 214.20 | -0.83% |
| Active validators | 657.00 | 642.00 | -2.28% |
| Delinquent validators | 31.00 | 31.00 | +0.00% |
| Solana TVL | 4,618,435,898.00 | 4,334,752,953.00 | -6.14% |
| SOL price | 70.91 | 65.17 | -8.09% |
| Stablecoin supply | 13,335,197,886.00 | 12,795,384,560.00 | -4.05% |
| 24h DEX volume | 1,511,024,370.80 | 1,163,749,300.96 | -22.98% |
| 24h chain fees | 7,477,459.91 | 7,207,513.62 | -3.61% |

### Change over 30d (vs run at 2026-11-03T22:38:19Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,437.77 | 2,198.52 | -9.81% |
| Average non-vote TPS | 2,437.77 | 2,198.52 | -9.81% |
| Average slot time (ms) | 215.00 | 214.20 | -0.37% |
| Active validators | 666.00 | 642.00 | -3.60% |
| Delinquent validators | 27.00 | 31.00 | +14.81% |
| Solana TVL | 5,464,894,047.00 | 4,334,752,953.00 | -20.68% |
| SOL price | 93.28 | 65.17 | -30.14% |
| Stablecoin supply | 15,373,798,720.00 | 12,795,384,560.00 | -16.77% |
| 24h DEX volume | 1,852,604,853.50 | 1,163,749,300.96 | -37.18% |
| 24h chain fees | 11,209,317.50 | 7,207,513.62 | -35.70% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 19.5s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
