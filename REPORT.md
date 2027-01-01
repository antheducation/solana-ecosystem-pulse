# Solana Ecosystem Pulse

**Generated:** 2027-01-01T22:57:37Z · **Schema:** `1.0.0` · **Collection time:** 24.1s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.01 | -1.93% |
| Market cap | $35.23B | rank #7 |
| Total value locked | $4.09B | +3.88% |
| Stablecoin supply | $12.77B | +0.64% |
| DEX volume (24h) | $1.38B | +10.13% |
| Chain fees / REV (24h) | $6.58M | +7.38% |
| Non-vote TPS (1h avg) | 3,086 | peak 4,275 total |
| Active validators | 636 | 58 delinquent |
| Epoch 1131 | 40.70% complete | 256,158 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 179 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 17: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 3,085.9 average over the last 60 minutes; 3,274.3 in the latest sample.
- **Total TPS:** 3,085.9 average, 4,275.2 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.3 ms average (target 400 ms), worst 1-minute bucket 220.6 ms.
- **Block height:** 466,766,224 at absolute slot 488,767,842.
- **Epoch 1131:** slot 175,842 of 432,000 (40.70% complete).
- **Client:** agave `4.5.2`, feature set `3542326233`. Inflation 3.487% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 219 ms |
| `solana-rpc.publicnode.com` | yes | 142 ms |
| `api.mainnet.solana.com` | yes | 148 ms |

## Validators & stake

- **636 active** validators, **58 delinquent** (8.36% by count, 0.024% by stake).
- **Total stake:** 416,574,744 SOL ($24.58B); stake rate 65.06% of total supply.
- **Concentration:** Nakamoto coefficient **17**; top 10 hold 25.35% and top 33 hold 46.76% of active stake.
- **Commission:** median 5.0%, mean 13.62%; 205 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,311,812 | 4.157% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,165,152 | 3.881% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,608,577 | 2.787% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,494,489 | 2.520% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,924,810 | 2.383% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,232,012 | 2.217% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,033,637 | 2.169% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,217,889 | 1.973% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,958,563 | 1.671% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,619,966 | 1.590% | 5% |

## Economics

- **SOL:** $59.01 (-1.93% 24h, -3.60% 7d, -17.53% 30d). Market cap $35.23B, 24h volume $1.56B (4.43% of cap). Price source: `coingecko`.
- **TVL:** $4.09B across 369 protocols - rank #3 of 427 chains, 6.78% of all tracked chain TVL. -0.71% over 7d, -55.9% from its ATH.
- **Stablecoins:** $12.77B circulating on Solana (-1.02% 7d) - $3.12 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.38B in 24h, $7.94B over 7d across 160 venues. Volume/TVL turnover 0.336x per day.
- **REV (chain fees):** $6.58M in 24h, $187.49M over 30d. Retained chain revenue $2.69M (40.9% of fees). Annualised fees are 6.81% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 597,000,030 SOL circulating of 640,278,025 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $921.58M | -0.5% | +1.6% |
| 2 | Kamino Lend | Lending | $854.96M | -0.0% | -1.4% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $750.45M | -1.6% | -3.5% |
| 4 | Raydium AMM | Dexs | $679.06M | +1.7% | -1.4% |
| 5 | Jito Liquid Staking | Liquid Staking | $577.12M | -1.0% | -3.6% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $549.33M | -0.6% | -2.2% |
| 7 | Binance Staked SOL | Liquid Staking | $524.26M | -0.6% | -0.8% |
| 8 | Sentora Curator | Risk Curators | $358.84M | -0.1% | +0.3% |
| 9 | CCIP | Bridge | $317.07M | -0.6% | -0.5% |
| 10 | Jupiter Staked SOL | Liquid Staking | $289.54M | +0.6% | -1.9% |
| 11 | Huma | RWA | $277.69M | -3.9% | +0.5% |
| 12 | PumpSwap | Dexs | $214.96M | +1.5% | -1.8% |

