# Solana Ecosystem Pulse

**Generated:** 2026-12-10T11:47:30Z · **Schema:** `1.0.0` · **Collection time:** 20.3s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.89 | -1.48% |
| Market cap | $35.57B | rank #7 |
| Total value locked | $4.21B | +0.89% |
| Stablecoin supply | $13.72B | +1.57% |
| DEX volume (24h) | $1.24B | +20.05% |
| Chain fees / REV (24h) | $6.19M | +7.88% |
| Non-vote TPS (1h avg) | 1,175 | peak 1,717 total |
| Active validators | 635 | 40 delinquent |
| Epoch 1110 | 62.06% complete | 163,887 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 141 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 1 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,175; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,174.7 average over the last 60 minutes; 1,263.1 in the latest sample.
- **Total TPS:** 1,174.7 average, 1,716.8 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 214.5 ms average (target 400 ms), worst 1-minute bucket 220.6 ms.
- **Block height:** 457,796,027 at absolute slot 479,788,113.
- **Epoch 1110:** slot 268,113 of 432,000 (62.06% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.519% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 132 ms |
| `solana-rpc.publicnode.com` | yes | 139 ms |
| `api.mainnet.solana.com` | yes | 213 ms |

## Validators & stake

- **635 active** validators, **40 delinquent** (5.93% by count, 0.192% by stake).
- **Total stake:** 413,706,092 SOL ($24.78B); stake rate 64.74% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.08% and top 33 hold 46.53% of active stake.
- **Commission:** median 5.0%, mean 13.58%; 206 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,329,808 | 3.955% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,203,185 | 3.924% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,479,219 | 2.780% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,197,784 | 2.470% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,103,111 | 2.447% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 8,931,992 | 2.163% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,901,117 | 2.156% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,947,829 | 1.925% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 7,006,837 | 1.697% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,438,151 | 1.559% | 5% |

## Economics

- **SOL:** $59.89 (-1.48% 24h, -7.07% 7d, -29.04% 30d). Market cap $35.57B, 24h volume $3.79B (10.64% of cap). Price source: `coingecko`.
- **TVL:** $4.21B across 356 protocols - rank #2 of 426 chains, 7.08% of all tracked chain TVL. -10.34% over 7d, -59.8% from its ATH.
- **Stablecoins:** $13.72B circulating on Solana (+7.17% 7d) - $3.26 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.24B in 24h, $11.54B over 7d across 154 venues. Volume/TVL turnover 0.296x per day.
- **REV (chain fees):** $6.19M in 24h, $228.85M over 30d. Retained chain revenue $2.40M (38.7% of fees). Annualised fees are 6.35% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 593,920,849 SOL circulating of 639,013,039 total (92.94%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $1.01B | +1.2% | -9.5% |
| 2 | Jupiter Lend | Lending | $891.63M | +0.7% | -11.3% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $775.95M | -11.2% | -38.1% |
| 4 | Raydium AMM | Dexs | $680.64M | +0.6% | -13.2% |
| 5 | Jito Liquid Staking | Liquid Staking | $598.79M | -1.0% | -16.0% |
| 6 | Binance Staked SOL | Liquid Staking | $544.48M | +0.4% | -18.8% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $524.16M | +0.1% | -8.6% |
| 8 | Sentora Curator | Risk Curators | $352.16M | -0.4% | -2.3% |
| 9 | CCIP | Bridge | $291.04M | -0.2% | -5.5% |
| 10 | Jupiter Staked SOL | Liquid Staking | $282.57M | -1.4% | -25.5% |
| 11 | Huma | RWA | $265.26M | +1.7% | -7.4% |
| 12 | PumpSwap | Dexs | $211.82M | -0.5% | -11.8% |

The top five protocols hold 41.2% of Solana's tracked TVL. Summed across all 356 protocols the total is $9.59B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 35.5% · Lending 21.5% · Dexs 15.6% · Derivatives 6.1% · Risk Curators 4.9% · Bridge 4.6%

### Tokenised assets

$475.31M of tokenised real-world assets and equities are locked on Solana - 4.956% of chain TVL.

- Huma (RWA): $265.26M
- Solstice (Basis Trading): $185.45M
- BitFi Basis (Basis Trading): $10.64M
- Unitas USDu (Basis Trading): $6.73M
- Mansory (RWA): $2.22M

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

- [QUALT — Post-Quantum Vault](https://github.com/solana-foundation/solana-improvement-documents/pull/765) - updated 2026-12-10
- [SIMD-0759: SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-10
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10
- [SIMD-0326: Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-09
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-09
- [SIMD-0568: SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) - updated 2026-12-08
- [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) - updated 2026-12-03
- [SIMD-0714: SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02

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

### Change over 24h (vs run at 2026-12-09T19:31:42Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,251.77 | 1,174.74 | -47.83% |
| Average non-vote TPS | 2,251.77 | 1,174.74 | -47.83% |
| Average slot time (ms) | 214.40 | 214.50 | +0.05% |
| Active validators | 635.00 | 635.00 | +0.00% |
| Delinquent validators | 39.00 | 40.00 | +2.56% |
| Solana TVL | 4,360,488,373.00 | 4,210,219,892.00 | -3.45% |
| SOL price | 61.20 | 59.89 | -2.14% |
| Stablecoin supply | 13,505,003,113.00 | 13,716,900,722.00 | +1.57% |
| 24h DEX volume | 1,036,986,871.04 | 1,244,939,418.38 | +20.05% |
| 24h chain fees | 5,862,247.94 | 6,186,821.57 | +5.54% |

### Change over 7d (vs run at 2026-12-03T13:59:23Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,198.52 | 1,174.74 | -46.57% |
| Average non-vote TPS | 2,198.52 | 1,174.74 | -46.57% |
| Average slot time (ms) | 214.20 | 214.50 | +0.14% |
| Active validators | 642.00 | 635.00 | -1.09% |
| Delinquent validators | 31.00 | 40.00 | +29.03% |
| Solana TVL | 4,334,752,953.00 | 4,210,219,892.00 | -2.87% |
| SOL price | 65.17 | 59.89 | -8.10% |
| Stablecoin supply | 12,795,384,560.00 | 13,716,900,722.00 | +7.20% |
| 24h DEX volume | 1,163,749,300.96 | 1,244,939,418.38 | +6.98% |
| 24h chain fees | 7,207,513.62 | 6,186,821.57 | -14.16% |

### Change over 30d (vs run at 2026-11-10T22:36:44Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,898.72 | 1,174.74 | -38.13% |
| Average non-vote TPS | 1,898.72 | 1,174.74 | -38.13% |
| Average slot time (ms) | 214.20 | 214.50 | +0.14% |
| Active validators | 658.00 | 635.00 | -3.50% |
| Delinquent validators | 41.00 | 40.00 | -2.44% |
| Solana TVL | 5,016,904,733.00 | 4,210,219,892.00 | -16.08% |
| SOL price | 82.98 | 59.89 | -27.83% |
| Stablecoin supply | 14,833,203,510.00 | 13,716,900,722.00 | -7.53% |
| 24h DEX volume | 1,487,777,537.32 | 1,244,939,418.38 | -16.32% |
| 24h chain fees | 9,382,942.72 | 6,186,821.57 | -34.06% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 20.3s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
