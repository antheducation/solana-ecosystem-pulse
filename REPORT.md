# Solana Ecosystem Pulse

**Generated:** 2026-12-05T04:55:20Z · **Schema:** `1.0.0` · **Collection time:** 19.4s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $56.94 | -15.74% |
| Market cap | $33.77B | rank #7 |
| Total value locked | $3.98B | -10.79% |
| Stablecoin supply | $12.42B | +2.06% |
| DEX volume (24h) | $2.38B | -5.91% |
| Chain fees / REV (24h) | $8.72M | -18.45% |
| Non-vote TPS (1h avg) | 1,806 | peak 2,605 total |
| Active validators | 639 | 34 delinquent |
| Epoch 1105 | 67.11% complete | 142,072 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 137 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 3 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | SOL price moved sharply (down 15.7% in 24h) | SOL price changed -15.7% over the last day, past the 8% alert band. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Solana TVL moved sharply (down 10.8% in 24h) | Solana TVL changed -10.8% over the last day, past the 6% alert band. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 12,424,423,835.00 sits 4.0 sigma below the median of the last 137 runs (15,965,866,149.00, -22.2%). | `zscore` |

## Network performance

- **Non-vote (user) TPS:** 1,805.7 average over the last 60 minutes; 1,536.1 in the latest sample.
- **Total TPS:** 1,805.7 average, 2,605.3 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 213.8 ms average (target 400 ms), worst 1-minute bucket 219.0 ms.
- **Block height:** 455,660,176 at absolute slot 477,649,928.
- **Epoch 1105:** slot 289,928 of 432,000 (67.11% complete).
- **Client:** agave `4.4.2`, feature set `2681577653`. Inflation 3.527% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 96 ms |
| `solana-rpc.publicnode.com` | yes | 68 ms |
| `api.mainnet.solana.com` | yes | 86 ms |

## Validators & stake

- **639 active** validators, **34 delinquent** (5.05% by count, 0.066% by stake).
- **Total stake:** 420,381,217 SOL ($23.94B); stake rate 65.82% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.69% and top 33 hold 46.52% of active stake.
- **Commission:** median 5.0%, mean 13.37%; 209 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,534,505 | 3.936% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 15,961,737 | 3.799% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,618,887 | 2.766% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,148,858 | 2.416% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,955,170 | 2.370% | 10% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,122,522 | 2.171% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,883,102 | 2.115% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,082,522 | 1.924% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,725 | 1.655% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,473,754 | 1.541% | 5% |

## Economics

- **SOL:** $56.94 (-15.74% 24h, -20.57% 7d, -40.84% 30d). Market cap $33.77B, 24h volume $9.10B (26.95% of cap). Price source: `coingecko`.
- **TVL:** $3.98B across 348 protocols - rank #2 of 426 chains, 6.95% of all tracked chain TVL. -14.02% over 7d, -64.8% from its ATH.
- **Stablecoins:** $12.42B circulating on Solana (-7.20% 7d) - $3.12 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $2.38B in 24h, $9.21B over 7d across 150 venues. Volume/TVL turnover 0.599x per day.
- **REV (chain fees):** $8.72M in 24h, $241.25M over 30d. Retained chain revenue $2.66M (30.5% of fees). Annualised fees are 9.42% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 593,002,436 SOL circulating of 638,710,330 total (92.84%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $972.89M | -9.3% | -14.1% |
| 2 | Jupiter Lend | Lending | $855.29M | -8.4% | -11.1% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $773.92M | -34.1% | -39.2% |
| 4 | Raydium AMM | Dexs | $634.60M | -16.2% | -19.7% |
| 5 | Jito Liquid Staking | Liquid Staking | $570.27M | -17.5% | -21.1% |
| 6 | Binance Staked SOL | Liquid Staking | $512.01M | -20.3% | -30.3% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $497.75M | -11.1% | -12.7% |
| 8 | Sentora Curator | Risk Curators | $349.51M | -1.8% | -2.5% |
| 9 | CCIP | Bridge | $289.81M | -1.1% | +5.1% |
| 10 | Jupiter Staked SOL | Liquid Staking | $257.44M | -22.3% | -31.8% |
| 11 | Forward Industries SOL | Liquid Staking | $238.95M | -10.7% | -15.1% |
| 12 | Huma | RWA | $237.91M | -13.6% | -3.7% |

The top five protocols hold 40.9% of Solana's tracked TVL. Summed across all 348 protocols the total is $9.31B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 36.4% · Lending 21.3% · Dexs 15.2% · Derivatives 6.0% · Risk Curators 4.8% · Bridge 4.7%

### Tokenised assets

$487.23M of tokenised real-world assets and equities are locked on Solana - 5.231% of chain TVL.

- Huma (RWA): $237.91M
- Solstice (Basis Trading): $187.46M
- JupUSD (Basis Trading): $36.53M
- Solomon USDv (Basis Trading): $9.60M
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

### Change over 24h (vs run at 2026-12-04T09:20:35Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,531.33 | 1,805.74 | +17.92% |
| Average non-vote TPS | 1,531.33 | 1,805.74 | +17.92% |
| Average slot time (ms) | 214.40 | 213.80 | -0.28% |
| Active validators | 639.00 | 639.00 | +0.00% |
| Delinquent validators | 34.00 | 34.00 | +0.00% |
| Solana TVL | 4,416,213,441.00 | 3,979,036,218.00 | -9.90% |
| SOL price | 66.91 | 56.94 | -14.90% |
| Stablecoin supply | 12,171,726,199.00 | 12,424,423,835.00 | +2.08% |
| 24h DEX volume | 1,887,547,923.67 | 2,383,109,754.91 | +26.25% |
| 24h chain fees | 10,562,538.03 | 8,715,257.86 | -17.49% |

### Change over 7d (vs run at 2026-11-28T00:45:54Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,311.20 | 1,805.74 | +37.72% |
| Average non-vote TPS | 1,311.20 | 1,805.74 | +37.72% |
| Average slot time (ms) | 214.30 | 213.80 | -0.23% |
| Active validators | 653.00 | 639.00 | -2.14% |
| Delinquent validators | 35.00 | 34.00 | -2.86% |
| Solana TVL | 4,640,931,900.00 | 3,979,036,218.00 | -14.26% |
| SOL price | 71.71 | 56.94 | -20.60% |
| Stablecoin supply | 12,691,626,832.00 | 12,424,423,835.00 | -2.11% |
| 24h DEX volume | 885,191,708.12 | 2,383,109,754.91 | +169.22% |
| 24h chain fees | 6,237,864.74 | 8,715,257.86 | +39.72% |

### Change over 30d (vs run at 2026-11-04T22:56:58Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,468.89 | 1,805.74 | -26.86% |
| Average non-vote TPS | 2,468.89 | 1,805.74 | -26.86% |
| Average slot time (ms) | 215.10 | 213.80 | -0.60% |
| Active validators | 661.00 | 639.00 | -3.33% |
| Delinquent validators | 32.00 | 34.00 | +6.25% |
| Solana TVL | 5,531,107,333.00 | 3,979,036,218.00 | -28.06% |
| SOL price | 96.03 | 56.94 | -40.71% |
| Stablecoin supply | 14,903,512,986.00 | 12,424,423,835.00 | -16.63% |
| 24h DEX volume | 1,881,110,224.90 | 2,383,109,754.91 | +26.69% |
| 24h chain fees | 11,462,001.17 | 8,715,257.86 | -23.96% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 19.3s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
