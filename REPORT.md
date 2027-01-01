# Solana Ecosystem Pulse

**Generated:** 2027-01-01T14:02:50Z · **Schema:** `1.0.0` · **Collection time:** 17.7s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $61.00 | -2.71% |
| Market cap | $36.42B | rank #7 |
| Total value locked | $4.12B | +4.68% |
| Stablecoin supply | $12.77B | +0.64% |
| DEX volume (24h) | $1.38B | +10.13% |
| Chain fees / REV (24h) | $6.34M | +4.31% |
| Non-vote TPS (1h avg) | 2,222 | peak 3,389 total |
| Active validators | 636 | 58 delinquent |
| Epoch 1131 | 6.37% complete | 404,481 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 179 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 17: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,221.8 average over the last 60 minutes; 1,809.8 in the latest sample.
- **Total TPS:** 2,221.8 average, 3,388.7 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 215.8 ms average (target 400 ms), worst 1-minute bucket 221.4 ms.
- **Block height:** 466,617,992 at absolute slot 488,619,519.
- **Epoch 1131:** slot 27,519 of 432,000 (6.37% complete).
- **Client:** agave `4.5.2`, feature set `3542326233`. Inflation 3.487% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 93 ms |
| `solana-rpc.publicnode.com` | yes | 45 ms |
| `api.mainnet.solana.com` | yes | 106 ms |

## Validators & stake

- **636 active** validators, **58 delinquent** (8.36% by count, 0.024% by stake).
- **Total stake:** 416,574,744 SOL ($25.41B); stake rate 65.06% of total supply.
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

- **SOL:** $61.00 (-2.71% 24h, -1.00% 7d, -15.73% 30d). Market cap $36.42B, 24h volume $1.89B (5.19% of cap). Price source: `coingecko`.
- **TVL:** $4.12B across 368 protocols - rank #3 of 427 chains, 6.75% of all tracked chain TVL. +0.05% over 7d, -55.5% from its ATH.
- **Stablecoins:** $12.77B circulating on Solana (-1.02% 7d) - $3.10 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.38B in 24h, $7.94B over 7d across 160 venues. Volume/TVL turnover 0.334x per day.
- **REV (chain fees):** $6.34M in 24h, $187.12M over 30d. Retained chain revenue $2.45M (38.7% of fees). Annualised fees are 6.35% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 597,000,318 SOL circulating of 640,278,270 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $932.40M | +25.8% | +2.8% |
| 2 | Kamino Lend | Lending | $859.98M | -0.2% | -0.8% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $771.74M | -1.9% | -0.8% |
| 4 | Raydium AMM | Dexs | $681.08M | -0.3% | -1.1% |
| 5 | Jito Liquid Staking | Liquid Staking | $589.71M | -2.6% | -1.5% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $557.94M | -0.4% | -0.7% |
| 7 | Binance Staked SOL | Liquid Staking | $534.87M | -1.2% | +1.2% |
| 8 | Sentora Curator | Risk Curators | $359.79M | +0.4% | +0.5% |
| 9 | CCIP | Bridge | $318.68M | -0.1% | +0.0% |
| 10 | Jupiter Staked SOL | Liquid Staking | $291.36M | -2.8% | -1.3% |
| 11 | Huma | RWA | $278.35M | -3.6% | +0.7% |
| 12 | PumpSwap | Dexs | $214.38M | -0.7% | -2.1% |

The top five protocols hold 40.4% of Solana's tracked TVL. Summed across all 368 protocols the total is $9.50B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.6% · Lending 20.5% · Dexs 15.7% · Derivatives 6.5% · Bridge 5.1% · Risk Curators 5.1%

### Tokenised assets

$517.85M of tokenised real-world assets and equities are locked on Solana - 5.449% of chain TVL.

- Huma (RWA): $278.35M
- Solstice (Basis Trading): $185.09M
- Ethena USDtb (RWA): $30.31M
- BitFi Basis (Basis Trading): $11.09M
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

### Change over 24h (vs run at 2026-12-31T13:35:12Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,262.68 | 2,221.80 | -1.81% |
| Average non-vote TPS | 2,262.68 | 2,221.80 | -1.81% |
| Average slot time (ms) | 216.40 | 215.80 | -0.28% |
| Active validators | 637.00 | 636.00 | -0.16% |
| Delinquent validators | 56.00 | 58.00 | +3.57% |
| Solana TVL | 3,943,204,192.00 | 4,124,924,284.00 | +4.61% |
| SOL price | 62.40 | 61.00 | -2.24% |
| Stablecoin supply | 12,692,061,054.00 | 12,773,280,932.00 | +0.64% |
| 24h DEX volume | 1,249,933,797.01 | 1,376,495,948.06 | +10.13% |
| 24h chain fees | 6,161,784.09 | 6,335,864.69 | +2.83% |

### Change over 7d (vs run at 2026-12-25T12:44:49Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,358.94 | 2,221.80 | +63.50% |
| Average non-vote TPS | 1,358.94 | 2,221.80 | +63.50% |
| Average slot time (ms) | 216.10 | 215.80 | -0.14% |
| Active validators | 640.00 | 636.00 | -0.62% |
| Delinquent validators | 50.00 | 58.00 | +16.00% |
| Solana TVL | 4,167,917,431.00 | 4,124,924,284.00 | -1.03% |
| SOL price | 62.37 | 61.00 | -2.20% |
| Stablecoin supply | 12,904,954,046.00 | 12,773,280,932.00 | -1.02% |
| 24h DEX volume | 1,415,097,489.10 | 1,376,495,948.06 | -2.73% |
| 24h chain fees | 5,624,566.93 | 6,335,864.69 | +12.65% |

### Change over 30d (vs run at 2026-12-02T09:36:20Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,609.06 | 2,221.80 | +38.08% |
| Average non-vote TPS | 1,609.05 | 2,221.80 | +38.08% |
| Average slot time (ms) | 205.70 | 215.80 | +4.91% |
| Active validators | 645.00 | 636.00 | -1.40% |
| Delinquent validators | 28.00 | 58.00 | +107.14% |
| Solana TVL | 4,692,638,677.00 | 4,124,924,284.00 | -12.10% |
| SOL price | 72.53 | 61.00 | -15.90% |
| Stablecoin supply | 12,852,487,612.00 | 12,773,280,932.00 | -0.62% |
| 24h DEX volume | 1,285,849,267.34 | 1,376,495,948.06 | +7.05% |
| 24h chain fees | 7,120,895.31 | 6,335,864.69 | -11.02% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 17.7s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
