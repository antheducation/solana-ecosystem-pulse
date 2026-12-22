# Solana Ecosystem Pulse

**Generated:** 2026-12-22T22:34:22Z · **Schema:** `1.0.0` · **Collection time:** 23.6s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $61.07 | +5.70% |
| Market cap | $36.41B | rank #7 |
| Total value locked | $4.03B | -0.43% |
| Stablecoin supply | $12.84B | -0.14% |
| DEX volume (24h) | $956.14M | +11.12% |
| Chain fees / REV (24h) | $5.64M | +8.03% |
| Non-vote TPS (1h avg) | 2,422 | peak 3,480 total |
| Active validators | 641 | 49 delinquent |
| Epoch 1122 | 14.71% complete | 368,472 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 159 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,422.0 average over the last 60 minutes; 3,227.9 in the latest sample.
- **Total TPS:** 2,422.0 average, 3,480.1 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.1 ms average (target 400 ms), worst 1-minute bucket 222.2 ms.
- **Block height:** 462,768,841 at absolute slot 484,767,528.
- **Epoch 1122:** slot 63,528 of 432,000 (14.71% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.501% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 171 ms |
| `solana-rpc.publicnode.com` | yes | 144 ms |
| `api.mainnet.solana.com` | yes | 227 ms |

## Validators & stake

- **641 active** validators, **49 delinquent** (7.10% by count, 0.027% by stake).
- **Total stake:** 416,281,809 SOL ($25.42B); stake rate 65.07% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.03% and top 33 hold 46.41% of active stake.
- **Commission:** median 5.0%, mean 13.39%; 207 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,724,183 | 4.019% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,297,727 | 3.916% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,071,957 | 2.660% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,439,983 | 2.509% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,876,489 | 2.373% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,256,642 | 2.224% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,918,133 | 2.143% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,112,296 | 1.949% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,942,384 | 1.668% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,544,999 | 1.573% | 5% |

## Economics

- **SOL:** $61.07 (+5.70% 24h, +10.07% 7d, -13.20% 30d). Market cap $36.41B, 24h volume $2.84B (7.79% of cap). Price source: `coingecko`.
- **TVL:** $4.03B across 367 protocols - rank #3 of 426 chains, 6.74% of all tracked chain TVL. +2.73% over 7d, -57.4% from its ATH.
- **Stablecoins:** $12.84B circulating on Solana (-2.69% 7d) - $3.18 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $956.14M in 24h, $6.99B over 7d across 160 venues. Volume/TVL turnover 0.237x per day.
- **REV (chain fees):** $5.64M in 24h, $195.74M over 30d. Retained chain revenue $2.23M (39.6% of fees). Annualised fees are 5.65% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,472,879 SOL circulating of 639,737,331 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $896.73M | +0.8% | +0.9% |
| 2 | Kamino Lend | Lending | $875.45M | +1.9% | -0.1% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $786.87M | +6.8% | +9.9% |
| 4 | Raydium AMM | Dexs | $642.37M | -0.3% | +2.0% |
| 5 | Jito Liquid Staking | Liquid Staking | $593.59M | +6.2% | +6.7% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $552.47M | +5.5% | +9.3% |
| 7 | Binance Staked SOL | Liquid Staking | $520.86M | +6.4% | +7.7% |
| 8 | Sentora Curator | Risk Curators | $357.82M | +0.3% | +1.7% |
| 9 | CCIP | Bridge | $316.15M | +0.6% | +5.9% |
| 10 | Jupiter Staked SOL | Liquid Staking | $291.93M | +6.3% | +9.6% |
| 11 | Huma | RWA | $250.94M | +1.3% | +1.8% |
| 12 | PumpSwap | Dexs | $202.04M | +0.7% | +12.5% |

The top five protocols hold 40.5% of Solana's tracked TVL. Summed across all 367 protocols the total is $9.37B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 35.4% · Lending 20.6% · Dexs 15.2% · Derivatives 6.5% · Risk Curators 5.2% · Bridge 5.1%

### Tokenised assets

$489.80M of tokenised real-world assets and equities are locked on Solana - 5.230% of chain TVL.

- Huma (RWA): $250.94M
- Solstice (Basis Trading): $185.09M
- Ethena USDtb (RWA): $30.26M
- BitFi Basis (Basis Trading): $10.70M
- Unitas USDu (Basis Trading): $6.34M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

### Validator client releases (Agave)

| Tag | Published | Channel |
|---|---|---|
| [v4.5.2](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) | 2026-12-22 | pre-release |
| [v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) | 2026-12-16 | stable |
| [v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | 2026-12-08 | stable |
| [v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | 2026-12-08 | pre-release |
| [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | 2026-11-27 | stable |

### Open SIMD proposals (live from the SIMD repository)

- [SIMD-0772: SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-22
- [SIMD-0676: Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) - updated 2026-12-22
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-21
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-21
- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-21
- [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) - updated 2026-12-19
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10
- [SIMD-0568: SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) - updated 2026-12-08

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

### Change over 24h (vs run at 2026-12-21T23:52:43Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,043.05 | 2,422.04 | +18.55% |
| Average non-vote TPS | 2,043.05 | 2,422.04 | +18.55% |
| Average slot time (ms) | 217.10 | 216.10 | -0.46% |
| Active validators | 641.00 | 641.00 | +0.00% |
| Delinquent validators | 47.00 | 49.00 | +4.26% |
| Solana TVL | 3,989,512,762.00 | 4,033,395,682.00 | +1.10% |
| SOL price | 58.02 | 61.07 | +5.26% |
| Stablecoin supply | 12,854,373,983.00 | 12,835,843,507.00 | -0.14% |
| 24h DEX volume | 860,482,504.53 | 956,141,674.96 | +11.12% |
| 24h chain fees | 5,228,016.13 | 5,637,833.39 | +7.84% |

### Change over 7d (vs run at 2026-12-15T17:18:02Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,123.10 | 2,422.04 | +14.08% |
| Average non-vote TPS | 2,123.10 | 2,422.04 | +14.08% |
| Average slot time (ms) | 216.80 | 216.10 | -0.32% |
| Active validators | 636.00 | 641.00 | +0.79% |
| Delinquent validators | 46.00 | 49.00 | +6.52% |
| Solana TVL | 3,933,886,719.00 | 4,033,395,682.00 | +2.53% |
| SOL price | 55.50 | 61.07 | +10.04% |
| Stablecoin supply | 13,192,625,221.00 | 12,835,843,507.00 | -2.70% |
| 24h DEX volume | 972,037,112.11 | 956,141,674.96 | -1.64% |
| 24h chain fees | 5,889,308.94 | 5,637,833.39 | -4.27% |

### Change over 30d (vs run at 2026-11-22T22:53:49Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,892.44 | 2,422.04 | +27.99% |
| Average non-vote TPS | 1,892.44 | 2,422.04 | +27.99% |
| Average slot time (ms) | 215.30 | 216.10 | +0.37% |
| Active validators | 662.00 | 641.00 | -3.17% |
| Delinquent validators | 23.00 | 49.00 | +113.04% |
| Solana TVL | 4,630,499,032.00 | 4,033,395,682.00 | -12.90% |
| SOL price | 70.17 | 61.07 | -12.97% |
| Stablecoin supply | 13,365,903,932.00 | 12,835,843,507.00 | -3.97% |
| 24h DEX volume | 1,345,931,988.87 | 956,141,674.96 | -28.96% |
| 24h chain fees | 7,588,213.38 | 5,637,833.39 | -25.70% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 23.5s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
