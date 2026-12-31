# Solana Ecosystem Pulse

**Generated:** 2026-12-31T13:35:12Z · **Schema:** `1.0.0` · **Collection time:** 21.6s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $62.40 | +3.70% |
| Market cap | $37.25B | rank #7 |
| Total value locked | $3.94B | -3.99% |
| Stablecoin supply | $12.69B | -1.65% |
| DEX volume (24h) | $1.25B | +9.65% |
| Chain fees / REV (24h) | $6.16M | -2.11% |
| Non-vote TPS (1h avg) | 2,263 | peak 3,210 total |
| Active validators | 637 | 56 delinquent |
| Epoch 1130 | 12.10% complete | 379,717 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 179 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,262.7 average over the last 60 minutes; 1,852.2 in the latest sample.
- **Total TPS:** 2,262.7 average, 3,209.8 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.4 ms average (target 400 ms), worst 1-minute bucket 221.4 ms.
- **Block height:** 466,210,911 at absolute slot 488,212,283.
- **Epoch 1130:** slot 52,283 of 432,000 (12.10% complete).
- **Client:** agave `4.5.2`, feature set `3542326233`. Inflation 3.488% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 153 ms |
| `solana-rpc.publicnode.com` | yes | 142 ms |
| `api.mainnet.solana.com` | yes | 179 ms |

## Validators & stake

- **637 active** validators, **56 delinquent** (8.08% by count, 0.034% by stake).
- **Total stake:** 416,529,036 SOL ($25.99B); stake rate 65.06% of total supply.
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

- **SOL:** $62.40 (+3.70% 24h, +2.97% 7d, -15.53% 30d). Market cap $37.25B, 24h volume $2.98B (8.00% of cap). Price source: `coingecko`.
- **TVL:** $3.94B across 371 protocols - rank #4 of 427 chains, 6.45% of all tracked chain TVL. -2.60% over 7d, -57.5% from its ATH.
- **Stablecoins:** $12.69B circulating on Solana (-0.53% 7d) - $3.22 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.25B in 24h, $7.97B over 7d across 160 venues. Volume/TVL turnover 0.317x per day.
- **REV (chain fees):** $6.16M in 24h, $188.11M over 30d. Retained chain revenue $2.58M (41.9% of fees). Annualised fees are 6.04% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,906,470 SOL circulating of 640,218,253 total (93.23%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $861.74M | +0.2% | -0.6% |
| 2 | Sanctum Validator LSTs | Liquid Staking | $787.03M | +2.7% | +2.4% |
| 3 | Jupiter Lend | Lending | $741.00M | -20.6% | -17.1% |
| 4 | Raydium AMM | Dexs | $682.94M | +0.4% | +2.6% |
| 5 | Jito Liquid Staking | Liquid Staking | $596.18M | +1.6% | +3.1% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $560.11M | +0.9% | +2.4% |
| 7 | Binance Staked SOL | Liquid Staking | $541.53M | +1.6% | +6.6% |
| 8 | Sentora Curator | Risk Curators | $358.19M | +0.2% | +0.3% |
| 9 | CCIP | Bridge | $319.05M | +0.3% | +0.6% |
| 10 | Jupiter Staked SOL | Liquid Staking | $294.35M | +1.7% | +3.5% |
| 11 | Huma | RWA | $288.88M | +0.8% | +4.2% |
| 12 | PumpSwap | Dexs | $215.93M | -0.3% | +3.0% |

The top five protocols hold 39.1% of Solana's tracked TVL. Summed across all 371 protocols the total is $9.39B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 35.6% · Lending 18.7% · Dexs 16.0% · Derivatives 6.6% · Bridge 5.2% · Risk Curators 5.1%

### Tokenised assets

$528.74M of tokenised real-world assets and equities are locked on Solana - 5.633% of chain TVL.

- Huma (RWA): $288.88M
- Solstice (Basis Trading): $185.10M
- Ethena USDtb (RWA): $30.30M
- BitFi Basis (Basis Trading): $11.43M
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

### Change over 24h (vs run at 2026-12-30T13:16:34Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,116.81 | 2,262.68 | +6.89% |
| Average non-vote TPS | 2,116.81 | 2,262.68 | +6.89% |
| Average slot time (ms) | 216.10 | 216.40 | +0.14% |
| Active validators | 638.00 | 637.00 | -0.16% |
| Delinquent validators | 55.00 | 56.00 | +1.82% |
| Solana TVL | 4,115,158,600.00 | 3,943,204,192.00 | -4.18% |
| SOL price | 60.27 | 62.40 | +3.53% |
| Stablecoin supply | 12,905,997,308.00 | 12,692,061,054.00 | -1.66% |
| 24h DEX volume | 1,139,906,819.97 | 1,249,933,797.01 | +9.65% |
| 24h chain fees | 6,291,690.48 | 6,161,784.09 | -2.06% |

### Change over 7d (vs run at 2026-12-24T12:53:37Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,488.14 | 2,262.68 | +52.05% |
| Average non-vote TPS | 1,488.14 | 2,262.68 | +52.05% |
| Average slot time (ms) | 217.50 | 216.40 | -0.51% |
| Active validators | 640.00 | 637.00 | -0.47% |
| Delinquent validators | 50.00 | 56.00 | +12.00% |
| Solana TVL | 4,107,499,971.00 | 3,943,204,192.00 | -4.00% |
| SOL price | 60.57 | 62.40 | +3.02% |
| Stablecoin supply | 12,758,793,048.00 | 12,692,061,054.00 | -0.52% |
| 24h DEX volume | 1,244,080,667.71 | 1,249,933,797.01 | +0.47% |
| 24h chain fees | 6,392,357.13 | 6,161,784.09 | -3.61% |

### Change over 30d (vs run at 2026-12-01T07:59:36Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,111.05 | 2,262.68 | +103.65% |
| Average non-vote TPS | 1,111.05 | 2,262.68 | +103.65% |
| Average slot time (ms) | 214.10 | 216.40 | +1.07% |
| Active validators | 648.00 | 637.00 | -1.70% |
| Delinquent validators | 25.00 | 56.00 | +124.00% |
| Solana TVL | 4,697,394,447.00 | 3,943,204,192.00 | -16.06% |
| SOL price | 73.01 | 62.40 | -14.53% |
| Stablecoin supply | 12,864,235,035.00 | 12,692,061,054.00 | -1.34% |
| 24h DEX volume | 1,082,846,669.74 | 1,249,933,797.01 | +15.43% |
| 24h chain fees | 6,632,324.15 | 6,161,784.09 | -7.09% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 21.5s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
