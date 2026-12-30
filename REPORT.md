# Solana Ecosystem Pulse

**Generated:** 2026-12-30T03:55:25Z · **Schema:** `1.0.0` · **Collection time:** 22.5s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.13 | -1.76% |
| Market cap | $35.29B | rank #7 |
| Total value locked | $4.11B | +0.49% |
| Stablecoin supply | $12.90B | +0.78% |
| DEX volume (24h) | $1.12B | -7.66% |
| Chain fees / REV (24h) | $6.22M | +4.21% |
| Non-vote TPS (1h avg) | 2,419 | peak 3,125 total |
| Active validators | 636 | 57 delinquent |
| Epoch 1128 | 82.36% complete | 76,189 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 176 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,419.4 average over the last 60 minutes; 2,418.3 in the latest sample.
- **Total TPS:** 2,419.4 average, 3,124.8 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.3 ms average (target 400 ms), worst 1-minute bucket 221.4 ms.
- **Block height:** 465,650,755 at absolute slot 487,651,811.
- **Epoch 1128:** slot 355,811 of 432,000 (82.36% complete).
- **Client:** agave `4.5.2`, feature set `3542326233`. Inflation 3.491% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 174 ms |
| `solana-rpc.publicnode.com` | yes | 114 ms |
| `api.mainnet.solana.com` | yes | 146 ms |

## Validators & stake

- **636 active** validators, **57 delinquent** (8.23% by count, 0.033% by stake).
- **Total stake:** 416,325,776 SOL ($24.62B); stake rate 65.04% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.34% and top 33 hold 46.66% of active stake.
- **Commission:** median 5.0%, mean 13.62%; 204 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,226,893 | 4.139% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,290,300 | 3.914% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,608,982 | 2.789% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,514,677 | 2.526% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,888,437 | 2.376% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,174,047 | 2.204% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,050,842 | 2.175% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,165,233 | 1.962% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,955,106 | 1.671% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,605,505 | 1.587% | 5% |

## Economics

- **SOL:** $59.13 (-1.76% 24h, +0.43% 7d, -17.69% 30d). Market cap $35.29B, 24h volume $1.26B (3.58% of cap). Price source: `coingecko`.
- **TVL:** $4.11B across 372 protocols - rank #2 of 427 chains, 6.84% of all tracked chain TVL. +1.38% over 7d, -55.7% from its ATH.
- **Stablecoins:** $12.90B circulating on Solana (+0.20% 7d) - $3.14 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.12B in 24h, $7.45B over 7d across 161 venues. Volume/TVL turnover 0.272x per day.
- **REV (chain fees):** $6.22M in 24h, $187.60M over 30d. Retained chain revenue $2.52M (40.6% of fees). Annualised fees are 6.44% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,800,833 SOL circulating of 640,097,900 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $948.59M | +3.3% | +5.2% |
| 2 | Kamino Lend | Lending | $857.94M | -0.1% | -1.8% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $753.50M | -2.2% | -2.4% |
| 4 | Raydium AMM | Dexs | $669.29M | -0.8% | +1.9% |
| 5 | Jito Liquid Staking | Liquid Staking | $579.47M | -1.0% | -0.8% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $547.30M | -0.9% | -0.3% |
| 7 | Binance Staked SOL | Liquid Staking | $523.98M | -1.2% | +2.5% |
| 8 | Sentora Curator | Risk Curators | $358.49M | -0.0% | +0.2% |
| 9 | CCIP | Bridge | $318.34M | +0.1% | +0.3% |
| 10 | Huma | RWA | $286.61M | -0.4% | +13.8% |
| 11 | Jupiter Staked SOL | Liquid Staking | $285.72M | -3.5% | -0.1% |
| 12 | PumpSwap | Dexs | $214.68M | -0.3% | +3.5% |

The top five protocols hold 40.5% of Solana's tracked TVL. Summed across all 372 protocols the total is $9.41B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.2% · Lending 20.8% · Dexs 15.7% · Derivatives 6.5% · Bridge 5.1% · Risk Curators 5.1%

### Tokenised assets

$525.87M of tokenised real-world assets and equities are locked on Solana - 5.586% of chain TVL.

- Huma (RWA): $286.61M
- Solstice (Basis Trading): $185.11M
- Ethena USDtb (RWA): $30.29M
- BitFi Basis (Basis Trading): $10.79M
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

- [SIMD-XXXX: Native Signer Policy](https://github.com/solana-foundation/solana-improvement-documents/pull/798) - updated 2026-12-30
- [SIMD-0792: SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) - updated 2026-12-26
- [SIMD-0385: SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) - updated 2026-12-25
- [SIMD-0433: Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) - updated 2026-12-25
- [SIMD-0791: SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-25
- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-21
- [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) - updated 2026-12-19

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

### Change over 24h (vs run at 2026-12-29T01:19:20Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,350.79 | 2,419.41 | +2.92% |
| Average non-vote TPS | 2,350.79 | 2,419.41 | +2.92% |
| Average slot time (ms) | 216.30 | 216.30 | +0.00% |
| Active validators | 639.00 | 636.00 | -0.47% |
| Delinquent validators | 54.00 | 57.00 | +5.56% |
| Solana TVL | 4,084,151,215.00 | 4,107,882,605.00 | +0.58% |
| SOL price | 60.06 | 59.13 | -1.55% |
| Stablecoin supply | 12,806,812,965.00 | 12,904,617,266.00 | +0.76% |
| 24h DEX volume | 1,012,153,771.41 | 1,116,409,374.97 | +10.30% |
| 24h chain fees | 5,033,604.88 | 6,221,825.86 | +23.61% |

### Change over 7d (vs run at 2026-12-23T03:50:05Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,705.29 | 2,419.41 | +41.88% |
| Average non-vote TPS | 1,705.29 | 2,419.41 | +41.88% |
| Average slot time (ms) | 217.00 | 216.30 | -0.32% |
| Active validators | 641.00 | 636.00 | -0.78% |
| Delinquent validators | 49.00 | 57.00 | +16.33% |
| Solana TVL | 4,059,956,575.00 | 4,107,882,605.00 | +1.18% |
| SOL price | 58.46 | 59.13 | +1.15% |
| Stablecoin supply | 12,877,858,682.00 | 12,904,617,266.00 | +0.21% |
| 24h DEX volume | 1,256,033,108.38 | 1,116,409,374.97 | -11.12% |
| 24h chain fees | 6,135,172.65 | 6,221,825.86 | +1.41% |

### Change over 30d (vs run at 2026-11-29T23:25:17Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,978.59 | 2,419.41 | +22.28% |
| Average non-vote TPS | 1,978.59 | 2,419.41 | +22.28% |
| Average slot time (ms) | 213.60 | 216.30 | +1.26% |
| Active validators | 651.00 | 636.00 | -2.30% |
| Delinquent validators | 19.00 | 57.00 | +200.00% |
| Solana TVL | 4,590,133,806.00 | 4,107,882,605.00 | -10.51% |
| SOL price | 70.12 | 59.13 | -15.67% |
| Stablecoin supply | 13,208,068,115.00 | 12,904,617,266.00 | -2.30% |
| 24h DEX volume | 806,618,363.78 | 1,116,409,374.97 | +38.41% |
| 24h chain fees | 5,483,243.17 | 6,221,825.86 | +13.47% |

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
