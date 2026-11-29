# Solana Ecosystem Pulse

**Generated:** 2026-11-29T04:14:25Z · **Schema:** `1.0.0` · **Collection time:** 21.7s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $70.28 | -1.87% |
| Market cap | $41.64B | rank #7 |
| Total value locked | $4.58B | -0.86% |
| Stablecoin supply | $13.21B | -1.35% |
| DEX volume (24h) | $1.01B | -1.99% |
| Chain fees / REV (24h) | $5.52M | -4.19% |
| Non-vote TPS (1h avg) | 1,281 | peak 1,707 total |
| Active validators | 651 | 19 delinquent |
| Epoch 1100 | 4.42% complete | 412,924 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 136 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 2 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,281; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 13,207,932,999.00 sits 3.2 sigma below the median of the last 136 runs (15,967,932,747.50, -17.3%). | `zscore` |

## Network performance

- **Non-vote (user) TPS:** 1,281.5 average over the last 60 minutes; 1,114.9 in the latest sample.
- **Total TPS:** 1,281.5 average, 1,706.7 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 213.2 ms average (target 400 ms), worst 1-minute bucket 220.6 ms.
- **Block height:** 453,231,443 at absolute slot 475,219,076.
- **Epoch 1100:** slot 19,076 of 432,000 (4.42% complete).
- **Client:** agave `4.4.2`, feature set `2681577653`. Inflation 3.535% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 203 ms |
| `solana-rpc.publicnode.com` | yes | 110 ms |
| `api.mainnet.solana.com` | yes | 178 ms |

## Validators & stake

- **651 active** validators, **19 delinquent** (2.84% by count, 0.034% by stake).
- **Total stake:** 424,119,684 SOL ($29.81B); stake rate 66.43% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.93% and top 33 hold 46.60% of active stake.
- **Commission:** median 5.0%, mean 13.05%; 216 validators at 0% and 62 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,823,496 | 3.968% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 15,950,856 | 3.762% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 12,438,404 | 2.934% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,241,092 | 2.415% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,932,550 | 2.343% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,634,649 | 2.272% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,309,263 | 2.196% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,050,098 | 1.899% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,973,945 | 1.645% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,347,251 | 1.497% | 5% |

## Economics

