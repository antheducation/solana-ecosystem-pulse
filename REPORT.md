# Solana Ecosystem Pulse

**Generated:** 2026-12-09T02:57:42Z · **Schema:** `1.0.0` · **Collection time:** 19.7s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.23 | +0.11% |
| Market cap | $35.17B | rank #7 |
| Total value locked | $4.17B | +0.79% |
| Stablecoin supply | $13.50B | +0.72% |
| DEX volume (24h) | $1.21B | -15.68% |
| Chain fees / REV (24h) | $5.73M | -8.13% |
| Non-vote TPS (1h avg) | 1,400 | peak 1,713 total |
| Active validators | 635 | 39 delinquent |
| Epoch 1109 | 34.25% complete | 284,032 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 140 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 1 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,400; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,400.1 average over the last 60 minutes; 1,407.7 in the latest sample.
- **Total TPS:** 1,400.1 average, 1,712.6 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 213.6 ms average (target 400 ms), worst 1-minute bucket 219.0 ms.
- **Block height:** 457,244,468 at absolute slot 479,235,968.
- **Epoch 1109:** slot 147,968 of 432,000 (34.25% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.521% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 176 ms |
| `solana-rpc.publicnode.com` | yes | 136 ms |
| `api.mainnet.solana.com` | yes | 202 ms |

## Validators & stake

- **635 active** validators, **39 delinquent** (5.79% by count, 0.067% by stake).
- **Total stake:** 412,795,475 SOL ($24.45B); stake rate 64.61% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.09% and top 33 hold 46.28% of active stake.
- **Commission:** median 5.0%, mean 13.40%; 209 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,257,790 | 3.941% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,202,296 | 3.928% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,349,123 | 2.751% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,218,770 | 2.477% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,157,192 | 2.462% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,023,233 | 2.187% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,889,433 | 2.155% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,941,890 | 1.925% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 7,033,699 | 1.705% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,421,685 | 1.557% | 5% |

## Economics

- **SOL:** $59.23 (+0.11% 24h, -17.88% 7d, -32.49% 30d). Market cap $35.17B, 24h volume $2.55B (7.25% of cap). Price source: `coingecko`.
- **TVL:** $4.17B across 353 protocols - rank #2 of 425 chains, 7.08% of all tracked chain TVL. -11.89% over 7d, -60.2% from its ATH.
- **Stablecoins:** $13.50B circulating on Solana (+5.07% 7d) - $3.24 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.21B in 24h, $11.46B over 7d across 153 venues. Volume/TVL turnover 0.291x per day.
- **REV (chain fees):** $5.73M in 24h, $230.82M over 30d. Retained chain revenue $2.20M (38.3% of fees). Annualised fees are 5.95% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 593,866,215 SOL circulating of 638,952,642 total (92.94%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $998.27M | +0.2% | -10.0% |
| 2 | Sanctum Validator LSTs | Liquid Staking | $937.01M | +15.4% | -26.5% |
| 3 | Jupiter Lend | Lending | $881.30M | +1.1% | -12.6% |
| 4 | Raydium AMM | Dexs | $670.56M | +1.1% | -15.2% |
| 5 | Jito Liquid Staking | Liquid Staking | $597.96M | +1.1% | -18.0% |
| 6 | Binance Staked SOL | Liquid Staking | $532.36M | +1.5% | -22.7% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $518.43M | +1.2% | -10.8% |
| 8 | Sentora Curator | Risk Curators | $353.39M | +0.3% | -1.6% |
| 9 | CCIP | Bridge | $291.43M | +0.1% | -4.5% |
| 10 | Jupiter Staked SOL | Liquid Staking | $283.61M | +1.6% | -25.7% |
| 11 | Huma | RWA | $260.73M | +11.8% | -7.9% |
| 12 | PumpSwap | Dexs | $209.09M | +1.8% | -15.9% |

The top five protocols hold 41.8% of Solana's tracked TVL. Summed across all 353 protocols the total is $9.77B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 37.1% · Lending 20.9% · Dexs 15.1% · Derivatives 5.9% · Risk Curators 4.9% · Bridge 4.6%

### Tokenised assets

$471.60M of tokenised real-world assets and equities are locked on Solana - 4.826% of chain TVL.

- Huma (RWA): $260.73M
- Solstice (Basis Trading): $185.39M
- BitFi Basis (Basis Trading): $10.62M
- Unitas USDu (Basis Trading): $6.83M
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

- [SIMD-0759: SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-09
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-09
- [Experimental Quantum Vault Documentation](https://github.com/solana-foundation/solana-improvement-documents/pull/760) - updated 2026-12-08
- [SIMD-0568: SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) - updated 2026-12-08
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-07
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

### Change over 24h (vs run at 2026-12-08T05:50:39Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,413.49 | 1,400.14 | -0.94% |
| Average non-vote TPS | 1,413.49 | 1,400.14 | -0.94% |
| Average slot time (ms) | 213.50 | 213.60 | +0.05% |
| Active validators | 637.00 | 635.00 | -0.31% |
| Delinquent validators | 37.00 | 39.00 | +5.41% |
| Solana TVL | 4,138,973,069.00 | 4,170,510,664.00 | +0.76% |
| SOL price | 59.82 | 59.23 | -0.99% |
| Stablecoin supply | 13,406,006,661.00 | 13,502,997,348.00 | +0.72% |
| 24h DEX volume | 1,376,264,186.91 | 1,211,550,350.04 | -11.97% |
| 24h chain fees | 6,286,488.75 | 5,733,581.35 | -8.80% |

### Change over 7d (vs run at 2026-12-02T09:36:20Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,609.06 | 1,400.14 | -12.98% |
| Average non-vote TPS | 1,609.05 | 1,400.14 | -12.98% |
| Average slot time (ms) | 205.70 | 213.60 | +3.84% |
| Active validators | 645.00 | 635.00 | -1.55% |
| Delinquent validators | 28.00 | 39.00 | +39.29% |
| Solana TVL | 4,692,638,677.00 | 4,170,510,664.00 | -11.13% |
| SOL price | 72.53 | 59.23 | -18.34% |
| Stablecoin supply | 12,852,487,612.00 | 13,502,997,348.00 | +5.06% |
| 24h DEX volume | 1,285,849,267.34 | 1,211,550,350.04 | -5.78% |
| 24h chain fees | 7,120,895.31 | 5,733,581.35 | -19.48% |

### Change over 30d (vs run at 2026-11-08T21:25:16Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,720.02 | 1,400.14 | -18.60% |
| Average non-vote TPS | 1,720.02 | 1,400.14 | -18.60% |
| Average slot time (ms) | 214.60 | 213.60 | -0.47% |
| Active validators | 660.00 | 635.00 | -3.79% |
| Delinquent validators | 37.00 | 39.00 | +5.41% |
| Solana TVL | 5,218,639,304.00 | 4,170,510,664.00 | -20.08% |
| SOL price | 89.02 | 59.23 | -33.46% |
| Stablecoin supply | 15,146,574,447.00 | 13,502,997,348.00 | -10.85% |
| 24h DEX volume | 917,438,831.61 | 1,211,550,350.04 | +32.06% |
| 24h chain fees | 8,033,239.47 | 5,733,581.35 | -28.63% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 19.7s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
