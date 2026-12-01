# Solana Ecosystem Pulse

**Generated:** 2026-12-01T07:59:36Z · **Schema:** `1.0.0` · **Collection time:** 23.5s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $73.01 | +1.86% |
| Market cap | $43.26B | rank #7 |
| Total value locked | $4.70B | +1.79% |
| Stablecoin supply | $12.86B | -0.16% |
| DEX volume (24h) | $1.08B | +13.39% |
| Chain fees / REV (24h) | $6.63M | +14.43% |
| Non-vote TPS (1h avg) | 1,111 | peak 1,556 total |
| Active validators | 648 | 25 delinquent |
| Epoch 1102 | 6.07% complete | 405,786 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 138 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 2 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,111; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 12,864,235,035.00 sits 3.5 sigma below the median of the last 138 runs (15,964,734,473.50, -19.4%). | `zscore` |

## Network performance

- **Non-vote (user) TPS:** 1,111.0 average over the last 60 minutes; 740.5 in the latest sample.
- **Total TPS:** 1,111.0 average, 1,555.8 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 214.1 ms average (target 400 ms), worst 1-minute bucket 221.4 ms.
- **Block height:** 454,102,141 at absolute slot 476,090,214.
- **Epoch 1102:** slot 26,214 of 432,000 (6.07% complete).
- **Client:** agave `4.4.2`, feature set `2681577653`. Inflation 3.532% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 289 ms |
| `solana-rpc.publicnode.com` | yes | 188 ms |
| `api.mainnet.solana.com` | yes | 224 ms |

## Validators & stake

- **648 active** validators, **25 delinquent** (3.71% by count, 0.149% by stake).
- **Total stake:** 423,074,741 SOL ($30.89B); stake rate 66.26% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.91% and top 33 hold 46.70% of active stake.
- **Commission:** median 5.0%, mean 13.11%; 213 validators at 0% and 62 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,824,278 | 3.983% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,023,997 | 3.793% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,718,694 | 2.774% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,144,356 | 2.401% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,949,988 | 2.355% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,630,848 | 2.280% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,171,707 | 2.171% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,054,971 | 1.907% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,976,304 | 1.651% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,743,436 | 1.596% | 5% |

## Economics

