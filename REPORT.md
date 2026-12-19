# Solana Ecosystem Pulse

**Generated:** 2026-12-19T02:52:47Z · **Schema:** `1.0.0` · **Collection time:** 18.5s · **Sources OK:** 38/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.35 | +7.42% |
| Market cap | $35.36B | rank #7 |
| Total value locked | $4.05B | +2.44% |
| Stablecoin supply | $12.98B | -0.96% |
| DEX volume (24h) | $1.07B | +0.40% |
| Chain fees / REV (24h) | $6.36M | +3.81% |
| Non-vote TPS (1h avg) | 1,606 | peak 2,036 total |
| Active validators | 640 | 44 delinquent |
| Epoch 1118 | 61.76% complete | 165,191 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 151 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,606.2 average over the last 60 minutes; 1,927.0 in the latest sample.
- **Total TPS:** 1,606.2 average, 2,035.8 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 217.4 ms average (target 400 ms), worst 1-minute bucket 223.0 ms.
- **Block height:** 461,244,535 at absolute slot 483,242,809.
- **Epoch 1118:** slot 266,809 of 432,000 (61.76% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.507% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 178 ms |
| `solana-rpc.publicnode.com` | yes | 122 ms |
| `api.mainnet.solana.com` | yes | 105 ms |

## Validators & stake

- **640 active** validators, **44 delinquent** (6.43% by count, 0.012% by stake).
- **Total stake:** 413,000,497 SOL ($24.51B); stake rate 64.58% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.15% and top 33 hold 46.29% of active stake.
- **Commission:** median 5.0%, mean 13.67%; 206 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,545,408 | 4.007% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,296,380 | 3.946% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,045,708 | 2.675% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,323,790 | 2.500% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,984,767 | 2.418% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,219,285 | 2.233% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,921,892 | 2.161% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,082,196 | 1.957% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,932,650 | 1.679% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,523,885 | 1.580% | 5% |

## Economics

- **SOL:** $59.35 (+7.42% 24h, +3.06% 7d, -19.21% 30d). Market cap $35.36B, 24h volume $3.31B (9.35% of cap). Price source: `coingecko`.
- **TVL:** $4.05B across 367 protocols - rank #2 of 427 chains, 6.69% of all tracked chain TVL. +0.57% over 7d, -57.2% from its ATH.
- **Stablecoins:** $12.98B circulating on Solana (-2.44% 7d) - $3.21 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.07B in 24h, $6.19B over 7d across 159 venues. Volume/TVL turnover 0.265x per day.
- **REV (chain fees):** $6.36M in 24h, $203.90M over 30d. Retained chain revenue $2.66M (41.8% of fees). Annualised fees are 6.57% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,703,330 SOL circulating of 639,495,551 total (93.15%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $909.74M | +3.4% | +2.7% |
| 2 | Kamino Lend | Lending | $863.38M | -0.2% | -5.1% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $771.09M | +7.3% | +2.7% |
| 4 | Raydium AMM | Dexs | $652.71M | +1.7% | +0.2% |
| 5 | Jito Liquid Staking | Liquid Staking | $574.52M | +4.5% | +0.2% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $541.21M | +5.0% | +6.3% |
| 7 | Binance Staked SOL | Liquid Staking | $510.48M | +5.6% | -0.7% |
| 8 | Sentora Curator | Risk Curators | $357.09M | +0.5% | +1.1% |
| 9 | CCIP | Bridge | $310.39M | +0.6% | +4.8% |
| 10 | Jupiter Staked SOL | Liquid Staking | $287.58M | +5.2% | +4.4% |
| 11 | Huma | RWA | $248.87M | +0.8% | +1.8% |
| 12 | PumpSwap | Dexs | $213.37M | +4.7% | +5.3% |

The top five protocols hold 40.6% of Solana's tracked TVL. Summed across all 367 protocols the total is $9.29B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.8% · Lending 20.8% · Dexs 15.7% · Derivatives 6.4% · Risk Curators 5.2% · Bridge 5.0%

### Tokenised assets

$487.37M of tokenised real-world assets and equities are locked on Solana - 5.246% of chain TVL.

- Huma (RWA): $248.87M
- Solstice (Basis Trading): $185.11M
- Ethena USDtb (RWA): $30.26M
- BitFi Basis (Basis Trading): $10.33M
- Unitas USDu (Basis Trading): $6.33M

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

### Change over 24h (vs run at 2026-12-18T02:56:10Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,598.73 | 1,606.23 | +0.47% |
| Average non-vote TPS | 1,598.73 | 1,606.23 | +0.47% |
| Average slot time (ms) | 217.60 | 217.40 | -0.09% |
| Active validators | 639.00 | 640.00 | +0.16% |
| Delinquent validators | 44.00 | 44.00 | +0.00% |
| Solana TVL | 3,961,557,491.00 | 4,048,231,228.00 | +2.19% |
| SOL price | 55.28 | 59.35 | +7.36% |
| Stablecoin supply | 13,102,038,549.00 | 12,977,119,025.00 | -0.95% |
| 24h DEX volume | 1,080,375,400.59 | 1,071,488,252.67 | -0.82% |
| 24h chain fees | 6,223,826.30 | 6,361,492.44 | +2.21% |

### Change over 7d (vs run at 2026-12-11T22:33:12Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,374.61 | 1,606.23 | -32.36% |
| Average non-vote TPS | 2,374.61 | 1,606.23 | -32.36% |
| Average slot time (ms) | 215.00 | 217.40 | +1.12% |
| Active validators | 636.00 | 640.00 | +0.63% |
| Delinquent validators | 42.00 | 44.00 | +4.76% |
| Solana TVL | 3,994,285,353.00 | 4,048,231,228.00 | +1.35% |
| SOL price | 57.11 | 59.35 | +3.92% |
| Stablecoin supply | 13,216,482,367.00 | 12,977,119,025.00 | -1.81% |
| 24h DEX volume | 1,106,304,857.45 | 1,071,488,252.67 | -3.15% |
| 24h chain fees | 5,951,103.74 | 6,361,492.44 | +6.90% |

### Change over 30d (vs run at 2026-11-18T23:39:14Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,148.25 | 1,606.23 | -25.23% |
| Average non-vote TPS | 2,148.25 | 1,606.23 | -25.23% |
| Average slot time (ms) | 215.30 | 217.40 | +0.98% |
| Active validators | 660.00 | 640.00 | -3.03% |
| Delinquent validators | 25.00 | 44.00 | +76.00% |
| Solana TVL | 4,729,553,664.00 | 4,048,231,228.00 | -14.41% |
| SOL price | 73.41 | 59.35 | -19.15% |
| Stablecoin supply | 13,976,223,818.00 | 12,977,119,025.00 | -7.15% |
| 24h DEX volume | 1,509,645,641.17 | 1,071,488,252.67 | -29.02% |
| 24h chain fees | 8,200,783.62 | 6,361,492.44 | -22.43% |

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

This run made 41 HTTP calls (38 succeeded, 3 failed) in 18.5s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)
- `github:agave_releases` - HTTP 403 (1 attempts)
- `github:simd_prs` - HTTP 403 (1 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
