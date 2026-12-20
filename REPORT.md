# Solana Ecosystem Pulse

**Generated:** 2026-12-20T20:50:14Z · **Schema:** `1.0.0` · **Collection time:** 23.3s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $60.29 | +0.62% |
| Market cap | $35.93B | rank #7 |
| Total value locked | $4.09B | +0.80% |
| Stablecoin supply | $12.98B | -0.01% |
| DEX volume (24h) | $855.19M | -15.71% |
| Chain fees / REV (24h) | $5.14M | -20.51% |
| Non-vote TPS (1h avg) | 1,839 | peak 3,045 total |
| Active validators | 641 | 46 delinquent |
| Epoch 1120 | 23.29% complete | 331,371 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 155 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,839.2 average over the last 60 minutes; 1,700.5 in the latest sample.
- **Total TPS:** 1,839.2 average, 3,045.4 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.6 ms average (target 400 ms), worst 1-minute bucket 224.7 ms.
- **Block height:** 461,942,206 at absolute slot 483,940,629.
- **Epoch 1120:** slot 100,629 of 432,000 (23.29% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.504% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 177 ms |
| `solana-rpc.publicnode.com` | yes | 111 ms |
| `api.mainnet.solana.com` | yes | 201 ms |

## Validators & stake

- **641 active** validators, **46 delinquent** (6.70% by count, 0.056% by stake).
- **Total stake:** 413,469,221 SOL ($24.93B); stake rate 64.64% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.22% and top 33 hold 46.37% of active stake.
- **Commission:** median 5.0%, mean 13.83%; 205 validators at 0% and 66 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,693,080 | 4.040% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,293,916 | 3.943% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,080,303 | 2.681% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,425,377 | 2.523% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,986,984 | 2.417% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,214,016 | 2.230% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,955,737 | 2.167% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,065,415 | 1.952% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,935,059 | 1.678% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,553,987 | 1.586% | 5% |

## Economics

- **SOL:** $60.29 (+0.62% 24h, +4.23% 7d, -11.52% 30d). Market cap $35.93B, 24h volume $1.72B (4.80% of cap). Price source: `coingecko`.
- **TVL:** $4.09B across 365 protocols - rank #2 of 427 chains, 6.81% of all tracked chain TVL. +1.41% over 7d, -56.8% from its ATH.
- **Stablecoins:** $12.98B circulating on Solana (-2.77% 7d) - $3.17 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $855.19M in 24h, $6.83B over 7d across 159 venues. Volume/TVL turnover 0.209x per day.
- **REV (chain fees):** $5.14M in 24h, $200.93M over 30d. Retained chain revenue $2.07M (40.3% of fees). Annualised fees are 5.22% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,913,315 SOL circulating of 639,616,630 total (93.17%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $919.21M | +0.9% | +2.9% |
| 2 | Kamino Lend | Lending | $872.54M | +0.1% | -3.6% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $779.22M | +0.8% | +4.3% |
| 4 | Raydium AMM | Dexs | $670.73M | -1.0% | +3.4% |
| 5 | Jito Liquid Staking | Liquid Staking | $588.87M | +1.4% | +2.6% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $546.40M | +0.8% | +6.9% |
| 7 | Binance Staked SOL | Liquid Staking | $518.33M | +0.9% | +1.1% |
| 8 | Sentora Curator | Risk Curators | $356.21M | -0.2% | +0.9% |
| 9 | CCIP | Bridge | $310.61M | +0.1% | +3.5% |
| 10 | Jupiter Staked SOL | Liquid Staking | $291.88M | +0.5% | +6.1% |
| 11 | Huma | RWA | $249.06M | -0.0% | +0.8% |
| 12 | PumpSwap | Dexs | $212.43M | -1.0% | +4.5% |

The top five protocols hold 40.8% of Solana's tracked TVL. Summed across all 365 protocols the total is $9.38B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 35.0% · Lending 20.8% · Dexs 15.7% · Derivatives 6.4% · Risk Curators 5.1% · Bridge 5.0%

### Tokenised assets

$487.78M of tokenised real-world assets and equities are locked on Solana - 5.198% of chain TVL.

- Huma (RWA): $249.06M
- Solstice (Basis Trading): $185.13M
- Ethena USDtb (RWA): $30.27M
- BitFi Basis (Basis Trading): $10.49M
- Unitas USDu (Basis Trading): $6.35M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

### Validator client releases (Agave)

| Tag | Published | Channel |
|---|---|---|
| [v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) | 2026-12-16 | pre-release |
| [v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | 2026-12-08 | stable |
| [v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | 2026-12-08 | pre-release |
| [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | 2026-11-27 | stable |
| [v4.4.2](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | 2026-11-27 | stable |

### Open SIMD proposals (live from the SIMD repository)

- [SIMD-0784: SIMD-0784: Increase TxV1/TxV2 Size Limit to 12288 Bytes](https://github.com/solana-foundation/solana-improvement-documents/pull/784) - updated 2026-12-20
- [SIMD-0782: SIMD-0782: Q-Day Cutover and Two-Stage Recovery Verify](https://github.com/solana-foundation/solana-improvement-documents/pull/782) - updated 2026-12-20
- [SIMD-0781: SIMD-0781: PQ Witness Separation and Byte-Weighted Fees](https://github.com/solana-foundation/solana-improvement-documents/pull/781) - updated 2026-12-20
- [SIMD-0772: SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-19
- [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) - updated 2026-12-19
- [SIMD-0759: Revert "SIMD-0759: Typed Transaction Signers (#759)"](https://github.com/solana-foundation/solana-improvement-documents/pull/778) - updated 2026-12-19
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-18
- [SIMD-0558: Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) - updated 2026-12-18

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

### Change over 24h (vs run at 2026-12-19T20:39:02Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,723.71 | 1,839.16 | +6.70% |
| Average non-vote TPS | 1,723.71 | 1,839.16 | +6.70% |
| Average slot time (ms) | 216.90 | 216.60 | -0.14% |
| Active validators | 637.00 | 641.00 | +0.63% |
| Delinquent validators | 48.00 | 46.00 | -4.17% |
| Solana TVL | 4,090,368,564.00 | 4,088,076,244.00 | -0.06% |
| SOL price | 59.84 | 60.29 | +0.75% |
| Stablecoin supply | 12,977,495,768.00 | 12,977,320,934.00 | -0.00% |
| 24h DEX volume | 1,014,526,170.67 | 855,186,004.72 | -15.71% |
| 24h chain fees | 6,474,127.79 | 5,142,971.52 | -20.56% |

### Change over 7d (vs run at 2026-12-14T02:46:01Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,492.01 | 1,839.16 | +23.27% |
| Average non-vote TPS | 1,492.01 | 1,839.16 | +23.27% |
| Average slot time (ms) | 214.70 | 216.60 | +0.88% |
| Active validators | 638.00 | 641.00 | +0.47% |
| Delinquent validators | 44.00 | 46.00 | +4.55% |
| Solana TVL | 4,037,778,832.00 | 4,088,076,244.00 | +1.25% |
| SOL price | 57.89 | 60.29 | +4.15% |
| Stablecoin supply | 13,359,267,777.00 | 12,977,320,934.00 | -2.86% |
| 24h DEX volume | 675,952,737.58 | 855,186,004.72 | +26.52% |
| 24h chain fees | 5,135,794.88 | 5,142,971.52 | +0.14% |

### Change over 30d (vs run at 2026-11-20T23:26:37Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,463.53 | 1,839.16 | +25.67% |
| Average non-vote TPS | 1,463.53 | 1,839.16 | +25.67% |
| Average slot time (ms) | 215.10 | 216.60 | +0.70% |
| Active validators | 662.00 | 641.00 | -3.17% |
| Delinquent validators | 23.00 | 46.00 | +100.00% |
| Solana TVL | 4,588,288,121.00 | 4,088,076,244.00 | -10.90% |
| SOL price | 69.14 | 60.29 | -12.80% |
| Stablecoin supply | 13,451,822,446.00 | 12,977,320,934.00 | -3.53% |
| 24h DEX volume | 1,904,105,685.06 | 855,186,004.72 | -55.09% |
| 24h chain fees | 9,305,684.57 | 5,142,971.52 | -44.73% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 23.2s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
