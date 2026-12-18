# Solana Ecosystem Pulse

**Generated:** 2026-12-18T02:56:10Z · **Schema:** `1.0.0` · **Collection time:** 23.3s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $55.28 | +0.32% |
| Market cap | $32.93B | rank #7 |
| Total value locked | $3.96B | +0.88% |
| Stablecoin supply | $13.10B | +0.08% |
| DEX volume (24h) | $1.08B | -4.88% |
| Chain fees / REV (24h) | $6.22M | +3.40% |
| Non-vote TPS (1h avg) | 1,599 | peak 2,090 total |
| Active validators | 639 | 44 delinquent |
| Epoch 1117 | 69.97% complete | 129,715 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 148 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,598.7 average over the last 60 minutes; 1,145.5 in the latest sample.
- **Total TPS:** 1,598.7 average, 2,089.9 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 217.6 ms average (target 400 ms), worst 1-minute bucket 224.7 ms.
- **Block height:** 460,848,098 at absolute slot 482,846,285.
- **Epoch 1117:** slot 302,285 of 432,000 (69.97% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.508% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 203 ms |
| `solana-rpc.publicnode.com` | yes | 109 ms |
| `api.mainnet.solana.com` | yes | 115 ms |

## Validators & stake

- **639 active** validators, **44 delinquent** (6.44% by count, 0.012% by stake).
- **Total stake:** 413,133,586 SOL ($22.84B); stake rate 64.61% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.14% and top 33 hold 46.26% of active stake.
- **Commission:** median 5.0%, mean 13.69%; 205 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,516,919 | 3.998% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,375,158 | 3.964% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,059,286 | 2.677% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,366,289 | 2.509% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,980,527 | 2.416% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,151,826 | 2.215% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,907,483 | 2.156% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,073,209 | 1.954% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,932,691 | 1.678% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,498,498 | 1.573% | 5% |

## Economics

- **SOL:** $55.28 (+0.32% 24h, -5.32% 7d, -25.48% 30d). Market cap $32.93B, 24h volume $2.27B (6.90% of cap). Price source: `coingecko`.
- **TVL:** $3.96B across 367 protocols - rank #2 of 427 chains, 6.73% of all tracked chain TVL. -2.32% over 7d, -58.4% from its ATH.
- **Stablecoins:** $13.10B circulating on Solana (-0.87% 7d) - $3.31 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.08B in 24h, $6.16B over 7d across 156 venues. Volume/TVL turnover 0.273x per day.
- **REV (chain fees):** $6.22M in 24h, $210.62M over 30d. Retained chain revenue $2.46M (39.5% of fees). Annualised fees are 6.90% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,652,263 SOL circulating of 639,435,191 total (93.15%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $879.58M | -1.4% | -0.8% |
| 2 | Kamino Lend | Lending | $864.97M | +2.0% | -5.7% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $716.69M | +2.1% | -6.0% |
| 4 | Raydium AMM | Dexs | $642.09M | +3.0% | -2.0% |
| 5 | Jito Liquid Staking | Liquid Staking | $549.77M | -0.1% | -5.9% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $516.08M | +1.4% | +1.1% |
| 7 | Binance Staked SOL | Liquid Staking | $486.84M | +2.5% | -6.4% |
| 8 | Sentora Curator | Risk Curators | $355.67M | +0.2% | +1.0% |
| 9 | CCIP | Bridge | $308.84M | +0.5% | +5.2% |
| 10 | Jupiter Staked SOL | Liquid Staking | $271.61M | +3.5% | -2.4% |
| 11 | Huma | RWA | $246.95M | +0.2% | +2.4% |
| 12 | PumpSwap | Dexs | $203.80M | +30.5% | -0.6% |

The top five protocols hold 40.6% of Solana's tracked TVL. Summed across all 367 protocols the total is $8.99B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.0% · Lending 21.1% · Dexs 15.9% · Derivatives 6.4% · Risk Curators 5.3% · Bridge 5.1%

### Tokenised assets

$484.99M of tokenised real-world assets and equities are locked on Solana - 5.396% of chain TVL.

- Huma (RWA): $246.95M
- Solstice (Basis Trading): $185.11M
- Ethena USDtb (RWA): $30.25M
- BitFi Basis (Basis Trading): $10.15M
- Unitas USDu (Basis Trading): $6.34M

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

- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-18
- [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) - updated 2026-12-17
- [SIMD-0772: SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-17
- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-17
- [SIMD-0630: SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) - updated 2026-12-15
- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10
- [SIMD-0326: Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-09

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

### Change over 24h (vs run at 2026-12-17T03:42:23Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,601.02 | 1,598.73 | -0.14% |
| Average non-vote TPS | 1,601.02 | 1,598.73 | -0.14% |
| Average slot time (ms) | 214.50 | 217.60 | +1.45% |
| Active validators | 637.00 | 639.00 | +0.31% |
| Delinquent validators | 45.00 | 44.00 | -2.22% |
| Solana TVL | 3,843,453,102.00 | 3,961,557,491.00 | +3.07% |
| SOL price | 55.37 | 55.28 | -0.16% |
| Stablecoin supply | 13,087,142,193.00 | 13,102,038,549.00 | +0.11% |
| 24h DEX volume | 1,079,328,804.32 | 1,080,375,400.59 | +0.10% |
| 24h chain fees | 5,970,961.22 | 6,223,826.30 | +4.23% |

### Change over 7d (vs run at 2026-12-11T04:53:47Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,381.56 | 1,598.73 | +15.72% |
| Average non-vote TPS | 1,381.56 | 1,598.73 | +15.72% |
| Average slot time (ms) | 214.40 | 217.60 | +1.49% |
| Active validators | 637.00 | 639.00 | +0.31% |
| Delinquent validators | 41.00 | 44.00 | +7.32% |
| Solana TVL | 4,050,810,378.00 | 3,961,557,491.00 | -2.20% |
| SOL price | 57.89 | 55.28 | -4.51% |
| Stablecoin supply | 13,215,159,958.00 | 13,102,038,549.00 | -0.86% |
| 24h DEX volume | 1,160,867,844.45 | 1,080,375,400.59 | -6.93% |
| 24h chain fees | 5,881,355.81 | 6,223,826.30 | +5.82% |

### Change over 30d (vs run at 2026-11-17T15:00:27Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,920.75 | 1,598.73 | -16.77% |
| Average non-vote TPS | 1,920.75 | 1,598.73 | -16.77% |
| Average slot time (ms) | 215.30 | 217.60 | +1.07% |
| Active validators | 661.00 | 639.00 | -3.33% |
| Delinquent validators | 5.00 | 44.00 | +780.00% |
| Solana TVL | 4,802,561,637.00 | 3,961,557,491.00 | -17.51% |
| SOL price | 73.69 | 55.28 | -24.98% |
| Stablecoin supply | 14,334,215,667.00 | 13,102,038,549.00 | -8.60% |
| 24h DEX volume | 1,479,923,822.31 | 1,080,375,400.59 | -27.00% |
| 24h chain fees | 8,328,280.55 | 6,223,826.30 | -25.27% |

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
