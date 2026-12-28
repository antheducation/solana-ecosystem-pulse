# Solana Ecosystem Pulse

**Generated:** 2026-12-28T03:39:26Z · **Schema:** `1.0.0` · **Collection time:** 18.6s · **Sources OK:** 38/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.16 | -1.08% |
| Market cap | $35.30B | rank #7 |
| Total value locked | $4.09B | -0.03% |
| Stablecoin supply | $12.73B | -0.85% |
| DEX volume (24h) | $860.12M | -5.28% |
| Chain fees / REV (24h) | $4.96M | -6.15% |
| Non-vote TPS (1h avg) | 2,137 | peak 2,767 total |
| Active validators | 638 | 53 delinquent |
| Epoch 1126 | 96.67% complete | 14,399 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 172 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,137.2 average over the last 60 minutes; 1,868.7 in the latest sample.
- **Total TPS:** 2,137.2 average, 2,767.0 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.4 ms average (target 400 ms), worst 1-minute bucket 227.3 ms.
- **Block height:** 464,848,762 at absolute slot 486,849,601.
- **Epoch 1126:** slot 417,601 of 432,000 (96.67% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.494% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 152 ms |
| `solana-rpc.publicnode.com` | yes | 120 ms |
| `api.mainnet.solana.com` | yes | 119 ms |

## Validators & stake

- **638 active** validators, **53 delinquent** (7.67% by count, 0.057% by stake).
- **Total stake:** 415,765,459 SOL ($24.60B); stake rate 64.97% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.21% and top 33 hold 46.66% of active stake.
- **Commission:** median 5.0%, mean 13.59%; 205 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,221,211 | 4.144% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,295,510 | 3.922% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,154,319 | 2.684% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,445,423 | 2.514% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,884,768 | 2.379% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,065,285 | 2.182% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,966,481 | 2.158% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,154,256 | 1.962% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,403 | 1.673% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,600,848 | 1.589% | 5% |

## Economics

- **SOL:** $59.16 (-1.08% 24h, +0.70% 7d, -17.45% 30d). Market cap $35.30B, 24h volume $1.40B (3.96% of cap). Price source: `coingecko`.
- **TVL:** $4.09B across 370 protocols - rank #3 of 426 chains, 6.70% of all tracked chain TVL. +1.03% over 7d, -55.9% from its ATH.
- **Stablecoins:** $12.73B circulating on Solana (-0.93% 7d) - $3.11 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $860.12M in 24h, $7.54B over 7d across 161 venues. Volume/TVL turnover 0.210x per day.
- **REV (chain fees):** $4.96M in 24h, $186.98M over 30d. Retained chain revenue $2.09M (42.0% of fees). Annualised fees are 5.13% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,691,412 SOL circulating of 639,977,700 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $907.65M | +0.2% | -0.3% |
| 2 | Kamino Lend | Lending | $857.32M | -0.2% | -1.2% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $760.41M | -0.0% | -0.8% |
| 4 | Raydium AMM | Dexs | $683.92M | +2.2% | +3.5% |
| 5 | Jito Liquid Staking | Liquid Staking | $580.27M | -0.4% | +0.1% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $552.37M | +0.2% | +2.1% |
| 7 | Binance Staked SOL | Liquid Staking | $520.27M | +0.7% | +1.7% |
| 8 | Sentora Curator | Risk Curators | $358.38M | -0.1% | +0.7% |
| 9 | CCIP | Bridge | $318.18M | -0.1% | +2.4% |
| 10 | Jupiter Staked SOL | Liquid Staking | $289.50M | +0.1% | +1.7% |
| 11 | Huma | RWA | $286.73M | -0.0% | +15.1% |
| 12 | PumpSwap | Dexs | $215.50M | +0.8% | +2.9% |

The top five protocols hold 40.3% of Solana's tracked TVL. Summed across all 370 protocols the total is $9.41B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.4% · Lending 20.4% · Dexs 15.9% · Derivatives 6.5% · Risk Curators 5.1% · Bridge 5.1%

### Tokenised assets

$525.96M of tokenised real-world assets and equities are locked on Solana - 5.588% of chain TVL.

- Huma (RWA): $286.73M
- Solstice (Basis Trading): $185.13M
- Ethena USDtb (RWA): $30.29M
- BitFi Basis (Basis Trading): $11.01M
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

### Change over 24h (vs run at 2026-12-27T03:05:29Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,845.04 | 2,137.20 | +15.83% |
| Average non-vote TPS | 1,845.04 | 2,137.20 | +15.83% |
| Average slot time (ms) | 216.10 | 216.40 | +0.14% |
| Active validators | 638.00 | 638.00 | +0.00% |
| Delinquent validators | 53.00 | 53.00 | +0.00% |
| Solana TVL | 4,074,436,350.00 | 4,091,992,701.00 | +0.43% |
| SOL price | 59.53 | 59.16 | -0.62% |
| Stablecoin supply | 12,844,118,962.00 | 12,734,653,301.00 | -0.85% |
| 24h DEX volume | 1,038,249,716.72 | 860,117,176.23 | -17.16% |
| 24h chain fees | 4,794,168.13 | 4,963,867.48 | +3.54% |

### Change over 7d (vs run at 2026-12-21T02:53:24Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,620.33 | 2,137.20 | +31.90% |
| Average non-vote TPS | 1,620.33 | 2,137.20 | +31.90% |
| Average slot time (ms) | 216.50 | 216.40 | -0.05% |
| Active validators | 641.00 | 638.00 | -0.47% |
| Delinquent validators | 46.00 | 53.00 | +15.22% |
| Solana TVL | 4,041,697,419.00 | 4,091,992,701.00 | +1.24% |
| SOL price | 58.86 | 59.16 | +0.51% |
| Stablecoin supply | 12,855,092,406.00 | 12,734,653,301.00 | -0.94% |
| 24h DEX volume | 884,519,043.53 | 860,117,176.23 | -2.76% |
| 24h chain fees | 5,140,408.55 | 4,963,867.48 | -3.43% |

### Change over 30d (vs run at 2026-11-27T15:42:51Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,542.14 | 2,137.20 | -15.93% |
| Average non-vote TPS | 2,542.14 | 2,137.20 | -15.93% |
| Average slot time (ms) | 215.20 | 216.40 | +0.56% |
| Active validators | 654.00 | 638.00 | -2.45% |
| Delinquent validators | 34.00 | 53.00 | +55.88% |
| Solana TVL | 4,676,136,354.00 | 4,091,992,701.00 | -12.49% |
| SOL price | 72.06 | 59.16 | -17.90% |
| Stablecoin supply | 12,691,672,190.00 | 12,734,653,301.00 | +0.34% |
| 24h DEX volume | 870,578,806.17 | 860,117,176.23 | -1.20% |
| 24h chain fees | 6,154,381.14 | 4,963,867.48 | -19.34% |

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

This run made 41 HTTP calls (38 succeeded, 3 failed) in 18.6s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)
- `github:agave_releases` - HTTP 403 (1 attempts)
- `github:simd_prs` - HTTP 403 (1 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
