# Solana Ecosystem Pulse

**Generated:** 2026-12-27T12:14:50Z · **Schema:** `1.0.0` · **Collection time:** 22.6s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $60.51 | +0.88% |
| Market cap | $36.11B | rank #7 |
| Total value locked | $4.10B | -0.80% |
| Stablecoin supply | $12.84B | +0.66% |
| DEX volume (24h) | $908.11M | -27.10% |
| Chain fees / REV (24h) | $5.29M | +10.06% |
| Non-vote TPS (1h avg) | 1,437 | peak 2,099 total |
| Active validators | 638 | 53 delinquent |
| Epoch 1126 | 37.30% complete | 270,875 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 170 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,437; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,436.6 average over the last 60 minutes; 1,458.4 in the latest sample.
- **Total TPS:** 1,436.6 average, 2,098.5 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.0 ms average (target 400 ms), worst 1-minute bucket 223.0 ms.
- **Block height:** 464,592,447 at absolute slot 486,593,125.
- **Epoch 1126:** slot 161,125 of 432,000 (37.30% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.494% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 171 ms |
| `solana-rpc.publicnode.com` | yes | 112 ms |
| `api.mainnet.solana.com` | yes | 144 ms |

## Validators & stake

- **638 active** validators, **53 delinquent** (7.67% by count, 0.057% by stake).
- **Total stake:** 415,765,459 SOL ($25.16B); stake rate 64.97% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.21% and top 33 hold 46.66% of active stake.
- **Commission:** median 5.0%, mean 13.59%; 205 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,221,211 | 4.144% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,295,510 | 3.922% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,154,319 | 2.684% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,445,423 | 2.514% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,884,768 | 2.379% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,065,285 | 2.182% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,966,481 | 2.158% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,154,256 | 1.962% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,403 | 1.673% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,600,848 | 1.589% | 5% |

## Economics

- **SOL:** $60.51 (+0.88% 24h, +1.10% 7d, -17.21% 30d). Market cap $36.11B, 24h volume $828.62M (2.29% of cap). Price source: `coingecko`.
- **TVL:** $4.10B across 370 protocols - rank #3 of 426 chains, 6.67% of all tracked chain TVL. +0.22% over 7d, -55.8% from its ATH.
- **Stablecoins:** $12.84B circulating on Solana (-1.03% 7d) - $3.13 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $908.11M in 24h, $8.08B over 7d across 161 venues. Volume/TVL turnover 0.221x per day.
- **REV (chain fees):** $5.29M in 24h, $189.32M over 30d. Retained chain revenue $2.13M (40.3% of fees). Annualised fees are 5.35% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,691,701 SOL circulating of 639,977,987 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $913.01M | +0.1% | -0.2% |
| 2 | Kamino Lend | Lending | $863.31M | +0.2% | -1.1% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $770.15M | +0.6% | -1.0% |
| 4 | Raydium AMM | Dexs | $674.86M | +0.4% | -0.1% |
| 5 | Jito Liquid Staking | Liquid Staking | $588.92M | +0.8% | +0.9% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $556.55M | +0.3% | +2.2% |
| 7 | Binance Staked SOL | Liquid Staking | $523.91M | +0.9% | +1.6% |
| 8 | Sentora Curator | Risk Curators | $358.22M | +0.3% | +0.4% |
| 9 | CCIP | Bridge | $318.80M | +0.1% | +2.6% |
| 10 | Jupiter Staked SOL | Liquid Staking | $292.95M | +0.6% | +0.4% |
| 11 | Huma | RWA | $286.96M | +0.0% | +15.2% |
| 12 | PumpSwap | Dexs | $217.24M | +2.1% | +3.5% |

The top five protocols hold 40.2% of Solana's tracked TVL. Summed across all 370 protocols the total is $9.47B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.6% · Lending 20.4% · Dexs 15.7% · Derivatives 6.5% · Risk Curators 5.1% · Bridge 5.1%

### Tokenised assets

$526.35M of tokenised real-world assets and equities are locked on Solana - 5.559% of chain TVL.

- Huma (RWA): $286.96M
- Solstice (Basis Trading): $185.14M
- Ethena USDtb (RWA): $30.28M
- BitFi Basis (Basis Trading): $11.15M
- Unitas USDu (Basis Trading): $6.36M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

### Validator client releases (Agave)

| Tag | Published | Channel |
|---|---|---|
| [v5.0.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0) | 2026-12-23 | pre-release |
| [v4.5.2](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) | 2026-12-22 | stable |
| [v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) | 2026-12-16 | stable |
| [v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | 2026-12-08 | stable |
| [v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | 2026-12-08 | pre-release |

### Open SIMD proposals (live from the SIMD repository)

- [SIMD-0792: SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) - updated 2026-12-26
- [SIMD-0385: SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) - updated 2026-12-25
- [SIMD-0433: Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) - updated 2026-12-25
- [SIMD-0791: SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-25
- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-21
- [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) - updated 2026-12-19
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10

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

### Change over 24h (vs run at 2026-12-26T12:00:52Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,574.60 | 1,436.61 | -8.76% |
| Average non-vote TPS | 1,574.60 | 1,436.61 | -8.76% |
| Average slot time (ms) | 215.80 | 216.00 | +0.09% |
| Active validators | 637.00 | 638.00 | +0.16% |
| Delinquent validators | 54.00 | 53.00 | -1.85% |
| Solana TVL | 4,079,949,805.00 | 4,100,967,771.00 | +0.52% |
| SOL price | 59.98 | 60.51 | +0.88% |
| Stablecoin supply | 12,759,149,335.00 | 12,843,942,475.00 | +0.66% |
| 24h DEX volume | 1,245,609,406.48 | 908,110,209.40 | -27.10% |
| 24h chain fees | 4,525,200.70 | 5,291,619.57 | +16.94% |

### Change over 7d (vs run at 2026-12-20T11:17:10Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 909.82 | 1,436.61 | +57.90% |
| Average non-vote TPS | 909.82 | 1,436.61 | +57.90% |
| Average slot time (ms) | 215.70 | 216.00 | +0.14% |
| Active validators | 637.00 | 638.00 | +0.16% |
| Delinquent validators | 48.00 | 53.00 | +10.42% |
| Solana TVL | 4,074,361,501.00 | 4,100,967,771.00 | +0.65% |
| SOL price | 59.71 | 60.51 | +1.34% |
| Stablecoin supply | 12,977,520,969.00 | 12,843,942,475.00 | -1.03% |
| 24h DEX volume | 915,496,950.72 | 908,110,209.40 | -0.81% |
| 24h chain fees | 5,224,786.44 | 5,291,619.57 | +1.28% |

### Change over 30d (vs run at 2026-11-27T15:42:51Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,542.14 | 1,436.61 | -43.49% |
| Average non-vote TPS | 2,542.14 | 1,436.61 | -43.49% |
| Average slot time (ms) | 215.20 | 216.00 | +0.37% |
| Active validators | 654.00 | 638.00 | -2.45% |
| Delinquent validators | 34.00 | 53.00 | +55.88% |
| Solana TVL | 4,676,136,354.00 | 4,100,967,771.00 | -12.30% |
| SOL price | 72.06 | 60.51 | -16.03% |
| Stablecoin supply | 12,691,672,190.00 | 12,843,942,475.00 | +1.20% |
| 24h DEX volume | 870,578,806.17 | 908,110,209.40 | +4.31% |
| 24h chain fees | 6,154,381.14 | 5,291,619.57 | -14.02% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 22.5s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
