# Solana Ecosystem Pulse

**Generated:** 2026-12-25T12:44:49Z · **Schema:** `1.0.0` · **Collection time:** 20.8s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $62.37 | +3.09% |
| Market cap | $37.21B | rank #7 |
| Total value locked | $4.17B | +2.99% |
| Stablecoin supply | $12.90B | +1.14% |
| DEX volume (24h) | $1.42B | +13.75% |
| Chain fees / REV (24h) | $5.62M | -10.65% |
| Non-vote TPS (1h avg) | 1,359 | peak 1,896 total |
| Active validators | 640 | 50 delinquent |
| Epoch 1124 | 54.10% complete | 198,267 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 165 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,359; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,358.9 average over the last 60 minutes; 1,184.0 in the latest sample.
- **Total TPS:** 1,358.9 average, 1,896.0 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.1 ms average (target 400 ms), worst 1-minute bucket 221.4 ms.
- **Block height:** 463,802,054 at absolute slot 485,801,733.
- **Epoch 1124:** slot 233,733 of 432,000 (54.10% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.497% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 117 ms |
| `solana-rpc.publicnode.com` | yes | 165 ms |
| `api.mainnet.solana.com` | yes | 146 ms |

## Validators & stake

- **640 active** validators, **50 delinquent** (7.25% by count, 0.104% by stake).
- **Total stake:** 416,606,916 SOL ($25.98B); stake rate 65.11% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.18% and top 33 hold 46.58% of active stake.
- **Commission:** median 5.0%, mean 14.28%; 202 validators at 0% and 65 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,203,129 | 4.134% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,288,387 | 3.914% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,112,926 | 2.670% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,463,897 | 2.514% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,881,856 | 2.374% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,248,954 | 2.222% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,931,338 | 2.146% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,139,604 | 1.956% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,743 | 1.670% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,587,477 | 1.583% | 5% |

## Economics

- **SOL:** $62.37 (+3.09% 24h, +12.89% 7d, -7.56% 30d). Market cap $37.21B, 24h volume $3.05B (8.21% of cap). Price source: `coingecko`.
- **TVL:** $4.17B across 370 protocols - rank #3 of 426 chains, 6.75% of all tracked chain TVL. +5.94% over 7d, -55.1% from its ATH.
- **Stablecoins:** $12.90B circulating on Solana (-1.60% 7d) - $3.10 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.42B in 24h, $7.79B over 7d across 161 venues. Volume/TVL turnover 0.340x per day.
- **REV (chain fees):** $5.62M in 24h, $192.47M over 30d. Retained chain revenue $2.16M (38.3% of fees). Annualised fees are 5.52% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,582,287 SOL circulating of 639,857,611 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $918.90M | +0.8% | +4.5% |
| 2 | Kamino Lend | Lending | $875.63M | +0.2% | +1.2% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $792.87M | +0.9% | +11.3% |
| 4 | Raydium AMM | Dexs | $693.64M | +2.2% | +8.8% |
| 5 | Jito Liquid Staking | Liquid Staking | $607.95M | +2.9% | +10.2% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $569.98M | +2.8% | +10.5% |
| 7 | Binance Staked SOL | Liquid Staking | $538.32M | +3.6% | +10.6% |
| 8 | Sentora Curator | Risk Curators | $358.14M | -0.0% | +0.7% |
| 9 | CCIP | Bridge | $318.73M | +0.4% | +3.3% |
| 10 | Jupiter Staked SOL | Liquid Staking | $300.85M | +3.2% | +10.0% |
| 11 | Huma | RWA | $277.14M | -0.2% | +12.2% |
| 12 | PumpSwap | Dexs | $222.27M | +3.4% | +20.8% |

The top five protocols hold 40.4% of Solana's tracked TVL. Summed across all 370 protocols the total is $9.64B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 35.0% · Lending 20.3% · Dexs 15.8% · Derivatives 6.5% · Bridge 5.0% · Risk Curators 5.0%

### Tokenised assets

$516.64M of tokenised real-world assets and equities are locked on Solana - 5.360% of chain TVL.

- Huma (RWA): $277.14M
- Solstice (Basis Trading): $185.11M
- Ethena USDtb (RWA): $30.30M
- BitFi Basis (Basis Trading): $11.26M
- Unitas USDu (Basis Trading): $6.34M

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

- [SIMD-0385: SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) - updated 2026-12-25
- [SIMD-0433: Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) - updated 2026-12-25
- [SIMD-0791: SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-25
- [SIMD-0792: SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) - updated 2026-12-25
- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-21
- [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) - updated 2026-12-19
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10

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

### Change over 24h (vs run at 2026-12-24T12:53:37Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,488.14 | 1,358.94 | -8.68% |
| Average non-vote TPS | 1,488.14 | 1,358.94 | -8.68% |
| Average slot time (ms) | 217.50 | 216.10 | -0.64% |
| Active validators | 640.00 | 640.00 | +0.00% |
| Delinquent validators | 50.00 | 50.00 | +0.00% |
| Solana TVL | 4,107,499,971.00 | 4,167,917,431.00 | +1.47% |
| SOL price | 60.57 | 62.37 | +2.97% |
| Stablecoin supply | 12,758,793,048.00 | 12,904,954,046.00 | +1.15% |
| 24h DEX volume | 1,244,080,667.71 | 1,415,097,489.10 | +13.75% |
| 24h chain fees | 6,392,357.13 | 5,624,566.93 | -12.01% |

### Change over 7d (vs run at 2026-12-18T11:41:37Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,338.56 | 1,358.94 | +1.52% |
| Average non-vote TPS | 1,338.56 | 1,358.94 | +1.52% |
| Average slot time (ms) | 217.20 | 216.10 | -0.51% |
| Active validators | 640.00 | 640.00 | +0.00% |
| Delinquent validators | 44.00 | 50.00 | +13.64% |
| Solana TVL | 3,897,071,996.00 | 4,167,917,431.00 | +6.95% |
| SOL price | 55.30 | 62.37 | +12.78% |
| Stablecoin supply | 13,102,421,106.00 | 12,904,954,046.00 | -1.51% |
| 24h DEX volume | 1,054,907,174.59 | 1,415,097,489.10 | +34.14% |
| 24h chain fees | 6,104,385.30 | 5,624,566.93 | -7.86% |

### Change over 30d (vs run at 2026-11-25T16:18:44Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,791.23 | 1,358.94 | -51.31% |
| Average non-vote TPS | 2,791.23 | 1,358.94 | -51.31% |
| Average slot time (ms) | 214.80 | 216.10 | +0.61% |
| Active validators | 659.00 | 640.00 | -2.88% |
| Delinquent validators | 28.00 | 50.00 | +78.57% |
| Solana TVL | 4,442,324,165.00 | 4,167,917,431.00 | -6.18% |
| SOL price | 67.77 | 62.37 | -7.97% |
| Stablecoin supply | 13,517,716,588.00 | 12,904,954,046.00 | -4.53% |
| 24h DEX volume | 1,456,787,101.44 | 1,415,097,489.10 | -2.86% |
| 24h chain fees | 7,153,686.50 | 5,624,566.93 | -21.38% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 20.7s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
