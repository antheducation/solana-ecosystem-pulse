# Solana Ecosystem Pulse

**Generated:** 2026-12-15T17:18:02Z · **Schema:** `1.0.0` · **Collection time:** 17.4s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $55.50 | -2.42% |
| Market cap | $33.06B | rank #7 |
| Total value locked | $3.93B | -2.40% |
| Stablecoin supply | $13.19B | -1.25% |
| DEX volume (24h) | $972.04M | +46.41% |
| Chain fees / REV (24h) | $5.89M | +17.69% |
| Non-vote TPS (1h avg) | 2,123 | peak 2,975 total |
| Active validators | 636 | 46 delinquent |
| Epoch 1115 | 48.02% complete | 224,560 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 141 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 2 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | DEX volume moved sharply (up 46.4% in 24h) | DEX volume changed +46.4% over the last day, past the 40% alert band. | `threshold` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,123.1 average over the last 60 minutes; 2,257.0 in the latest sample.
- **Total TPS:** 2,123.1 average, 2,975.2 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.8 ms average (target 400 ms), worst 1-minute bucket 221.4 ms.
- **Block height:** 459,890,147 at absolute slot 481,887,440.
- **Epoch 1115:** slot 207,440 of 432,000 (48.02% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.511% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 107 ms |
| `solana-rpc.publicnode.com` | yes | 89 ms |
| `api.mainnet.solana.com` | yes | 73 ms |

## Validators & stake

- **636 active** validators, **46 delinquent** (6.74% by count, 0.223% by stake).
- **Total stake:** 414,872,773 SOL ($23.03B); stake rate 64.89% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.08% and top 33 hold 46.35% of active stake.
- **Commission:** median 5.0%, mean 13.63%; 204 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,495,182 | 3.985% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,378,457 | 3.957% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,161,811 | 2.696% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,337,340 | 2.497% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,973,181 | 2.409% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,154,687 | 2.212% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,879,307 | 2.145% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,071,577 | 1.950% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,919,730 | 1.672% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,454,112 | 1.559% | 5% |

## Economics

- **SOL:** $55.50 (-2.42% 24h, -5.73% 7d, -22.26% 30d). Market cap $33.06B, 24h volume $2.92B (8.82% of cap). Price source: `coingecko`.
- **TVL:** $3.93B across 364 protocols - rank #2 of 427 chains, 6.83% of all tracked chain TVL. -4.83% over 7d, -62.5% from its ATH.
- **Stablecoins:** $13.19B circulating on Solana (-1.59% 7d) - $3.35 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $972.04M in 24h, $6.89B over 7d across 156 venues. Volume/TVL turnover 0.247x per day.
- **REV (chain fees):** $5.89M in 24h, $217.43M over 30d. Retained chain revenue $2.26M (38.4% of fees). Annualised fees are 6.50% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,541,456 SOL circulating of 639,314,750 total (93.15%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $887.67M | -1.3% | +1.6% |
| 2 | Kamino Lend | Lending | $871.14M | -2.5% | -12.6% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $706.90M | -3.9% | -13.0% |
| 4 | Raydium AMM | Dexs | $632.37M | -2.4% | -4.6% |
| 5 | Jito Liquid Staking | Liquid Staking | $549.15M | -4.7% | -7.2% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $507.09M | -1.8% | -1.0% |
| 7 | Binance Staked SOL | Liquid Staking | $482.16M | -3.6% | -7.9% |
| 8 | Sentora Curator | Risk Curators | $351.57M | -0.2% | -0.2% |
| 9 | CCIP | Bridge | $299.47M | +0.3% | +2.7% |
| 10 | Jupiter Staked SOL | Liquid Staking | $264.96M | -4.0% | -4.8% |
| 11 | Huma | RWA | $245.70M | -0.2% | +5.4% |
| 12 | Orca DEX | Dexs | $194.51M | -1.8% | -3.4% |

The top five protocols hold 41.0% of Solana's tracked TVL. Summed across all 364 protocols the total is $8.91B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 33.9% · Lending 21.4% · Dexs 15.7% · Derivatives 6.3% · Risk Curators 5.4% · Bridge 5.0%

### Tokenised assets

$483.95M of tokenised real-world assets and equities are locked on Solana - 5.434% of chain TVL.

- Huma (RWA): $245.70M
- Solstice (Basis Trading): $185.09M
- Ethena USDtb (RWA): $30.26M
- BitFi Basis (Basis Trading): $10.10M
- Unitas USDu (Basis Trading): $6.74M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

### Validator client releases (Agave)

| Tag | Published | Channel |
|---|---|---|
| [v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | 2026-12-08 | stable |
| [v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | 2026-12-08 | pre-release |
| [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | 2026-11-27 | stable |
| [v4.4.2](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | 2026-11-27 | stable |
| [v4.5.0-rc.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) | 2026-11-25 | pre-release |

### Open SIMD proposals (live from the SIMD repository)

- [SIMD-0630: SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) - updated 2026-12-15
- [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) - updated 2026-12-14
- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-14
- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12
- [SIMD-0759: SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-12
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10
- [SIMD-0326: Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-09
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-09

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

### Change over 24h (vs run at 2026-12-14T23:42:36Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,131.57 | 2,123.10 | -0.40% |
| Average non-vote TPS | 2,131.57 | 2,123.10 | -0.40% |
| Average slot time (ms) | 217.10 | 216.80 | -0.14% |
| Active validators | 635.00 | 636.00 | +0.16% |
| Delinquent validators | 47.00 | 46.00 | -2.13% |
| Solana TVL | 3,976,330,795.00 | 3,933,886,719.00 | -1.07% |
| SOL price | 55.59 | 55.50 | -0.16% |
| Stablecoin supply | 13,359,628,497.00 | 13,192,625,221.00 | -1.25% |
| 24h DEX volume | 663,931,111.58 | 972,037,112.11 | +46.41% |
| 24h chain fees | 5,003,719.72 | 5,889,308.94 | +17.70% |

### Change over 7d (vs run at 2026-12-08T17:19:25Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,005.45 | 2,123.10 | +5.87% |
| Average non-vote TPS | 2,005.45 | 2,123.10 | +5.87% |
| Average slot time (ms) | 213.80 | 216.80 | +1.40% |
| Active validators | 636.00 | 636.00 | +0.00% |
| Delinquent validators | 38.00 | 46.00 | +21.05% |
| Solana TVL | 4,141,358,578.00 | 3,933,886,719.00 | -5.01% |
| SOL price | 59.09 | 55.50 | -6.08% |
| Stablecoin supply | 13,406,127,391.00 | 13,192,625,221.00 | -1.59% |
| 24h DEX volume | 1,436,867,633.91 | 972,037,112.11 | -32.35% |
| 24h chain fees | 6,397,779.63 | 5,889,308.94 | -7.95% |

### Change over 30d (vs run at 2026-11-15T22:11:07Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,936.81 | 2,123.10 | +9.62% |
| Average non-vote TPS | 1,936.81 | 2,123.10 | +9.62% |
| Average slot time (ms) | 214.60 | 216.80 | +1.03% |
| Active validators | 662.00 | 636.00 | -3.93% |
| Delinquent validators | 38.00 | 46.00 | +21.05% |
| Solana TVL | 4,706,449,733.00 | 3,933,886,719.00 | -16.41% |
| SOL price | 72.09 | 55.50 | -23.01% |
| Stablecoin supply | 14,224,861,314.00 | 13,192,625,221.00 | -7.26% |
| 24h DEX volume | 1,677,928,733.70 | 972,037,112.11 | -42.07% |
| 24h chain fees | 7,947,344.14 | 5,889,308.94 | -25.90% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 17.4s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
