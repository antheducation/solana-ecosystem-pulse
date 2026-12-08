# Solana Ecosystem Pulse

**Generated:** 2026-12-08T05:50:39Z · **Schema:** `1.0.0` · **Collection time:** 15.5s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.82 | -2.65% |
| Market cap | $35.52B | rank #7 |
| Total value locked | $4.14B | -1.68% |
| Stablecoin supply | $13.41B | +7.62% |
| DEX volume (24h) | $1.38B | +14.57% |
| Chain fees / REV (24h) | $6.29M | +9.93% |
| Non-vote TPS (1h avg) | 1,413 | peak 1,864 total |
| Active validators | 637 | 37 delinquent |
| Epoch 1108 | 51.85% complete | 207,991 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 139 historical runs, sigma = 3.0).

Critical 0 · Serious 2 · Warning 1 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,413; the healthy floor used here is 1,500. | `threshold` |
| [SERIOUS] | Stablecoin supply moved sharply (up 7.6% in 24h) | Stablecoin supply changed +7.6% over the last day, past the 3% alert band. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,413.5 average over the last 60 minutes; 1,319.6 in the latest sample.
- **Total TPS:** 1,413.5 average, 1,864.1 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 213.5 ms average (target 400 ms), worst 1-minute bucket 219.8 ms.
- **Block height:** 456,888,778 at absolute slot 478,880,009.
- **Epoch 1108:** slot 224,009 of 432,000 (51.85% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.522% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 124 ms |
| `solana-rpc.publicnode.com` | yes | 60 ms |
| `api.mainnet.solana.com` | yes | 108 ms |

## Validators & stake

- **637 active** validators, **37 delinquent** (5.49% by count, 0.041% by stake).
- **Total stake:** 414,556,239 SOL ($24.80B); stake rate 64.89% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.83% and top 33 hold 46.32% of active stake.
- **Commission:** median 5.0%, mean 13.53%; 209 validators at 0% and 64 at 100%.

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

- **SOL:** $59.82 (-2.65% 24h, -18.57% 7d, -32.77% 30d). Market cap $35.52B, 24h volume $3.67B (10.33% of cap). Price source: `coingecko`.
- **TVL:** $4.14B across 349 protocols - rank #2 of 425 chains, 7.03% of all tracked chain TVL. -12.28% over 7d, -60.7% from its ATH.
- **Stablecoins:** $13.41B circulating on Solana (+4.46% 7d) - $3.24 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.38B in 24h, $11.56B over 7d across 153 venues. Volume/TVL turnover 0.333x per day.
- **REV (chain fees):** $6.29M in 24h, $234.66M over 30d. Retained chain revenue $2.33M (37.1% of fees). Annualised fees are 6.46% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 593,811,361 SOL circulating of 638,891,972 total (92.94%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $996.71M | -1.5% | -11.2% |
| 2 | Jupiter Lend | Lending | $873.91M | -2.1% | -11.2% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $816.62M | -3.5% | -36.0% |
| 4 | Raydium AMM | Dexs | $662.96M | -2.3% | -15.8% |
| 5 | Jito Liquid Staking | Liquid Staking | $595.21M | -3.8% | -18.1% |
| 6 | Binance Staked SOL | Liquid Staking | $526.34M | -6.3% | -28.8% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $513.24M | -1.6% | -11.8% |
| 8 | Sentora Curator | Risk Curators | $352.24M | +1.0% | -1.9% |
| 9 | CCIP | Bridge | $291.43M | +0.6% | +3.7% |
| 10 | Jupiter Staked SOL | Liquid Staking | $279.70M | -4.0% | -26.5% |
| 11 | Huma | RWA | $232.86M | +1.6% | -0.8% |
| 12 | PumpSwap | Dexs | $205.49M | -0.9% | -18.5% |

The top five protocols hold 41.9% of Solana's tracked TVL. Summed across all 349 protocols the total is $9.42B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 35.7% · Lending 21.6% · Dexs 15.6% · Derivatives 6.1% · Risk Curators 4.8% · Bridge 4.7%

### Tokenised assets

$435.11M of tokenised real-world assets and equities are locked on Solana - 4.619% of chain TVL.

- Huma (RWA): $232.86M
- Solstice (Basis Trading): $187.44M
- Unitas USDu (Basis Trading): $6.83M
- Mansory (RWA): $2.19M
- Exceed Finance exUSDC (RWA): $1.90M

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

- [SIMD-0759: SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-08
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-08
- [SIMD-0568: SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) - updated 2026-12-08
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-07
- [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) - updated 2026-12-03
- [SIMD-0714: SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Bump picomatch from 2.3.1 to 2.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/679) - updated 2026-12-02
- [Bump js-yaml from 4.1.0 to 4.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/680) - updated 2026-12-02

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

### Change over 24h (vs run at 2026-12-07T04:53:28Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,515.45 | 1,413.49 | -6.73% |
| Average non-vote TPS | 1,515.45 | 1,413.49 | -6.73% |
| Average slot time (ms) | 212.50 | 213.50 | +0.47% |
| Active validators | 639.00 | 637.00 | -0.31% |
| Delinquent validators | 35.00 | 37.00 | +5.71% |
| Solana TVL | 4,166,255,603.00 | 4,138,973,069.00 | -0.65% |
| SOL price | 61.64 | 59.82 | -2.95% |
| Stablecoin supply | 12,451,480,897.00 | 13,406,006,661.00 | +7.67% |
| 24h DEX volume | 1,729,372,367.45 | 1,376,264,186.91 | -20.42% |
| 24h chain fees | 5,907,544.39 | 6,286,488.75 | +6.41% |

### Change over 7d (vs run at 2026-12-01T07:59:36Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,111.05 | 1,413.49 | +27.22% |
| Average non-vote TPS | 1,111.05 | 1,413.49 | +27.22% |
| Average slot time (ms) | 214.10 | 213.50 | -0.28% |
| Active validators | 648.00 | 637.00 | -1.70% |
| Delinquent validators | 25.00 | 37.00 | +48.00% |
| Solana TVL | 4,697,394,447.00 | 4,138,973,069.00 | -11.89% |
| SOL price | 73.01 | 59.82 | -18.07% |
| Stablecoin supply | 12,864,235,035.00 | 13,406,006,661.00 | +4.21% |
| 24h DEX volume | 1,082,846,669.74 | 1,376,264,186.91 | +27.10% |
| 24h chain fees | 6,632,324.15 | 6,286,488.75 | -5.21% |

### Change over 30d (vs run at 2026-11-07T21:09:21Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,746.41 | 1,413.49 | -19.06% |
| Average non-vote TPS | 1,746.41 | 1,413.49 | -19.06% |
| Average slot time (ms) | 214.20 | 213.50 | -0.33% |
| Active validators | 663.00 | 637.00 | -3.92% |
| Delinquent validators | 34.00 | 37.00 | +8.82% |
| Solana TVL | 5,227,801,801.00 | 4,138,973,069.00 | -20.83% |
| SOL price | 88.92 | 59.82 | -32.73% |
| Stablecoin supply | 14,838,386,518.00 | 13,406,006,661.00 | -9.65% |
| 24h DEX volume | 1,479,986,839.85 | 1,376,264,186.91 | -7.01% |
| 24h chain fees | 9,301,190.12 | 6,286,488.75 | -32.41% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 15.5s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
