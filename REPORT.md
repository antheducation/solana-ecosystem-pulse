# Solana Ecosystem Pulse

**Generated:** 2026-12-18T11:41:37Z · **Schema:** `1.0.0` · **Collection time:** 17.8s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $55.30 | -2.71% |
| Market cap | $32.94B | rank #7 |
| Total value locked | $3.90B | +0.49% |
| Stablecoin supply | $13.10B | +0.08% |
| DEX volume (24h) | $1.05B | -7.13% |
| Chain fees / REV (24h) | $6.10M | +1.42% |
| Non-vote TPS (1h avg) | 1,339 | peak 1,815 total |
| Active validators | 640 | 44 delinquent |
| Epoch 1118 | 3.50% complete | 416,887 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 149 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,339; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,338.6 average over the last 60 minutes; 1,484.7 in the latest sample.
- **Total TPS:** 1,338.6 average, 1,814.6 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 217.2 ms average (target 400 ms), worst 1-minute bucket 222.2 ms.
- **Block height:** 460,992,886 at absolute slot 482,991,113.
- **Epoch 1118:** slot 15,113 of 432,000 (3.50% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.507% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 100 ms |
| `solana-rpc.publicnode.com` | yes | 394 ms |
| `api.mainnet.solana.com` | yes | 105 ms |

## Validators & stake

- **640 active** validators, **44 delinquent** (6.43% by count, 0.012% by stake).
- **Total stake:** 413,000,497 SOL ($22.84B); stake rate 64.58% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.15% and top 33 hold 46.29% of active stake.
- **Commission:** median 5.0%, mean 13.51%; 207 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,545,408 | 4.007% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,296,380 | 3.946% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,045,708 | 2.675% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,323,790 | 2.500% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,984,767 | 2.418% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,219,285 | 2.233% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,921,892 | 2.161% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,082,196 | 1.957% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,932,650 | 1.679% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,523,885 | 1.580% | 5% |

## Economics

- **SOL:** $55.30 (-2.71% 24h, -3.56% 7d, -25.92% 30d). Market cap $32.94B, 24h volume $2.30B (6.98% of cap). Price source: `coingecko`.
- **TVL:** $3.90B across 367 protocols - rank #2 of 427 chains, 6.68% of all tracked chain TVL. -3.94% over 7d, -59.1% from its ATH.
- **Stablecoins:** $13.10B circulating on Solana (-0.86% 7d) - $3.36 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.05B in 24h, $6.69B over 7d across 156 venues. Volume/TVL turnover 0.271x per day.
- **REV (chain fees):** $6.10M in 24h, $211.96M over 30d. Retained chain revenue $2.44M (40.0% of fees). Annualised fees are 6.76% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,707,473 SOL circulating of 639,495,834 total (93.15%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $872.22M | -3.4% | -1.7% |
| 2 | Kamino Lend | Lending | $858.01M | +0.3% | -6.5% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $700.14M | -2.2% | -8.1% |
| 4 | Raydium AMM | Dexs | $635.80M | -1.2% | -3.0% |
| 5 | Jito Liquid Staking | Liquid Staking | $533.58M | -5.6% | -8.6% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $507.21M | -1.5% | -0.6% |
| 7 | Binance Staked SOL | Liquid Staking | $472.02M | -2.4% | -9.3% |
| 8 | Sentora Curator | Risk Curators | $354.58M | -0.3% | +0.7% |
| 9 | CCIP | Bridge | $308.87M | +0.5% | +5.2% |
| 10 | Jupiter Staked SOL | Liquid Staking | $267.24M | -1.6% | -4.0% |
| 11 | Huma | RWA | $247.95M | +0.4% | +2.8% |
| 12 | Orca DEX | Dexs | $192.18M | -3.4% | -3.0% |

The top five protocols hold 40.7% of Solana's tracked TVL. Summed across all 367 protocols the total is $8.84B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 33.7% · Lending 21.3% · Dexs 15.7% · Derivatives 6.4% · Risk Curators 5.4% · Bridge 5.2%

### Tokenised assets

$485.74M of tokenised real-world assets and equities are locked on Solana - 5.496% of chain TVL.

- Huma (RWA): $247.95M
- Solstice (Basis Trading): $185.13M
- Ethena USDtb (RWA): $30.26M
- BitFi Basis (Basis Trading): $9.92M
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

### Change over 24h (vs run at 2026-12-17T11:59:18Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,587.13 | 1,338.56 | -15.66% |
| Average non-vote TPS | 1,587.13 | 1,338.56 | -15.66% |
| Average slot time (ms) | 215.00 | 217.20 | +1.02% |
| Active validators | 638.00 | 640.00 | +0.31% |
| Delinquent validators | 45.00 | 44.00 | -2.22% |
| Solana TVL | 3,967,651,787.00 | 3,897,071,996.00 | -1.78% |
| SOL price | 57.03 | 55.30 | -3.03% |
| Stablecoin supply | 13,087,762,688.00 | 13,102,421,106.00 | +0.11% |
| 24h DEX volume | 1,135,754,118.76 | 1,054,907,174.59 | -7.12% |
| 24h chain fees | 6,013,922.05 | 6,104,385.30 | +1.50% |

### Change over 7d (vs run at 2026-12-11T04:53:47Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,381.56 | 1,338.56 | -3.11% |
| Average non-vote TPS | 1,381.56 | 1,338.56 | -3.11% |
| Average slot time (ms) | 214.40 | 217.20 | +1.31% |
| Active validators | 637.00 | 640.00 | +0.47% |
| Delinquent validators | 41.00 | 44.00 | +7.32% |
| Solana TVL | 4,050,810,378.00 | 3,897,071,996.00 | -3.80% |
| SOL price | 57.89 | 55.30 | -4.47% |
| Stablecoin supply | 13,215,159,958.00 | 13,102,421,106.00 | -0.85% |
| 24h DEX volume | 1,160,867,844.45 | 1,054,907,174.59 | -9.13% |
| 24h chain fees | 5,881,355.81 | 6,104,385.30 | +3.79% |

### Change over 30d (vs run at 2026-11-18T23:39:14Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,148.25 | 1,338.56 | -37.69% |
| Average non-vote TPS | 2,148.25 | 1,338.56 | -37.69% |
| Average slot time (ms) | 215.30 | 217.20 | +0.88% |
| Active validators | 660.00 | 640.00 | -3.03% |
| Delinquent validators | 25.00 | 44.00 | +76.00% |
| Solana TVL | 4,729,553,664.00 | 3,897,071,996.00 | -17.60% |
| SOL price | 73.41 | 55.30 | -24.67% |
| Stablecoin supply | 13,976,223,818.00 | 13,102,421,106.00 | -6.25% |
| 24h DEX volume | 1,509,645,641.17 | 1,054,907,174.59 | -30.12% |
| 24h chain fees | 8,200,783.62 | 6,104,385.30 | -25.56% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 17.8s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
