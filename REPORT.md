# Solana Ecosystem Pulse

**Generated:** 2026-12-06T04:33:36Z · **Schema:** `1.0.0` · **Collection time:** 19.6s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $58.97 | +3.36% |
| Market cap | $34.99B | rank #7 |
| Total value locked | $3.99B | -0.20% |
| Stablecoin supply | $12.33B | -0.74% |
| DEX volume (24h) | $2.26B | -3.99% |
| Chain fees / REV (24h) | $6.74M | -21.62% |
| Non-vote TPS (1h avg) | 1,521 | peak 1,940 total |
| Active validators | 638 | 36 delinquent |
| Epoch 1106 | 59.31% complete | 175,760 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 137 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 2 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 12,334,536,752.00 sits 4.1 sigma below the median of the last 137 runs (15,965,866,149.00, -22.7%). | `zscore` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,520.8 average over the last 60 minutes; 1,437.3 in the latest sample.
- **Total TPS:** 1,520.8 average, 1,939.5 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 212.9 ms average (target 400 ms), worst 1-minute bucket 218.2 ms.
- **Block height:** 456,057,561 at absolute slot 478,048,240.
- **Epoch 1106:** slot 256,240 of 432,000 (59.31% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.526% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 134 ms |
| `solana-rpc.publicnode.com` | yes | 149 ms |
| `api.mainnet.solana.com` | yes | 95 ms |

## Validators & stake

- **638 active** validators, **36 delinquent** (5.34% by count, 0.060% by stake).
- **Total stake:** 416,118,878 SOL ($24.54B); stake rate 65.14% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.77% and top 33 hold 46.39% of active stake.
- **Commission:** median 5.0%, mean 13.38%; 209 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,348,281 | 3.931% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,113,945 | 3.875% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,313,499 | 2.720% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,150,719 | 2.441% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,001,630 | 2.405% | 10% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,016,646 | 2.168% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,863,798 | 2.131% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,924,552 | 1.906% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,929,095 | 1.666% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,367,830 | 1.531% | 5% |

## Economics

- **SOL:** $58.97 (+3.36% 24h, -16.14% 7d, -34.21% 30d). Market cap $34.99B, 24h volume $6.82B (19.48% of cap). Price source: `coingecko`.
- **TVL:** $3.99B across 349 protocols - rank #2 of 426 chains, 7.09% of all tracked chain TVL. -12.91% over 7d, -64.6% from its ATH.
- **Stablecoins:** $12.33B circulating on Solana (-6.61% 7d) - $3.10 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $2.26B in 24h, $10.65B over 7d across 151 venues. Volume/TVL turnover 0.567x per day.
- **REV (chain fees):** $6.74M in 24h, $238.10M over 30d. Retained chain revenue $2.70M (40.1% of fees). Annualised fees are 7.03% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 593,057,009 SOL circulating of 638,770,930 total (92.84%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $976.95M | -0.7% | -12.9% |
| 2 | Jupiter Lend | Lending | $856.86M | +1.3% | -9.7% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $780.42M | -1.3% | -37.3% |
| 4 | Raydium AMM | Dexs | $644.50M | +1.6% | -16.5% |
| 5 | Jito Liquid Staking | Liquid Staking | $565.99M | +0.1% | -20.0% |
| 6 | Binance Staked SOL | Liquid Staking | $520.98M | -0.8% | -27.9% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $484.14M | -2.9% | -13.9% |
| 8 | Sentora Curator | Risk Curators | $347.64M | -0.6% | -3.3% |
| 9 | CCIP | Bridge | $286.96M | -2.0% | +4.0% |
| 10 | Jupiter Staked SOL | Liquid Staking | $267.57M | +0.3% | -27.7% |
| 11 | Huma | RWA | $227.49M | -4.4% | +0.4% |
| 12 | Orca DEX | Dexs | $201.92M | -1.2% | -11.6% |

The top five protocols hold 41.8% of Solana's tracked TVL. Summed across all 349 protocols the total is $9.15B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 35.4% · Lending 21.8% · Dexs 15.6% · Derivatives 5.9% · Risk Curators 4.9% · Bridge 4.7%

### Tokenised assets

$476.35M of tokenised real-world assets and equities are locked on Solana - 5.204% of chain TVL.

- Huma (RWA): $227.49M
- Solstice (Basis Trading): $187.52M
- JupUSD (Basis Trading): $35.99M
- Solomon USDv (Basis Trading): $9.58M
- Unitas USDu (Basis Trading): $6.82M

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

### Change over 24h (vs run at 2026-12-05T04:55:20Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,805.74 | 1,520.79 | -15.78% |
| Average non-vote TPS | 1,805.74 | 1,520.79 | -15.78% |
| Average slot time (ms) | 213.80 | 212.90 | -0.42% |
| Active validators | 639.00 | 638.00 | -0.16% |
| Delinquent validators | 34.00 | 36.00 | +5.88% |
| Solana TVL | 3,979,036,218.00 | 3,985,279,602.00 | +0.16% |
| SOL price | 56.94 | 58.97 | +3.57% |
| Stablecoin supply | 12,424,423,835.00 | 12,334,536,752.00 | -0.72% |
| 24h DEX volume | 2,383,109,754.91 | 2,261,411,097.56 | -5.11% |
| 24h chain fees | 8,715,257.86 | 6,741,002.08 | -22.65% |

### Change over 7d (vs run at 2026-11-29T04:14:25Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,281.49 | 1,520.79 | +18.67% |
| Average non-vote TPS | 1,281.49 | 1,520.79 | +18.67% |
| Average slot time (ms) | 213.20 | 212.90 | -0.14% |
| Active validators | 651.00 | 638.00 | -2.00% |
| Delinquent validators | 19.00 | 36.00 | +89.47% |
| Solana TVL | 4,577,259,320.00 | 3,985,279,602.00 | -12.93% |
| SOL price | 70.28 | 58.97 | -16.09% |
| Stablecoin supply | 13,207,932,999.00 | 12,334,536,752.00 | -6.61% |
| 24h DEX volume | 1,011,052,010.78 | 2,261,411,097.56 | +123.67% |
| 24h chain fees | 5,519,571.68 | 6,741,002.08 | +22.13% |

### Change over 30d (vs run at 2026-11-05T22:57:47Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,837.49 | 1,520.79 | -17.24% |
| Average non-vote TPS | 1,837.49 | 1,520.79 | -17.24% |
| Average slot time (ms) | 213.90 | 212.90 | -0.47% |
| Active validators | 662.00 | 638.00 | -3.63% |
| Delinquent validators | 32.00 | 36.00 | +12.50% |
| Solana TVL | 5,293,425,753.00 | 3,985,279,602.00 | -24.71% |
| SOL price | 89.52 | 58.97 | -34.13% |
| Stablecoin supply | 15,182,475,286.00 | 12,334,536,752.00 | -18.76% |
| 24h DEX volume | 2,385,538,829.94 | 2,261,411,097.56 | -5.20% |
| 24h chain fees | 11,227,806.64 | 6,741,002.08 | -39.96% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 19.5s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
