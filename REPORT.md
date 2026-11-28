# Solana Ecosystem Pulse

**Generated:** 2026-11-28T23:01:43Z · **Schema:** `1.0.0` · **Collection time:** 22.6s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $70.55 | -1.50% |
| Market cap | $41.80B | rank #7 |
| Total value locked | $4.57B | -1.78% |
| Stablecoin supply | $13.39B | +5.49% |
| DEX volume (24h) | $1.03B | +18.49% |
| Chain fees / REV (24h) | $5.79M | -5.95% |
| Non-vote TPS (1h avg) | 1,694 | peak 2,666 total |
| Active validators | 655 | 10 delinquent |
| Epoch 1099 | 84.04% complete | 68,955 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 136 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 2 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Stablecoin supply moved sharply (up 5.5% in 24h) | Stablecoin supply changed +5.5% over the last day, past the 3% alert band. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,693.9 average over the last 60 minutes; 2,240.7 in the latest sample.
- **Total TPS:** 1,693.9 average, 2,666.2 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 212.8 ms average (target 400 ms), worst 1-minute bucket 219.8 ms.
- **Block height:** 453,143,434 at absolute slot 475,131,045.
- **Epoch 1099:** slot 363,045 of 432,000 (84.04% complete).
- **Client:** agave `4.4.2`, feature set `2681577653`. Inflation 3.537% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 174 ms |
| `solana-rpc.publicnode.com` | yes | 168 ms |
| `api.mainnet.solana.com` | yes | 259 ms |

## Validators & stake

- **655 active** validators, **10 delinquent** (1.50% by count, 0.027% by stake).
- **Total stake:** 423,553,544 SOL ($29.88B); stake rate 66.35% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.95% and top 33 hold 46.62% of active stake.
- **Commission:** median 5.0%, mean 13.29%; 216 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,820,639 | 3.972% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 15,937,964 | 3.764% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 12,430,259 | 2.936% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,239,621 | 2.418% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,920,125 | 2.343% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,625,966 | 2.273% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,299,548 | 2.196% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,045,358 | 1.900% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,973,110 | 1.647% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,346,579 | 1.499% | 5% |

## Economics

- **SOL:** $70.55 (-1.50% 24h, +0.66% 7d, -27.17% 30d). Market cap $41.80B, 24h volume $1.45B (3.47% of cap). Price source: `coingecko`.
- **TVL:** $4.57B across 345 protocols - rank #3 of 426 chains, 6.78% of all tracked chain TVL. -0.09% over 7d, -61.6% from its ATH.
- **Stablecoins:** $13.39B circulating on Solana (+0.99% 7d) - $2.93 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.03B in 24h, $9.00B over 7d across 147 venues. Volume/TVL turnover 0.226x per day.
- **REV (chain fees):** $5.79M in 24h, $265.14M over 30d. Retained chain revenue $2.37M (41.0% of fees). Annualised fees are 5.05% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 592,430,300 SOL circulating of 638,346,228 total (92.81%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Sanctum Validator LSTs | Liquid Staking | $1.25B | -1.7% | -2.2% |
| 2 | Kamino Lend | Lending | $1.12B | -0.9% | -0.3% |
| 3 | Jupiter Lend | Lending | $948.38M | -0.7% | +0.1% |
| 4 | Raydium AMM | Dexs | $772.70M | -2.7% | +1.0% |
| 5 | Binance Staked SOL | Liquid Staking | $722.69M | -1.7% | +1.6% |
| 6 | Jito Liquid Staking | Liquid Staking | $707.45M | -2.4% | +1.9% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $561.44M | -1.3% | -0.4% |
| 8 | Jupiter Staked SOL | Liquid Staking | $370.12M | -2.1% | +4.0% |
| 9 | Sentora Curator | Risk Curators | $359.57M | +0.3% | +1.1% |
| 10 | OnRe | RWA | $292.27M | -0.0% | +1.0% |
| 11 | Forward Industries SOL | Liquid Staking | $276.69M | -1.7% | +1.9% |
| 12 | CCIP | Bridge | $275.81M | -0.0% | +2.5% |

The top five protocols hold 41.4% of Solana's tracked TVL. Summed across all 345 protocols the total is $11.62B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 40.0% · Lending 19.4% · Dexs 14.4% · Derivatives 5.3% · RWA 4.5% · Risk Curators 4.3%

### Tokenised assets

$785.23M of tokenised real-world assets and equities are locked on Solana - 6.760% of chain TVL.

- OnRe (RWA): $292.27M
- Huma (RWA): $226.39M
- Solstice (Basis Trading): $201.07M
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
| Average TPS | 1,311.20 | 1,693.94 | +29.19% |
| Average non-vote TPS | 1,311.20 | 1,693.94 | +29.19% |
| Average slot time (ms) | 214.30 | 212.80 | -0.70% |
| Active validators | 653.00 | 655.00 | +0.31% |
| Delinquent validators | 35.00 | 10.00 | -71.43% |
| Solana TVL | 4,640,931,900.00 | 4,572,857,662.00 | -1.47% |
| SOL price | 71.71 | 70.55 | -1.62% |
| Stablecoin supply | 12,691,626,832.00 | 13,388,667,279.00 | +5.49% |
| 24h DEX volume | 885,191,708.12 | 1,031,541,693.38 | +16.53% |
| 24h chain fees | 6,237,864.74 | 5,787,664.67 | -7.22% |

### Change over 7d (vs run at 2026-11-21T22:30:14Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,844.50 | 1,693.94 | -8.16% |
| Average non-vote TPS | 1,844.50 | 1,693.94 | -8.16% |
| Average slot time (ms) | 215.40 | 212.80 | -1.21% |
| Active validators | 661.00 | 655.00 | -0.91% |
| Delinquent validators | 24.00 | 10.00 | -58.33% |
| Solana TVL | 4,634,019,893.00 | 4,572,857,662.00 | -1.32% |
| SOL price | 70.20 | 70.55 | +0.50% |
| Stablecoin supply | 13,256,078,315.00 | 13,388,667,279.00 | +1.00% |
| 24h DEX volume | 1,884,688,072.35 | 1,031,541,693.38 | -45.27% |
| 24h chain fees | 8,298,729.06 | 5,787,664.67 | -30.26% |

### Change over 30d (vs run at 2026-10-29T22:06:52Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,732.84 | 1,693.94 | -38.02% |
| Average non-vote TPS | 2,732.84 | 1,693.94 | -38.02% |
| Average slot time (ms) | 214.30 | 212.80 | -0.70% |
| Active validators | 666.00 | 655.00 | -1.65% |
| Delinquent validators | 23.00 | 10.00 | -56.52% |
| Solana TVL | 5,655,014,849.00 | 4,572,857,662.00 | -19.14% |
| SOL price | 97.17 | 70.55 | -27.40% |
| Stablecoin supply | 15,693,912,574.00 | 13,388,667,279.00 | -14.69% |
| 24h DEX volume | 1,733,397,982.06 | 1,031,541,693.38 | -40.49% |
| 24h chain fees | 10,347,418.88 | 5,787,664.67 | -44.07% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 22.6s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
