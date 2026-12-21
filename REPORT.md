# Solana Ecosystem Pulse

**Generated:** 2026-12-21T23:52:43Z · **Schema:** `1.0.0` · **Collection time:** 18.0s · **Sources OK:** 38/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $58.02 | -2.34% |
| Market cap | $34.57B | rank #7 |
| Total value locked | $3.99B | -2.52% |
| Stablecoin supply | $12.85B | -0.95% |
| DEX volume (24h) | $860.48M | +0.62% |
| Chain fees / REV (24h) | $5.23M | +4.49% |
| Non-vote TPS (1h avg) | 2,043 | peak 2,709 total |
| Active validators | 641 | 47 delinquent |
| Epoch 1121 | 27.42% complete | 313,557 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 157 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,043.0 average over the last 60 minutes; 1,914.5 in the latest sample.
- **Total TPS:** 2,043.0 average, 2,708.8 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 217.1 ms average (target 400 ms), worst 1-minute bucket 223.0 ms.
- **Block height:** 462,391,855 at absolute slot 484,390,443.
- **Epoch 1121:** slot 118,443 of 432,000 (27.42% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.502% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 155 ms |
| `solana-rpc.publicnode.com` | yes | 333 ms |
| `api.mainnet.solana.com` | yes | 121 ms |

## Validators & stake

- **641 active** validators, **47 delinquent** (6.83% by count, 0.037% by stake).
- **Total stake:** 413,632,237 SOL ($24.00B); stake rate 64.66% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.22% and top 33 hold 46.27% of active stake.
- **Commission:** median 5.0%, mean 13.66%; 206 validators at 0% and 65 at 100%.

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

- **SOL:** $58.02 (-2.34% 24h, +5.23% 7d, -17.23% 30d). Market cap $34.57B, 24h volume $1.89B (5.48% of cap). Price source: `coingecko`.
- **TVL:** $3.99B across 366 protocols - rank #2 of 426 chains, 6.82% of all tracked chain TVL. -1.11% over 7d, -57.8% from its ATH.
- **Stablecoins:** $12.85B circulating on Solana (-3.79% 7d) - $3.22 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $860.48M in 24h, $7.02B over 7d across 160 venues. Volume/TVL turnover 0.216x per day.
- **REV (chain fees):** $5.23M in 24h, $197.73M over 30d. Retained chain revenue $2.07M (39.6% of fees). Annualised fees are 5.52% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,968,149 SOL circulating of 639,676,990 total (93.17%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $896.83M | -1.1% | +0.1% |
| 2 | Kamino Lend | Lending | $862.34M | -0.6% | -4.7% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $746.77M | -1.7% | -0.2% |
| 4 | Raydium AMM | Dexs | $644.07M | -4.2% | -1.0% |
| 5 | Jito Liquid Staking | Liquid Staking | $568.21M | -0.6% | -1.1% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $528.59M | -1.6% | +2.9% |
| 7 | Binance Staked SOL | Liquid Staking | $493.06M | -2.3% | -0.8% |
| 8 | Sentora Curator | Risk Curators | $356.64M | +0.2% | +1.2% |
| 9 | CCIP | Bridge | $314.21M | +1.1% | +4.7% |
| 10 | Jupiter Staked SOL | Liquid Staking | $278.39M | -3.2% | +1.1% |
| 11 | Huma | RWA | $248.11M | -0.4% | +0.4% |
| 12 | PumpSwap | Dexs | $200.62M | -3.9% | -1.8% |

The top five protocols hold 40.7% of Solana's tracked TVL. Summed across all 366 protocols the total is $9.13B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.5% · Lending 20.9% · Dexs 15.6% · Derivatives 6.4% · Risk Curators 5.3% · Bridge 5.1%

### Tokenised assets

$486.33M of tokenised real-world assets and equities are locked on Solana - 5.325% of chain TVL.

- Huma (RWA): $248.11M
- Solstice (Basis Trading): $185.10M
- Ethena USDtb (RWA): $30.26M
- BitFi Basis (Basis Trading): $10.08M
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

### Change over 24h (vs run at 2026-12-21T02:53:24Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,620.33 | 2,043.05 | +26.09% |
| Average non-vote TPS | 1,620.33 | 2,043.05 | +26.09% |
| Average slot time (ms) | 216.50 | 217.10 | +0.28% |
| Active validators | 641.00 | 641.00 | +0.00% |
| Delinquent validators | 46.00 | 47.00 | +2.17% |
| Solana TVL | 4,041,697,419.00 | 3,989,512,762.00 | -1.29% |
| SOL price | 58.86 | 58.02 | -1.43% |
| Stablecoin supply | 12,855,092,406.00 | 12,854,373,983.00 | -0.01% |
| 24h DEX volume | 884,519,043.53 | 860,482,504.53 | -2.72% |
| 24h chain fees | 5,140,408.55 | 5,228,016.13 | +1.70% |

### Change over 7d (vs run at 2026-12-14T23:42:36Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,131.57 | 2,043.05 | -4.15% |
| Average non-vote TPS | 2,131.57 | 2,043.05 | -4.15% |
| Average slot time (ms) | 217.10 | 217.10 | +0.00% |
| Active validators | 635.00 | 641.00 | +0.94% |
| Delinquent validators | 47.00 | 47.00 | +0.00% |
| Solana TVL | 3,976,330,795.00 | 3,989,512,762.00 | +0.33% |
| SOL price | 55.59 | 58.02 | +4.37% |
| Stablecoin supply | 13,359,628,497.00 | 12,854,373,983.00 | -3.78% |
| 24h DEX volume | 663,931,111.58 | 860,482,504.53 | +29.60% |
| 24h chain fees | 5,003,719.72 | 5,228,016.13 | +4.48% |

### Change over 30d (vs run at 2026-11-21T22:30:14Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,844.50 | 2,043.05 | +10.76% |
| Average non-vote TPS | 1,844.50 | 2,043.05 | +10.76% |
| Average slot time (ms) | 215.40 | 217.10 | +0.79% |
| Active validators | 661.00 | 641.00 | -3.03% |
| Delinquent validators | 24.00 | 47.00 | +95.83% |
| Solana TVL | 4,634,019,893.00 | 3,989,512,762.00 | -13.91% |
| SOL price | 70.20 | 58.02 | -17.35% |
| Stablecoin supply | 13,256,078,315.00 | 12,854,373,983.00 | -3.03% |
| 24h DEX volume | 1,884,688,072.35 | 860,482,504.53 | -54.34% |
| 24h chain fees | 8,298,729.06 | 5,228,016.13 | -37.00% |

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

This run made 41 HTTP calls (38 succeeded, 3 failed) in 17.9s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)
- `github:agave_releases` - HTTP 403 (1 attempts)
- `github:simd_prs` - HTTP 403 (1 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
