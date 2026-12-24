# Solana Ecosystem Pulse

**Generated:** 2026-12-24T12:53:37Z · **Schema:** `1.0.0` · **Collection time:** 21.1s · **Sources OK:** 38/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $60.57 | +2.38% |
| Market cap | $36.13B | rank #7 |
| Total value locked | $4.11B | +1.32% |
| Stablecoin supply | $12.76B | -0.93% |
| DEX volume (24h) | $1.24B | -14.10% |
| Chain fees / REV (24h) | $6.39M | +0.38% |
| Non-vote TPS (1h avg) | 1,488 | peak 2,151 total |
| Active validators | 640 | 50 delinquent |
| Epoch 1123 | 62.31% complete | 162,832 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 162 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,488; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,488.1 average over the last 60 minutes; 1,175.6 in the latest sample.
- **Total TPS:** 1,488.1 average, 2,151.2 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 217.5 ms average (target 400 ms), worst 1-minute bucket 223.9 ms.
- **Block height:** 463,405,915 at absolute slot 485,405,168.
- **Epoch 1123:** slot 269,168 of 432,000 (62.31% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.499% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 200 ms |
| `solana-rpc.publicnode.com` | yes | 205 ms |
| `api.mainnet.solana.com` | yes | 114 ms |

## Validators & stake

- **640 active** validators, **50 delinquent** (7.25% by count, 0.285% by stake).
- **Total stake:** 416,202,155 SOL ($25.21B); stake rate 65.05% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.14% and top 33 hold 46.57% of active stake.
- **Commission:** median 5.0%, mean 14.43%; 202 validators at 0% and 66 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,735,594 | 4.033% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,308,047 | 3.929% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,091,278 | 2.672% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,473,619 | 2.524% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,878,026 | 2.380% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,256,039 | 2.230% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,923,483 | 2.150% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,127,460 | 1.958% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,412 | 1.675% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,576,669 | 1.585% | 5% |

## Economics

- **SOL:** $60.57 (+2.38% 24h, +6.28% 7d, -14.51% 30d). Market cap $36.13B, 24h volume $2.49B (6.88% of cap). Price source: `coingecko`.
- **TVL:** $4.11B across 367 protocols - rank #3 of 426 chains, 6.78% of all tracked chain TVL. +5.95% over 7d, -55.7% from its ATH.
- **Stablecoins:** $12.76B circulating on Solana (-2.95% 7d) - $3.11 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.24B in 24h, $7.45B over 7d across 160 venues. Volume/TVL turnover 0.303x per day.
- **REV (chain fees):** $6.39M in 24h, $194.31M over 30d. Retained chain revenue $2.44M (38.2% of fees). Annualised fees are 6.46% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,527,541 SOL circulating of 639,797,432 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $911.63M | +2.1% | +3.0% |
| 2 | Kamino Lend | Lending | $873.53M | +0.7% | +3.6% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $785.51M | +2.5% | +13.4% |
| 4 | Raydium AMM | Dexs | $678.43M | +2.6% | +8.8% |
| 5 | Jito Liquid Staking | Liquid Staking | $590.75M | +1.8% | +8.7% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $554.65M | +1.6% | +10.4% |
| 7 | Binance Staked SOL | Liquid Staking | $519.59M | +2.3% | +11.1% |
| 8 | Sentora Curator | Risk Curators | $358.24M | -0.0% | +1.0% |
| 9 | CCIP | Bridge | $317.57M | +0.1% | +3.4% |
| 10 | Jupiter Staked SOL | Liquid Staking | $291.57M | +2.6% | +11.8% |
| 11 | Huma | RWA | $277.68M | +0.1% | +12.7% |
| 12 | PumpSwap | Dexs | $215.12M | +3.3% | +24.1% |

The top five protocols hold 40.5% of Solana's tracked TVL. Summed across all 367 protocols the total is $9.49B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.8% · Lending 20.5% · Dexs 15.7% · Derivatives 6.5% · Risk Curators 5.1% · Bridge 5.0%

### Tokenised assets

$516.70M of tokenised real-world assets and equities are locked on Solana - 5.446% of chain TVL.

- Huma (RWA): $277.68M
- Solstice (Basis Trading): $185.11M
- Ethena USDtb (RWA): $30.29M
- BitFi Basis (Basis Trading): $10.82M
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

### Change over 24h (vs run at 2026-12-23T12:47:46Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,245.77 | 1,488.14 | +19.46% |
| Average non-vote TPS | 1,245.77 | 1,488.14 | +19.46% |
| Average slot time (ms) | 216.50 | 217.50 | +0.46% |
| Active validators | 641.00 | 640.00 | -0.16% |
| Delinquent validators | 49.00 | 50.00 | +2.04% |
| Solana TVL | 4,037,411,545.00 | 4,107,499,971.00 | +1.74% |
| SOL price | 59.29 | 60.57 | +2.16% |
| Stablecoin supply | 12,878,164,663.00 | 12,758,793,048.00 | -0.93% |
| 24h DEX volume | 1,448,221,498.38 | 1,244,080,667.71 | -14.10% |
| 24h chain fees | 6,385,406.62 | 6,392,357.13 | +0.11% |

### Change over 7d (vs run at 2026-12-17T11:59:18Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,587.13 | 1,488.14 | -6.24% |
| Average non-vote TPS | 1,587.13 | 1,488.14 | -6.24% |
| Average slot time (ms) | 215.00 | 217.50 | +1.16% |
| Active validators | 638.00 | 640.00 | +0.31% |
| Delinquent validators | 45.00 | 50.00 | +11.11% |
| Solana TVL | 3,967,651,787.00 | 4,107,499,971.00 | +3.52% |
| SOL price | 57.03 | 60.57 | +6.21% |
| Stablecoin supply | 13,087,762,688.00 | 12,758,793,048.00 | -2.51% |
| 24h DEX volume | 1,135,754,118.76 | 1,244,080,667.71 | +9.54% |
| 24h chain fees | 6,013,922.05 | 6,392,357.13 | +6.29% |

### Change over 30d (vs run at 2026-11-24T16:36:28Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,985.71 | 1,488.14 | -50.16% |
| Average non-vote TPS | 2,985.71 | 1,488.14 | -50.16% |
| Average slot time (ms) | 205.30 | 217.50 | +5.94% |
| Active validators | 661.00 | 640.00 | -3.18% |
| Delinquent validators | 25.00 | 50.00 | +100.00% |
| Solana TVL | 4,565,087,427.00 | 4,107,499,971.00 | -10.02% |
| SOL price | 68.97 | 60.57 | -12.18% |
| Stablecoin supply | 13,889,158,688.00 | 12,758,793,048.00 | -8.14% |
| 24h DEX volume | 1,805,966,413.26 | 1,244,080,667.71 | -31.11% |
| 24h chain fees | 8,461,387.38 | 6,392,357.13 | -24.45% |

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

This run made 41 HTTP calls (38 succeeded, 3 failed) in 21.0s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)
- `github:agave_releases` - HTTP 403 (1 attempts)
- `github:simd_prs` - HTTP 403 (1 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
