# Solana Ecosystem Pulse

**Generated:** 2026-12-24T22:16:28Z · **Schema:** `1.0.0` · **Collection time:** 17.8s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $60.48 | +2.10% |
| Market cap | $36.08B | rank #7 |
| Total value locked | $4.07B | +0.47% |
| Stablecoin supply | $12.76B | -0.92% |
| DEX volume (24h) | $1.24B | -14.10% |
| Chain fees / REV (24h) | $6.40M | +0.50% |
| Non-vote TPS (1h avg) | 1,722 | peak 2,362 total |
| Active validators | 640 | 50 delinquent |
| Epoch 1123 | 98.33% complete | 7,228 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 163 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,722.5 average over the last 60 minutes; 1,747.1 in the latest sample.
- **Total TPS:** 1,722.5 average, 2,362.3 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.0 ms average (target 400 ms), worst 1-minute bucket 224.7 ms.
- **Block height:** 463,561,365 at absolute slot 485,560,772.
- **Epoch 1123:** slot 424,772 of 432,000 (98.33% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.499% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 85 ms |
| `solana-rpc.publicnode.com` | yes | 77 ms |
| `api.mainnet.solana.com` | yes | 61 ms |

## Validators & stake

- **640 active** validators, **50 delinquent** (7.25% by count, 0.279% by stake).
- **Total stake:** 416,202,155 SOL ($25.17B); stake rate 65.05% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.14% and top 33 hold 46.56% of active stake.
- **Commission:** median 5.0%, mean 14.44%; 201 validators at 0% and 66 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,735,594 | 4.032% | 7% |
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

- **SOL:** $60.48 (+2.10% 24h, +4.53% 7d, -12.81% 30d). Market cap $36.08B, 24h volume $2.94B (8.15% of cap). Price source: `coingecko`.
- **TVL:** $4.07B across 370 protocols - rank #3 of 426 chains, 6.74% of all tracked chain TVL. +5.06% over 7d, -56.1% from its ATH.
- **Stablecoins:** $12.76B circulating on Solana (-2.93% 7d) - $3.13 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.24B in 24h, $7.45B over 7d across 161 venues. Volume/TVL turnover 0.305x per day.
- **REV (chain fees):** $6.40M in 24h, $194.36M over 30d. Retained chain revenue $2.45M (38.3% of fees). Annualised fees are 6.48% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,527,374 SOL circulating of 639,797,266 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $895.75M | +0.4% | +1.2% |
| 2 | Kamino Lend | Lending | $862.25M | -0.7% | +2.3% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $765.18M | +0.1% | +10.5% |
| 4 | Raydium AMM | Dexs | $676.11M | +2.3% | +8.4% |
| 5 | Jito Liquid Staking | Liquid Staking | $587.00M | +2.2% | +8.0% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $553.19M | +1.2% | +10.1% |
| 7 | Binance Staked SOL | Liquid Staking | $517.90M | +1.9% | +10.7% |
| 8 | Sentora Curator | Risk Curators | $358.03M | +0.1% | +0.9% |
| 9 | CCIP | Bridge | $318.43M | +0.4% | +3.7% |
| 10 | Jupiter Staked SOL | Liquid Staking | $290.31M | +2.0% | +11.3% |
| 11 | Huma | RWA | $276.34M | -0.5% | +12.1% |
| 12 | PumpSwap | Dexs | $212.86M | +1.4% | +22.7% |

The top five protocols hold 40.3% of Solana's tracked TVL. Summed across all 370 protocols the total is $9.40B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.6% · Lending 20.4% · Dexs 15.7% · Derivatives 6.5% · Risk Curators 5.1% · Bridge 5.1%

### Tokenised assets

$515.47M of tokenised real-world assets and equities are locked on Solana - 5.484% of chain TVL.

- Huma (RWA): $276.34M
- Solstice (Basis Trading): $185.15M
- Ethena USDtb (RWA): $30.29M
- BitFi Basis (Basis Trading): $10.88M
- Unitas USDu (Basis Trading): $6.34M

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

- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24
- [SIMD-0791: SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-23
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-21
- [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) - updated 2026-12-19
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10
- [SIMD-0568: SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) - updated 2026-12-08
- [SIMD-0714: SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) - updated 2026-12-01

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

### Change over 24h (vs run at 2026-12-23T22:21:16Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,272.92 | 1,722.47 | -24.22% |
| Average non-vote TPS | 2,272.92 | 1,722.47 | -24.22% |
| Average slot time (ms) | 216.80 | 216.00 | -0.37% |
| Active validators | 641.00 | 640.00 | -0.16% |
| Delinquent validators | 49.00 | 50.00 | +2.04% |
| Solana TVL | 4,046,285,942.00 | 4,072,937,130.00 | +0.66% |
| SOL price | 59.30 | 60.48 | +1.99% |
| Stablecoin supply | 12,878,698,080.00 | 12,760,499,389.00 | -0.92% |
| 24h DEX volume | 1,448,221,498.38 | 1,244,080,667.71 | -14.10% |
| 24h chain fees | 6,389,247.62 | 6,402,646.13 | +0.21% |

### Change over 7d (vs run at 2026-12-17T21:34:24Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,874.66 | 1,722.47 | -8.12% |
| Average non-vote TPS | 1,874.66 | 1,722.47 | -8.12% |
| Average slot time (ms) | 218.00 | 216.00 | -0.92% |
| Active validators | 639.00 | 640.00 | +0.16% |
| Delinquent validators | 44.00 | 50.00 | +13.64% |
| Solana TVL | 4,027,265,593.00 | 4,072,937,130.00 | +1.13% |
| SOL price | 57.89 | 60.48 | +4.47% |
| Stablecoin supply | 13,088,711,112.00 | 12,760,499,389.00 | -2.51% |
| 24h DEX volume | 1,135,754,118.76 | 1,244,080,667.71 | +9.54% |
| 24h chain fees | 6,019,063.05 | 6,402,646.13 | +6.37% |

### Change over 30d (vs run at 2026-11-24T16:36:28Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,985.71 | 1,722.47 | -42.31% |
| Average non-vote TPS | 2,985.71 | 1,722.47 | -42.31% |
| Average slot time (ms) | 205.30 | 216.00 | +5.21% |
| Active validators | 661.00 | 640.00 | -3.18% |
| Delinquent validators | 25.00 | 50.00 | +100.00% |
| Solana TVL | 4,565,087,427.00 | 4,072,937,130.00 | -10.78% |
| SOL price | 68.97 | 60.48 | -12.31% |
| Stablecoin supply | 13,889,158,688.00 | 12,760,499,389.00 | -8.13% |
| 24h DEX volume | 1,805,966,413.26 | 1,244,080,667.71 | -31.11% |
| 24h chain fees | 8,461,387.38 | 6,402,646.13 | -24.33% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 17.7s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
