# Solana Ecosystem Pulse

**Generated:** 2027-01-01T04:20:08Z · **Schema:** `1.0.0` · **Collection time:** 16.9s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.89 | -2.20% |
| Market cap | $35.75B | rank #7 |
| Total value locked | $4.09B | +4.56% |
| Stablecoin supply | $12.77B | +0.64% |
| DEX volume (24h) | $1.33B | +6.33% |
| Chain fees / REV (24h) | $6.21M | +2.24% |
| Non-vote TPS (1h avg) | 2,084 | peak 2,778 total |
| Active validators | 635 | 58 delinquent |
| Epoch 1130 | 68.92% complete | 134,246 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 178 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,083.6 average over the last 60 minutes; 1,679.2 in the latest sample.
- **Total TPS:** 2,083.6 average, 2,778.3 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.2 ms average (target 400 ms), worst 1-minute bucket 224.7 ms.
- **Block height:** 466,456,278 at absolute slot 488,457,754.
- **Epoch 1130:** slot 297,754 of 432,000 (68.92% complete).
- **Client:** agave `4.5.2`, feature set `3542326233`. Inflation 3.488% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 64 ms |
| `solana-rpc.publicnode.com` | yes | 60 ms |
| `api.mainnet.solana.com` | yes | 72 ms |

## Validators & stake

- **635 active** validators, **58 delinquent** (8.37% by count, 0.076% by stake).
- **Total stake:** 416,529,036 SOL ($24.95B); stake rate 65.06% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.28% and top 33 hold 46.67% of active stake.
- **Commission:** median 5.0%, mean 13.78%; 205 validators at 0% and 65 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,295,942 | 4.156% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,157,164 | 3.882% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,533,974 | 2.771% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,440,317 | 2.508% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,892,609 | 2.377% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,207,546 | 2.212% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,909,570 | 2.141% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,202,424 | 1.971% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,957,718 | 1.672% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,614,213 | 1.589% | 5% |

## Economics

- **SOL:** $59.89 (-2.20% 24h, -2.56% 7d, -17.27% 30d). Market cap $35.75B, 24h volume $2.73B (7.64% of cap). Price source: `coingecko`.
- **TVL:** $4.09B across 369 protocols - rank #3 of 427 chains, 6.73% of all tracked chain TVL. -0.42% over 7d, -55.8% from its ATH.
- **Stablecoins:** $12.77B circulating on Solana (-1.02% 7d) - $3.12 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.33B in 24h, $7.29B over 7d across 160 venues. Volume/TVL turnover 0.325x per day.
- **REV (chain fees):** $6.21M in 24h, $185.66M over 30d. Retained chain revenue $2.46M (39.6% of fees). Annualised fees are 6.34% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,945,630 SOL circulating of 640,217,899 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $924.48M | +26.0% | +2.0% |
| 2 | Kamino Lend | Lending | $855.68M | -0.2% | -1.3% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $761.87M | -2.1% | -2.0% |
| 4 | Raydium AMM | Dexs | $673.84M | -2.4% | -2.2% |
| 5 | Jito Liquid Staking | Liquid Staking | $578.74M | -2.7% | -3.3% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $552.40M | -2.1% | -1.7% |
| 7 | Binance Staked SOL | Liquid Staking | $527.38M | -1.5% | -0.2% |
| 8 | Sentora Curator | Risk Curators | $359.57M | +0.6% | +0.5% |
| 9 | CCIP | Bridge | $318.76M | -0.1% | +0.1% |
| 10 | Jupiter Staked SOL | Liquid Staking | $286.21M | -2.6% | -3.0% |
| 11 | Huma | RWA | $279.62M | -0.9% | +1.2% |
| 12 | PumpSwap | Dexs | $212.80M | -4.0% | -2.8% |

The top five protocols hold 40.3% of Solana's tracked TVL. Summed across all 369 protocols the total is $9.41B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.4% · Lending 20.5% · Dexs 15.7% · Derivatives 6.5% · Bridge 5.1% · Risk Curators 5.1%

### Tokenised assets

$519.07M of tokenised real-world assets and equities are locked on Solana - 5.514% of chain TVL.

- Huma (RWA): $279.62M
- Solstice (Basis Trading): $185.09M
- Ethena USDtb (RWA): $30.31M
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

### Change over 24h (vs run at 2026-12-31T04:02:48Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,816.65 | 2,083.56 | -26.03% |
| Average non-vote TPS | 2,816.65 | 2,083.56 | -26.03% |
| Average slot time (ms) | 216.60 | 216.20 | -0.18% |
| Active validators | 637.00 | 635.00 | -0.31% |
| Delinquent validators | 56.00 | 58.00 | +3.57% |
| Solana TVL | 3,949,195,911.00 | 4,090,436,070.00 | +3.58% |
| SOL price | 61.22 | 59.89 | -2.17% |
| Stablecoin supply | 12,693,919,636.00 | 12,773,491,021.00 | +0.63% |
| 24h DEX volume | 1,174,838,094.01 | 1,329,046,989.06 | +13.13% |
| 24h chain fees | 6,193,210.79 | 6,209,668.73 | +0.27% |

### Change over 7d (vs run at 2026-12-25T03:39:02Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,487.12 | 2,083.56 | +40.11% |
| Average non-vote TPS | 1,487.12 | 2,083.56 | +40.11% |
| Average slot time (ms) | 215.10 | 216.20 | +0.51% |
| Active validators | 642.00 | 635.00 | -1.09% |
| Delinquent validators | 48.00 | 58.00 | +20.83% |
| Solana TVL | 4,126,525,645.00 | 4,090,436,070.00 | -0.87% |
| SOL price | 61.24 | 59.89 | -2.20% |
| Stablecoin supply | 12,905,720,749.00 | 12,773,491,021.00 | -1.02% |
| 24h DEX volume | 1,385,873,471.10 | 1,329,046,989.06 | -4.10% |
| 24h chain fees | 5,813,578.53 | 6,209,668.73 | +6.81% |

### Change over 30d (vs run at 2026-12-02T09:36:20Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,609.06 | 2,083.56 | +29.49% |
| Average non-vote TPS | 1,609.05 | 2,083.56 | +29.49% |
| Average slot time (ms) | 205.70 | 216.20 | +5.10% |
| Active validators | 645.00 | 635.00 | -1.55% |
| Delinquent validators | 28.00 | 58.00 | +107.14% |
| Solana TVL | 4,692,638,677.00 | 4,090,436,070.00 | -12.83% |
| SOL price | 72.53 | 59.89 | -17.43% |
| Stablecoin supply | 12,852,487,612.00 | 12,773,491,021.00 | -0.61% |
| 24h DEX volume | 1,285,849,267.34 | 1,329,046,989.06 | +3.36% |
| 24h chain fees | 7,120,895.31 | 6,209,668.73 | -12.80% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 16.8s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