The top five protocols hold 40.3% of Solana's tracked TVL. Summed across all 369 protocols the total is $9.39B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.3% · Lending 20.5% · Dexs 15.9% · Derivatives 6.5% · Bridge 5.1% · Risk Curators 5.1%

### Tokenised assets

$517.10M of tokenised real-world assets and equities are locked on Solana - 5.505% of chain TVL.

- Huma (RWA): $277.69M
- Solstice (Basis Trading): $185.16M
- Ethena USDtb (RWA): $30.30M
- BitFi Basis (Basis Trading): $10.94M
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

- [SIMD-0706: Amend SIMD-0706: clarify that ExtendProgram and core program migrations are unaffected](https://github.com/solana-foundation/solana-improvement-documents/pull/800) - updated 2026-12-31
- [SIMD-XXXX: Native Signer Policy](https://github.com/solana-foundation/solana-improvement-documents/pull/798) - updated 2026-12-30
- [SIMD-0792: SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) - updated 2026-12-26
- [SIMD-0385: SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) - updated 2026-12-25
- [SIMD-0433: Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) - updated 2026-12-25
- [SIMD-0791: SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-25
- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-21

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

### Change over 24h (vs run at 2026-12-31T22:54:10Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,293.59 | 3,085.91 | +34.54% |
| Average non-vote TPS | 2,293.59 | 3,085.91 | +34.54% |
| Average slot time (ms) | 216.60 | 216.30 | -0.14% |
| Active validators | 637.00 | 636.00 | -0.16% |
| Delinquent validators | 56.00 | 58.00 | +3.57% |
| Solana TVL | 4,075,710,892.00 | 4,093,745,364.00 | +0.44% |
| SOL price | 60.21 | 59.01 | -1.99% |
| Stablecoin supply | 12,691,671,868.00 | 12,773,706,110.00 | +0.65% |
| 24h DEX volume | 1,249,933,797.01 | 1,376,495,948.06 | +10.13% |
| 24h chain fees | 6,178,352.09 | 6,576,570.69 | +6.45% |

### Change over 7d (vs run at 2026-12-25T22:15:26Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,827.04 | 3,085.91 | +68.90% |
| Average non-vote TPS | 1,827.04 | 3,085.91 | +68.90% |
| Average slot time (ms) | 216.20 | 216.30 | +0.05% |
| Active validators | 637.00 | 636.00 | -0.16% |
| Delinquent validators | 53.00 | 58.00 | +9.43% |
| Solana TVL | 4,109,792,904.00 | 4,093,745,364.00 | -0.39% |
| SOL price | 61.60 | 59.01 | -4.20% |
| Stablecoin supply | 12,905,738,833.00 | 12,773,706,110.00 | -1.02% |
| 24h DEX volume | 1,415,097,489.10 | 1,376,495,948.06 | -2.73% |
| 24h chain fees | 5,678,371.93 | 6,576,570.69 | +15.82% |

### Change over 30d (vs run at 2026-12-02T09:36:20Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,609.06 | 3,085.91 | +91.78% |
| Average non-vote TPS | 1,609.05 | 3,085.91 | +91.78% |
| Average slot time (ms) | 205.70 | 216.30 | +5.15% |
| Active validators | 645.00 | 636.00 | -1.40% |
| Delinquent validators | 28.00 | 58.00 | +107.14% |
| Solana TVL | 4,692,638,677.00 | 4,093,745,364.00 | -12.76% |
| SOL price | 72.53 | 59.01 | -18.64% |
| Stablecoin supply | 12,852,487,612.00 | 12,773,706,110.00 | -0.61% |
| 24h DEX volume | 1,285,849,267.34 | 1,376,495,948.06 | +7.05% |
| 24h chain fees | 7,120,895.31 | 6,576,570.69 | -7.64% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 24.0s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
