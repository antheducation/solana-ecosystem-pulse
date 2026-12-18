# Solana Ecosystem Pulse

**Generated:** 2026-12-18T16:59:22Z · **Schema:** `1.0.0` · **Collection time:** 23.4s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $56.96 | -1.05% |
| Market cap | $33.93B | rank #7 |
| Total value locked | $3.91B | +0.82% |
| Stablecoin supply | $13.10B | +0.08% |
| DEX volume (24h) | $1.07B | -7.21% |
| Chain fees / REV (24h) | $6.13M | +0.98% |
| Non-vote TPS (1h avg) | 2,107 | peak 2,662 total |
| Active validators | 639 | 45 delinquent |
| Epoch 1118 | 23.83% complete | 329,074 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 150 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,107.4 average over the last 60 minutes; 2,232.1 in the latest sample.
- **Total TPS:** 2,107.4 average, 2,662.4 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.9 ms average (target 400 ms), worst 1-minute bucket 223.9 ms.
- **Block height:** 461,080,671 at absolute slot 483,078,926.
- **Epoch 1118:** slot 102,926 of 432,000 (23.83% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.507% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 205 ms |
| `solana-rpc.publicnode.com` | yes | 88 ms |
| `api.mainnet.solana.com` | yes | 215 ms |

## Validators & stake

- **639 active** validators, **45 delinquent** (6.58% by count, 0.012% by stake).
- **Total stake:** 413,000,497 SOL ($23.52B); stake rate 64.58% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.15% and top 33 hold 46.29% of active stake.
- **Commission:** median 5.0%, mean 13.38%; 207 validators at 0% and 62 at 100%.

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

- **SOL:** $56.96 (-1.05% 24h, +0.18% 7d, -22.44% 30d). Market cap $33.93B, 24h volume $2.65B (7.80% of cap). Price source: `coingecko`.
- **TVL:** $3.91B across 367 protocols - rank #2 of 427 chains, 6.63% of all tracked chain TVL. -3.62% over 7d, -59.0% from its ATH.
- **Stablecoins:** $13.10B circulating on Solana (-0.87% 7d) - $3.35 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.07B in 24h, $6.77B over 7d across 157 venues. Volume/TVL turnover 0.273x per day.
- **REV (chain fees):** $6.13M in 24h, $212.40M over 30d. Retained chain revenue $2.44M (39.9% of fees). Annualised fees are 6.59% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,703,493 SOL circulating of 639,495,741 total (93.15%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $881.00M | -3.3% | -0.7% |
| 2 | Kamino Lend | Lending | $856.20M | -2.1% | -6.7% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $714.24M | -1.9% | -6.3% |
| 4 | Raydium AMM | Dexs | $629.69M | -2.9% | -3.9% |
| 5 | Jito Liquid Staking | Liquid Staking | $541.65M | -5.2% | -7.2% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $517.95M | -0.7% | +1.5% |
| 7 | Binance Staked SOL | Liquid Staking | $481.05M | -2.2% | -7.5% |
| 8 | Sentora Curator | Risk Curators | $354.51M | -0.3% | +0.6% |
| 9 | CCIP | Bridge | $310.26M | +0.5% | +5.7% |
| 10 | Jupiter Staked SOL | Liquid Staking | $273.30M | -1.0% | -1.8% |
| 11 | Huma | RWA | $248.68M | +0.8% | +3.1% |
| 12 | Orca DEX | Dexs | $189.92M | -2.9% | -4.1% |

The top five protocols hold 40.6% of Solana's tracked TVL. Summed across all 367 protocols the total is $8.92B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.0% · Lending 21.2% · Dexs 15.5% · Derivatives 6.5% · Risk Curators 5.3% · Bridge 5.2%

### Tokenised assets

$486.88M of tokenised real-world assets and equities are locked on Solana - 5.460% of chain TVL.

- Huma (RWA): $248.68M
- Solstice (Basis Trading): $185.09M
- Ethena USDtb (RWA): $30.26M
- BitFi Basis (Basis Trading): $10.09M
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

- [SIMD-0558: Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) - updated 2026-12-18
- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-18
- [SIMD-0772: SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-18
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-18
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

### Change over 24h (vs run at 2026-12-17T17:40:10Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,580.05 | 2,107.39 | -18.32% |
| Average non-vote TPS | 2,580.05 | 2,107.39 | -18.32% |
| Average slot time (ms) | 215.00 | 216.90 | +0.88% |
| Active validators | 638.00 | 639.00 | +0.16% |
| Delinquent validators | 45.00 | 45.00 | +0.00% |
| Solana TVL | 4,020,921,074.00 | 3,909,799,997.00 | -2.76% |
| SOL price | 58.19 | 56.96 | -2.11% |
| Stablecoin supply | 13,089,034,821.00 | 13,101,934,194.00 | +0.10% |
| 24h DEX volume | 1,135,754,118.76 | 1,067,253,908.59 | -6.03% |
| 24h chain fees | 6,019,063.05 | 6,127,127.30 | +1.80% |

### Change over 7d (vs run at 2026-12-11T22:33:12Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,374.61 | 2,107.39 | -11.25% |
| Average non-vote TPS | 2,374.61 | 2,107.39 | -11.25% |
| Average slot time (ms) | 215.00 | 216.90 | +0.88% |
| Active validators | 636.00 | 639.00 | +0.47% |
| Delinquent validators | 42.00 | 45.00 | +7.14% |
| Solana TVL | 3,994,285,353.00 | 3,909,799,997.00 | -2.12% |
| SOL price | 57.11 | 56.96 | -0.26% |
| Stablecoin supply | 13,216,482,367.00 | 13,101,934,194.00 | -0.87% |
| 24h DEX volume | 1,106,304,857.45 | 1,067,253,908.59 | -3.53% |
| 24h chain fees | 5,951,103.74 | 6,127,127.30 | +2.96% |

### Change over 30d (vs run at 2026-11-18T23:39:14Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,148.25 | 2,107.39 | -1.90% |
| Average non-vote TPS | 2,148.25 | 2,107.39 | -1.90% |
| Average slot time (ms) | 215.30 | 216.90 | +0.74% |
| Active validators | 660.00 | 639.00 | -3.18% |
| Delinquent validators | 25.00 | 45.00 | +80.00% |
| Solana TVL | 4,729,553,664.00 | 3,909,799,997.00 | -17.33% |
| SOL price | 73.41 | 56.96 | -22.41% |
| Stablecoin supply | 13,976,223,818.00 | 13,101,934,194.00 | -6.26% |
| 24h DEX volume | 1,509,645,641.17 | 1,067,253,908.59 | -29.30% |
| 24h chain fees | 8,200,783.62 | 6,127,127.30 | -25.29% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 23.4s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
