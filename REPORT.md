# Solana Ecosystem Pulse

**Generated:** 2027-01-02T03:52:24Z · **Schema:** `1.0.0` · **Collection time:** 19.1s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $58.09 | -3.18% |
| Market cap | $34.68B | rank #7 |
| Total value locked | $4.02B | -0.81% |
| Stablecoin supply | $12.73B | -0.31% |
| DEX volume (24h) | $1.20B | -12.75% |
| Chain fees / REV (24h) | $5.97M | -8.45% |
| Non-vote TPS (1h avg) | 2,726 | peak 3,792 total |
| Active validators | 636 | 58 delinquent |
| Epoch 1131 | 59.64% complete | 174,340 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 178 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 17: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,726.4 average over the last 60 minutes; 2,434.9 in the latest sample.
- **Total TPS:** 2,726.4 average, 3,791.7 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 215.9 ms average (target 400 ms), worst 1-minute bucket 220.6 ms.
- **Block height:** 466,848,015 at absolute slot 488,849,660.
- **Epoch 1131:** slot 257,660 of 432,000 (59.64% complete).
- **Client:** agave `4.5.2`, feature set `3542326233`. Inflation 3.487% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 192 ms |
| `solana-rpc.publicnode.com` | yes | 52 ms |
| `api.mainnet.solana.com` | yes | 127 ms |

## Validators & stake

- **636 active** validators, **58 delinquent** (8.36% by count, 0.024% by stake).
- **Total stake:** 416,574,744 SOL ($24.20B); stake rate 65.06% of total supply.
- **Concentration:** Nakamoto coefficient **17**; top 10 hold 25.35% and top 33 hold 46.76% of active stake.
- **Commission:** median 5.0%, mean 13.77%; 204 validators at 0% and 65 at 100%.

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

- **SOL:** $58.09 (-3.18% 24h, -4.06% 7d, -18.10% 30d). Market cap $34.68B, 24h volume $1.85B (5.34% of cap). Price source: `coingecko`.
- **TVL:** $4.02B across 369 protocols - rank #3 of 427 chains, 6.79% of all tracked chain TVL. -2.36% over 7d, -56.5% from its ATH.
- **Stablecoins:** $12.73B circulating on Solana (-0.19% 7d) - $3.17 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.20B in 24h, $7.25B over 7d across 160 venues. Volume/TVL turnover 0.299x per day.
- **REV (chain fees):** $5.97M in 24h, $184.53M over 30d. Retained chain revenue $2.45M (41.0% of fees). Annualised fees are 6.28% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,999,885 SOL circulating of 640,277,882 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $909.48M | -1.6% | -1.1% |
| 2 | Kamino Lend | Lending | $847.33M | -0.8% | -2.5% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $738.63M | -2.3% | -5.3% |
| 4 | Raydium AMM | Dexs | $648.49M | -4.1% | -5.5% |
| 5 | Jito Liquid Staking | Liquid Staking | $557.10M | -3.7% | -6.8% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $540.41M | -1.9% | -4.1% |
| 7 | Binance Staked SOL | Liquid Staking | $512.16M | -2.3% | -3.6% |
| 8 | Sentora Curator | Risk Curators | $358.95M | -0.2% | +0.2% |
| 9 | CCIP | Bridge | $316.90M | -0.6% | -0.5% |
| 10 | Huma | RWA | $277.72M | -4.4% | -3.1% |
| 11 | Jupiter Staked SOL | Liquid Staking | $277.37M | -3.1% | -6.3% |
| 12 | PumpSwap | Dexs | $208.07M | -2.2% | -3.8% |

The top five protocols hold 40.2% of Solana's tracked TVL. Summed across all 369 protocols the total is $9.21B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.0% · Lending 20.7% · Dexs 15.7% · Derivatives 6.5% · Risk Curators 5.2% · Bridge 5.2%

### Tokenised assets

$516.68M of tokenised real-world assets and equities are locked on Solana - 5.611% of chain TVL.

- Huma (RWA): $277.72M
- Solstice (Basis Trading): $185.12M
- Ethena USDtb (RWA): $30.30M
- BitFi Basis (Basis Trading): $10.58M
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

### Change over 24h (vs run at 2027-01-01T04:20:08Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,083.56 | 2,726.38 | +30.85% |
| Average non-vote TPS | 2,083.56 | 2,726.38 | +30.85% |
| Average slot time (ms) | 216.20 | 215.90 | -0.14% |
| Active validators | 635.00 | 636.00 | +0.16% |
| Delinquent validators | 58.00 | 58.00 | +0.00% |
| Solana TVL | 4,090,436,070.00 | 4,016,305,087.00 | -1.81% |
| SOL price | 59.89 | 58.09 | -3.01% |
| Stablecoin supply | 12,773,491,021.00 | 12,734,487,477.00 | -0.31% |
| 24h DEX volume | 1,329,046,989.06 | 1,201,055,597.67 | -9.63% |
| 24h chain fees | 6,209,668.73 | 5,970,708.30 | -3.85% |

### Change over 7d (vs run at 2026-12-26T03:36:39Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,887.67 | 2,726.38 | +44.43% |
| Average non-vote TPS | 1,887.67 | 2,726.38 | +44.43% |
| Average slot time (ms) | 216.70 | 215.90 | -0.37% |
| Active validators | 637.00 | 636.00 | -0.16% |
| Delinquent validators | 54.00 | 58.00 | +7.41% |
| Solana TVL | 4,130,906,224.00 | 4,016,305,087.00 | -2.77% |
| SOL price | 60.46 | 58.09 | -3.92% |
| Stablecoin supply | 12,760,638,243.00 | 12,734,487,477.00 | -0.20% |
| 24h DEX volume | 1,385,693,794.48 | 1,201,055,597.67 | -13.32% |
| 24h chain fees | 4,476,548.52 | 5,970,708.30 | +33.38% |

### Change over 30d (vs run at 2026-12-03T13:59:23Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,198.52 | 2,726.38 | +24.01% |
| Average non-vote TPS | 2,198.52 | 2,726.38 | +24.01% |
| Average slot time (ms) | 214.20 | 215.90 | +0.79% |
| Active validators | 642.00 | 636.00 | -0.93% |
| Delinquent validators | 31.00 | 58.00 | +87.10% |
| Solana TVL | 4,334,752,953.00 | 4,016,305,087.00 | -7.35% |
| SOL price | 65.17 | 58.09 | -10.86% |
| Stablecoin supply | 12,795,384,560.00 | 12,734,487,477.00 | -0.48% |
| 24h DEX volume | 1,163,749,300.96 | 1,201,055,597.67 | +3.21% |
| 24h chain fees | 7,207,513.62 | 5,970,708.30 | -17.16% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 19.0s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
