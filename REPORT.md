# Solana Ecosystem Pulse

**Generated:** 2026-12-19T11:08:29Z · **Schema:** `1.0.0` · **Collection time:** 17.8s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.91 | +8.09% |
| Market cap | $35.69B | rank #7 |
| Total value locked | $4.10B | +4.11% |
| Stablecoin supply | $12.98B | -0.96% |
| DEX volume (24h) | $1.07B | +0.40% |
| Chain fees / REV (24h) | $6.24M | +1.86% |
| Non-vote TPS (1h avg) | 1,095 | peak 1,530 total |
| Active validators | 640 | 44 delinquent |
| Epoch 1118 | 93.49% complete | 28,127 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 152 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 2 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,095; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | SOL price moved sharply (up 8.1% in 24h) | SOL price changed +8.1% over the last day, past the 8% alert band. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,095.5 average over the last 60 minutes; 1,298.0 in the latest sample.
- **Total TPS:** 1,095.5 average, 1,530.2 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.5 ms average (target 400 ms), worst 1-minute bucket 222.2 ms.
- **Block height:** 461,381,576 at absolute slot 483,379,873.
- **Epoch 1118:** slot 403,873 of 432,000 (93.49% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.507% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 127 ms |
| `solana-rpc.publicnode.com` | yes | 120 ms |
| `api.mainnet.solana.com` | yes | 132 ms |

## Validators & stake

- **640 active** validators, **44 delinquent** (6.43% by count, 0.012% by stake).
- **Total stake:** 413,000,497 SOL ($24.74B); stake rate 64.58% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.15% and top 33 hold 46.29% of active stake.
- **Commission:** median 5.0%, mean 13.67%; 206 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,545,408 | 4.007% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,296,380 | 3.946% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,045,708 | 2.675% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,323,790 | 2.500% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,984,767 | 2.418% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,219,285 | 2.233% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,921,892 | 2.161% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,082,196 | 1.957% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,932,650 | 1.679% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,523,885 | 1.580% | 5% |

## Economics

- **SOL:** $59.91 (+8.09% 24h, +3.37% 7d, -19.47% 30d). Market cap $35.69B, 24h volume $3.51B (9.83% of cap). Price source: `coingecko`.
- **TVL:** $4.10B across 367 protocols - rank #2 of 427 chains, 6.73% of all tracked chain TVL. +1.77% over 7d, -56.7% from its ATH.
- **Stablecoins:** $12.98B circulating on Solana (-2.44% 7d) - $3.17 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.07B in 24h, $6.19B over 7d across 159 venues. Volume/TVL turnover 0.262x per day.
- **REV (chain fees):** $6.24M in 24h, $204.59M over 30d. Retained chain revenue $2.48M (39.8% of fees). Annualised fees are 6.38% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,703,218 SOL circulating of 639,495,443 total (93.15%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $909.58M | +4.3% | +2.7% |
| 2 | Kamino Lend | Lending | $872.13M | +1.6% | -4.1% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $776.98M | +11.0% | +3.5% |
| 4 | Raydium AMM | Dexs | $678.23M | +6.7% | +4.1% |
| 5 | Jito Liquid Staking | Liquid Staking | $583.44M | +9.3% | +1.8% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $544.53M | +7.4% | +7.0% |
| 7 | Binance Staked SOL | Liquid Staking | $515.27M | +9.2% | +0.2% |
| 8 | Sentora Curator | Risk Curators | $357.00M | +0.7% | +1.1% |
| 9 | CCIP | Bridge | $310.54M | +0.5% | +4.9% |
| 10 | Jupiter Staked SOL | Liquid Staking | $292.43M | +9.4% | +6.2% |
| 11 | Huma | RWA | $249.15M | +0.5% | +1.9% |
| 12 | PumpSwap | Dexs | $216.92M | +21.2% | +7.0% |

The top five protocols hold 40.7% of Solana's tracked TVL. Summed across all 367 protocols the total is $9.38B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.9% · Lending 20.7% · Dexs 15.9% · Derivatives 6.4% · Risk Curators 5.1% · Bridge 5.0%

### Tokenised assets

$487.86M of tokenised real-world assets and equities are locked on Solana - 5.202% of chain TVL.

- Huma (RWA): $249.15M
- Solstice (Basis Trading): $185.09M
- Ethena USDtb (RWA): $30.26M
- BitFi Basis (Basis Trading): $10.53M
- Unitas USDu (Basis Trading): $6.34M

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

- [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) - updated 2026-12-19
- [SIMD-0759: Revert "SIMD-0759: Typed Transaction Signers (#759)"](https://github.com/solana-foundation/solana-improvement-documents/pull/778) - updated 2026-12-19
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-18
- [SIMD-0772: SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-18
- [SIMD-0558: Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) - updated 2026-12-18
- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-18
- [SIMD-0630: SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) - updated 2026-12-15
- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12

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

### Change over 24h (vs run at 2026-12-18T11:41:37Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,338.56 | 1,095.45 | -18.16% |
| Average non-vote TPS | 1,338.56 | 1,095.45 | -18.16% |
| Average slot time (ms) | 217.20 | 216.50 | -0.32% |
| Active validators | 640.00 | 640.00 | +0.00% |
| Delinquent validators | 44.00 | 44.00 | +0.00% |
| Solana TVL | 3,897,071,996.00 | 4,096,179,134.00 | +5.11% |
| SOL price | 55.30 | 59.91 | +8.34% |
| Stablecoin supply | 13,102,421,106.00 | 12,977,711,709.00 | -0.95% |
| 24h DEX volume | 1,054,907,174.59 | 1,071,488,246.67 | +1.57% |
| 24h chain fees | 6,104,385.30 | 6,241,538.79 | +2.25% |

### Change over 7d (vs run at 2026-12-12T12:42:25Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,015.41 | 1,095.45 | +7.88% |
| Average non-vote TPS | 1,015.41 | 1,095.45 | +7.88% |
| Average slot time (ms) | 214.60 | 216.50 | +0.89% |
| Active validators | 637.00 | 640.00 | +0.47% |
| Delinquent validators | 44.00 | 44.00 | +0.00% |
| Solana TVL | 4,038,236,666.00 | 4,096,179,134.00 | +1.43% |
| SOL price | 57.79 | 59.91 | +3.67% |
| Stablecoin supply | 13,301,740,707.00 | 12,977,711,709.00 | -2.44% |
| 24h DEX volume | 1,107,680,175.98 | 1,071,488,246.67 | -3.27% |
| 24h chain fees | 9,154,231.34 | 6,241,538.79 | -31.82% |

### Change over 30d (vs run at 2026-11-18T23:39:14Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,148.25 | 1,095.45 | -49.01% |
| Average non-vote TPS | 2,148.25 | 1,095.45 | -49.01% |
| Average slot time (ms) | 215.30 | 216.50 | +0.56% |
| Active validators | 660.00 | 640.00 | -3.03% |
| Delinquent validators | 25.00 | 44.00 | +76.00% |
| Solana TVL | 4,729,553,664.00 | 4,096,179,134.00 | -13.39% |
| SOL price | 73.41 | 59.91 | -18.39% |
| Stablecoin supply | 13,976,223,818.00 | 12,977,711,709.00 | -7.14% |
| 24h DEX volume | 1,509,645,641.17 | 1,071,488,246.67 | -29.02% |
| 24h chain fees | 8,200,783.62 | 6,241,538.79 | -23.89% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 17.8s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
