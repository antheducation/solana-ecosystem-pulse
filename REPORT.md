# Solana Ecosystem Pulse

**Generated:** 2026-12-28T14:57:42Z · **Schema:** `1.0.0` · **Collection time:** 23.4s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $58.94 | -2.46% |
| Market cap | $35.17B | rank #7 |
| Total value locked | $4.05B | -0.73% |
| Stablecoin supply | $12.73B | -0.86% |
| DEX volume (24h) | $806.95M | -11.14% |
| Chain fees / REV (24h) | $5.08M | -4.61% |
| Non-vote TPS (1h avg) | 2,172 | peak 3,009 total |
| Active validators | 639 | 54 delinquent |
| Epoch 1127 | 40.18% complete | 258,406 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 173 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,171.7 average over the last 60 minutes; 2,106.3 in the latest sample.
- **Total TPS:** 2,171.7 average, 3,009.0 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.3 ms average (target 400 ms), worst 1-minute bucket 223.0 ms.
- **Block height:** 465,036,696 at absolute slot 487,037,594.
- **Epoch 1127:** slot 173,594 of 432,000 (40.18% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.493% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 139 ms |
| `solana-rpc.publicnode.com` | yes | 255 ms |
| `api.mainnet.solana.com` | yes | 171 ms |

## Validators & stake

- **639 active** validators, **54 delinquent** (7.79% by count, 0.010% by stake).
- **Total stake:** 416,794,076 SOL ($24.57B); stake rate 65.12% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.21% and top 33 hold 46.61% of active stake.
- **Commission:** median 5.0%, mean 13.42%; 206 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,230,478 | 4.134% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,299,722 | 3.911% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,346,919 | 2.723% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,451,857 | 2.508% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,886,366 | 2.372% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,169,867 | 2.200% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,970,865 | 2.153% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,156,652 | 1.957% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,995 | 1.668% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,606,114 | 1.585% | 5% |

## Economics

- **SOL:** $58.94 (-2.46% 24h, +2.07% 7d, -16.06% 30d). Market cap $35.17B, 24h volume $1.65B (4.70% of cap). Price source: `coingecko`.
- **TVL:** $4.05B across 370 protocols - rank #3 of 426 chains, 6.71% of all tracked chain TVL. -0.05% over 7d, -56.4% from its ATH.
- **Stablecoins:** $12.73B circulating on Solana (-0.94% 7d) - $3.15 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $806.95M in 24h, $8.02B over 7d across 161 venues. Volume/TVL turnover 0.199x per day.
- **REV (chain fees):** $5.08M in 24h, $188.62M over 30d. Retained chain revenue $2.10M (41.4% of fees). Annualised fees are 5.27% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,746,461 SOL circulating of 640,038,073 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $908.70M | -0.3% | -0.2% |
| 2 | Kamino Lend | Lending | $854.01M | -1.0% | -1.6% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $762.52M | -1.3% | -0.5% |
| 4 | Raydium AMM | Dexs | $661.39M | -2.3% | +0.1% |
| 5 | Jito Liquid Staking | Liquid Staking | $575.94M | -2.1% | -0.6% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $547.67M | -1.6% | +1.2% |
| 7 | Binance Staked SOL | Liquid Staking | $524.73M | -1.0% | +2.6% |
| 8 | Sentora Curator | Risk Curators | $358.53M | +0.1% | +0.7% |
| 9 | CCIP | Bridge | $318.13M | -0.2% | +2.4% |
| 10 | Jupiter Staked SOL | Liquid Staking | $292.12M | -0.8% | +2.6% |
| 11 | Huma | RWA | $287.78M | +0.3% | +15.5% |
| 12 | PumpSwap | Dexs | $209.23M | -3.5% | -0.1% |

The top five protocols hold 40.2% of Solana's tracked TVL. Summed across all 370 protocols the total is $9.36B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.5% · Lending 20.5% · Dexs 15.6% · Derivatives 6.5% · Risk Curators 5.1% · Bridge 5.1%

### Tokenised assets

$526.89M of tokenised real-world assets and equities are locked on Solana - 5.627% of chain TVL.

- Huma (RWA): $287.78M
- Solstice (Basis Trading): $185.15M
- Ethena USDtb (RWA): $30.28M
- BitFi Basis (Basis Trading): $10.90M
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

- [SIMD-0792: SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) - updated 2026-12-26
- [SIMD-0385: SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) - updated 2026-12-25
- [SIMD-0433: Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) - updated 2026-12-25
- [SIMD-0791: SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-25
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

### Change over 24h (vs run at 2026-12-27T12:14:50Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,436.61 | 2,171.73 | +51.17% |
| Average non-vote TPS | 1,436.61 | 2,171.73 | +51.17% |
| Average slot time (ms) | 216.00 | 216.30 | +0.14% |
| Active validators | 638.00 | 639.00 | +0.16% |
| Delinquent validators | 53.00 | 54.00 | +1.89% |
| Solana TVL | 4,100,967,771.00 | 4,048,771,494.00 | -1.27% |
| SOL price | 60.51 | 58.94 | -2.59% |
| Stablecoin supply | 12,843,942,475.00 | 12,734,189,663.00 | -0.85% |
| 24h DEX volume | 908,110,209.40 | 806,949,254.23 | -11.14% |
| 24h chain fees | 5,291,619.57 | 5,077,447.63 | -4.05% |

### Change over 7d (vs run at 2026-12-21T13:40:45Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,396.84 | 2,171.73 | +55.47% |
| Average non-vote TPS | 1,396.84 | 2,171.73 | +55.47% |
| Average slot time (ms) | 216.70 | 216.30 | -0.18% |
| Active validators | 642.00 | 639.00 | -0.47% |
| Delinquent validators | 45.00 | 54.00 | +20.00% |
| Solana TVL | 3,997,529,118.00 | 4,048,771,494.00 | +1.28% |
| SOL price | 57.59 | 58.94 | +2.34% |
| Stablecoin supply | 12,854,509,326.00 | 12,734,189,663.00 | -0.94% |
| 24h DEX volume | 860,482,504.53 | 806,949,254.23 | -6.22% |
| 24h chain fees | 5,216,147.13 | 5,077,447.63 | -2.66% |

### Change over 30d (vs run at 2026-11-28T23:01:43Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,693.94 | 2,171.73 | +28.21% |
| Average non-vote TPS | 1,693.94 | 2,171.73 | +28.21% |
| Average slot time (ms) | 212.80 | 216.30 | +1.64% |
| Active validators | 655.00 | 639.00 | -2.44% |
| Delinquent validators | 10.00 | 54.00 | +440.00% |
| Solana TVL | 4,572,857,662.00 | 4,048,771,494.00 | -11.46% |
| SOL price | 70.55 | 58.94 | -16.46% |
| Stablecoin supply | 13,388,667,279.00 | 12,734,189,663.00 | -4.89% |
| 24h DEX volume | 1,031,541,693.38 | 806,949,254.23 | -21.77% |
| 24h chain fees | 5,787,664.67 | 5,077,447.63 | -12.27% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 23.4s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
