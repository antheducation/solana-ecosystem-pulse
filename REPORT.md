# Solana Ecosystem Pulse

**Generated:** 2026-12-07T17:42:49Z · **Schema:** `1.0.0` · **Collection time:** 16.6s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.90 | -3.33% |
| Market cap | $35.57B | rank #7 |
| Total value locked | $4.18B | +3.97% |
| Stablecoin supply | $12.45B | +0.95% |
| DEX volume (24h) | $1.20B | -46.12% |
| Chain fees / REV (24h) | $5.81M | -15.46% |
| Non-vote TPS (1h avg) | 2,502 | peak 4,132 total |
| Active validators | 637 | 37 delinquent |
| Epoch 1108 | 4.50% complete | 412,573 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 139 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 3 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | DEX volume moved sharply (down 46.1% in 24h) | DEX volume changed -46.1% over the last day, past the 40% alert band. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 12,453,540,771.00 sits 3.9 sigma below the median of the last 139 runs (15,963,602,798.00, -22.0%). | `zscore` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,502.2 average over the last 60 minutes; 3,645.6 in the latest sample.
- **Total TPS:** 2,502.2 average, 4,131.9 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 212.8 ms average (target 400 ms), worst 1-minute bucket 218.2 ms.
- **Block height:** 456,684,322 at absolute slot 478,675,427.
- **Epoch 1108:** slot 19,427 of 432,000 (4.50% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.522% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 152 ms |
| `solana-rpc.publicnode.com` | yes | 34 ms |
| `api.mainnet.solana.com` | yes | 104 ms |

## Validators & stake

- **637 active** validators, **37 delinquent** (5.49% by count, 0.041% by stake).
- **Total stake:** 414,556,239 SOL ($24.83B); stake rate 64.89% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.83% and top 33 hold 46.32% of active stake.
- **Commission:** median 5.0%, mean 13.37%; 210 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,274,243 | 3.927% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,182,802 | 3.905% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,051,685 | 2.667% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,154,923 | 2.451% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,081,223 | 2.433% | 10% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,027,323 | 2.178% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,860,043 | 2.138% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,932,068 | 1.914% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,931,308 | 1.673% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,409,411 | 1.547% | 5% |

## Economics

- **SOL:** $59.90 (-3.33% 24h, -15.46% 7d, -33.06% 30d). Market cap $35.57B, 24h volume $3.86B (10.86% of cap). Price source: `coingecko`.
- **TVL:** $4.18B across 348 protocols - rank #2 of 425 chains, 7.04% of all tracked chain TVL. -9.58% over 7d, -62.9% from its ATH.
- **Stablecoins:** $12.45B circulating on Solana (-3.35% 7d) - $2.98 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.20B in 24h, $12.04B over 7d across 151 venues. Volume/TVL turnover 0.288x per day.
- **REV (chain fees):** $5.81M in 24h, $237.19M over 30d. Retained chain revenue $2.32M (39.9% of fees). Annualised fees are 5.96% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 593,811,641 SOL circulating of 638,892,194 total (92.94%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $1.00B | -0.9% | -10.1% |
| 2 | Jupiter Lend | Lending | $885.52M | -1.3% | -7.5% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $827.43M | -5.1% | -34.6% |
| 4 | Raydium AMM | Dexs | $689.10M | -1.4% | -12.3% |
| 5 | Jito Liquid Staking | Liquid Staking | $605.37M | -3.2% | -15.8% |
| 6 | Binance Staked SOL | Liquid Staking | $550.31M | -4.4% | -25.0% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $528.02M | +1.0% | -8.1% |
| 8 | Sentora Curator | Risk Curators | $351.12M | +1.0% | -2.3% |
| 9 | CCIP | Bridge | $291.94M | +1.7% | +5.5% |
| 10 | Jupiter Staked SOL | Liquid Staking | $285.35M | -3.4% | -24.4% |
| 11 | Huma | RWA | $232.81M | +2.5% | +2.3% |
| 12 | PumpSwap | Dexs | $212.03M | -2.0% | -14.3% |

The top five protocols hold 41.8% of Solana's tracked TVL. Summed across all 348 protocols the total is $9.60B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 35.9% · Lending 21.4% · Dexs 15.8% · Derivatives 6.1% · Bridge 4.7% · Risk Curators 4.7%

### Tokenised assets

$480.75M of tokenised real-world assets and equities are locked on Solana - 5.007% of chain TVL.

- Huma (RWA): $232.81M
- Solstice (Basis Trading): $187.53M
- JupUSD (Basis Trading): $36.00M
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

- [SIMD-0568: SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) - updated 2026-12-07
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-07
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-03
- [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) - updated 2026-12-03
- [SIMD-0714: SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Bump picomatch from 2.3.1 to 2.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/679) - updated 2026-12-02
- [Bump js-yaml from 4.1.0 to 4.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/680) - updated 2026-12-02
- [Bump uuid and @actions/core](https://github.com/solana-foundation/solana-improvement-documents/pull/681) - updated 2026-12-02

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

### Change over 24h (vs run at 2026-12-06T14:46:57Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,805.68 | 2,502.22 | +38.57% |
| Average non-vote TPS | 1,805.68 | 2,502.22 | +38.57% |
| Average slot time (ms) | 214.10 | 212.80 | -0.61% |
| Active validators | 639.00 | 637.00 | -0.31% |
| Delinquent validators | 35.00 | 37.00 | +5.71% |
| Solana TVL | 4,132,476,860.00 | 4,175,576,615.00 | +1.04% |
| SOL price | 60.97 | 59.90 | -1.75% |
| Stablecoin supply | 12,335,075,762.00 | 12,453,540,771.00 | +0.96% |
| 24h DEX volume | 2,229,386,374.56 | 1,201,280,813.45 | -46.12% |
| 24h chain fees | 6,809,738.64 | 5,807,283.01 | -14.72% |

### Change over 7d (vs run at 2026-11-30T17:36:04Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,774.92 | 2,502.22 | -9.83% |
| Average non-vote TPS | 2,774.92 | 2,502.22 | -9.83% |
| Average slot time (ms) | 214.80 | 212.80 | -0.93% |
| Active validators | 650.00 | 637.00 | -2.00% |
| Delinquent validators | 23.00 | 37.00 | +60.87% |
| Solana TVL | 4,587,929,760.00 | 4,175,576,615.00 | -8.99% |
| SOL price | 70.95 | 59.90 | -15.57% |
| Stablecoin supply | 12,885,247,542.00 | 12,453,540,771.00 | -3.35% |
| 24h DEX volume | 955,000,583.16 | 1,201,280,813.45 | +25.79% |
| 24h chain fees | 5,815,225.66 | 5,807,283.01 | -0.14% |

### Change over 30d (vs run at 2026-11-07T21:09:21Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,746.41 | 2,502.22 | +43.28% |
| Average non-vote TPS | 1,746.41 | 2,502.22 | +43.28% |
| Average slot time (ms) | 214.20 | 212.80 | -0.65% |
| Active validators | 663.00 | 637.00 | -3.92% |
| Delinquent validators | 34.00 | 37.00 | +8.82% |
| Solana TVL | 5,227,801,801.00 | 4,175,576,615.00 | -20.13% |
| SOL price | 88.92 | 59.90 | -32.64% |
| Stablecoin supply | 14,838,386,518.00 | 12,453,540,771.00 | -16.07% |
| 24h DEX volume | 1,479,986,839.85 | 1,201,280,813.45 | -18.83% |
| 24h chain fees | 9,301,190.12 | 5,807,283.01 | -37.56% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 16.6s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
