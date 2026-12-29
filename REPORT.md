# Solana Ecosystem Pulse

**Generated:** 2026-12-29T14:05:48Z · **Schema:** `1.0.0` · **Collection time:** 19.9s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.38 | +0.56% |
| Market cap | $35.44B | rank #7 |
| Total value locked | $4.09B | +0.67% |
| Stablecoin supply | $12.81B | +0.56% |
| DEX volume (24h) | $1.21B | +49.84% |
| Chain fees / REV (24h) | $6.01M | +18.23% |
| Non-vote TPS (1h avg) | 2,013 | peak 3,192 total |
| Active validators | 637 | 56 delinquent |
| Epoch 1128 | 29.13% complete | 306,152 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 174 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 2 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | DEX volume moved sharply (up 49.8% in 24h) | DEX volume changed +49.8% over the last day, past the 40% alert band. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,013.5 average over the last 60 minutes; 2,466.5 in the latest sample.
- **Total TPS:** 2,013.5 average, 3,192.2 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 217.5 ms average (target 400 ms), worst 1-minute bucket 224.7 ms.
- **Block height:** 465,420,882 at absolute slot 487,421,848.
- **Epoch 1128:** slot 125,848 of 432,000 (29.13% complete).
- **Client:** agave `4.5.2`, feature set `3542326233`. Inflation 3.491% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 100 ms |
| `solana-rpc.publicnode.com` | yes | 106 ms |
| `api.mainnet.solana.com` | yes | 87 ms |

## Validators & stake

- **637 active** validators, **56 delinquent** (8.08% by count, 0.012% by stake).
- **Total stake:** 416,325,776 SOL ($24.72B); stake rate 65.04% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.34% and top 33 hold 46.65% of active stake.
- **Commission:** median 5.0%, mean 13.46%; 204 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,226,893 | 4.138% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,290,300 | 3.913% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,608,982 | 2.789% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,514,677 | 2.526% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,888,437 | 2.375% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,174,047 | 2.204% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,050,842 | 2.174% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,165,233 | 1.961% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,955,106 | 1.671% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,605,505 | 1.587% | 5% |

## Economics

- **SOL:** $59.38 (+0.56% 24h, +3.94% 7d, -17.07% 30d). Market cap $35.44B, 24h volume $1.30B (3.68% of cap). Price source: `coingecko`.
- **TVL:** $4.09B across 371 protocols - rank #3 of 427 chains, 6.78% of all tracked chain TVL. +2.82% over 7d, -55.9% from its ATH.
- **Stablecoins:** $12.81B circulating on Solana (-0.24% 7d) - $3.13 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.21B in 24h, $8.28B over 7d across 161 venues. Volume/TVL turnover 0.295x per day.
- **REV (chain fees):** $6.01M in 24h, $189.11M over 30d. Retained chain revenue $2.29M (38.1% of fees). Annualised fees are 6.19% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,801,140 SOL circulating of 640,098,259 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $925.96M | +1.9% | +5.2% |
| 2 | Kamino Lend | Lending | $856.10M | -0.0% | -0.7% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $761.23M | -0.2% | +1.0% |
| 4 | Raydium AMM | Dexs | $673.62M | +1.9% | +3.4% |
| 5 | Jito Liquid Staking | Liquid Staking | $581.08M | +0.9% | +2.2% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $548.44M | +0.3% | +3.5% |
| 7 | Binance Staked SOL | Liquid Staking | $524.71M | -0.0% | +5.3% |
| 8 | Sentora Curator | Risk Curators | $358.22M | +0.0% | +0.4% |
| 9 | CCIP | Bridge | $318.14M | +0.0% | +1.1% |
| 10 | Jupiter Staked SOL | Liquid Staking | $290.03M | -0.7% | +4.9% |
| 11 | Huma | RWA | $287.86M | +0.0% | +15.7% |
| 12 | PumpSwap | Dexs | $215.14M | +2.8% | +5.7% |

The top five protocols hold 40.3% of Solana's tracked TVL. Summed across all 371 protocols the total is $9.42B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.4% · Lending 20.6% · Dexs 15.7% · Derivatives 6.5% · Bridge 5.1% · Risk Curators 5.1%

### Tokenised assets

$526.64M of tokenised real-world assets and equities are locked on Solana - 5.592% of chain TVL.

- Huma (RWA): $287.86M
- Solstice (Basis Trading): $185.10M
- Ethena USDtb (RWA): $30.28M
- BitFi Basis (Basis Trading): $10.81M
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

### Change over 24h (vs run at 2026-12-28T14:57:42Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,171.73 | 2,013.46 | -7.29% |
| Average non-vote TPS | 2,171.73 | 2,013.46 | -7.29% |
| Average slot time (ms) | 216.30 | 217.50 | +0.55% |
| Active validators | 639.00 | 637.00 | -0.31% |
| Delinquent validators | 54.00 | 56.00 | +3.70% |
| Solana TVL | 4,048,771,494.00 | 4,091,595,220.00 | +1.06% |
| SOL price | 58.94 | 59.38 | +0.75% |
| Stablecoin supply | 12,734,189,663.00 | 12,805,175,531.00 | +0.56% |
| 24h DEX volume | 806,949,254.23 | 1,209,024,542.56 | +49.83% |
| 24h chain fees | 5,077,447.63 | 6,008,319.97 | +18.33% |

### Change over 7d (vs run at 2026-12-22T13:04:07Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,482.30 | 2,013.46 | +35.83% |
| Average non-vote TPS | 1,482.30 | 2,013.46 | +35.83% |
| Average slot time (ms) | 217.40 | 217.50 | +0.05% |
| Active validators | 641.00 | 637.00 | -0.62% |
| Delinquent validators | 47.00 | 56.00 | +19.15% |
| Solana TVL | 3,966,589,792.00 | 4,091,595,220.00 | +3.15% |
| SOL price | 57.21 | 59.38 | +3.79% |
| Stablecoin supply | 12,835,823,147.00 | 12,805,175,531.00 | -0.24% |
| 24h DEX volume | 956,141,674.96 | 1,209,024,542.56 | +26.45% |
| 24h chain fees | 5,636,024.39 | 6,008,319.97 | +6.61% |

### Change over 30d (vs run at 2026-11-29T23:25:17Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,978.59 | 2,013.46 | +1.76% |
| Average non-vote TPS | 1,978.59 | 2,013.46 | +1.76% |
| Average slot time (ms) | 213.60 | 217.50 | +1.83% |
| Active validators | 651.00 | 637.00 | -2.15% |
| Delinquent validators | 19.00 | 56.00 | +194.74% |
| Solana TVL | 4,590,133,806.00 | 4,091,595,220.00 | -10.86% |
| SOL price | 70.12 | 59.38 | -15.32% |
| Stablecoin supply | 13,208,068,115.00 | 12,805,175,531.00 | -3.05% |
| 24h DEX volume | 806,618,363.78 | 1,209,024,542.56 | +49.89% |
| 24h chain fees | 5,483,243.17 | 6,008,319.97 | +9.58% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 19.9s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
