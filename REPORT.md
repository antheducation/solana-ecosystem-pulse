# Solana Ecosystem Pulse

**Generated:** 2026-12-05T14:48:31Z · **Schema:** `1.0.0` · **Collection time:** 22.4s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $55.63 | -14.10% |
| Market cap | $32.99B | rank #7 |
| Total value locked | $3.90B | -12.88% |
| Stablecoin supply | $12.43B | +2.07% |
| DEX volume (24h) | $2.37B | -6.46% |
| Chain fees / REV (24h) | $8.63M | -19.48% |
| Non-vote TPS (1h avg) | 2,229 | peak 3,548 total |
| Active validators | 638 | 36 delinquent |
| Epoch 1106 | 5.64% complete | 407,635 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 137 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 3 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Solana TVL moved sharply (down 12.9% in 24h) | Solana TVL changed -12.9% over the last day, past the 6% alert band. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | SOL price moved sharply (down 14.1% in 24h) | SOL price changed -14.1% over the last day, past the 8% alert band. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 12,426,123,446.00 sits 4.0 sigma below the median of the last 137 runs (15,965,866,149.00, -22.2%). | `zscore` |

## Network performance

- **Non-vote (user) TPS:** 2,229.3 average over the last 60 minutes; 2,450.8 in the latest sample.
- **Total TPS:** 2,229.3 average, 3,548.0 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 214.1 ms average (target 400 ms), worst 1-minute bucket 221.4 ms.
- **Block height:** 455,826,465 at absolute slot 477,816,365.
- **Epoch 1106:** slot 24,365 of 432,000 (5.64% complete).
- **Client:** agave `4.4.2`, feature set `2681577653`. Inflation 3.526% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 156 ms |
| `solana-rpc.publicnode.com` | yes | 94 ms |
| `api.mainnet.solana.com` | yes | 160 ms |

## Validators & stake

- **638 active** validators, **36 delinquent** (5.34% by count, 0.060% by stake).
- **Total stake:** 416,118,878 SOL ($23.15B); stake rate 65.14% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.77% and top 33 hold 46.39% of active stake.
- **Commission:** median 5.0%, mean 13.22%; 210 validators at 0% and 62 at 100%.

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

- **SOL:** $55.63 (-14.10% 24h, -20.79% 7d, -41.63% 30d). Market cap $32.99B, 24h volume $10.73B (32.54% of cap). Price source: `coingecko`.
- **TVL:** $3.90B across 348 protocols - rank #2 of 426 chains, 7.03% of all tracked chain TVL. -16.03% over 7d, -65.7% from its ATH.
- **Stablecoins:** $12.43B circulating on Solana (-7.19% 7d) - $3.19 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $2.37B in 24h, $10.38B over 7d across 150 venues. Volume/TVL turnover 0.608x per day.
- **REV (chain fees):** $8.63M in 24h, $242.52M over 30d. Retained chain revenue $2.94M (34.1% of fees). Annualised fees are 9.55% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 593,057,371 SOL circulating of 638,771,189 total (92.84%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $971.08M | -8.3% | -14.2% |
| 2 | Jupiter Lend | Lending | $843.86M | -7.7% | -12.2% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $752.07M | -32.5% | -40.9% |
| 4 | Raydium AMM | Dexs | $613.57M | -16.3% | -22.4% |
| 5 | Jito Liquid Staking | Liquid Staking | $536.79M | -19.4% | -25.8% |
| 6 | Binance Staked SOL | Liquid Staking | $493.83M | -19.3% | -32.8% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $477.10M | -13.3% | -16.3% |
| 8 | Sentora Curator | Risk Curators | $348.67M | -1.9% | -2.7% |
| 9 | CCIP | Bridge | $286.89M | -2.1% | +4.0% |
| 10 | Jupiter Staked SOL | Liquid Staking | $255.11M | -18.1% | -32.4% |
| 11 | Huma | RWA | $238.03M | -10.2% | -3.6% |
| 12 | Orca DEX | Dexs | $200.67M | -9.2% | -12.8% |

The top five protocols hold 41.7% of Solana's tracked TVL. Summed across all 348 protocols the total is $8.92B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.7% · Lending 22.1% · Dexs 15.4% · Derivatives 6.0% · Risk Curators 5.0% · Bridge 4.9%

### Tokenised assets

$486.81M of tokenised real-world assets and equities are locked on Solana - 5.460% of chain TVL.

- Huma (RWA): $238.03M
- Solstice (Basis Trading): $187.47M
- JupUSD (Basis Trading): $36.00M
- Solomon USDv (Basis Trading): $9.60M
- Unitas USDu (Basis Trading): $6.83M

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

### Change over 24h (vs run at 2026-12-04T19:58:39Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,414.23 | 2,229.27 | -7.66% |
| Average non-vote TPS | 2,414.23 | 2,229.27 | -7.66% |
| Average slot time (ms) | 215.60 | 214.10 | -0.70% |
| Active validators | 637.00 | 638.00 | +0.16% |
| Delinquent validators | 36.00 | 36.00 | +0.00% |
| Solana TVL | 4,259,973,429.00 | 3,897,051,494.00 | -8.52% |
| SOL price | 62.25 | 55.63 | -10.63% |
| Stablecoin supply | 12,173,660,054.00 | 12,426,123,446.00 | +2.07% |
| 24h DEX volume | 2,532,778,955.67 | 2,369,211,062.91 | -6.46% |
| 24h chain fees | 10,718,480.96 | 8,633,561.28 | -19.45% |

### Change over 7d (vs run at 2026-11-28T14:38:47Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,477.27 | 2,229.27 | +50.90% |
| Average non-vote TPS | 1,477.27 | 2,229.27 | +50.90% |
| Average slot time (ms) | 212.80 | 214.10 | +0.61% |
| Active validators | 653.00 | 638.00 | -2.30% |
| Delinquent validators | 12.00 | 36.00 | +200.00% |
| Solana TVL | 4,583,323,748.00 | 3,897,051,494.00 | -14.97% |
| SOL price | 70.58 | 55.63 | -21.18% |
| Stablecoin supply | 13,387,896,130.00 | 12,426,123,446.00 | -7.18% |
| 24h DEX volume | 1,031,504,044.38 | 2,369,211,062.91 | +129.69% |
| 24h chain fees | 5,583,174.67 | 8,633,561.28 | +54.64% |

### Change over 30d (vs run at 2026-11-05T22:57:47Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,837.49 | 2,229.27 | +21.32% |
| Average non-vote TPS | 1,837.49 | 2,229.27 | +21.32% |
| Average slot time (ms) | 213.90 | 214.10 | +0.09% |
| Active validators | 662.00 | 638.00 | -3.63% |
| Delinquent validators | 32.00 | 36.00 | +12.50% |
| Solana TVL | 5,293,425,753.00 | 3,897,051,494.00 | -26.38% |
| SOL price | 89.52 | 55.63 | -37.86% |
| Stablecoin supply | 15,182,475,286.00 | 12,426,123,446.00 | -18.15% |
| 24h DEX volume | 2,385,538,829.94 | 2,369,211,062.91 | -0.68% |
| 24h chain fees | 11,227,806.64 | 8,633,561.28 | -23.11% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 22.4s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
