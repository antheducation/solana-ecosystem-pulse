# Solana Ecosystem Pulse

**Generated:** 2026-12-09T19:31:42Z · **Schema:** `1.0.0` · **Collection time:** 17.6s · **Sources OK:** 38/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $61.20 | +1.66% |
| Market cap | $36.34B | rank #7 |
| Total value locked | $4.36B | +5.46% |
| Stablecoin supply | $13.51B | +0.74% |
| DEX volume (24h) | $1.04B | -27.83% |
| Chain fees / REV (24h) | $5.86M | -7.82% |
| Non-vote TPS (1h avg) | 2,252 | peak 3,621 total |
| Active validators | 635 | 39 delinquent |
| Epoch 1109 | 98.89% complete | 4,792 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 141 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,251.8 average over the last 60 minutes; 2,302.5 in the latest sample.
- **Total TPS:** 2,251.8 average, 3,621.2 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 214.4 ms average (target 400 ms), worst 1-minute bucket 221.4 ms.
- **Block height:** 457,523,312 at absolute slot 479,515,208.
- **Epoch 1109:** slot 427,208 of 432,000 (98.89% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.521% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 178 ms |
| `solana-rpc.publicnode.com` | yes | 135 ms |
| `api.mainnet.solana.com` | yes | 105 ms |

## Validators & stake

- **635 active** validators, **39 delinquent** (5.79% by count, 0.078% by stake).
- **Total stake:** 412,795,475 SOL ($25.26B); stake rate 64.61% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.09% and top 33 hold 46.28% of active stake.
- **Commission:** median 5.0%, mean 13.58%; 205 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,257,790 | 3.942% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,202,296 | 3.928% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,349,123 | 2.751% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,218,770 | 2.477% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,157,192 | 2.463% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,023,233 | 2.188% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,889,433 | 2.155% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,941,890 | 1.925% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 7,033,699 | 1.705% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,421,685 | 1.557% | 5% |

## Economics

- **SOL:** $61.20 (+1.66% 24h, -14.95% 7d, -29.22% 30d). Market cap $36.34B, 24h volume $3.25B (8.94% of cap). Price source: `coingecko`.
- **TVL:** $4.36B across 355 protocols - rank #2 of 425 chains, 7.17% of all tracked chain TVL. -7.85% over 7d, -58.4% from its ATH.
- **Stablecoins:** $13.51B circulating on Solana (+5.08% 7d) - $3.10 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.04B in 24h, $11.96B over 7d across 154 venues. Volume/TVL turnover 0.238x per day.
- **REV (chain fees):** $5.86M in 24h, $232.88M over 30d. Retained chain revenue $2.24M (38.2% of fees). Annualised fees are 5.89% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 593,865,962 SOL circulating of 638,952,400 total (92.94%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $1.01B | +1.0% | -8.7% |
| 2 | Jupiter Lend | Lending | $905.08M | +2.5% | -10.2% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $893.15M | +6.9% | -30.0% |
| 4 | Raydium AMM | Dexs | $775.87M | +15.5% | -1.9% |
| 5 | Jito Liquid Staking | Liquid Staking | $621.91M | +2.3% | -14.7% |
| 6 | Binance Staked SOL | Liquid Staking | $557.29M | +3.4% | -19.1% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $535.51M | +2.7% | -7.9% |
| 8 | Sentora Curator | Risk Curators | $353.12M | +0.2% | -1.6% |
| 9 | Jupiter Staked SOL | Liquid Staking | $293.48M | +2.1% | -23.1% |
| 10 | CCIP | Bridge | $290.47M | -0.2% | -4.8% |
| 11 | Huma | RWA | $260.81M | +0.1% | -7.9% |
| 12 | PumpSwap | Dexs | $217.85M | +4.6% | -12.3% |

The top five protocols hold 42.3% of Solana's tracked TVL. Summed across all 355 protocols the total is $9.96B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 36.2% · Lending 20.9% · Dexs 16.1% · Derivatives 6.0% · Risk Curators 4.8% · Bridge 4.5%

### Tokenised assets

$471.62M of tokenised real-world assets and equities are locked on Solana - 4.735% of chain TVL.

- Huma (RWA): $260.81M
- Solstice (Basis Trading): $185.46M
- BitFi Basis (Basis Trading): $11.39M
- Unitas USDu (Basis Trading): $6.73M
- Mansory (RWA): $2.23M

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

### Change over 24h (vs run at 2026-12-08T17:19:25Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,005.45 | 2,251.77 | +12.28% |
| Average non-vote TPS | 2,005.45 | 2,251.77 | +12.28% |
| Average slot time (ms) | 213.80 | 214.40 | +0.28% |
| Active validators | 636.00 | 635.00 | -0.16% |
| Delinquent validators | 38.00 | 39.00 | +2.63% |
| Solana TVL | 4,141,358,578.00 | 4,360,488,373.00 | +5.29% |
| SOL price | 59.09 | 61.20 | +3.57% |
| Stablecoin supply | 13,406,127,391.00 | 13,505,003,113.00 | +0.74% |
| 24h DEX volume | 1,436,867,633.91 | 1,036,986,871.04 | -27.83% |
| 24h chain fees | 6,397,779.63 | 5,862,247.94 | -8.37% |

### Change over 7d (vs run at 2026-12-02T09:36:20Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,609.06 | 2,251.77 | +39.94% |
| Average non-vote TPS | 1,609.05 | 2,251.77 | +39.94% |
| Average slot time (ms) | 205.70 | 214.40 | +4.23% |
| Active validators | 645.00 | 635.00 | -1.55% |
| Delinquent validators | 28.00 | 39.00 | +39.29% |
| Solana TVL | 4,692,638,677.00 | 4,360,488,373.00 | -7.08% |
| SOL price | 72.53 | 61.20 | -15.62% |
| Stablecoin supply | 12,852,487,612.00 | 13,505,003,113.00 | +5.08% |
| 24h DEX volume | 1,285,849,267.34 | 1,036,986,871.04 | -19.35% |
| 24h chain fees | 7,120,895.31 | 5,862,247.94 | -17.68% |

### Change over 30d (vs run at 2026-11-09T14:31:13Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,665.74 | 2,251.77 | +35.18% |
| Average non-vote TPS | 1,665.74 | 2,251.77 | +35.18% |
| Average slot time (ms) | 214.30 | 214.40 | +0.05% |
| Active validators | 663.00 | 635.00 | -4.22% |
| Delinquent validators | 34.00 | 39.00 | +14.71% |
| Solana TVL | 5,081,946,678.00 | 4,360,488,373.00 | -14.20% |
| SOL price | 86.96 | 61.20 | -29.62% |
| Stablecoin supply | 15,065,947,064.00 | 13,505,003,113.00 | -10.36% |
| 24h DEX volume | 1,043,374,478.30 | 1,036,986,871.04 | -0.61% |
| 24h chain fees | 8,307,454.36 | 5,862,247.94 | -29.43% |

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

This run made 41 HTTP calls (38 succeeded, 3 failed) in 17.5s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)
- `github:agave_releases` - HTTP 403 (1 attempts)
- `github:simd_prs` - HTTP 403 (1 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
