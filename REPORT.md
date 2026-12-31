# Solana Ecosystem Pulse

**Generated:** 2026-12-31T04:02:48Z · **Schema:** `1.0.0` · **Collection time:** 22.7s · **Sources OK:** 38/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $61.22 | +3.70% |
| Market cap | $36.54B | rank #7 |
| Total value locked | $3.95B | -4.53% |
| Stablecoin supply | $12.69B | -1.64% |
| DEX volume (24h) | $1.17B | +3.06% |
| Chain fees / REV (24h) | $6.19M | -1.61% |
| Non-vote TPS (1h avg) | 2,817 | peak 3,970 total |
| Active validators | 637 | 56 delinquent |
| Epoch 1129 | 75.31% complete | 106,666 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 178 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,816.7 average over the last 60 minutes; 3,382.7 in the latest sample.
- **Total TPS:** 2,816.7 average, 3,969.7 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.6 ms average (target 400 ms), worst 1-minute bucket 223.0 ms.
- **Block height:** 466,052,021 at absolute slot 488,053,334.
- **Epoch 1129:** slot 325,334 of 432,000 (75.31% complete).
- **Client:** agave `4.5.2`, feature set `3542326233`. Inflation 3.490% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 147 ms |
| `solana-rpc.publicnode.com` | yes | 1570 ms |
| `api.mainnet.solana.com` | yes | 116 ms |

## Validators & stake

- **637 active** validators, **56 delinquent** (8.08% by count, 0.038% by stake).
- **Total stake:** 417,168,761 SOL ($25.54B); stake rate 65.17% of total supply.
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

- **SOL:** $61.22 (+3.70% 24h, +3.71% 7d, -17.10% 30d). Market cap $36.54B, 24h volume $2.42B (6.63% of cap). Price source: `coingecko`.
- **TVL:** $3.95B across 371 protocols - rank #4 of 427 chains, 6.43% of all tracked chain TVL. -3.15% over 7d, -57.8% from its ATH.
- **Stablecoins:** $12.69B circulating on Solana (-0.52% 7d) - $3.21 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.17B in 24h, $7.38B over 7d across 160 venues. Volume/TVL turnover 0.297x per day.
- **REV (chain fees):** $6.19M in 24h, $186.69M over 30d. Retained chain revenue $2.60M (42.0% of fees). Annualised fees are 6.19% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,851,697 SOL circulating of 640,157,907 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $857.40M | -0.0% | -1.1% |
| 2 | Sanctum Validator LSTs | Liquid Staking | $777.89M | +3.3% | +1.2% |
| 3 | Jupiter Lend | Lending | $733.94M | -22.5% | -17.9% |
| 4 | Raydium AMM | Dexs | $690.23M | +3.3% | +3.8% |
| 5 | Jito Liquid Staking | Liquid Staking | $594.86M | +2.5% | +2.9% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $564.49M | +3.1% | +3.2% |
| 7 | Binance Staked SOL | Liquid Staking | $535.52M | +2.3% | +5.5% |
| 8 | Sentora Curator | Risk Curators | $357.45M | -0.3% | +0.1% |
| 9 | CCIP | Bridge | $319.10M | +0.2% | +0.6% |
| 10 | Jupiter Staked SOL | Liquid Staking | $293.90M | +3.1% | +3.3% |
| 11 | Huma | RWA | $282.29M | -1.5% | +1.8% |
| 12 | PumpSwap | Dexs | $221.69M | +4.3% | +5.7% |

The top five protocols hold 39.0% of Solana's tracked TVL. Summed across all 371 protocols the total is $9.36B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 35.4% · Lending 18.7% · Dexs 16.2% · Derivatives 6.7% · Bridge 5.2% · Risk Curators 5.1%

### Tokenised assets

$522.07M of tokenised real-world assets and equities are locked on Solana - 5.578% of chain TVL.

- Huma (RWA): $282.29M
- Solstice (Basis Trading): $185.09M
- Ethena USDtb (RWA): $30.28M
- BitFi Basis (Basis Trading): $11.38M
- Unitas USDu (Basis Trading): $6.35M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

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

### Change over 24h (vs run at 2026-12-30T03:55:25Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,419.41 | 2,816.65 | +16.42% |
| Average non-vote TPS | 2,419.41 | 2,816.65 | +16.42% |
| Average slot time (ms) | 216.30 | 216.60 | +0.14% |
| Active validators | 636.00 | 637.00 | +0.16% |
| Delinquent validators | 57.00 | 56.00 | -1.75% |
| Solana TVL | 4,107,882,605.00 | 3,949,195,911.00 | -3.86% |
| SOL price | 59.13 | 61.22 | +3.53% |
| Stablecoin supply | 12,904,617,266.00 | 12,693,919,636.00 | -1.63% |
| 24h DEX volume | 1,116,409,374.97 | 1,174,838,094.01 | +5.23% |
| 24h chain fees | 6,221,825.86 | 6,193,210.79 | -0.46% |

### Change over 7d (vs run at 2026-12-24T03:53:39Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,525.49 | 2,816.65 | +84.64% |
| Average non-vote TPS | 1,525.49 | 2,816.65 | +84.64% |
| Average slot time (ms) | 216.20 | 216.60 | +0.19% |
| Active validators | 640.00 | 637.00 | -0.47% |
| Delinquent validators | 50.00 | 56.00 | +12.00% |
| Solana TVL | 4,049,954,951.00 | 3,949,195,911.00 | -2.49% |
| SOL price | 58.97 | 61.22 | +3.82% |
| Stablecoin supply | 12,777,056,506.00 | 12,693,919,636.00 | -0.65% |
| 24h DEX volume | 1,329,963,068.71 | 1,174,838,094.01 | -11.66% |
| 24h chain fees | 6,353,050.17 | 6,193,210.79 | -2.52% |

### Change over 30d (vs run at 2026-12-01T07:59:36Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,111.05 | 2,816.65 | +153.51% |
| Average non-vote TPS | 1,111.05 | 2,816.65 | +153.51% |
| Average slot time (ms) | 214.10 | 216.60 | +1.17% |
| Active validators | 648.00 | 637.00 | -1.70% |
| Delinquent validators | 25.00 | 56.00 | +124.00% |
| Solana TVL | 4,697,394,447.00 | 3,949,195,911.00 | -15.93% |
| SOL price | 73.01 | 61.22 | -16.15% |
| Stablecoin supply | 12,864,235,035.00 | 12,693,919,636.00 | -1.32% |
| 24h DEX volume | 1,082,846,669.74 | 1,174,838,094.01 | +8.50% |
| 24h chain fees | 6,632,324.15 | 6,193,210.79 | -6.62% |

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

This run made 41 HTTP calls (38 succeeded, 3 failed) in 22.7s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)
- `github:agave_releases` - HTTP 403 (1 attempts)
- `github:simd_prs` - HTTP 403 (1 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
