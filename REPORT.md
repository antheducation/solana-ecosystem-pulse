# Solana Ecosystem Pulse

**Generated:** 2026-12-31T22:54:10Z · **Schema:** `1.0.0` · **Collection time:** 25.3s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $60.21 | +0.51% |
| Market cap | $35.93B | rank #7 |
| Total value locked | $4.08B | -0.54% |
| Stablecoin supply | $12.69B | -1.66% |
| DEX volume (24h) | $1.25B | +9.65% |
| Chain fees / REV (24h) | $6.18M | -2.08% |
| Non-vote TPS (1h avg) | 2,294 | peak 3,854 total |
| Active validators | 637 | 56 delinquent |
| Epoch 1130 | 47.96% complete | 224,816 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 179 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,293.6 average over the last 60 minutes; 2,409.2 in the latest sample.
- **Total TPS:** 2,293.6 average, 3,854.2 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.6 ms average (target 400 ms), worst 1-minute bucket 223.9 ms.
- **Block height:** 466,365,760 at absolute slot 488,367,184.
- **Epoch 1130:** slot 207,184 of 432,000 (47.96% complete).
- **Client:** agave `4.5.2`, feature set `3542326233`. Inflation 3.488% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 153 ms |
| `solana-rpc.publicnode.com` | yes | 85 ms |
| `api.mainnet.solana.com` | yes | 192 ms |

## Validators & stake

- **637 active** validators, **56 delinquent** (8.08% by count, 0.034% by stake).
- **Total stake:** 416,529,036 SOL ($25.08B); stake rate 65.06% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.27% and top 33 hold 46.65% of active stake.
- **Commission:** median 5.0%, mean 13.59%; 206 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,295,942 | 4.154% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,157,164 | 3.880% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,533,974 | 2.770% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,440,317 | 2.507% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,892,609 | 2.376% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,207,546 | 2.211% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,909,570 | 2.140% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,202,424 | 1.970% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,957,718 | 1.671% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,614,213 | 1.588% | 5% |

## Economics

- **SOL:** $60.21 (+0.51% 24h, -0.22% 7d, -17.72% 30d). Market cap $35.93B, 24h volume $3.23B (8.99% of cap). Price source: `coingecko`.
- **TVL:** $4.08B across 370 protocols - rank #3 of 427 chains, 6.71% of all tracked chain TVL. +0.90% over 7d, -56.0% from its ATH.
- **Stablecoins:** $12.69B circulating on Solana (-0.53% 7d) - $3.11 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.25B in 24h, $7.97B over 7d across 160 venues. Volume/TVL turnover 0.307x per day.
- **REV (chain fees):** $6.18M in 24h, $188.24M over 30d. Retained chain revenue $2.60M (42.0% of fees). Annualised fees are 6.28% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,906,227 SOL circulating of 640,218,010 total (93.23%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $925.73M | +0.3% | +3.6% |
| 2 | Kamino Lend | Lending | $855.33M | +0.9% | -1.4% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $762.25M | +1.2% | -0.8% |
| 4 | Raydium AMM | Dexs | $667.54M | +0.6% | +0.3% |
| 5 | Jito Liquid Staking | Liquid Staking | $578.62M | +0.2% | +0.0% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $552.54M | +1.2% | +1.0% |
| 7 | Binance Staked SOL | Liquid Staking | $527.47M | +0.5% | +3.9% |
| 8 | Sentora Curator | Risk Curators | $359.10M | +0.6% | +0.6% |
| 9 | CCIP | Bridge | $319.09M | -0.0% | +0.6% |
| 10 | Huma | RWA | $288.89M | +0.5% | +4.2% |
| 11 | Jupiter Staked SOL | Liquid Staking | $285.98M | +0.3% | +0.5% |
| 12 | PumpSwap | Dexs | $211.86M | -0.1% | +1.0% |

The top five protocols hold 40.2% of Solana's tracked TVL. Summed across all 370 protocols the total is $9.41B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.4% · Lending 20.5% · Dexs 15.7% · Derivatives 6.5% · Bridge 5.1% · Risk Curators 5.1%

### Tokenised assets

$528.31M of tokenised real-world assets and equities are locked on Solana - 5.611% of chain TVL.

- Huma (RWA): $288.89M
- Solstice (Basis Trading): $185.08M
- Ethena USDtb (RWA): $30.30M
- BitFi Basis (Basis Trading): $11.03M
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

### Change over 24h (vs run at 2026-12-30T23:01:11Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,707.32 | 2,293.59 | -15.28% |
| Average non-vote TPS | 2,707.32 | 2,293.59 | -15.28% |
| Average slot time (ms) | 216.40 | 216.60 | +0.09% |
| Active validators | 637.00 | 637.00 | +0.00% |
| Delinquent validators | 56.00 | 56.00 | +0.00% |
| Solana TVL | 4,060,375,203.00 | 4,075,710,892.00 | +0.38% |
| SOL price | 59.81 | 60.21 | +0.67% |
| Stablecoin supply | 12,906,501,864.00 | 12,691,671,868.00 | -1.66% |
| 24h DEX volume | 1,139,906,819.97 | 1,249,933,797.01 | +9.65% |
| 24h chain fees | 6,300,761.48 | 6,178,352.09 | -1.94% |

### Change over 7d (vs run at 2026-12-24T22:16:28Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,722.47 | 2,293.59 | +33.16% |
| Average non-vote TPS | 1,722.47 | 2,293.59 | +33.16% |
| Average slot time (ms) | 216.00 | 216.60 | +0.28% |
| Active validators | 640.00 | 637.00 | -0.47% |
| Delinquent validators | 50.00 | 56.00 | +12.00% |
| Solana TVL | 4,072,937,130.00 | 4,075,710,892.00 | +0.07% |
| SOL price | 60.48 | 60.21 | -0.45% |
| Stablecoin supply | 12,760,499,389.00 | 12,691,671,868.00 | -0.54% |
| 24h DEX volume | 1,244,080,667.71 | 1,249,933,797.01 | +0.47% |
| 24h chain fees | 6,402,646.13 | 6,178,352.09 | -3.50% |

### Change over 30d (vs run at 2026-12-02T09:36:20Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,609.06 | 2,293.59 | +42.54% |
| Average non-vote TPS | 1,609.05 | 2,293.59 | +42.54% |
| Average slot time (ms) | 205.70 | 216.60 | +5.30% |
| Active validators | 645.00 | 637.00 | -1.24% |
| Delinquent validators | 28.00 | 56.00 | +100.00% |
| Solana TVL | 4,692,638,677.00 | 4,075,710,892.00 | -13.15% |
| SOL price | 72.53 | 60.21 | -16.99% |
| Stablecoin supply | 12,852,487,612.00 | 12,691,671,868.00 | -1.25% |
| 24h DEX volume | 1,285,849,267.34 | 1,249,933,797.01 | -2.79% |
| 24h chain fees | 7,120,895.31 | 6,178,352.09 | -13.24% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 25.3s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
