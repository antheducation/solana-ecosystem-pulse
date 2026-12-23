# Solana Ecosystem Pulse

**Generated:** 2026-12-23T03:50:05Z · **Schema:** `1.0.0` · **Collection time:** 17.0s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $58.46 | +0.86% |
| Market cap | $34.88B | rank #7 |
| Total value locked | $4.06B | +0.87% |
| Stablecoin supply | $12.88B | +0.33% |
| DEX volume (24h) | $1.26B | +31.36% |
| Chain fees / REV (24h) | $6.14M | +8.83% |
| Non-vote TPS (1h avg) | 1,705 | peak 2,241 total |
| Active validators | 641 | 49 delinquent |
| Epoch 1122 | 34.93% complete | 281,116 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 159 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,705.3 average over the last 60 minutes; 1,559.9 in the latest sample.
- **Total TPS:** 1,705.3 average, 2,241.1 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 217.0 ms average (target 400 ms), worst 1-minute bucket 224.7 ms.
- **Block height:** 462,856,189 at absolute slot 484,854,884.
- **Epoch 1122:** slot 150,884 of 432,000 (34.93% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.501% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 119 ms |
| `solana-rpc.publicnode.com` | yes | 23 ms |
| `api.mainnet.solana.com` | yes | 41 ms |

## Validators & stake

- **641 active** validators, **49 delinquent** (7.10% by count, 0.027% by stake).
- **Total stake:** 416,281,809 SOL ($24.34B); stake rate 65.07% of total supply.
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

- **SOL:** $58.46 (+0.86% 24h, +5.17% 7d, -16.69% 30d). Market cap $34.88B, 24h volume $3.36B (9.64% of cap). Price source: `coingecko`.
- **TVL:** $4.06B across 367 protocols - rank #2 of 426 chains, 6.82% of all tracked chain TVL. +4.42% over 7d, -57.1% from its ATH.
- **Stablecoins:** $12.88B circulating on Solana (-2.32% 7d) - $3.17 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.26B in 24h, $6.73B over 7d across 160 venues. Volume/TVL turnover 0.309x per day.
- **REV (chain fees):** $6.14M in 24h, $195.00M over 30d. Retained chain revenue $2.26M (36.9% of fees). Annualised fees are 6.42% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,472,784 SOL circulating of 639,737,236 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $889.50M | +0.9% | -0.1% |
| 2 | Kamino Lend | Lending | $868.07M | +0.9% | +2.0% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $767.05M | +1.6% | +9.3% |
| 4 | Raydium AMM | Dexs | $682.12M | +4.7% | +8.8% |
| 5 | Jito Liquid Staking | Liquid Staking | $575.48M | +0.8% | +4.9% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $541.52M | +2.8% | +7.8% |
| 7 | Binance Staked SOL | Liquid Staking | $501.17M | +1.3% | +4.7% |
| 8 | Sentora Curator | Risk Curators | $357.96M | +0.4% | +1.9% |
| 9 | CCIP | Bridge | $317.28M | +0.9% | +5.8% |
| 10 | Jupiter Staked SOL | Liquid Staking | $283.19M | +1.3% | +7.5% |
| 11 | Huma | RWA | $251.91M | +1.2% | +2.7% |
| 12 | PumpSwap | Dexs | $217.44M | +6.8% | +23.7% |

The top five protocols hold 40.7% of Solana's tracked TVL. Summed across all 367 protocols the total is $9.30B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.5% · Lending 20.6% · Dexs 15.9% · Derivatives 6.4% · Risk Curators 5.2% · Bridge 5.1%

### Tokenised assets

$490.55M of tokenised real-world assets and equities are locked on Solana - 5.277% of chain TVL.

- Huma (RWA): $251.91M
- Solstice (Basis Trading): $185.09M
- Ethena USDtb (RWA): $30.25M
- BitFi Basis (Basis Trading): $10.52M
- Unitas USDu (Basis Trading): $6.35M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

### Validator client releases (Agave)

| Tag | Published | Channel |
|---|---|---|
| [v5.0.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0) | 2026-12-23 | pre-release |
| [v4.5.2](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) | 2026-12-22 | stable |
| [v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) | 2026-12-16 | stable |
| [v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | 2026-12-08 | stable |
| [v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | 2026-12-08 | pre-release |

### Open SIMD proposals (live from the SIMD repository)

- [SIMD-0772: SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-23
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

### Change over 24h (vs run at 2026-12-22T04:37:30Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,383.00 | 1,705.29 | +23.30% |
| Average non-vote TPS | 1,383.00 | 1,705.29 | +23.30% |
| Average slot time (ms) | 215.50 | 217.00 | +0.70% |
| Active validators | 641.00 | 641.00 | +0.00% |
| Delinquent validators | 47.00 | 49.00 | +4.26% |
| Solana TVL | 3,992,269,882.00 | 4,059,956,575.00 | +1.70% |
| SOL price | 57.96 | 58.46 | +0.86% |
| Stablecoin supply | 12,835,939,988.00 | 12,877,858,682.00 | +0.33% |
| 24h DEX volume | 919,171,642.96 | 1,256,033,108.38 | +36.65% |
| 24h chain fees | 5,499,387.23 | 6,135,172.65 | +11.56% |

### Change over 7d (vs run at 2026-12-16T08:12:15Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,562.17 | 1,705.29 | +9.16% |
| Average non-vote TPS | 1,562.16 | 1,705.29 | +9.16% |
| Average slot time (ms) | 216.90 | 217.00 | +0.05% |
| Active validators | 635.00 | 641.00 | +0.94% |
| Delinquent validators | 47.00 | 49.00 | +4.26% |
| Solana TVL | 3,915,593,377.00 | 4,059,956,575.00 | +3.69% |
| SOL price | 55.64 | 58.46 | +5.07% |
| Stablecoin supply | 13,184,720,066.00 | 12,877,858,682.00 | -2.33% |
| 24h DEX volume | 996,633,053.00 | 1,256,033,108.38 | +26.03% |
| 24h chain fees | 5,777,810.93 | 6,135,172.65 | +6.19% |

### Change over 30d (vs run at 2026-11-22T22:53:49Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,892.44 | 1,705.29 | -9.89% |
| Average non-vote TPS | 1,892.44 | 1,705.29 | -9.89% |
| Average slot time (ms) | 215.30 | 217.00 | +0.79% |
| Active validators | 662.00 | 641.00 | -3.17% |
| Delinquent validators | 23.00 | 49.00 | +113.04% |
| Solana TVL | 4,630,499,032.00 | 4,059,956,575.00 | -12.32% |
| SOL price | 70.17 | 58.46 | -16.69% |
| Stablecoin supply | 13,365,903,932.00 | 12,877,858,682.00 | -3.65% |
| 24h DEX volume | 1,345,931,988.87 | 1,256,033,108.38 | -6.68% |
| 24h chain fees | 7,588,213.38 | 6,135,172.65 | -19.15% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 17.0s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
