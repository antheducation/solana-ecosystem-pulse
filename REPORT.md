# Solana Ecosystem Pulse

**Generated:** 2026-12-20T11:17:10Z · **Schema:** `1.0.0` · **Collection time:** 21.9s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.71 | -0.35% |
| Market cap | $35.58B | rank #7 |
| Total value locked | $4.07B | +0.46% |
| Stablecoin supply | $12.98B | -0.00% |
| DEX volume (24h) | $915.50M | -9.76% |
| Chain fees / REV (24h) | $5.22M | -18.67% |
| Non-vote TPS (1h avg) | 910 | peak 1,267 total |
| Active validators | 637 | 48 delinquent |
| Epoch 1119 | 86.52% complete | 58,224 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 154 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 910; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 909.8 average over the last 60 minutes; 870.4 in the latest sample.
- **Total TPS:** 909.8 average, 1,267.2 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 215.7 ms average (target 400 ms), worst 1-minute bucket 222.2 ms.
- **Block height:** 461,783,389 at absolute slot 483,781,776.
- **Epoch 1119:** slot 373,776 of 432,000 (86.52% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.505% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 234 ms |
| `solana-rpc.publicnode.com` | yes | 153 ms |
| `api.mainnet.solana.com` | yes | 204 ms |

## Validators & stake

- **637 active** validators, **48 delinquent** (7.01% by count, 0.099% by stake).
- **Total stake:** 413,653,595 SOL ($24.70B); stake rate 64.68% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.21% and top 33 hold 46.34% of active stake.
- **Commission:** median 5.0%, mean 13.59%; 205 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,686,477 | 4.038% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,304,189 | 3.945% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,059,335 | 2.676% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,399,083 | 2.516% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,986,324 | 2.417% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,211,726 | 2.229% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,952,954 | 2.167% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,085,031 | 1.956% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,934,484 | 1.678% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,542,894 | 1.583% | 5% |

## Economics

- **SOL:** $59.71 (-0.35% 24h, +3.91% 7d, -17.49% 30d). Market cap $35.58B, 24h volume $1.56B (4.40% of cap). Price source: `coingecko`.
- **TVL:** $4.07B across 365 protocols - rank #2 of 427 chains, 6.73% of all tracked chain TVL. +1.07% over 7d, -56.9% from its ATH.
- **Stablecoins:** $12.98B circulating on Solana (-2.77% 7d) - $3.19 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $915.50M in 24h, $6.41B over 7d across 159 venues. Volume/TVL turnover 0.225x per day.
- **REV (chain fees):** $5.22M in 24h, $200.37M over 30d. Retained chain revenue $1.98M (37.8% of fees). Annualised fees are 5.36% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,858,166 SOL circulating of 639,555,932 total (93.17%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $912.20M | +0.3% | +2.1% |
| 2 | Kamino Lend | Lending | $869.26M | -0.3% | -4.0% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $771.80M | -0.7% | +3.3% |
| 4 | Raydium AMM | Dexs | $668.43M | -1.4% | +3.0% |
| 5 | Jito Liquid Staking | Liquid Staking | $579.56M | -0.7% | +1.0% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $542.64M | -0.3% | +6.2% |
| 7 | Binance Staked SOL | Liquid Staking | $512.06M | -0.6% | -0.2% |
| 8 | Sentora Curator | Risk Curators | $356.42M | -0.2% | +1.0% |
| 9 | CCIP | Bridge | $310.46M | -0.0% | +3.5% |
| 10 | Jupiter Staked SOL | Liquid Staking | $290.41M | -0.5% | +5.6% |
| 11 | Huma | RWA | $249.15M | -0.0% | +0.8% |
| 12 | PumpSwap | Dexs | $212.00M | -2.3% | +4.3% |

The top five protocols hold 40.7% of Solana's tracked TVL. Summed across all 365 protocols the total is $9.33B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.8% · Lending 20.8% · Dexs 15.8% · Derivatives 6.4% · Risk Curators 5.1% · Bridge 5.0%

### Tokenised assets

$487.80M of tokenised real-world assets and equities are locked on Solana - 5.228% of chain TVL.

- Huma (RWA): $249.15M
- Solstice (Basis Trading): $185.13M
- Ethena USDtb (RWA): $30.27M
- BitFi Basis (Basis Trading): $10.42M
- Unitas USDu (Basis Trading): $6.35M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

### Validator client releases (Agave)

| Tag | Published | Channel |
|---|---|---|
| [v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) | 2026-12-16 | pre-release |
| [v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | 2026-12-08 | stable |
| [v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | 2026-12-08 | pre-release |
| [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | 2026-11-27 | stable |
| [v4.4.2](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | 2026-11-27 | stable |

### Open SIMD proposals (live from the SIMD repository)

- [SIMD-0782: SIMD-0782: Q-Day Cutover and Two-Stage Recovery Verify](https://github.com/solana-foundation/solana-improvement-documents/pull/782) - updated 2026-12-20
- [SIMD-0781: SIMD-0781: PQ Witness Separation and Byte-Weighted Fees](https://github.com/solana-foundation/solana-improvement-documents/pull/781) - updated 2026-12-20
- [SIMD-0772: SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-19
- [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) - updated 2026-12-19
- [SIMD-0759: Revert "SIMD-0759: Typed Transaction Signers (#759)"](https://github.com/solana-foundation/solana-improvement-documents/pull/778) - updated 2026-12-19
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-18
- [SIMD-0558: Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) - updated 2026-12-18
- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-18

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

### Change over 24h (vs run at 2026-12-19T11:08:29Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,095.45 | 909.82 | -16.95% |
| Average non-vote TPS | 1,095.45 | 909.82 | -16.95% |
| Average slot time (ms) | 216.50 | 215.70 | -0.37% |
| Active validators | 640.00 | 637.00 | -0.47% |
| Delinquent validators | 44.00 | 48.00 | +9.09% |
| Solana TVL | 4,096,179,134.00 | 4,074,361,501.00 | -0.53% |
| SOL price | 59.91 | 59.71 | -0.33% |
| Stablecoin supply | 12,977,711,709.00 | 12,977,520,969.00 | -0.00% |
| 24h DEX volume | 1,071,488,246.67 | 915,496,950.72 | -14.56% |
| 24h chain fees | 6,241,538.79 | 5,224,786.44 | -16.29% |

### Change over 7d (vs run at 2026-12-13T07:07:56Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,360.79 | 909.82 | -33.14% |
| Average non-vote TPS | 1,360.79 | 909.82 | -33.14% |
| Average slot time (ms) | 214.10 | 215.70 | +0.75% |
| Active validators | 638.00 | 637.00 | -0.16% |
| Delinquent validators | 44.00 | 48.00 | +9.09% |
| Solana TVL | 4,057,111,005.00 | 4,074,361,501.00 | +0.43% |
| SOL price | 58.01 | 59.71 | +2.93% |
| Stablecoin supply | 13,347,377,031.00 | 12,977,520,969.00 | -2.77% |
| 24h DEX volume | 888,286,320.38 | 915,496,950.72 | +3.06% |
| 24h chain fees | 7,918,332.53 | 5,224,786.44 | -34.02% |

### Change over 30d (vs run at 2026-11-19T23:57:50Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,928.85 | 909.82 | -52.83% |
| Average non-vote TPS | 1,928.85 | 909.82 | -52.83% |
| Average slot time (ms) | 215.70 | 215.70 | +0.00% |
| Active validators | 659.00 | 637.00 | -3.34% |
| Delinquent validators | 26.00 | 48.00 | +84.62% |
| Solana TVL | 4,721,393,649.00 | 4,074,361,501.00 | -13.70% |
| SOL price | 73.08 | 59.71 | -18.30% |
| Stablecoin supply | 13,055,005,144.00 | 12,977,520,969.00 | -0.59% |
| 24h DEX volume | 1,815,395,819.31 | 915,496,950.72 | -49.57% |
| 24h chain fees | 10,954,885.63 | 5,224,786.44 | -52.31% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 21.8s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
