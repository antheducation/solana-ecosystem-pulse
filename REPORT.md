# Solana Ecosystem Pulse

**Generated:** 2026-12-11T04:53:47Z · **Schema:** `1.0.0` · **Collection time:** 20.1s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $57.89 | -5.17% |
| Market cap | $34.40B | rank #7 |
| Total value locked | $4.05B | -5.46% |
| Stablecoin supply | $13.22B | -3.64% |
| DEX volume (24h) | $1.16B | -11.92% |
| Chain fees / REV (24h) | $5.88M | -5.93% |
| Non-vote TPS (1h avg) | 1,382 | peak 1,697 total |
| Active validators | 637 | 41 delinquent |
| Epoch 1111 | 28.52% complete | 308,804 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 142 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 2 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,382; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Stablecoin supply moved sharply (down 3.6% in 24h) | Stablecoin supply changed -3.6% over the last day, past the 3% alert band. | `threshold` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,381.6 average over the last 60 minutes; 1,329.7 in the latest sample.
- **Total TPS:** 1,381.6 average, 1,696.8 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 214.4 ms average (target 400 ms), worst 1-minute bucket 222.2 ms.
- **Block height:** 458,082,953 at absolute slot 480,075,196.
- **Epoch 1111:** slot 123,196 of 432,000 (28.52% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.518% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 78 ms |
| `solana-rpc.publicnode.com` | yes | 158 ms |
| `api.mainnet.solana.com` | yes | 104 ms |

## Validators & stake

- **637 active** validators, **41 delinquent** (6.05% by count, 0.020% by stake).
- **Total stake:** 412,165,877 SOL ($23.86B); stake rate 64.49% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.11% and top 33 hold 46.32% of active stake.
- **Commission:** median 5.0%, mean 13.39%; 207 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,336,394 | 3.964% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,316,860 | 3.960% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,404,734 | 2.768% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,173,284 | 2.469% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,966,167 | 2.418% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 8,978,085 | 2.179% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,949,201 | 2.172% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,984,247 | 1.938% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,909,490 | 1.677% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,449,307 | 1.565% | 5% |

## Economics

- **SOL:** $57.89 (-5.17% 24h, -14.95% 7d, -30.47% 30d). Market cap $34.40B, 24h volume $2.43B (7.08% of cap). Price source: `coingecko`.
- **TVL:** $4.05B across 359 protocols - rank #2 of 426 chains, 6.87% of all tracked chain TVL. -10.39% over 7d, -61.4% from its ATH.
- **Stablecoins:** $13.22B circulating on Solana (+8.55% 7d) - $3.26 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.16B in 24h, $10.16B over 7d across 154 venues. Volume/TVL turnover 0.287x per day.
- **REV (chain fees):** $5.88M in 24h, $226.74M over 30d. Retained chain revenue $2.28M (38.8% of fees). Annualised fees are 6.24% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 594,180,826 SOL circulating of 639,073,658 total (92.98%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $918.39M | -9.7% | -14.9% |
| 2 | Jupiter Lend | Lending | $882.13M | -2.1% | -6.1% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $753.34M | -4.7% | -36.4% |
| 4 | Raydium AMM | Dexs | $655.17M | -3.9% | -11.9% |
| 5 | Jito Liquid Staking | Liquid Staking | $580.38M | -4.8% | -16.6% |
| 6 | Binance Staked SOL | Liquid Staking | $518.41M | -5.5% | -20.5% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $509.17M | -3.8% | -9.7% |
| 8 | Sentora Curator | Risk Curators | $352.32M | +0.1% | -1.1% |
| 9 | CCIP | Bridge | $293.51M | +0.8% | -3.1% |
| 10 | Jupiter Staked SOL | Liquid Staking | $277.37M | -3.8% | -26.5% |
| 11 | Huma | RWA | $241.09M | -9.1% | -12.5% |
| 12 | PumpSwap | Dexs | $205.12M | -4.2% | -12.0% |

The top five protocols hold 41.2% of Solana's tracked TVL. Summed across all 359 protocols the total is $9.21B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.8% · Lending 21.3% · Dexs 15.8% · Derivatives 6.2% · Risk Curators 5.2% · Bridge 4.8%

### Tokenised assets

$450.91M of tokenised real-world assets and equities are locked on Solana - 4.898% of chain TVL.

- Huma (RWA): $241.09M
- Solstice (Basis Trading): $185.40M
- BitFi Basis (Basis Trading): $10.50M
- Unitas USDu (Basis Trading): $6.73M
- Mansory (RWA): $2.20M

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

- [SIMD-0759: SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-11
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10
- [SIMD-0326: Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-09
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-09
- [SIMD-0568: SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) - updated 2026-12-08
- [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) - updated 2026-12-03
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

### Change over 24h (vs run at 2026-12-10T11:47:30Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,174.74 | 1,381.56 | +17.61% |
| Average non-vote TPS | 1,174.74 | 1,381.56 | +17.61% |
| Average slot time (ms) | 214.50 | 214.40 | -0.05% |
| Active validators | 635.00 | 637.00 | +0.31% |
| Delinquent validators | 40.00 | 41.00 | +2.50% |
| Solana TVL | 4,210,219,892.00 | 4,050,810,378.00 | -3.79% |
| SOL price | 59.89 | 57.89 | -3.34% |
| Stablecoin supply | 13,716,900,722.00 | 13,215,159,958.00 | -3.66% |
| 24h DEX volume | 1,244,939,418.38 | 1,160,867,844.45 | -6.75% |
| 24h chain fees | 6,186,821.57 | 5,881,355.81 | -4.94% |

### Change over 7d (vs run at 2026-12-04T09:20:35Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,531.33 | 1,381.56 | -9.78% |
| Average non-vote TPS | 1,531.33 | 1,381.56 | -9.78% |
| Average slot time (ms) | 214.40 | 214.40 | +0.00% |
| Active validators | 639.00 | 637.00 | -0.31% |
| Delinquent validators | 34.00 | 41.00 | +20.59% |
| Solana TVL | 4,416,213,441.00 | 4,050,810,378.00 | -8.27% |
| SOL price | 66.91 | 57.89 | -13.48% |
| Stablecoin supply | 12,171,726,199.00 | 13,215,159,958.00 | +8.57% |
| 24h DEX volume | 1,887,547,923.67 | 1,160,867,844.45 | -38.50% |
| 24h chain fees | 10,562,538.03 | 5,881,355.81 | -44.32% |

### Change over 30d (vs run at 2026-11-10T22:36:44Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,898.72 | 1,381.56 | -27.24% |
| Average non-vote TPS | 1,898.72 | 1,381.56 | -27.24% |
| Average slot time (ms) | 214.20 | 214.40 | +0.09% |
| Active validators | 658.00 | 637.00 | -3.19% |
| Delinquent validators | 41.00 | 41.00 | +0.00% |
| Solana TVL | 5,016,904,733.00 | 4,050,810,378.00 | -19.26% |
| SOL price | 82.98 | 57.89 | -30.24% |
| Stablecoin supply | 14,833,203,510.00 | 13,215,159,958.00 | -10.91% |
| 24h DEX volume | 1,487,777,537.32 | 1,160,867,844.45 | -21.97% |
| 24h chain fees | 9,382,942.72 | 5,881,355.81 | -37.32% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 20.1s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
