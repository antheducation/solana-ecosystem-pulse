# Solana Ecosystem Pulse

**Generated:** 2026-12-30T23:01:11Z · **Schema:** `1.0.0` · **Collection time:** 20.4s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.81 | +0.72% |
| Market cap | $35.70B | rank #7 |
| Total value locked | $4.06B | -0.90% |
| Stablecoin supply | $12.91B | +0.79% |
| DEX volume (24h) | $1.14B | -5.72% |
| Chain fees / REV (24h) | $6.30M | +5.42% |
| Non-vote TPS (1h avg) | 2,707 | peak 4,337 total |
| Active validators | 637 | 56 delinquent |
| Epoch 1129 | 55.95% complete | 190,284 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 178 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,707.3 average over the last 60 minutes; 2,492.0 in the latest sample.
- **Total TPS:** 2,707.3 average, 4,336.5 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.4 ms average (target 400 ms), worst 1-minute bucket 223.0 ms.
- **Block height:** 465,968,456 at absolute slot 487,969,716.
- **Epoch 1129:** slot 241,716 of 432,000 (55.95% complete).
- **Client:** agave `4.5.2`, feature set `3542326233`. Inflation 3.490% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 170 ms |
| `solana-rpc.publicnode.com` | yes | 127 ms |
| `api.mainnet.solana.com` | yes | 124 ms |

## Validators & stake

- **637 active** validators, **56 delinquent** (8.08% by count, 0.038% by stake).
- **Total stake:** 417,168,761 SOL ($24.95B); stake rate 65.17% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.28% and top 33 hold 46.61% of active stake.
- **Commission:** median 5.0%, mean 13.91%; 204 validators at 0% and 66 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,255,460 | 4.138% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,295,537 | 3.908% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,624,551 | 2.788% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,514,097 | 2.521% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,891,075 | 2.372% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,178,527 | 2.201% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,907,105 | 2.136% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,165,666 | 1.958% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,956,577 | 1.668% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,610,882 | 1.585% | 5% |

## Economics

- **SOL:** $59.81 (+0.72% 24h, +1.72% 7d, -16.20% 30d). Market cap $35.70B, 24h volume $1.84B (5.17% of cap). Price source: `coingecko`.
- **TVL:** $4.06B across 371 protocols - rank #3 of 427 chains, 6.73% of all tracked chain TVL. +0.15% over 7d, -56.2% from its ATH.
- **Stablecoins:** $12.91B circulating on Solana (+0.22% 7d) - $3.18 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.14B in 24h, $7.97B over 7d across 160 venues. Volume/TVL turnover 0.281x per day.
- **REV (chain fees):** $6.30M in 24h, $189.16M over 30d. Retained chain revenue $2.57M (40.8% of fees). Annualised fees are 6.44% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,851,834 SOL circulating of 640,158,043 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $922.65M | -2.6% | +2.3% |
| 2 | Kamino Lend | Lending | $847.62M | -0.9% | -3.0% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $753.31M | +0.5% | -2.4% |
| 4 | Raydium AMM | Dexs | $663.27M | -0.2% | +1.0% |
| 5 | Jito Liquid Staking | Liquid Staking | $571.24M | -1.0% | -2.2% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $545.96M | +0.1% | -0.5% |
| 7 | Binance Staked SOL | Liquid Staking | $524.69M | +0.8% | +2.7% |
| 8 | Sentora Curator | Risk Curators | $356.94M | -0.4% | -0.3% |
| 9 | CCIP | Bridge | $319.06M | +0.2% | +0.6% |
| 10 | Huma | RWA | $287.37M | -0.2% | +14.1% |
| 11 | Jupiter Staked SOL | Liquid Staking | $282.04M | -0.7% | -1.4% |
| 12 | PumpSwap | Dexs | $212.07M | +0.6% | +2.3% |

The top five protocols hold 40.2% of Solana's tracked TVL. Summed across all 371 protocols the total is $9.35B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.3% · Lending 20.6% · Dexs 15.7% · Derivatives 6.5% · Bridge 5.2% · Risk Curators 5.1%

### Tokenised assets

$526.56M of tokenised real-world assets and equities are locked on Solana - 5.632% of chain TVL.

- Huma (RWA): $287.37M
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

- [SIMD-XXXX: Native Signer Policy](https://github.com/solana-foundation/solana-improvement-documents/pull/798) - updated 2026-12-30
- [SIMD-0792: SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) - updated 2026-12-26
- [SIMD-0385: SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) - updated 2026-12-25
- [SIMD-0433: Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) - updated 2026-12-25
- [SIMD-0791: SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-25
- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-21
- [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) - updated 2026-12-19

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

### Change over 24h (vs run at 2026-12-29T22:54:18Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,470.47 | 2,707.32 | +9.59% |
| Average non-vote TPS | 2,470.47 | 2,707.32 | +9.59% |
| Average slot time (ms) | 217.30 | 216.40 | -0.41% |
| Active validators | 636.00 | 637.00 | +0.16% |
| Delinquent validators | 57.00 | 56.00 | -1.75% |
| Solana TVL | 4,087,927,838.00 | 4,060,375,203.00 | -0.67% |
| SOL price | 59.30 | 59.81 | +0.86% |
| Stablecoin supply | 12,805,474,546.00 | 12,906,501,864.00 | +0.79% |
| 24h DEX volume | 1,209,024,542.83 | 1,139,906,819.97 | -5.72% |
| 24h chain fees | 6,008,319.97 | 6,300,761.48 | +4.87% |

### Change over 7d (vs run at 2026-12-23T22:21:16Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,272.92 | 2,707.32 | +19.11% |
| Average non-vote TPS | 2,272.92 | 2,707.32 | +19.11% |
| Average slot time (ms) | 216.80 | 216.40 | -0.18% |
| Active validators | 641.00 | 637.00 | -0.62% |
| Delinquent validators | 49.00 | 56.00 | +14.29% |
| Solana TVL | 4,046,285,942.00 | 4,060,375,203.00 | +0.35% |
| SOL price | 59.30 | 59.81 | +0.86% |
| Stablecoin supply | 12,878,698,080.00 | 12,906,501,864.00 | +0.22% |
| 24h DEX volume | 1,448,221,498.38 | 1,139,906,819.97 | -21.29% |
| 24h chain fees | 6,389,247.62 | 6,300,761.48 | -1.38% |

### Change over 30d (vs run at 2026-11-30T17:36:04Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,774.92 | 2,707.32 | -2.44% |
| Average non-vote TPS | 2,774.92 | 2,707.32 | -2.44% |
| Average slot time (ms) | 214.80 | 216.40 | +0.74% |
| Active validators | 650.00 | 637.00 | -2.00% |
| Delinquent validators | 23.00 | 56.00 | +143.48% |
| Solana TVL | 4,587,929,760.00 | 4,060,375,203.00 | -11.50% |
| SOL price | 70.95 | 59.81 | -15.70% |
| Stablecoin supply | 12,885,247,542.00 | 12,906,501,864.00 | +0.16% |
| 24h DEX volume | 955,000,583.16 | 1,139,906,819.97 | +19.36% |
| 24h chain fees | 5,815,225.66 | 6,300,761.48 | +8.35% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 20.4s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
