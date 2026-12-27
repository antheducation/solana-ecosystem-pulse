# Solana Ecosystem Pulse

**Generated:** 2026-12-27T03:05:29Z · **Schema:** `1.0.0` · **Collection time:** 15.2s · **Sources OK:** 38/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.53 | -1.69% |
| Market cap | $35.52B | rank #7 |
| Total value locked | $4.07B | -1.12% |
| Stablecoin supply | $12.84B | +0.67% |
| DEX volume (24h) | $1.04B | -16.65% |
| Chain fees / REV (24h) | $4.79M | +5.93% |
| Non-vote TPS (1h avg) | 1,845 | peak 2,522 total |
| Active validators | 638 | 53 delinquent |
| Epoch 1126 | 1.97% complete | 423,486 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 169 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,845.0 average over the last 60 minutes; 2,095.6 in the latest sample.
- **Total TPS:** 1,845.0 average, 2,522.1 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.1 ms average (target 400 ms), worst 1-minute bucket 223.9 ms.
- **Block height:** 464,440,144 at absolute slot 486,440,514.
- **Epoch 1126:** slot 8,514 of 432,000 (1.97% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.494% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 73 ms |
| `solana-rpc.publicnode.com` | yes | 24 ms |
| `api.mainnet.solana.com` | yes | 29 ms |

## Validators & stake

- **638 active** validators, **53 delinquent** (7.67% by count, 0.057% by stake).
- **Total stake:** 415,765,459 SOL ($24.75B); stake rate 64.97% of total supply.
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

- **SOL:** $59.53 (-1.69% 24h, +0.05% 7d, -17.67% 30d). Market cap $35.52B, 24h volume $1.19B (3.34% of cap). Price source: `coingecko`.
- **TVL:** $4.07B across 370 protocols - rank #3 of 426 chains, 6.67% of all tracked chain TVL. -0.43% over 7d, -56.1% from its ATH.
- **Stablecoins:** $12.84B circulating on Solana (-1.03% 7d) - $3.15 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.04B in 24h, $7.54B over 7d across 161 venues. Volume/TVL turnover 0.255x per day.
- **REV (chain fees):** $4.79M in 24h, $186.48M over 30d. Retained chain revenue $1.92M (40.1% of fees). Annualised fees are 4.93% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,691,960 SOL circulating of 639,978,123 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $905.06M | -1.7% | -1.1% |
| 2 | Kamino Lend | Lending | $860.49M | -0.0% | -1.4% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $763.09M | -2.1% | -1.9% |
| 4 | Raydium AMM | Dexs | $672.30M | -2.0% | -0.5% |
| 5 | Jito Liquid Staking | Liquid Staking | $580.90M | -2.5% | -0.5% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $551.11M | -2.3% | +1.2% |
| 7 | Binance Staked SOL | Liquid Staking | $516.66M | -2.6% | +0.1% |
| 8 | Sentora Curator | Risk Curators | $358.78M | +0.2% | +0.6% |
| 9 | CCIP | Bridge | $318.60M | +0.0% | +2.6% |
| 10 | Jupiter Staked SOL | Liquid Staking | $289.90M | -2.1% | -0.7% |
| 11 | Huma | RWA | $286.86M | +0.1% | +15.1% |
| 12 | PumpSwap | Dexs | $213.81M | -3.2% | +1.9% |

The top five protocols hold 40.3% of Solana's tracked TVL. Summed across all 370 protocols the total is $9.40B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.4% · Lending 20.5% · Dexs 15.8% · Derivatives 6.5% · Risk Curators 5.1% · Bridge 5.1%

### Tokenised assets

$526.09M of tokenised real-world assets and equities are locked on Solana - 5.599% of chain TVL.

- Huma (RWA): $286.86M
- Solstice (Basis Trading): $185.13M
- Ethena USDtb (RWA): $30.28M
- BitFi Basis (Basis Trading): $11.03M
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

### Change over 24h (vs run at 2026-12-26T03:36:39Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,887.67 | 1,845.04 | -2.26% |
| Average non-vote TPS | 1,887.67 | 1,845.04 | -2.26% |
| Average slot time (ms) | 216.70 | 216.10 | -0.28% |
| Active validators | 637.00 | 638.00 | +0.16% |
| Delinquent validators | 54.00 | 53.00 | -1.85% |
| Solana TVL | 4,130,906,224.00 | 4,074,436,350.00 | -1.37% |
| SOL price | 60.46 | 59.53 | -1.54% |
| Stablecoin supply | 12,760,638,243.00 | 12,844,118,962.00 | +0.65% |
| 24h DEX volume | 1,385,693,794.48 | 1,038,249,716.72 | -25.07% |
| 24h chain fees | 4,476,548.52 | 4,794,168.13 | +7.10% |

### Change over 7d (vs run at 2026-12-20T02:36:50Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,497.61 | 1,845.04 | +23.20% |
| Average non-vote TPS | 1,497.61 | 1,845.04 | +23.20% |
| Average slot time (ms) | 215.90 | 216.10 | +0.09% |
| Active validators | 637.00 | 638.00 | +0.16% |
| Delinquent validators | 48.00 | 53.00 | +10.42% |
| Solana TVL | 4,098,740,251.00 | 4,074,436,350.00 | -0.59% |
| SOL price | 59.54 | 59.53 | -0.02% |
| Stablecoin supply | 12,977,359,168.00 | 12,844,118,962.00 | -1.03% |
| 24h DEX volume | 915,496,950.72 | 1,038,249,716.72 | +13.41% |
| 24h chain fees | 5,392,656.44 | 4,794,168.13 | -11.10% |

### Change over 30d (vs run at 2026-11-26T15:54:33Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,996.59 | 1,845.04 | -7.59% |
| Average non-vote TPS | 1,996.59 | 1,845.04 | -7.59% |
| Average slot time (ms) | 216.00 | 216.10 | +0.05% |
| Active validators | 657.00 | 638.00 | -2.89% |
| Delinquent validators | 31.00 | 53.00 | +70.97% |
| Solana TVL | 4,618,435,898.00 | 4,074,436,350.00 | -11.78% |
| SOL price | 70.91 | 59.53 | -16.05% |
| Stablecoin supply | 13,335,197,886.00 | 12,844,118,962.00 | -3.68% |
| 24h DEX volume | 1,511,024,370.80 | 1,038,249,716.72 | -31.29% |
| 24h chain fees | 7,477,459.91 | 4,794,168.13 | -35.89% |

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

This run made 41 HTTP calls (38 succeeded, 3 failed) in 15.1s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)
- `github:agave_releases` - HTTP 403 (1 attempts)
- `github:simd_prs` - HTTP 403 (1 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
