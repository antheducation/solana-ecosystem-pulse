# Solana Ecosystem Pulse

**Generated:** 2026-12-29T01:19:20Z · **Schema:** `1.0.0` · **Collection time:** 22.0s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $60.06 | +0.46% |
| Market cap | $35.84B | rank #7 |
| Total value locked | $4.08B | +0.04% |
| Stablecoin supply | $12.81B | +0.57% |
| DEX volume (24h) | $1.01B | +25.44% |
| Chain fees / REV (24h) | $5.03M | -0.21% |
| Non-vote TPS (1h avg) | 2,351 | peak 3,218 total |
| Active validators | 639 | 54 delinquent |
| Epoch 1127 | 80.07% complete | 86,089 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 174 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,350.8 average over the last 60 minutes; 2,023.8 in the latest sample.
- **Total TPS:** 2,350.8 average, 3,218.0 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.3 ms average (target 400 ms), worst 1-minute bucket 223.0 ms.
- **Block height:** 465,208,980 at absolute slot 487,209,911.
- **Epoch 1127:** slot 345,911 of 432,000 (80.07% complete).
- **Client:** agave `4.5.2`, feature set `3542326233`. Inflation 3.493% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 144 ms |
| `solana-rpc.publicnode.com` | yes | 218 ms |
| `api.mainnet.solana.com` | yes | 169 ms |

## Validators & stake

- **639 active** validators, **54 delinquent** (7.79% by count, 0.010% by stake).
- **Total stake:** 416,794,076 SOL ($25.03B); stake rate 65.12% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.21% and top 33 hold 46.61% of active stake.
- **Commission:** median 5.0%, mean 13.58%; 205 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,230,478 | 4.134% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,299,722 | 3.911% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,346,919 | 2.723% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,451,857 | 2.508% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,886,366 | 2.372% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,169,867 | 2.200% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,970,865 | 2.153% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,156,652 | 1.957% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,995 | 1.668% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,606,114 | 1.585% | 5% |

## Economics

- **SOL:** $60.06 (+0.46% 24h, +3.96% 7d, -14.46% 30d). Market cap $35.84B, 24h volume $1.56B (4.36% of cap). Price source: `coingecko`.
- **TVL:** $4.08B across 371 protocols - rank #3 of 427 chains, 6.73% of all tracked chain TVL. +2.63% over 7d, -56.0% from its ATH.
- **Stablecoins:** $12.81B circulating on Solana (-0.23% 7d) - $3.14 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.01B in 24h, $7.59B over 7d across 161 venues. Volume/TVL turnover 0.248x per day.
- **REV (chain fees):** $5.03M in 24h, $184.14M over 30d. Retained chain revenue $2.01M (40.0% of fees). Annualised fees are 5.13% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,746,234 SOL circulating of 640,037,848 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $917.31M | +1.1% | +4.2% |
| 2 | Kamino Lend | Lending | $858.58M | +0.1% | -0.4% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $769.66M | +1.2% | +2.1% |
| 4 | Raydium AMM | Dexs | $667.76M | -2.4% | +2.5% |
| 5 | Jito Liquid Staking | Liquid Staking | $585.50M | +0.9% | +3.0% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $553.82M | +0.3% | +4.5% |
| 7 | Binance Staked SOL | Liquid Staking | $531.43M | +2.1% | +6.7% |
| 8 | Sentora Curator | Risk Curators | $358.14M | -0.1% | +0.4% |
| 9 | CCIP | Bridge | $318.24M | +0.0% | +1.2% |
| 10 | Jupiter Staked SOL | Liquid Staking | $295.60M | +2.1% | +6.9% |
| 11 | Huma | RWA | $287.87M | +0.4% | +15.7% |
| 12 | PumpSwap | Dexs | $211.37M | -1.9% | +3.8% |

The top five protocols hold 40.2% of Solana's tracked TVL. Summed across all 371 protocols the total is $9.45B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.6% · Lending 20.5% · Dexs 15.6% · Derivatives 6.5% · Bridge 5.1% · Risk Curators 5.1%

### Tokenised assets

$527.04M of tokenised real-world assets and equities are locked on Solana - 5.577% of chain TVL.

- Huma (RWA): $287.87M
- Solstice (Basis Trading): $185.10M
- Ethena USDtb (RWA): $30.28M
- BitFi Basis (Basis Trading): $10.99M
- Unitas USDu (Basis Trading): $6.35M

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

### Change over 24h (vs run at 2026-12-28T03:39:26Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,137.20 | 2,350.79 | +9.99% |
| Average non-vote TPS | 2,137.20 | 2,350.79 | +9.99% |
| Average slot time (ms) | 216.40 | 216.30 | -0.05% |
| Active validators | 638.00 | 639.00 | +0.16% |
| Delinquent validators | 53.00 | 54.00 | +1.89% |
| Solana TVL | 4,091,992,701.00 | 4,084,151,215.00 | -0.19% |
| SOL price | 59.16 | 60.06 | +1.52% |
| Stablecoin supply | 12,734,653,301.00 | 12,806,812,965.00 | +0.57% |
| 24h DEX volume | 860,117,176.23 | 1,012,153,771.41 | +17.68% |
| 24h chain fees | 4,963,867.48 | 5,033,604.88 | +1.40% |

### Change over 7d (vs run at 2026-12-21T23:52:43Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,043.05 | 2,350.79 | +15.06% |
| Average non-vote TPS | 2,043.05 | 2,350.79 | +15.06% |
| Average slot time (ms) | 217.10 | 216.30 | -0.37% |
| Active validators | 641.00 | 639.00 | -0.31% |
| Delinquent validators | 47.00 | 54.00 | +14.89% |
| Solana TVL | 3,989,512,762.00 | 4,084,151,215.00 | +2.37% |
| SOL price | 58.02 | 60.06 | +3.52% |
| Stablecoin supply | 12,854,373,983.00 | 12,806,812,965.00 | -0.37% |
| 24h DEX volume | 860,482,504.53 | 1,012,153,771.41 | +17.63% |
| 24h chain fees | 5,228,016.13 | 5,033,604.88 | -3.72% |

### Change over 30d (vs run at 2026-11-28T23:01:43Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,693.94 | 2,350.79 | +38.78% |
| Average non-vote TPS | 1,693.94 | 2,350.79 | +38.78% |
| Average slot time (ms) | 212.80 | 216.30 | +1.64% |
| Active validators | 655.00 | 639.00 | -2.44% |
| Delinquent validators | 10.00 | 54.00 | +440.00% |
| Solana TVL | 4,572,857,662.00 | 4,084,151,215.00 | -10.69% |
| SOL price | 70.55 | 60.06 | -14.87% |
| Stablecoin supply | 13,388,667,279.00 | 12,806,812,965.00 | -4.35% |
| 24h DEX volume | 1,031,541,693.38 | 1,012,153,771.41 | -1.88% |
| 24h chain fees | 5,787,664.67 | 5,033,604.88 | -13.03% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 22.0s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
