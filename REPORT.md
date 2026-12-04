# Solana Ecosystem Pulse

**Generated:** 2026-12-04T19:58:39Z · **Schema:** `1.0.0` · **Collection time:** 20.4s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $62.25 | -6.60% |
| Market cap | $36.93B | rank #7 |
| Total value locked | $4.26B | -8.40% |
| Stablecoin supply | $12.17B | -4.89% |
| DEX volume (24h) | $2.53B | +117.63% |
| Chain fees / REV (24h) | $10.72M | +49.86% |
| Non-vote TPS (1h avg) | 2,414 | peak 4,046 total |
| Active validators | 637 | 36 delinquent |
| Epoch 1105 | 32.35% complete | 292,268 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 137 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 5 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | DEX volume moved sharply (up 117.6% in 24h) | DEX volume changed +117.6% over the last day, past the 40% alert band. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Solana TVL moved sharply (down 8.4% in 24h) | Solana TVL changed -8.4% over the last day, past the 6% alert band. | `threshold` |
| [WARNING] | Stablecoin supply moved sharply (down 4.9% in 24h) | Stablecoin supply changed -4.9% over the last day, past the 3% alert band. | `threshold` |
| [WARNING] | Chain fees moved sharply (up 49.9% in 24h) | Chain fees changed +49.9% over the last day, past the 40% alert band. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 12,173,660,054.00 sits 4.3 sigma below the median of the last 137 runs (15,965,866,149.00, -23.8%). | `zscore` |

## Network performance

- **Non-vote (user) TPS:** 2,414.2 average over the last 60 minutes; 3,072.5 in the latest sample.
- **Total TPS:** 2,414.2 average, 4,046.2 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 215.6 ms average (target 400 ms), worst 1-minute bucket 221.4 ms.
- **Block height:** 455,510,245 at absolute slot 477,499,732.
- **Epoch 1105:** slot 139,732 of 432,000 (32.35% complete).
- **Client:** agave `4.4.2`, feature set `2681577653`. Inflation 3.527% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 110 ms |
| `solana-rpc.publicnode.com` | yes | 82 ms |
| `api.mainnet.solana.com` | yes | 140 ms |

## Validators & stake

- **637 active** validators, **36 delinquent** (5.35% by count, 0.156% by stake).
- **Total stake:** 420,381,217 SOL ($26.17B); stake rate 65.82% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.71% and top 33 hold 46.56% of active stake.
- **Commission:** median 5.0%, mean 13.09%; 210 validators at 0% and 61 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,534,505 | 3.939% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 15,961,737 | 3.803% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,618,887 | 2.768% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,148,858 | 2.418% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,955,170 | 2.372% | 10% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,122,522 | 2.173% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,883,102 | 2.116% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,082,522 | 1.926% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,725 | 1.656% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,473,754 | 1.542% | 5% |

## Economics

