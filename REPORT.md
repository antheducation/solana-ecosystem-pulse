# Solana Ecosystem Pulse

**Generated:** 2026-12-04T09:20:35Z · **Schema:** `1.0.0` · **Collection time:** 22.7s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $66.91 | +0.70% |
| Market cap | $39.68B | rank #7 |
| Total value locked | $4.42B | -4.96% |
| Stablecoin supply | $12.17B | -4.90% |
| DEX volume (24h) | $1.89B | +62.19% |
| Chain fees / REV (24h) | $10.56M | +47.99% |
| Non-vote TPS (1h avg) | 1,531 | peak 2,921 total |
| Active validators | 639 | 34 delinquent |
| Epoch 1104 | 91.03% complete | 38,736 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 138 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 5 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Stablecoin supply moved sharply (down 4.9% in 24h) | Stablecoin supply changed -4.9% over the last day, past the 3% alert band. | `threshold` |
| [WARNING] | DEX volume moved sharply (up 62.2% in 24h) | DEX volume changed +62.2% over the last day, past the 40% alert band. | `threshold` |
| [WARNING] | Chain fees moved sharply (up 48.0% in 24h) | Chain fees changed +48.0% over the last day, past the 40% alert band. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 12,171,726,199.00 sits 4.3 sigma below the median of the last 138 runs (15,964,734,473.50, -23.8%). | `zscore` |

## Network performance

- **Non-vote (user) TPS:** 1,531.3 average over the last 60 minutes; 1,175.9 in the latest sample.
- **Total TPS:** 1,531.3 average, 2,921.4 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 214.4 ms average (target 400 ms), worst 1-minute bucket 220.6 ms.
- **Block height:** 455,331,950 at absolute slot 477,321,264.
- **Epoch 1104:** slot 393,264 of 432,000 (91.03% complete).
- **Client:** agave `4.4.2`, feature set `2681577653`. Inflation 3.529% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 70 ms |
| `solana-rpc.publicnode.com` | yes | 45 ms |
| `api.mainnet.solana.com` | yes | 98 ms |

## Validators & stake

- **639 active** validators, **34 delinquent** (5.05% by count, 0.088% by stake).
- **Total stake:** 422,585,461 SOL ($28.28B); stake rate 66.17% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.95% and top 33 hold 46.83% of active stake.
- **Commission:** median 5.0%, mean 13.20%; 212 validators at 0% and 62 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,786,177 | 3.976% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,323,681 | 3.866% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,610,276 | 2.750% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,147,349 | 2.403% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,942,453 | 2.355% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,623,623 | 2.279% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,125,958 | 2.161% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,081,405 | 1.914% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,320 | 1.646% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,745,202 | 1.598% | 5% |

## Economics

