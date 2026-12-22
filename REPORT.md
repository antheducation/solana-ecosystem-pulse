# Solana Ecosystem Pulse

**Generated:** 2026-12-22T13:04:07Z · **Schema:** `1.0.0` · **Collection time:** 23.5s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $57.21 | -0.78% |
| Market cap | $34.10B | rank #7 |
| Total value locked | $3.97B | -2.09% |
| Stablecoin supply | $12.84B | -0.14% |
| DEX volume (24h) | $956.14M | +11.12% |
| Chain fees / REV (24h) | $5.64M | +8.01% |
| Non-vote TPS (1h avg) | 1,482 | peak 1,970 total |
| Active validators | 641 | 47 delinquent |
| Epoch 1121 | 78.20% complete | 94,186 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 158 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,482; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,482.3 average over the last 60 minutes; 1,757.9 in the latest sample.
- **Total TPS:** 1,482.3 average, 1,970.3 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 217.4 ms average (target 400 ms), worst 1-minute bucket 223.9 ms.
- **Block height:** 462,611,165 at absolute slot 484,609,814.
- **Epoch 1121:** slot 337,814 of 432,000 (78.20% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.502% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 159 ms |
| `solana-rpc.publicnode.com` | yes | 153 ms |
| `api.mainnet.solana.com` | yes | 201 ms |

## Validators & stake

- **641 active** validators, **47 delinquent** (6.83% by count, 0.037% by stake).
- **Total stake:** 413,632,237 SOL ($23.66B); stake rate 64.66% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.22% and top 33 hold 46.27% of active stake.
- **Commission:** median 5.0%, mean 13.82%; 205 validators at 0% and 66 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,705,804 | 4.040% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,293,659 | 3.941% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,068,164 | 2.677% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,432,151 | 2.523% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,988,496 | 2.416% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,239,145 | 2.234% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,932,400 | 2.160% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,104,879 | 1.960% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,939,401 | 1.678% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,563,335 | 1.587% | 5% |

## Economics

- **SOL:** $57.21 (-0.78% 24h, +1.53% 7d, -18.45% 30d). Market cap $34.10B, 24h volume $1.99B (5.83% of cap). Price source: `coingecko`.
- **TVL:** $3.97B across 365 protocols - rank #2 of 426 chains, 6.79% of all tracked chain TVL. +1.02% over 7d, -58.1% from its ATH.
- **Stablecoins:** $12.84B circulating on Solana (-2.69% 7d) - $3.24 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $956.14M in 24h, $6.99B over 7d across 160 venues. Volume/TVL turnover 0.241x per day.
- **REV (chain fees):** $5.64M in 24h, $195.70M over 30d. Retained chain revenue $2.23M (39.5% of fees). Annualised fees are 6.03% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,967,952 SOL circulating of 639,676,794 total (93.17%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $877.84M | -2.6% | -1.2% |
| 2 | Kamino Lend | Lending | $857.99M | +0.1% | -2.1% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $744.70M | -0.1% | +4.0% |
| 4 | Raydium AMM | Dexs | $648.06M | -0.2% | +2.9% |
| 5 | Jito Liquid Staking | Liquid Staking | $565.89M | +0.4% | +1.7% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $533.08M | +0.6% | +5.5% |
| 7 | Binance Staked SOL | Liquid Staking | $494.08M | -0.8% | +2.2% |
| 8 | Sentora Curator | Risk Curators | $356.66M | +0.2% | +1.3% |
| 9 | CCIP | Bridge | $314.54M | +1.2% | +5.4% |
| 10 | Jupiter Staked SOL | Liquid Staking | $278.25M | -0.6% | +4.5% |
| 11 | Huma | RWA | $248.95M | +0.7% | +1.0% |
| 12 | PumpSwap | Dexs | $200.18M | -2.7% | +11.5% |

The top five protocols hold 40.6% of Solana's tracked TVL. Summed across all 365 protocols the total is $9.11B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.5% · Lending 20.7% · Dexs 15.6% · Derivatives 6.5% · Risk Curators 5.3% · Bridge 5.2%

### Tokenised assets

$487.22M of tokenised real-world assets and equities are locked on Solana - 5.349% of chain TVL.

- Huma (RWA): $248.95M
- Solstice (Basis Trading): $185.04M
- Ethena USDtb (RWA): $30.26M
- BitFi Basis (Basis Trading): $10.20M
- Unitas USDu (Basis Trading): $6.34M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

### Validator client releases (Agave)

| Tag | Published | Channel |
|---|---|---|
| [v4.5.2](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) | 2026-12-22 | pre-release |
| [v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) | 2026-12-16 | pre-release |
| [v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | 2026-12-08 | stable |
| [v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | 2026-12-08 | pre-release |
| [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | 2026-11-27 | stable |

### Open SIMD proposals (live from the SIMD repository)

- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-22
- [SIMD-0772: SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-22
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-21
- [SIMD-0676: Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) - updated 2026-12-21
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-21
- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-21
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

### Change over 24h (vs run at 2026-12-21T13:40:45Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,396.84 | 1,482.30 | +6.12% |
| Average non-vote TPS | 1,396.84 | 1,482.30 | +6.12% |
| Average slot time (ms) | 216.70 | 217.40 | +0.32% |
| Active validators | 642.00 | 641.00 | -0.16% |
| Delinquent validators | 45.00 | 47.00 | +4.44% |
| Solana TVL | 3,997,529,118.00 | 3,966,589,792.00 | -0.77% |
| SOL price | 57.59 | 57.21 | -0.66% |
| Stablecoin supply | 12,854,509,326.00 | 12,835,823,147.00 | -0.15% |
| 24h DEX volume | 860,482,504.53 | 956,141,674.96 | +11.12% |
| 24h chain fees | 5,216,147.13 | 5,636,024.39 | +8.05% |

### Change over 7d (vs run at 2026-12-15T17:18:02Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,123.10 | 1,482.30 | -30.18% |
| Average non-vote TPS | 2,123.10 | 1,482.30 | -30.18% |
| Average slot time (ms) | 216.80 | 217.40 | +0.28% |
| Active validators | 636.00 | 641.00 | +0.79% |
| Delinquent validators | 46.00 | 47.00 | +2.17% |
| Solana TVL | 3,933,886,719.00 | 3,966,589,792.00 | +0.83% |
| SOL price | 55.50 | 57.21 | +3.08% |
| Stablecoin supply | 13,192,625,221.00 | 12,835,823,147.00 | -2.70% |
| 24h DEX volume | 972,037,112.11 | 956,141,674.96 | -1.64% |
| 24h chain fees | 5,889,308.94 | 5,636,024.39 | -4.30% |

### Change over 30d (vs run at 2026-11-22T22:53:49Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,892.44 | 1,482.30 | -21.67% |
| Average non-vote TPS | 1,892.44 | 1,482.30 | -21.67% |
| Average slot time (ms) | 215.30 | 217.40 | +0.98% |
| Active validators | 662.00 | 641.00 | -3.17% |
| Delinquent validators | 23.00 | 47.00 | +104.35% |
| Solana TVL | 4,630,499,032.00 | 3,966,589,792.00 | -14.34% |
| SOL price | 70.17 | 57.21 | -18.47% |
| Stablecoin supply | 13,365,903,932.00 | 12,835,823,147.00 | -3.97% |
| 24h DEX volume | 1,345,931,988.87 | 956,141,674.96 | -28.96% |
| 24h chain fees | 7,588,213.38 | 5,636,024.39 | -25.73% |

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