- **SOL:** $62.25 (-6.60% 24h, -13.44% 7d, -34.62% 30d). Market cap $36.93B, 24h volume $6.36B (17.21% of cap). Price source: `coingecko`.
- **TVL:** $4.26B across 348 protocols - rank #2 of 426 chains, 6.90% of all tracked chain TVL. -8.59% over 7d, -62.5% from its ATH.
- **Stablecoins:** $12.17B circulating on Solana (-4.08% 7d) - $2.86 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $2.53B in 24h, $9.04B over 7d across 150 venues. Volume/TVL turnover 0.595x per day.
- **REV (chain fees):** $10.72M in 24h, $245.28M over 30d. Retained chain revenue $3.63M (33.8% of fees). Annualised fees are 10.59% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 593,002,335 SOL circulating of 638,710,568 total (92.84%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Sanctum Validator LSTs | Liquid Staking | $1.07B | -10.2% | -15.2% |
| 2 | Kamino Lend | Lending | $1.04B | -2.0% | -7.5% |
| 3 | Jupiter Lend | Lending | $887.14M | -6.8% | -8.2% |
| 4 | Raydium AMM | Dexs | $702.04M | -4.7% | -11.4% |
| 5 | Jito Liquid Staking | Liquid Staking | $627.97M | -6.6% | -12.5% |
| 6 | Binance Staked SOL | Liquid Staking | $574.19M | -9.9% | -21.4% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $529.99M | -3.9% | -7.0% |
| 8 | Sentora Curator | Risk Curators | $355.49M | -0.2% | -0.4% |
| 9 | CCIP | Bridge | $292.82M | -3.4% | +8.9% |
| 10 | Jupiter Staked SOL | Liquid Staking | $290.85M | -21.1% | -22.2% |
| 11 | Forward Industries SOL | Liquid Staking | $245.44M | -6.8% | -12.5% |
| 12 | Huma | RWA | $238.18M | -16.1% | -1.8% |

The top five protocols hold 42.1% of Solana's tracked TVL. Summed across all 348 protocols the total is $10.27B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 38.8% · Lending 20.4% · Dexs 15.1% · Derivatives 5.7% · Risk Curators 4.5% · Bridge 4.5%

### Tokenised assets

$487.62M of tokenised real-world assets and equities are locked on Solana - 4.748% of chain TVL.

- Huma (RWA): $238.18M
- Solstice (Basis Trading): $187.47M
- JupUSD (Basis Trading): $36.56M
- Solomon USDv (Basis Trading): $9.58M
- Unitas USDu (Basis Trading): $6.82M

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
| Average TPS | 2,198.52 | 2,414.23 | +9.81% |
| Average non-vote TPS | 2,198.52 | 2,414.23 | +9.81% |
| Average slot time (ms) | 214.20 | 215.60 | +0.65% |
| Active validators | 642.00 | 637.00 | -0.78% |
| Delinquent validators | 31.00 | 36.00 | +16.13% |
| Solana TVL | 4,334,752,953.00 | 4,259,973,429.00 | -1.73% |
| SOL price | 65.17 | 62.25 | -4.48% |
| Stablecoin supply | 12,795,384,560.00 | 12,173,660,054.00 | -4.86% |
| 24h DEX volume | 1,163,749,300.96 | 2,532,778,955.67 | +117.64% |
| 24h chain fees | 7,207,513.62 | 10,718,480.96 | +48.71% |

### Change over 7d (vs run at 2026-11-27T15:42:51Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,542.14 | 2,414.23 | -5.03% |
| Average non-vote TPS | 2,542.14 | 2,414.23 | -5.03% |
| Average slot time (ms) | 215.20 | 215.60 | +0.19% |
| Active validators | 654.00 | 637.00 | -2.60% |
| Delinquent validators | 34.00 | 36.00 | +5.88% |
| Solana TVL | 4,676,136,354.00 | 4,259,973,429.00 | -8.90% |
| SOL price | 72.06 | 62.25 | -13.61% |
| Stablecoin supply | 12,691,672,190.00 | 12,173,660,054.00 | -4.08% |
| 24h DEX volume | 870,578,806.17 | 2,532,778,955.67 | +190.93% |
| 24h chain fees | 6,154,381.14 | 10,718,480.96 | +74.16% |

### Change over 30d (vs run at 2026-11-04T22:56:58Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,468.89 | 2,414.23 | -2.21% |
| Average non-vote TPS | 2,468.89 | 2,414.23 | -2.21% |
| Average slot time (ms) | 215.10 | 215.60 | +0.23% |
| Active validators | 661.00 | 637.00 | -3.63% |
| Delinquent validators | 32.00 | 36.00 | +12.50% |
| Solana TVL | 5,531,107,333.00 | 4,259,973,429.00 | -22.98% |
| SOL price | 96.03 | 62.25 | -35.18% |
| Stablecoin supply | 14,903,512,986.00 | 12,173,660,054.00 | -18.32% |
| 24h DEX volume | 1,881,110,224.90 | 2,532,778,955.67 | +34.64% |
| 24h chain fees | 11,462,001.17 | 10,718,480.96 | -6.49% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 20.3s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
