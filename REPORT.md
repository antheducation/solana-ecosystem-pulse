# Solana Ecosystem Pulse

**Generated:** 2026-12-24T03:53:39Z · **Schema:** `1.0.0` · **Collection time:** 19.2s · **Sources OK:** 38/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $58.97 | +0.85% |
| Market cap | $35.18B | rank #7 |
| Total value locked | $4.05B | -0.11% |
| Stablecoin supply | $12.78B | -0.79% |
| DEX volume (24h) | $1.33B | -8.17% |
| Chain fees / REV (24h) | $6.35M | -0.24% |
| Non-vote TPS (1h avg) | 1,525 | peak 1,949 total |
| Active validators | 640 | 50 delinquent |
| Epoch 1123 | 27.64% complete | 312,592 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 161 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,525.5 average over the last 60 minutes; 1,469.7 in the latest sample.
- **Total TPS:** 1,525.5 average, 1,948.5 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.2 ms average (target 400 ms), worst 1-minute bucket 223.0 ms.
- **Block height:** 463,256,625 at absolute slot 485,255,408.
- **Epoch 1123:** slot 119,408 of 432,000 (27.64% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.499% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 188 ms |
| `solana-rpc.publicnode.com` | yes | 123 ms |
| `api.mainnet.solana.com` | yes | 121 ms |

## Validators & stake

- **640 active** validators, **50 delinquent** (7.25% by count, 0.036% by stake).
- **Total stake:** 416,202,155 SOL ($24.54B); stake rate 65.05% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.07% and top 33 hold 46.45% of active stake.
- **Commission:** median 5.0%, mean 14.12%; 203 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,735,594 | 4.022% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,308,047 | 3.920% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,091,278 | 2.666% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,473,619 | 2.517% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,878,026 | 2.374% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,256,039 | 2.225% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,923,483 | 2.145% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,127,460 | 1.953% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,412 | 1.671% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,576,669 | 1.581% | 5% |

## Economics

- **SOL:** $58.97 (+0.85% 24h, +6.89% 7d, -16.87% 30d). Market cap $35.18B, 24h volume $2.81B (7.99% of cap). Price source: `coingecko`.
- **TVL:** $4.05B across 367 protocols - rank #3 of 426 chains, 6.77% of all tracked chain TVL. +4.49% over 7d, -56.3% from its ATH.
- **Stablecoins:** $12.78B circulating on Solana (-2.81% 7d) - $3.15 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.33B in 24h, $6.91B over 7d across 160 venues. Volume/TVL turnover 0.328x per day.
- **REV (chain fees):** $6.35M in 24h, $193.19M over 30d. Retained chain revenue $2.47M (38.9% of fees). Annualised fees are 6.59% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,527,666 SOL circulating of 639,797,556 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $895.59M | +0.7% | +1.2% |
| 2 | Kamino Lend | Lending | $866.82M | -0.1% | +2.8% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $767.53M | +0.4% | +10.8% |
| 4 | Raydium AMM | Dexs | $665.29M | -2.5% | +6.7% |
| 5 | Jito Liquid Staking | Liquid Staking | $577.26M | -0.2% | +6.2% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $545.80M | +0.8% | +8.6% |
| 7 | Binance Staked SOL | Liquid Staking | $508.79M | +0.8% | +8.7% |
| 8 | Sentora Curator | Risk Curators | $357.72M | -0.1% | +0.9% |
| 9 | CCIP | Bridge | $317.25M | -0.0% | +3.3% |
| 10 | Jupiter Staked SOL | Liquid Staking | $285.06M | +1.5% | +9.3% |
| 11 | Huma | RWA | $277.23M | +10.1% | +12.5% |
| 12 | PumpSwap | Dexs | $209.75M | +1.2% | +20.9% |

The top five protocols hold 40.4% of Solana's tracked TVL. Summed across all 367 protocols the total is $9.34B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.6% · Lending 20.5% · Dexs 15.6% · Derivatives 6.5% · Risk Curators 5.1% · Bridge 5.1%

### Tokenised assets

$515.90M of tokenised real-world assets and equities are locked on Solana - 5.522% of chain TVL.

- Huma (RWA): $277.23M
- Solstice (Basis Trading): $185.07M
- Ethena USDtb (RWA): $30.25M
- BitFi Basis (Basis Trading): $10.57M
- Unitas USDu (Basis Trading): $6.34M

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

### Change over 24h (vs run at 2026-12-23T03:50:05Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,705.29 | 1,525.49 | -10.54% |
| Average non-vote TPS | 1,705.29 | 1,525.49 | -10.54% |
| Average slot time (ms) | 217.00 | 216.20 | -0.37% |
| Active validators | 641.00 | 640.00 | -0.16% |
| Delinquent validators | 49.00 | 50.00 | +2.04% |
| Solana TVL | 4,059,956,575.00 | 4,049,954,951.00 | -0.25% |
| SOL price | 58.46 | 58.97 | +0.87% |
| Stablecoin supply | 12,877,858,682.00 | 12,777,056,506.00 | -0.78% |
| 24h DEX volume | 1,256,033,108.38 | 1,329,963,068.71 | +5.89% |
| 24h chain fees | 6,135,172.65 | 6,353,050.17 | +3.55% |

### Change over 7d (vs run at 2026-12-17T03:42:23Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,601.02 | 1,525.49 | -4.72% |
| Average non-vote TPS | 1,601.02 | 1,525.49 | -4.72% |
| Average slot time (ms) | 214.50 | 216.20 | +0.79% |
| Active validators | 637.00 | 640.00 | +0.47% |
| Delinquent validators | 45.00 | 50.00 | +11.11% |
| Solana TVL | 3,843,453,102.00 | 4,049,954,951.00 | +5.37% |
| SOL price | 55.37 | 58.97 | +6.50% |
| Stablecoin supply | 13,087,142,193.00 | 12,777,056,506.00 | -2.37% |
| 24h DEX volume | 1,079,328,804.32 | 1,329,963,068.71 | +23.22% |
| 24h chain fees | 5,970,961.22 | 6,353,050.17 | +6.40% |

### Change over 30d (vs run at 2026-11-23T16:40:16Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,781.90 | 1,525.49 | -45.16% |
| Average non-vote TPS | 2,781.90 | 1,525.49 | -45.16% |
| Average slot time (ms) | 215.10 | 216.20 | +0.51% |
| Active validators | 659.00 | 640.00 | -2.88% |
| Delinquent validators | 26.00 | 50.00 | +92.31% |
| Solana TVL | 4,802,924,182.00 | 4,049,954,951.00 | -15.68% |
| SOL price | 74.68 | 58.97 | -21.04% |
| Stablecoin supply | 13,408,007,454.00 | 12,777,056,506.00 | -4.71% |
| 24h DEX volume | 975,738,121.97 | 1,329,963,068.71 | +36.30% |
| 24h chain fees | 5,919,028.93 | 6,353,050.17 | +7.33% |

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

This run made 41 HTTP calls (38 succeeded, 3 failed) in 19.1s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)
- `github:agave_releases` - HTTP 403 (1 attempts)
- `github:simd_prs` - HTTP 403 (1 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