- **SOL:** $66.91 (+0.70% 24h, -8.71% 7d, -28.19% 30d). Market cap $39.68B, 24h volume $8.56B (21.58% of cap). Price source: `coingecko`.
- **TVL:** $4.42B across 349 protocols - rank #2 of 426 chains, 7.09% of all tracked chain TVL. -5.16% over 7d, -61.1% from its ATH.
- **Stablecoins:** $12.17B circulating on Solana (-4.10% 7d) - $2.76 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.89B in 24h, $7.85B over 7d across 150 venues. Volume/TVL turnover 0.427x per day.
- **REV (chain fees):** $10.56M in 24h, $243.94M over 30d. Retained chain revenue $3.78M (35.8% of fees). Annualised fees are 9.72% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 592,947,296 SOL circulating of 638,649,770 total (92.84%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Sanctum Validator LSTs | Liquid Staking | $1.14B | -4.2% | -9.8% |
| 2 | Kamino Lend | Lending | $1.07B | -1.0% | -5.2% |
| 3 | Jupiter Lend | Lending | $927.74M | -4.7% | -4.0% |
| 4 | Raydium AMM | Dexs | $743.62M | -1.3% | -6.2% |
| 5 | Jito Liquid Staking | Liquid Staking | $669.52M | -0.8% | -6.7% |
| 6 | Binance Staked SOL | Liquid Staking | $629.23M | -0.7% | -13.8% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $546.51M | -0.1% | -4.1% |
| 8 | Sentora Curator | Risk Curators | $356.11M | -1.1% | -0.2% |
| 9 | Jupiter Staked SOL | Liquid Staking | $325.75M | -9.2% | -12.9% |
| 10 | CCIP | Bridge | $292.95M | -4.9% | +9.0% |
| 11 | OnRe | RWA | $290.94M | -1.4% | +0.3% |
| 12 | Huma | RWA | $275.39M | -4.0% | +13.5% |

The top five protocols hold 41.1% of Solana's tracked TVL. Summed across all 349 protocols the total is $11.07B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 38.6% · Lending 19.6% · Dexs 14.6% · Derivatives 5.5% · RWA 5.2% · Risk Curators 4.2%

### Tokenised assets

$815.80M of tokenised real-world assets and equities are locked on Solana - 7.372% of chain TVL.

- OnRe (RWA): $290.94M
- Huma (RWA): $275.39M
- Solstice (Basis Trading): $187.47M
- JupUSD (Basis Trading): $36.56M
- Solomon USDv (Basis Trading): $9.54M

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

- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-03
- [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) - updated 2026-12-03
- [SIMD-0714: SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Bump picomatch from 2.3.1 to 2.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/679) - updated 2026-12-02
- [Bump js-yaml from 4.1.0 to 4.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/680) - updated 2026-12-02
- [Bump uuid and @actions/core](https://github.com/solana-foundation/solana-improvement-documents/pull/681) - updated 2026-12-02
- [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) - updated 2026-12-01
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-01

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

### Change over 24h (vs run at 2026-12-03T13:59:23Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,198.52 | 1,531.33 | -30.35% |
| Average non-vote TPS | 2,198.52 | 1,531.33 | -30.35% |
| Average slot time (ms) | 214.20 | 214.40 | +0.09% |
| Active validators | 642.00 | 639.00 | -0.47% |
| Delinquent validators | 31.00 | 34.00 | +9.68% |
| Solana TVL | 4,334,752,953.00 | 4,416,213,441.00 | +1.88% |
| SOL price | 65.17 | 66.91 | +2.67% |
| Stablecoin supply | 12,795,384,560.00 | 12,171,726,199.00 | -4.87% |
| 24h DEX volume | 1,163,749,300.96 | 1,887,547,923.67 | +62.20% |
| 24h chain fees | 7,207,513.62 | 10,562,538.03 | +46.55% |

### Change over 7d (vs run at 2026-11-27T15:42:51Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,542.14 | 1,531.33 | -39.76% |
| Average non-vote TPS | 2,542.14 | 1,531.33 | -39.76% |
| Average slot time (ms) | 215.20 | 214.40 | -0.37% |
| Active validators | 654.00 | 639.00 | -2.29% |
| Delinquent validators | 34.00 | 34.00 | +0.00% |
| Solana TVL | 4,676,136,354.00 | 4,416,213,441.00 | -5.56% |
| SOL price | 72.06 | 66.91 | -7.15% |
| Stablecoin supply | 12,691,672,190.00 | 12,171,726,199.00 | -4.10% |
| 24h DEX volume | 870,578,806.17 | 1,887,547,923.67 | +116.82% |
| 24h chain fees | 6,154,381.14 | 10,562,538.03 | +71.63% |

### Change over 30d (vs run at 2026-11-03T22:38:19Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,437.77 | 1,531.33 | -37.18% |
| Average non-vote TPS | 2,437.77 | 1,531.33 | -37.18% |
| Average slot time (ms) | 215.00 | 214.40 | -0.28% |
| Active validators | 666.00 | 639.00 | -4.05% |
| Delinquent validators | 27.00 | 34.00 | +25.93% |
| Solana TVL | 5,464,894,047.00 | 4,416,213,441.00 | -19.19% |
| SOL price | 93.28 | 66.91 | -28.27% |
| Stablecoin supply | 15,373,798,720.00 | 12,171,726,199.00 | -20.83% |
| 24h DEX volume | 1,852,604,853.50 | 1,887,547,923.67 | +1.89% |
| 24h chain fees | 11,209,317.50 | 10,562,538.03 | -5.77% |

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
