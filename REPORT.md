# Solana Ecosystem Pulse

**Generated:** 2026-12-23T12:47:46Z · **Schema:** `1.0.0` · **Collection time:** 16.7s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.29 | +3.57% |
| Market cap | $35.36B | rank #7 |
| Total value locked | $4.04B | +1.45% |
| Stablecoin supply | $12.88B | +0.33% |
| DEX volume (24h) | $1.45B | +51.47% |
| Chain fees / REV (24h) | $6.39M | +13.27% |
| Non-vote TPS (1h avg) | 1,246 | peak 1,842 total |
| Active validators | 641 | 49 delinquent |
| Epoch 1122 | 69.47% complete | 131,869 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 160 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 2 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,246; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | DEX volume moved sharply (up 51.5% in 24h) | DEX volume changed +51.5% over the last day, past the 40% alert band. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,245.8 average over the last 60 minutes; 1,523.1 in the latest sample.
- **Total TPS:** 1,245.8 average, 1,841.7 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.5 ms average (target 400 ms), worst 1-minute bucket 222.2 ms.
- **Block height:** 463,005,424 at absolute slot 485,004,131.
- **Epoch 1122:** slot 300,131 of 432,000 (69.47% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.501% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 90 ms |
| `solana-rpc.publicnode.com` | yes | 30 ms |
| `api.mainnet.solana.com` | yes | 54 ms |

## Validators & stake

- **641 active** validators, **49 delinquent** (7.10% by count, 0.027% by stake).
- **Total stake:** 416,281,809 SOL ($24.68B); stake rate 65.07% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.03% and top 33 hold 46.41% of active stake.
- **Commission:** median 5.0%, mean 14.11%; 203 validators at 0% and 64 at 100%.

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

- **SOL:** $59.29 (+3.57% 24h, +7.22% 7d, -18.20% 30d). Market cap $35.36B, 24h volume $3.97B (11.23% of cap). Price source: `coingecko`.
- **TVL:** $4.04B across 368 protocols - rank #3 of 426 chains, 6.78% of all tracked chain TVL. +3.81% over 7d, -57.3% from its ATH.
- **Stablecoins:** $12.88B circulating on Solana (-2.32% 7d) - $3.19 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.45B in 24h, $7.35B over 7d across 160 venues. Volume/TVL turnover 0.359x per day.
- **REV (chain fees):** $6.39M in 24h, $196.18M over 30d. Retained chain revenue $2.34M (36.6% of fees). Annualised fees are 6.59% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,472,657 SOL circulating of 639,737,110 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $892.99M | +1.7% | +0.3% |
| 2 | Kamino Lend | Lending | $867.07M | +1.1% | +1.9% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $766.31M | +2.9% | +9.2% |
| 4 | Raydium AMM | Dexs | $661.20M | +2.0% | +5.5% |
| 5 | Jito Liquid Staking | Liquid Staking | $580.24M | +2.5% | +5.8% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $545.64M | +2.4% | +8.6% |
| 7 | Binance Staked SOL | Liquid Staking | $507.80M | +2.8% | +6.0% |
| 8 | Sentora Curator | Risk Curators | $358.38M | +0.5% | +2.0% |
| 9 | CCIP | Bridge | $317.30M | +0.9% | +5.8% |
| 10 | Jupiter Staked SOL | Liquid Staking | $284.18M | +2.1% | +7.9% |
| 11 | Huma | RWA | $277.51M | +11.5% | +13.2% |
| 12 | PumpSwap | Dexs | $208.26M | +4.0% | +18.5% |

The top five protocols hold 40.4% of Solana's tracked TVL. Summed across all 368 protocols the total is $9.32B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.6% · Lending 20.5% · Dexs 15.6% · Derivatives 6.5% · Risk Curators 5.2% · Bridge 5.1%

### Tokenised assets

$516.25M of tokenised real-world assets and equities are locked on Solana - 5.536% of chain TVL.

- Huma (RWA): $277.51M
- Solstice (Basis Trading): $185.14M
- Ethena USDtb (RWA): $30.25M
- BitFi Basis (Basis Trading): $10.57M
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
- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-21
- [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) - updated 2026-12-19
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10
- [SIMD-0568: SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) - updated 2026-12-08
- [SIMD-0714: SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02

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

### Change over 24h (vs run at 2026-12-22T13:04:07Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,482.30 | 1,245.77 | -15.96% |
| Average non-vote TPS | 1,482.30 | 1,245.77 | -15.96% |
| Average slot time (ms) | 217.40 | 216.50 | -0.41% |
| Active validators | 641.00 | 641.00 | +0.00% |
| Delinquent validators | 47.00 | 49.00 | +4.26% |
| Solana TVL | 3,966,589,792.00 | 4,037,411,545.00 | +1.79% |
| SOL price | 57.21 | 59.29 | +3.64% |
| Stablecoin supply | 12,835,823,147.00 | 12,878,164,663.00 | +0.33% |
| 24h DEX volume | 956,141,674.96 | 1,448,221,498.38 | +51.47% |
| 24h chain fees | 5,636,024.39 | 6,385,406.62 | +13.30% |

### Change over 7d (vs run at 2026-12-16T08:12:15Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,562.17 | 1,245.77 | -20.25% |
| Average non-vote TPS | 1,562.16 | 1,245.77 | -20.25% |
| Average slot time (ms) | 216.90 | 216.50 | -0.18% |
| Active validators | 635.00 | 641.00 | +0.94% |
| Delinquent validators | 47.00 | 49.00 | +4.26% |
| Solana TVL | 3,915,593,377.00 | 4,037,411,545.00 | +3.11% |
| SOL price | 55.64 | 59.29 | +6.56% |
| Stablecoin supply | 13,184,720,066.00 | 12,878,164,663.00 | -2.33% |
| 24h DEX volume | 996,633,053.00 | 1,448,221,498.38 | +45.31% |
| 24h chain fees | 5,777,810.93 | 6,385,406.62 | +10.52% |

### Change over 30d (vs run at 2026-11-23T16:40:16Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,781.90 | 1,245.77 | -55.22% |
| Average non-vote TPS | 2,781.90 | 1,245.77 | -55.22% |
| Average slot time (ms) | 215.10 | 216.50 | +0.65% |
| Active validators | 659.00 | 641.00 | -2.73% |
| Delinquent validators | 26.00 | 49.00 | +88.46% |
| Solana TVL | 4,802,924,182.00 | 4,037,411,545.00 | -15.94% |
| SOL price | 74.68 | 59.29 | -20.61% |
| Stablecoin supply | 13,408,007,454.00 | 12,878,164,663.00 | -3.95% |
| 24h DEX volume | 975,738,121.97 | 1,448,221,498.38 | +48.42% |
| 24h chain fees | 5,919,028.93 | 6,385,406.62 | +7.88% |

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
