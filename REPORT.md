# Solana Ecosystem Pulse

**Generated:** 2026-12-07T04:53:28Z · **Schema:** `1.0.0` · **Collection time:** 16.9s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $61.64 | +4.62% |
| Market cap | $36.60B | rank #7 |
| Total value locked | $4.17B | +3.74% |
| Stablecoin supply | $12.45B | +0.93% |
| DEX volume (24h) | $1.73B | -22.43% |
| Chain fees / REV (24h) | $5.91M | -12.92% |
| Non-vote TPS (1h avg) | 1,515 | peak 2,155 total |
| Active validators | 639 | 35 delinquent |
| Epoch 1107 | 54.31% complete | 197,390 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 138 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 2 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 12,451,480,897.00 sits 3.9 sigma below the median of the last 138 runs (15,964,734,473.50, -22.0%). | `zscore` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,515.5 average over the last 60 minutes; 1,256.8 in the latest sample.
- **Total TPS:** 1,515.5 average, 2,155.2 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 212.5 ms average (target 400 ms), worst 1-minute bucket 219.0 ms.
- **Block height:** 456,467,615 at absolute slot 478,458,610.
- **Epoch 1107:** slot 234,610 of 432,000 (54.31% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.524% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 91 ms |
| `solana-rpc.publicnode.com` | yes | 58 ms |
| `api.mainnet.solana.com` | yes | 82 ms |

## Validators & stake

- **639 active** validators, **35 delinquent** (5.19% by count, 0.049% by stake).
- **Total stake:** 415,666,810 SOL ($25.62B); stake rate 65.07% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.79% and top 33 hold 46.35% of active stake.
- **Commission:** median 5.0%, mean 13.51%; 209 validators at 0% and 64 at 100%.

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

- **SOL:** $61.64 (+4.62% 24h, -14.35% 7d, -31.46% 30d). Market cap $36.60B, 24h volume $4.14B (11.30% of cap). Price source: `coingecko`.
- **TVL:** $4.17B across 348 protocols - rank #2 of 425 chains, 7.05% of all tracked chain TVL. -9.79% over 7d, -62.9% from its ATH.
- **Stablecoins:** $12.45B circulating on Solana (-3.36% 7d) - $2.99 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.73B in 24h, $11.42B over 7d across 151 venues. Volume/TVL turnover 0.415x per day.
- **REV (chain fees):** $5.91M in 24h, $235.82M over 30d. Retained chain revenue $2.27M (38.4% of fees). Annualised fees are 5.89% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 593,756,556 SOL circulating of 638,831,433 total (92.94%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $1.01B | +3.5% | -9.3% |
| 2 | Jupiter Lend | Lending | $892.99M | +1.9% | -6.8% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $843.29M | +2.9% | -33.4% |
| 4 | Raydium AMM | Dexs | $678.79M | +2.7% | -13.6% |
| 5 | Jito Liquid Staking | Liquid Staking | $613.59M | +2.8% | -14.7% |
| 6 | Binance Staked SOL | Liquid Staking | $563.47M | +4.5% | -23.2% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $519.63M | +2.7% | -9.6% |
| 8 | Sentora Curator | Risk Curators | $347.65M | +0.0% | -3.2% |
| 9 | Jupiter Staked SOL | Liquid Staking | $290.18M | +4.9% | -23.1% |
| 10 | CCIP | Bridge | $288.58M | +0.6% | +4.3% |
| 11 | Huma | RWA | $229.14M | +0.7% | +0.7% |
| 12 | Orca DEX | Dexs | $208.02M | +3.0% | -10.2% |

The top five protocols hold 41.9% of Solana's tracked TVL. Summed across all 348 protocols the total is $9.63B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 36.3% · Lending 21.5% · Dexs 15.6% · Derivatives 6.0% · Risk Curators 4.6% · Bridge 4.6%

### Tokenised assets

$478.11M of tokenised real-world assets and equities are locked on Solana - 4.963% of chain TVL.

- Huma (RWA): $229.14M
- Solstice (Basis Trading): $187.52M
- JupUSD (Basis Trading): $35.99M
- Solomon USDv (Basis Trading): $9.60M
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

- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-07
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-03
- [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) - updated 2026-12-03
- [SIMD-0714: SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Bump picomatch from 2.3.1 to 2.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/679) - updated 2026-12-02
- [Bump js-yaml from 4.1.0 to 4.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/680) - updated 2026-12-02
- [Bump uuid and @actions/core](https://github.com/solana-foundation/solana-improvement-documents/pull/681) - updated 2026-12-02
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

### Change over 24h (vs run at 2026-12-06T04:33:36Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,520.79 | 1,515.45 | -0.35% |
| Average non-vote TPS | 1,520.79 | 1,515.45 | -0.35% |
| Average slot time (ms) | 212.90 | 212.50 | -0.19% |
| Active validators | 638.00 | 639.00 | +0.16% |
| Delinquent validators | 36.00 | 35.00 | -2.78% |
| Solana TVL | 3,985,279,602.00 | 4,166,255,603.00 | +4.54% |
| SOL price | 58.97 | 61.64 | +4.53% |
| Stablecoin supply | 12,334,536,752.00 | 12,451,480,897.00 | +0.95% |
| 24h DEX volume | 2,261,411,097.56 | 1,729,372,367.45 | -23.53% |
| 24h chain fees | 6,741,002.08 | 5,907,544.39 | -12.36% |

### Change over 7d (vs run at 2026-11-30T04:48:05Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,384.92 | 1,515.45 | +9.43% |
| Average non-vote TPS | 1,384.92 | 1,515.45 | +9.43% |
| Average slot time (ms) | 213.50 | 212.50 | -0.47% |
| Active validators | 653.00 | 639.00 | -2.14% |
| Delinquent validators | 20.00 | 35.00 | +75.00% |
| Solana TVL | 4,620,450,300.00 | 4,166,255,603.00 | -9.83% |
| SOL price | 71.90 | 61.64 | -14.27% |
| Stablecoin supply | 12,885,815,555.00 | 12,451,480,897.00 | -3.37% |
| 24h DEX volume | 862,408,213.16 | 1,729,372,367.45 | +100.53% |
| 24h chain fees | 5,446,151.67 | 5,907,544.39 | +8.47% |

### Change over 30d (vs run at 2026-11-06T22:28:12Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,010.28 | 1,515.45 | -24.61% |
| Average non-vote TPS | 2,010.28 | 1,515.45 | -24.61% |
| Average slot time (ms) | 214.70 | 212.50 | -1.02% |
| Active validators | 659.00 | 639.00 | -3.03% |
| Delinquent validators | 37.00 | 35.00 | -5.41% |
| Solana TVL | 5,241,110,141.00 | 4,166,255,603.00 | -20.51% |
| SOL price | 90.17 | 61.64 | -31.64% |
| Stablecoin supply | 15,033,474,849.00 | 12,451,480,897.00 | -17.17% |
| 24h DEX volume | 2,198,364,299.20 | 1,729,372,367.45 | -21.33% |
| 24h chain fees | 9,708,551.35 | 5,907,544.39 | -39.15% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 16.9s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
