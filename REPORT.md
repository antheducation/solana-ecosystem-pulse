# Solana Ecosystem Pulse

**Generated:** 2026-11-29T23:25:17Z · **Schema:** `1.0.0` · **Collection time:** 25.5s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $70.12 | -0.70% |
| Market cap | $41.55B | rank #7 |
| Total value locked | $4.59B | -1.00% |
| Stablecoin supply | $13.21B | -1.35% |
| DEX volume (24h) | $806.62M | -21.75% |
| Chain fees / REV (24h) | $5.48M | -5.08% |
| Non-vote TPS (1h avg) | 1,979 | peak 3,451 total |
| Active validators | 651 | 19 delinquent |
| Epoch 1100 | 79.26% complete | 89,602 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 137 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 2 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 13,208,068,115.00 sits 3.1 sigma below the median of the last 137 runs (15,965,866,149.00, -17.3%). | `zscore` |

## Network performance

- **Non-vote (user) TPS:** 1,978.6 average over the last 60 minutes; 1,788.5 in the latest sample.
- **Total TPS:** 1,978.6 average, 3,451.3 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 213.6 ms average (target 400 ms), worst 1-minute bucket 219.0 ms.
- **Block height:** 453,554,677 at absolute slot 475,542,398.
- **Epoch 1100:** slot 342,398 of 432,000 (79.26% complete).
- **Client:** agave `4.4.2`, feature set `2681577653`. Inflation 3.535% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 139 ms |
| `solana-rpc.publicnode.com` | yes | 61 ms |
| `api.mainnet.solana.com` | yes | 260 ms |

## Validators & stake

- **651 active** validators, **19 delinquent** (2.84% by count, 0.035% by stake).
- **Total stake:** 424,119,684 SOL ($29.74B); stake rate 66.43% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.93% and top 33 hold 46.60% of active stake.
- **Commission:** median 5.0%, mean 13.20%; 216 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,823,496 | 3.968% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 15,950,856 | 3.762% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 12,438,404 | 2.934% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,241,092 | 2.416% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,932,550 | 2.343% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,634,649 | 2.272% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,309,263 | 2.196% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,050,098 | 1.899% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,973,945 | 1.645% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,347,251 | 1.497% | 5% |

## Economics

- **SOL:** $70.12 (-0.70% 24h, -0.12% 7d, -26.79% 30d). Market cap $41.55B, 24h volume $2.06B (4.96% of cap). Price source: `coingecko`.
- **TVL:** $4.59B across 345 protocols - rank #3 of 426 chains, 6.81% of all tracked chain TVL. -0.64% over 7d, -61.4% from its ATH.
- **Stablecoins:** $13.21B circulating on Solana (-1.17% 7d) - $2.88 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $806.62M in 24h, $8.46B over 7d across 147 venues. Volume/TVL turnover 0.176x per day.
- **REV (chain fees):** $5.48M in 24h, $258.77M over 30d. Retained chain revenue $1.93M (35.3% of fees). Annualised fees are 4.82% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 592,485,321 SOL circulating of 638,407,076 total (92.81%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Sanctum Validator LSTs | Liquid Staking | $1.25B | +0.3% | -3.6% |
| 2 | Kamino Lend | Lending | $1.12B | -0.3% | -1.4% |
| 3 | Jupiter Lend | Lending | $952.16M | +0.3% | -0.2% |
| 4 | Raydium AMM | Dexs | $773.17M | +0.1% | -0.9% |
| 5 | Binance Staked SOL | Liquid Staking | $724.52M | +0.2% | +0.2% |
| 6 | Jito Liquid Staking | Liquid Staking | $710.85M | +0.5% | -0.1% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $570.65M | +1.6% | +0.4% |
| 8 | Jupiter Staked SOL | Liquid Staking | $374.34M | +1.1% | +3.6% |
| 9 | Sentora Curator | Risk Curators | $361.06M | +0.4% | +1.3% |
| 10 | OnRe | RWA | $292.52M | +0.1% | +1.8% |
| 11 | Forward Industries SOL | Liquid Staking | $277.49M | +0.3% | +0.4% |
| 12 | CCIP | Bridge | $276.67M | +0.3% | +3.5% |

The top five protocols hold 41.3% of Solana's tracked TVL. Summed across all 345 protocols the total is $11.66B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 40.0% · Lending 19.3% · Dexs 14.5% · Derivatives 5.4% · RWA 4.5% · Risk Curators 4.3%

### Tokenised assets

$786.33M of tokenised real-world assets and equities are locked on Solana - 6.741% of chain TVL.

- OnRe (RWA): $292.52M
- Huma (RWA): $227.46M
- Solstice (Basis Trading): $201.07M
- JupUSD (Basis Trading): $40.48M
- Solomon USDv (Basis Trading): $8.78M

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

- [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) - updated 2026-11-29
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

### Change over 24h (vs run at 2026-11-28T23:01:43Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,693.94 | 1,978.59 | +16.80% |
| Average non-vote TPS | 1,693.94 | 1,978.59 | +16.80% |
| Average slot time (ms) | 212.80 | 213.60 | +0.38% |
| Active validators | 655.00 | 651.00 | -0.61% |
| Delinquent validators | 10.00 | 19.00 | +90.00% |
| Solana TVL | 4,572,857,662.00 | 4,590,133,806.00 | +0.38% |
| SOL price | 70.55 | 70.12 | -0.61% |
| Stablecoin supply | 13,388,667,279.00 | 13,208,068,115.00 | -1.35% |
| 24h DEX volume | 1,031,541,693.38 | 806,618,363.78 | -21.80% |
| 24h chain fees | 5,787,664.67 | 5,483,243.17 | -5.26% |

### Change over 7d (vs run at 2026-11-22T22:53:49Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,892.44 | 1,978.59 | +4.55% |
| Average non-vote TPS | 1,892.44 | 1,978.59 | +4.55% |
| Average slot time (ms) | 215.30 | 213.60 | -0.79% |
| Active validators | 662.00 | 651.00 | -1.66% |
| Delinquent validators | 23.00 | 19.00 | -17.39% |
| Solana TVL | 4,630,499,032.00 | 4,590,133,806.00 | -0.87% |
| SOL price | 70.17 | 70.12 | -0.07% |
| Stablecoin supply | 13,365,903,932.00 | 13,208,068,115.00 | -1.18% |
| 24h DEX volume | 1,345,931,988.87 | 806,618,363.78 | -40.07% |
| 24h chain fees | 7,588,213.38 | 5,483,243.17 | -27.74% |

### Change over 30d (vs run at 2026-10-30T21:44:22Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,609.94 | 1,978.59 | +22.90% |
| Average non-vote TPS | 1,609.94 | 1,978.59 | +22.90% |
| Average slot time (ms) | 214.70 | 213.60 | -0.51% |
| Active validators | 666.00 | 651.00 | -2.25% |
| Delinquent validators | 25.00 | 19.00 | -24.00% |
| Solana TVL | 5,346,984,781.00 | 4,590,133,806.00 | -14.15% |
| SOL price | 95.38 | 70.12 | -26.48% |
| Stablecoin supply | 15,450,891,906.00 | 13,208,068,115.00 | -14.52% |
| 24h DEX volume | 2,295,364,281.70 | 806,618,363.78 | -64.86% |
| 24h chain fees | 12,329,690.27 | 5,483,243.17 | -55.53% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 25.5s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