- **SOL:** $70.28 (-1.87% 24h, +1.29% 7d, -27.54% 30d). Market cap $41.64B, 24h volume $1.35B (3.24% of cap). Price source: `coingecko`.
- **TVL:** $4.58B across 345 protocols - rank #3 of 426 chains, 6.79% of all tracked chain TVL. -0.98% over 7d, -61.5% from its ATH.
- **Stablecoins:** $13.21B circulating on Solana (-1.17% 7d) - $2.89 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.01B in 24h, $8.14B over 7d across 147 venues. Volume/TVL turnover 0.221x per day.
- **REV (chain fees):** $5.52M in 24h, $257.24M over 30d. Retained chain revenue $1.92M (34.8% of fees). Annualised fees are 4.84% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 592,485,677 SOL circulating of 638,407,356 total (92.81%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Sanctum Validator LSTs | Liquid Staking | $1.25B | -1.9% | -3.7% |
| 2 | Kamino Lend | Lending | $1.12B | -1.0% | -1.1% |
| 3 | Jupiter Lend | Lending | $947.97M | -1.2% | -0.6% |
| 4 | Raydium AMM | Dexs | $774.81M | -2.0% | -0.7% |
| 5 | Binance Staked SOL | Liquid Staking | $724.82M | -1.7% | +0.2% |
| 6 | Jito Liquid Staking | Liquid Staking | $712.16M | -2.0% | +0.1% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $563.13M | -1.2% | -0.9% |
| 8 | Jupiter Staked SOL | Liquid Staking | $371.09M | -2.3% | +2.7% |
| 9 | Sentora Curator | Risk Curators | $359.70M | +0.4% | +0.9% |
| 10 | OnRe | RWA | $292.44M | +0.0% | +1.7% |
| 11 | Forward Industries SOL | Liquid Staking | $277.57M | -1.8% | +0.4% |
| 12 | CCIP | Bridge | $275.66M | -0.1% | +3.1% |

The top five protocols hold 41.4% of Solana's tracked TVL. Summed across all 345 protocols the total is $11.64B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 40.0% · Lending 19.4% · Dexs 14.4% · Derivatives 5.3% · RWA 4.5% · Risk Curators 4.3%

### Tokenised assets

$785.58M of tokenised real-world assets and equities are locked on Solana - 6.751% of chain TVL.

- OnRe (RWA): $292.44M
- Huma (RWA): $226.58M
- Solstice (Basis Trading): $201.06M
- JupUSD (Basis Trading): $40.49M
- Solomon USDv (Basis Trading): $8.79M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

### Validator client releases (Agave)

| Tag | Published | Channel |
|---|---|---|
| [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | 2026-11-27 | stable |
| [v4.4.2](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | 2026-11-27 | stable |
| [v4.5.0-rc.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) | 2026-11-25 | pre-release |
| [v5.0.0-alpha.1](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.1) | 2026-11-19 | pre-release |
| [v4.5.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-beta.0) | 2026-11-06 | pre-release |

### Open SIMD proposals (live from the SIMD repository)

- [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) - updated 2026-11-26
- [SIMD-0709: SIMD-0709: Process for SIMDs that add cryptographic syscalls](https://github.com/solana-foundation/solana-improvement-documents/pull/709) - updated 2026-11-26
- [template: encourage authors to drill into details](https://github.com/solana-foundation/solana-improvement-documents/pull/737) - updated 2026-11-25
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-11-25
- [SIMD-0646: SIMD-0646: Disable legacy and v0 transaction formats](https://github.com/solana-foundation/solana-improvement-documents/pull/646) - updated 2026-11-25
- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-11-24
- [rewards: Use live block commission collector](https://github.com/solana-foundation/solana-improvement-documents/pull/700) - updated 2026-11-24
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-11-24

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

### Change over 24h (vs run at 2026-11-28T00:45:54Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,311.20 | 1,281.49 | -2.27% |
| Average non-vote TPS | 1,311.20 | 1,281.49 | -2.27% |
| Average slot time (ms) | 214.30 | 213.20 | -0.51% |
| Active validators | 653.00 | 651.00 | -0.31% |
| Delinquent validators | 35.00 | 19.00 | -45.71% |
| Solana TVL | 4,640,931,900.00 | 4,577,259,320.00 | -1.37% |
| SOL price | 71.71 | 70.28 | -1.99% |
| Stablecoin supply | 12,691,626,832.00 | 13,207,932,999.00 | +4.07% |
| 24h DEX volume | 885,191,708.12 | 1,011,052,010.78 | +14.22% |
| 24h chain fees | 6,237,864.74 | 5,519,571.68 | -11.52% |

### Change over 7d (vs run at 2026-11-22T03:45:15Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,378.16 | 1,281.49 | -7.01% |
| Average non-vote TPS | 1,378.16 | 1,281.49 | -7.01% |
| Average slot time (ms) | 215.60 | 213.20 | -1.11% |
| Active validators | 661.00 | 651.00 | -1.51% |
| Delinquent validators | 24.00 | 19.00 | -20.83% |
| Solana TVL | 4,619,778,328.00 | 4,577,259,320.00 | -0.92% |
| SOL price | 69.24 | 70.28 | +1.50% |
| Stablecoin supply | 13,364,640,996.00 | 13,207,932,999.00 | -1.17% |
| 24h DEX volume | 1,560,546,106.87 | 1,011,052,010.78 | -35.21% |
| 24h chain fees | 7,893,685.33 | 5,519,571.68 | -30.08% |

### Change over 30d (vs run at 2026-10-29T22:06:52Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,732.84 | 1,281.49 | -53.11% |
| Average non-vote TPS | 2,732.84 | 1,281.49 | -53.11% |
| Average slot time (ms) | 214.30 | 213.20 | -0.51% |
| Active validators | 666.00 | 651.00 | -2.25% |
| Delinquent validators | 23.00 | 19.00 | -17.39% |
| Solana TVL | 5,655,014,849.00 | 4,577,259,320.00 | -19.06% |
| SOL price | 97.17 | 70.28 | -27.67% |
| Stablecoin supply | 15,693,912,574.00 | 13,207,932,999.00 | -15.84% |
| 24h DEX volume | 1,733,397,982.06 | 1,011,052,010.78 | -41.67% |
| 24h chain fees | 10,347,418.88 | 5,519,571.68 | -46.66% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 21.7s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
