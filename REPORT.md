# Solana Ecosystem Pulse

**Generated:** 2026-12-23T22:21:16Z · **Schema:** `1.0.0` · **Collection time:** 22.1s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.30 | -4.07% |
| Market cap | $35.37B | rank #7 |
| Total value locked | $4.05B | +1.68% |
| Stablecoin supply | $12.88B | +0.33% |
| DEX volume (24h) | $1.45B | +51.47% |
| Chain fees / REV (24h) | $6.39M | +10.61% |
| Non-vote TPS (1h avg) | 2,273 | peak 3,707 total |
| Active validators | 641 | 49 delinquent |
| Epoch 1123 | 6.29% complete | 404,831 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 161 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 2 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | DEX volume moved sharply (up 51.5% in 24h) | DEX volume changed +51.5% over the last day, past the 40% alert band. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,272.9 average over the last 60 minutes; 2,262.0 in the latest sample.
- **Total TPS:** 2,272.9 average, 3,706.5 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.8 ms average (target 400 ms), worst 1-minute bucket 223.0 ms.
- **Block height:** 463,164,394 at absolute slot 485,163,169.
- **Epoch 1123:** slot 27,169 of 432,000 (6.29% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.499% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 91 ms |
| `solana-rpc.publicnode.com` | yes | 115 ms |
| `api.mainnet.solana.com` | yes | 76 ms |

## Validators & stake

- **641 active** validators, **49 delinquent** (7.10% by count, 0.035% by stake).
- **Total stake:** 416,202,155 SOL ($24.68B); stake rate 65.05% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.07% and top 33 hold 46.45% of active stake.
- **Commission:** median 5.0%, mean 14.26%; 203 validators at 0% and 65 at 100%.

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

- **SOL:** $59.30 (-4.07% 24h, +9.87% 7d, -18.04% 30d). Market cap $35.37B, 24h volume $3.31B (9.35% of cap). Price source: `coingecko`.
- **TVL:** $4.05B across 367 protocols - rank #3 of 426 chains, 6.80% of all tracked chain TVL. +4.04% over 7d, -57.2% from its ATH.
- **Stablecoins:** $12.88B circulating on Solana (-2.32% 7d) - $3.18 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.45B in 24h, $7.35B over 7d across 160 venues. Volume/TVL turnover 0.358x per day.
- **REV (chain fees):** $6.39M in 24h, $196.55M over 30d. Retained chain revenue $2.34M (36.7% of fees). Annualised fees are 6.59% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,527,798 SOL circulating of 639,797,651 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $895.68M | -0.1% | +0.6% |
| 2 | Kamino Lend | Lending | $868.54M | -0.8% | +2.1% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $764.35M | -2.9% | +8.9% |
| 4 | Raydium AMM | Dexs | $660.04M | +2.8% | +5.3% |
| 5 | Jito Liquid Staking | Liquid Staking | $582.75M | -1.8% | +6.2% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $546.43M | -1.1% | +8.7% |
| 7 | Binance Staked SOL | Liquid Staking | $508.34M | -2.4% | +6.2% |
| 8 | Sentora Curator | Risk Curators | $357.62M | -0.1% | +1.8% |
| 9 | CCIP | Bridge | $317.20M | +0.3% | +5.8% |
| 10 | Jupiter Staked SOL | Liquid Staking | $284.65M | -2.5% | +8.1% |
| 11 | Huma | RWA | $277.66M | +10.7% | +13.2% |
| 12 | PumpSwap | Dexs | $210.03M | +4.0% | +19.5% |

The top five protocols hold 40.4% of Solana's tracked TVL. Summed across all 367 protocols the total is $9.34B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.6% · Lending 20.6% · Dexs 15.6% · Derivatives 6.5% · Risk Curators 5.1% · Bridge 5.1%

### Tokenised assets

$516.37M of tokenised real-world assets and equities are locked on Solana - 5.531% of chain TVL.

- Huma (RWA): $277.66M
- Solstice (Basis Trading): $185.09M
- Ethena USDtb (RWA): $30.25M
- BitFi Basis (Basis Trading): $10.57M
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

- [SIMD-0791: SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-23
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-21
- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-21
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

### Change over 24h (vs run at 2026-12-22T22:34:22Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,422.04 | 2,272.92 | -6.16% |
| Average non-vote TPS | 2,422.04 | 2,272.92 | -6.16% |
| Average slot time (ms) | 216.10 | 216.80 | +0.32% |
| Active validators | 641.00 | 641.00 | +0.00% |
| Delinquent validators | 49.00 | 49.00 | +0.00% |
| Solana TVL | 4,033,395,682.00 | 4,046,285,942.00 | +0.32% |
| SOL price | 61.07 | 59.30 | -2.90% |
| Stablecoin supply | 12,835,843,507.00 | 12,878,698,080.00 | +0.33% |
| 24h DEX volume | 956,141,674.96 | 1,448,221,498.38 | +51.47% |
| 24h chain fees | 5,637,833.39 | 6,389,247.62 | +13.33% |

### Change over 7d (vs run at 2026-12-16T20:29:36Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,106.39 | 2,272.92 | +7.91% |
| Average non-vote TPS | 2,106.39 | 2,272.92 | +7.91% |
| Average slot time (ms) | 217.70 | 216.80 | -0.41% |
| Active validators | 637.00 | 641.00 | +0.63% |
| Delinquent validators | 45.00 | 49.00 | +8.89% |
| Solana TVL | 3,801,417,997.00 | 4,046,285,942.00 | +6.44% |
| SOL price | 53.82 | 59.30 | +10.18% |
| Stablecoin supply | 13,184,681,594.00 | 12,878,698,080.00 | -2.32% |
| 24h DEX volume | 1,068,802,513.00 | 1,448,221,498.38 | +35.50% |
| 24h chain fees | 5,858,433.76 | 6,389,247.62 | +9.06% |

### Change over 30d (vs run at 2026-11-23T16:40:16Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,781.90 | 2,272.92 | -18.30% |
| Average non-vote TPS | 2,781.90 | 2,272.92 | -18.30% |
| Average slot time (ms) | 215.10 | 216.80 | +0.79% |
| Active validators | 659.00 | 641.00 | -2.73% |
| Delinquent validators | 26.00 | 49.00 | +88.46% |
| Solana TVL | 4,802,924,182.00 | 4,046,285,942.00 | -15.75% |
| SOL price | 74.68 | 59.30 | -20.59% |
| Stablecoin supply | 13,408,007,454.00 | 12,878,698,080.00 | -3.95% |
| 24h DEX volume | 975,738,121.97 | 1,448,221,498.38 | +48.42% |
| 24h chain fees | 5,919,028.93 | 6,389,247.62 | +7.94% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 22.1s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
