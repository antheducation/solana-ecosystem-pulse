# Solana Ecosystem Pulse

**Generated:** 2026-12-08T17:19:25Z · **Schema:** `1.0.0` · **Collection time:** 20.7s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.09 | -2.01% |
| Market cap | $35.09B | rank #7 |
| Total value locked | $4.14B | -1.61% |
| Stablecoin supply | $13.41B | +7.62% |
| DEX volume (24h) | $1.44B | +19.61% |
| Chain fees / REV (24h) | $6.40M | +10.85% |
| Non-vote TPS (1h avg) | 2,005 | peak 2,821 total |
| Active validators | 636 | 38 delinquent |
| Epoch 1108 | 96.66% complete | 14,442 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 140 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 1 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Stablecoin supply moved sharply (up 7.6% in 24h) | Stablecoin supply changed +7.6% over the last day, past the 3% alert band. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,005.5 average over the last 60 minutes; 2,039.5 in the latest sample.
- **Total TPS:** 2,005.5 average, 2,820.8 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 213.8 ms average (target 400 ms), worst 1-minute bucket 221.4 ms.
- **Block height:** 457,082,247 at absolute slot 479,073,558.
- **Epoch 1108:** slot 417,558 of 432,000 (96.66% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.522% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 188 ms |
| `solana-rpc.publicnode.com` | yes | 143 ms |
| `api.mainnet.solana.com` | yes | 197 ms |

## Validators & stake

- **636 active** validators, **38 delinquent** (5.64% by count, 0.047% by stake).
- **Total stake:** 414,556,239 SOL ($24.50B); stake rate 64.89% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.83% and top 33 hold 46.32% of active stake.
- **Commission:** median 5.0%, mean 13.55%; 208 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,274,243 | 3.928% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,182,802 | 3.905% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,051,685 | 2.667% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,154,923 | 2.451% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,081,223 | 2.433% | 10% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,027,323 | 2.179% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,860,043 | 2.138% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,932,068 | 1.914% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,931,308 | 1.673% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,409,411 | 1.547% | 5% |

## Economics

- **SOL:** $59.09 (-2.01% 24h, -19.31% 7d, -33.56% 30d). Market cap $35.09B, 24h volume $2.75B (7.85% of cap). Price source: `coingecko`.
- **TVL:** $4.14B across 351 protocols - rank #2 of 425 chains, 7.07% of all tracked chain TVL. -12.22% over 7d, -60.7% from its ATH.
- **Stablecoins:** $13.41B circulating on Solana (+4.46% 7d) - $3.24 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.44B in 24h, $12.24B over 7d across 153 venues. Volume/TVL turnover 0.347x per day.
- **REV (chain fees):** $6.40M in 24h, $235.46M over 30d. Retained chain revenue $2.40M (37.5% of fees). Annualised fees are 6.65% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 593,811,211 SOL circulating of 638,891,822 total (92.94%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $990.42M | -1.1% | -11.7% |
| 2 | Jupiter Lend | Lending | $872.59M | -1.5% | -11.3% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $809.15M | -2.2% | -36.6% |
| 4 | Raydium AMM | Dexs | $671.51M | -2.5% | -14.7% |
| 5 | Jito Liquid Staking | Liquid Staking | $588.84M | -2.7% | -19.0% |
| 6 | Binance Staked SOL | Liquid Staking | $522.32M | -5.1% | -29.3% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $510.07M | -3.4% | -12.3% |
| 8 | Sentora Curator | Risk Curators | $352.29M | +0.3% | -1.9% |
| 9 | CCIP | Bridge | $291.17M | -0.3% | +3.6% |
| 10 | Jupiter Staked SOL | Liquid Staking | $278.04M | -2.6% | -27.0% |
| 11 | Huma | RWA | $260.51M | +11.9% | +10.9% |
| 12 | PumpSwap | Dexs | $208.20M | -1.8% | -17.4% |

The top five protocols hold 41.7% of Solana's tracked TVL. Summed across all 351 protocols the total is $9.44B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 35.3% · Lending 21.4% · Dexs 15.7% · Derivatives 6.0% · Risk Curators 4.9% · Bridge 4.7%

### Tokenised assets

$473.16M of tokenised real-world assets and equities are locked on Solana - 5.012% of chain TVL.

- Huma (RWA): $260.51M
- Solstice (Basis Trading): $187.48M
- BitFi Basis (Basis Trading): $10.35M
- Unitas USDu (Basis Trading): $6.83M
- Mansory (RWA): $2.19M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

### Validator client releases (Agave)

| Tag | Published | Channel |
|---|---|---|
| [v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | 2026-12-08 | pre-release |
| [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | 2026-11-27 | stable |
| [v4.4.2](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | 2026-11-27 | stable |
| [v4.5.0-rc.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) | 2026-11-25 | pre-release |
| [v5.0.0-alpha.1](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.1) | 2026-11-19 | pre-release |

### Open SIMD proposals (live from the SIMD repository)

- [SIMD-0759: SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-08
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-08
- [Experimental Quantum Vault Documentation](https://github.com/solana-foundation/solana-improvement-documents/pull/760) - updated 2026-12-08
- [SIMD-0568: SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) - updated 2026-12-08
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-07
- [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) - updated 2026-12-03
- [SIMD-0714: SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Bump picomatch from 2.3.1 to 2.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/679) - updated 2026-12-02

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

### Change over 24h (vs run at 2026-12-07T17:42:49Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,502.22 | 2,005.45 | -19.85% |
| Average non-vote TPS | 2,502.22 | 2,005.45 | -19.85% |
| Average slot time (ms) | 212.80 | 213.80 | +0.47% |
| Active validators | 637.00 | 636.00 | -0.16% |
| Delinquent validators | 37.00 | 38.00 | +2.70% |
| Solana TVL | 4,175,576,615.00 | 4,141,358,578.00 | -0.82% |
| SOL price | 59.90 | 59.09 | -1.35% |
| Stablecoin supply | 12,453,540,771.00 | 13,406,127,391.00 | +7.65% |
| 24h DEX volume | 1,201,280,813.45 | 1,436,867,633.91 | +19.61% |
| 24h chain fees | 5,807,283.01 | 6,397,779.63 | +10.17% |

### Change over 7d (vs run at 2026-12-01T07:59:36Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,111.05 | 2,005.45 | +80.50% |
| Average non-vote TPS | 1,111.05 | 2,005.45 | +80.50% |
| Average slot time (ms) | 214.10 | 213.80 | -0.14% |
| Active validators | 648.00 | 636.00 | -1.85% |
| Delinquent validators | 25.00 | 38.00 | +52.00% |
| Solana TVL | 4,697,394,447.00 | 4,141,358,578.00 | -11.84% |
| SOL price | 73.01 | 59.09 | -19.07% |
| Stablecoin supply | 12,864,235,035.00 | 13,406,127,391.00 | +4.21% |
| 24h DEX volume | 1,082,846,669.74 | 1,436,867,633.91 | +32.69% |
| 24h chain fees | 6,632,324.15 | 6,397,779.63 | -3.54% |

### Change over 30d (vs run at 2026-11-08T21:25:16Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,720.02 | 2,005.45 | +16.59% |
| Average non-vote TPS | 1,720.02 | 2,005.45 | +16.59% |
| Average slot time (ms) | 214.60 | 213.80 | -0.37% |
| Active validators | 660.00 | 636.00 | -3.64% |
| Delinquent validators | 37.00 | 38.00 | +2.70% |
| Solana TVL | 5,218,639,304.00 | 4,141,358,578.00 | -20.64% |
| SOL price | 89.02 | 59.09 | -33.62% |
| Stablecoin supply | 15,146,574,447.00 | 13,406,127,391.00 | -11.49% |
| 24h DEX volume | 917,438,831.61 | 1,436,867,633.91 | +56.62% |
| 24h chain fees | 8,033,239.47 | 6,397,779.63 | -20.36% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 20.6s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
