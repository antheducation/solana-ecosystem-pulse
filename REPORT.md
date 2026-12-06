# Solana Ecosystem Pulse

**Generated:** 2026-12-06T23:41:11Z · **Schema:** `1.0.0` · **Collection time:** 17.4s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $60.88 | +8.43% |
| Market cap | $36.11B | rank #7 |
| Total value locked | $4.18B | +4.99% |
| Stablecoin supply | $12.34B | -0.72% |
| DEX volume (24h) | $2.23B | -5.40% |
| Chain fees / REV (24h) | $6.81M | -21.12% |
| Non-vote TPS (1h avg) | 2,174 | peak 3,490 total |
| Active validators | 640 | 34 delinquent |
| Epoch 1107 | 33.97% complete | 285,241 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 138 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 3 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | SOL price moved sharply (up 8.4% in 24h) | SOL price changed +8.4% over the last day, past the 8% alert band. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 12,336,744,719.00 sits 4.1 sigma below the median of the last 138 runs (15,964,734,473.50, -22.7%). | `zscore` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,174.1 average over the last 60 minutes; 2,057.1 in the latest sample.
- **Total TPS:** 2,174.1 average, 3,489.9 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 213.1 ms average (target 400 ms), worst 1-minute bucket 219.8 ms.
- **Block height:** 456,379,836 at absolute slot 478,370,759.
- **Epoch 1107:** slot 146,759 of 432,000 (33.97% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.524% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 94 ms |
| `solana-rpc.publicnode.com` | yes | 51 ms |
| `api.mainnet.solana.com` | yes | 101 ms |

## Validators & stake

- **640 active** validators, **34 delinquent** (5.04% by count, 0.049% by stake).
- **Total stake:** 415,666,810 SOL ($25.31B); stake rate 65.07% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.79% and top 33 hold 46.35% of active stake.
- **Commission:** median 5.0%, mean 13.35%; 210 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,274,084 | 3.917% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,122,930 | 3.881% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,313,098 | 2.723% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,151,958 | 2.444% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,030,194 | 2.414% | 10% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,023,172 | 2.172% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,846,835 | 2.129% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,926,475 | 1.908% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,930,094 | 1.668% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,389,601 | 1.538% | 5% |

## Economics

- **SOL:** $60.88 (+8.43% 24h, -13.60% 7d, -32.35% 30d). Market cap $36.11B, 24h volume $4.53B (12.55% of cap). Price source: `coingecko`.
- **TVL:** $4.18B across 348 protocols - rank #2 of 425 chains, 7.10% of all tracked chain TVL. -8.61% over 7d, -62.9% from its ATH.
- **Stablecoins:** $12.34B circulating on Solana (-6.59% 7d) - $2.95 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $2.23B in 24h, $11.79B over 7d across 151 venues. Volume/TVL turnover 0.533x per day.
- **REV (chain fees):** $6.81M in 24h, $240.09M over 30d. Retained chain revenue $2.67M (39.3% of fees). Annualised fees are 6.89% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 593,111,759 SOL circulating of 638,831,521 total (92.84%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $1.01B | +3.6% | -9.6% |
| 2 | Jupiter Lend | Lending | $893.16M | +3.5% | -5.8% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $853.45M | +7.2% | -31.4% |
| 4 | Raydium AMM | Dexs | $689.70M | +7.0% | -10.7% |
| 5 | Jito Liquid Staking | Liquid Staking | $619.27M | +7.6% | -12.5% |
| 6 | Binance Staked SOL | Liquid Staking | $554.88M | +5.7% | -23.2% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $513.39M | +4.2% | -8.7% |
| 8 | Sentora Curator | Risk Curators | $347.55M | -0.0% | -3.4% |
| 9 | Jupiter Staked SOL | Liquid Staking | $289.86M | +9.2% | -21.6% |
| 10 | CCIP | Bridge | $287.19M | +0.1% | +4.1% |
| 11 | Huma | RWA | $227.21M | -1.4% | +0.3% |
| 12 | PumpSwap | Dexs | $213.54M | +7.1% | -11.4% |

The top five protocols hold 42.2% of Solana's tracked TVL. Summed across all 348 protocols the total is $9.64B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 36.4% · Lending 21.5% · Dexs 15.7% · Derivatives 5.9% · Risk Curators 4.6% · Bridge 4.6%

### Tokenised assets

$476.22M of tokenised real-world assets and equities are locked on Solana - 4.938% of chain TVL.

- Huma (RWA): $227.21M
- Solstice (Basis Trading): $187.52M
- JupUSD (Basis Trading): $35.99M
- Solomon USDv (Basis Trading): $9.60M
- Unitas USDu (Basis Trading): $6.84M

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

- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-03
- [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) - updated 2026-12-03
- [SIMD-0714: SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Bump picomatch from 2.3.1 to 2.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/679) - updated 2026-12-02
- [Bump js-yaml from 4.1.0 to 4.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/680) - updated 2026-12-02
- [Bump uuid and @actions/core](https://github.com/solana-foundation/solana-improvement-documents/pull/681) - updated 2026-12-02
- [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) - updated 2026-12-01
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-01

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

### Change over 24h (vs run at 2026-12-05T23:32:13Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,936.29 | 2,174.05 | +12.28% |
| Average non-vote TPS | 1,936.29 | 2,174.05 | +12.28% |
| Average slot time (ms) | 213.40 | 213.10 | -0.14% |
| Active validators | 638.00 | 640.00 | +0.31% |
| Delinquent validators | 36.00 | 34.00 | -5.56% |
| Solana TVL | 4,002,461,792.00 | 4,180,533,578.00 | +4.45% |
| SOL price | 55.94 | 60.88 | +8.83% |
| Stablecoin supply | 12,426,480,568.00 | 12,336,744,719.00 | -0.72% |
| 24h DEX volume | 2,356,731,885.91 | 2,229,386,374.56 | -5.40% |
| 24h chain fees | 8,633,563.50 | 6,812,400.87 | -21.09% |

### Change over 7d (vs run at 2026-11-29T23:25:17Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,978.59 | 2,174.05 | +9.88% |
| Average non-vote TPS | 1,978.59 | 2,174.05 | +9.88% |
| Average slot time (ms) | 213.60 | 213.10 | -0.23% |
| Active validators | 651.00 | 640.00 | -1.69% |
| Delinquent validators | 19.00 | 34.00 | +78.95% |
| Solana TVL | 4,590,133,806.00 | 4,180,533,578.00 | -8.92% |
| SOL price | 70.12 | 60.88 | -13.18% |
| Stablecoin supply | 13,208,068,115.00 | 12,336,744,719.00 | -6.60% |
| 24h DEX volume | 806,618,363.78 | 2,229,386,374.56 | +176.39% |
| 24h chain fees | 5,483,243.17 | 6,812,400.87 | +24.24% |

### Change over 30d (vs run at 2026-11-06T22:28:12Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,010.28 | 2,174.05 | +8.15% |
| Average non-vote TPS | 2,010.28 | 2,174.05 | +8.15% |
| Average slot time (ms) | 214.70 | 213.10 | -0.75% |
| Active validators | 659.00 | 640.00 | -2.88% |
| Delinquent validators | 37.00 | 34.00 | -8.11% |
| Solana TVL | 5,241,110,141.00 | 4,180,533,578.00 | -20.24% |
| SOL price | 90.17 | 60.88 | -32.48% |
| Stablecoin supply | 15,033,474,849.00 | 12,336,744,719.00 | -17.94% |
| 24h DEX volume | 2,198,364,299.20 | 2,229,386,374.56 | +1.41% |
| 24h chain fees | 9,708,551.35 | 6,812,400.87 | -29.83% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 17.3s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