- **SOL:** $73.01 (+1.86% 24h, +1.65% 7d, -23.60% 30d). Market cap $43.26B, 24h volume $2.57B (5.94% of cap). Price source: `coingecko`.
- **TVL:** $4.70B across 347 protocols - rank #2 of 426 chains, 6.91% of all tracked chain TVL. +0.77% over 7d, -60.2% from its ATH.
- **Stablecoins:** $12.86B circulating on Solana (-7.39% 7d) - $2.74 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.08B in 24h, $7.30B over 7d across 147 venues. Volume/TVL turnover 0.231x per day.
- **REV (chain fees):** $6.63M in 24h, $249.21M over 30d. Retained chain revenue $2.52M (37.9% of fees). Annualised fees are 5.60% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 592,595,501 SOL circulating of 638,528,864 total (92.81%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Sanctum Validator LSTs | Liquid Staking | $1.29B | +1.1% | -3.3% |
| 2 | Kamino Lend | Lending | $1.13B | +0.5% | +0.6% |
| 3 | Jupiter Lend | Lending | $987.71M | +2.4% | +1.9% |
| 4 | Raydium AMM | Dexs | $795.12M | +1.0% | +0.6% |
| 5 | Jito Liquid Staking | Liquid Staking | $736.46M | +1.4% | +0.7% |
| 6 | Binance Staked SOL | Liquid Staking | $697.39M | -5.7% | -5.7% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $589.40M | +1.6% | +2.3% |
| 8 | Jupiter Staked SOL | Liquid Staking | $384.04M | +0.8% | +3.0% |
| 9 | Sentora Curator | Risk Curators | $358.75M | -0.1% | +1.5% |
| 10 | OnRe | RWA | $292.57M | -0.0% | +0.9% |
| 11 | CCIP | Bridge | $292.35M | +5.7% | +11.1% |
| 12 | Forward Industries SOL | Liquid Staking | $287.70M | +1.6% | +1.7% |

The top five protocols hold 41.4% of Solana's tracked TVL. Summed across all 347 protocols the total is $11.92B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 39.9% · Lending 19.3% · Dexs 14.5% · Derivatives 5.4% · RWA 4.8% · Risk Curators 4.1%

### Tokenised assets

$811.37M of tokenised real-world assets and equities are locked on Solana - 6.807% of chain TVL.

- OnRe (RWA): $292.57M
- Huma (RWA): $268.86M
- Solstice (Basis Trading): $186.24M
- JupUSD (Basis Trading): $38.82M
- Solomon USDv (Basis Trading): $8.82M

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

- [SIMD-0674: VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) - updated 2026-12-01
- [SIMD-0741: SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) - updated 2026-12-01
- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-01
- [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) - updated 2026-12-01
- [SIMD-0326: Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-11-30
- [SIMD-0083: amend SIMD-0083: Update feature identifier in relax entry constraints proposal](https://github.com/solana-foundation/solana-improvement-documents/pull/691) - updated 2026-11-30
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-11-30
- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-11-30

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

### Change over 24h (vs run at 2026-11-30T04:48:05Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,384.92 | 1,111.05 | -19.78% |
| Average non-vote TPS | 1,384.92 | 1,111.05 | -19.78% |
| Average slot time (ms) | 213.50 | 214.10 | +0.28% |
| Active validators | 653.00 | 648.00 | -0.77% |
| Delinquent validators | 20.00 | 25.00 | +25.00% |
| Solana TVL | 4,620,450,300.00 | 4,697,394,447.00 | +1.67% |
| SOL price | 71.90 | 73.01 | +1.54% |
| Stablecoin supply | 12,885,815,555.00 | 12,864,235,035.00 | -0.17% |
| 24h DEX volume | 862,408,213.16 | 1,082,846,669.74 | +25.56% |
| 24h chain fees | 5,446,151.67 | 6,632,324.15 | +21.78% |

### Change over 7d (vs run at 2026-11-24T03:31:46Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,744.10 | 1,111.05 | -36.30% |
| Average non-vote TPS | 1,744.10 | 1,111.05 | -36.30% |
| Average slot time (ms) | 215.10 | 214.10 | -0.46% |
| Active validators | 659.00 | 648.00 | -1.67% |
| Delinquent validators | 27.00 | 25.00 | -7.41% |
| Solana TVL | 4,673,622,755.00 | 4,697,394,447.00 | +0.51% |
| SOL price | 70.79 | 73.01 | +3.14% |
| Stablecoin supply | 13,888,339,896.00 | 12,864,235,035.00 | -7.37% |
| 24h DEX volume | 1,405,495,770.26 | 1,082,846,669.74 | -22.96% |
| 24h chain fees | 8,059,529.76 | 6,632,324.15 | -17.71% |

### Change over 30d (vs run at 2026-10-31T20:43:49Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,655.68 | 1,111.05 | -32.89% |
| Average non-vote TPS | 1,655.68 | 1,111.05 | -32.89% |
| Average slot time (ms) | 214.00 | 214.10 | +0.05% |
| Active validators | 665.00 | 648.00 | -2.56% |
| Delinquent validators | 27.00 | 25.00 | -7.41% |
| Solana TVL | 5,449,917,859.00 | 4,697,394,447.00 | -13.81% |
| SOL price | 95.56 | 73.01 | -23.60% |
| Stablecoin supply | 15,493,312,766.00 | 12,864,235,035.00 | -16.97% |
| 24h DEX volume | 2,117,396,479.19 | 1,082,846,669.74 | -48.86% |
| 24h chain fees | 11,233,221.43 | 6,632,324.15 | -40.96% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 23.5s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
