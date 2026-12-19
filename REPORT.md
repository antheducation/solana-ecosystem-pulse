# Solana Ecosystem Pulse

**Generated:** 2026-12-19T16:08:49Z · **Schema:** `1.0.0` · **Collection time:** 17.3s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $60.19 | +7.49% |
| Market cap | $35.86B | rank #7 |
| Total value locked | $4.11B | +4.54% |
| Stablecoin supply | $12.98B | -0.96% |
| DEX volume (24h) | $1.01B | -4.94% |
| Chain fees / REV (24h) | $6.47M | +4.79% |
| Non-vote TPS (1h avg) | 1,542 | peak 2,212 total |
| Active validators | 637 | 48 delinquent |
| Epoch 1119 | 12.77% complete | 376,818 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 153 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,541.9 average over the last 60 minutes; 1,351.6 in the latest sample.
- **Total TPS:** 1,541.9 average, 2,211.5 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.4 ms average (target 400 ms), worst 1-minute bucket 223.9 ms.
- **Block height:** 461,464,866 at absolute slot 483,463,182.
- **Epoch 1119:** slot 55,182 of 432,000 (12.77% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.505% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 69 ms |
| `solana-rpc.publicnode.com` | yes | 246 ms |
| `api.mainnet.solana.com` | yes | 89 ms |

## Validators & stake

- **637 active** validators, **48 delinquent** (7.01% by count, 0.099% by stake).
- **Total stake:** 413,653,595 SOL ($24.90B); stake rate 64.68% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.21% and top 33 hold 46.34% of active stake.
- **Commission:** median 5.0%, mean 13.43%; 206 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,686,477 | 4.038% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,304,189 | 3.945% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,059,335 | 2.676% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,399,083 | 2.516% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,986,324 | 2.417% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,211,726 | 2.229% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,952,954 | 2.167% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,085,031 | 1.956% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,934,484 | 1.678% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,542,894 | 1.583% | 5% |

## Economics

- **SOL:** $60.19 (+7.49% 24h, +3.83% 7d, -18.15% 30d). Market cap $35.86B, 24h volume $3.21B (8.95% of cap). Price source: `coingecko`.
- **TVL:** $4.11B across 366 protocols - rank #2 of 427 chains, 6.75% of all tracked chain TVL. +2.19% over 7d, -56.5% from its ATH.
- **Stablecoins:** $12.98B circulating on Solana (-2.44% 7d) - $3.16 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.01B in 24h, $6.67B over 7d across 159 venues. Volume/TVL turnover 0.247x per day.
- **REV (chain fees):** $6.47M in 24h, $205.04M over 30d. Retained chain revenue $2.56M (39.6% of fees). Annualised fees are 6.59% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,758,434 SOL circulating of 639,556,197 total (93.15%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $921.56M | +4.6% | +4.0% |
| 2 | Kamino Lend | Lending | $874.51M | +2.2% | -3.9% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $779.16M | +9.3% | +3.8% |
| 4 | Raydium AMM | Dexs | $677.25M | +7.5% | +3.9% |
| 5 | Jito Liquid Staking | Liquid Staking | $587.12M | +8.4% | +2.4% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $546.51M | +6.1% | +7.4% |
| 7 | Binance Staked SOL | Liquid Staking | $517.31M | +7.4% | +0.6% |
| 8 | Sentora Curator | Risk Curators | $357.04M | +0.7% | +1.1% |
| 9 | CCIP | Bridge | $310.58M | +0.1% | +4.9% |
| 10 | Jupiter Staked SOL | Liquid Staking | $292.39M | +7.0% | +6.2% |
| 11 | Huma | RWA | $249.12M | +0.2% | +1.9% |
| 12 | PumpSwap | Dexs | $217.06M | +25.2% | +7.1% |

The top five protocols hold 40.8% of Solana's tracked TVL. Summed across all 366 protocols the total is $9.41B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.9% · Lending 20.8% · Dexs 15.9% · Derivatives 6.4% · Risk Curators 5.1% · Bridge 5.0%

### Tokenised assets

$487.90M of tokenised real-world assets and equities are locked on Solana - 5.185% of chain TVL.

- Huma (RWA): $249.12M
- Solstice (Basis Trading): $185.12M
- Ethena USDtb (RWA): $30.27M
- BitFi Basis (Basis Trading): $10.58M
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

- [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) - updated 2026-12-19
- [SIMD-0759: Revert "SIMD-0759: Typed Transaction Signers (#759)"](https://github.com/solana-foundation/solana-improvement-documents/pull/778) - updated 2026-12-19
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-18
- [SIMD-0772: SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-18
- [SIMD-0558: Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) - updated 2026-12-18
- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-18
- [SIMD-0630: SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) - updated 2026-12-15
- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12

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

### Change over 24h (vs run at 2026-12-18T16:59:22Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,107.39 | 1,541.87 | -26.84% |
| Average non-vote TPS | 2,107.39 | 1,541.87 | -26.84% |
| Average slot time (ms) | 216.90 | 216.40 | -0.23% |
| Active validators | 639.00 | 637.00 | -0.31% |
| Delinquent validators | 45.00 | 48.00 | +6.67% |
| Solana TVL | 3,909,799,997.00 | 4,113,257,173.00 | +5.20% |
| SOL price | 56.96 | 60.19 | +5.67% |
| Stablecoin supply | 13,101,934,194.00 | 12,977,614,411.00 | -0.95% |
| 24h DEX volume | 1,067,253,908.59 | 1,014,526,170.67 | -4.94% |
| 24h chain fees | 6,127,127.30 | 6,474,127.79 | +5.66% |

### Change over 7d (vs run at 2026-12-12T12:42:25Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,015.41 | 1,541.87 | +51.85% |
| Average non-vote TPS | 1,015.41 | 1,541.87 | +51.85% |
| Average slot time (ms) | 214.60 | 216.40 | +0.84% |
| Active validators | 637.00 | 637.00 | +0.00% |
| Delinquent validators | 44.00 | 48.00 | +9.09% |
| Solana TVL | 4,038,236,666.00 | 4,113,257,173.00 | +1.86% |
| SOL price | 57.79 | 60.19 | +4.15% |
| Stablecoin supply | 13,301,740,707.00 | 12,977,614,411.00 | -2.44% |
| 24h DEX volume | 1,107,680,175.98 | 1,014,526,170.67 | -8.41% |
| 24h chain fees | 9,154,231.34 | 6,474,127.79 | -29.28% |

### Change over 30d (vs run at 2026-11-19T23:57:50Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,928.85 | 1,541.87 | -20.06% |
| Average non-vote TPS | 1,928.85 | 1,541.87 | -20.06% |
| Average slot time (ms) | 215.70 | 216.40 | +0.32% |
| Active validators | 659.00 | 637.00 | -3.34% |
| Delinquent validators | 26.00 | 48.00 | +84.62% |
| Solana TVL | 4,721,393,649.00 | 4,113,257,173.00 | -12.88% |
| SOL price | 73.08 | 60.19 | -17.64% |
| Stablecoin supply | 13,055,005,144.00 | 12,977,614,411.00 | -0.59% |
| 24h DEX volume | 1,815,395,819.31 | 1,014,526,170.67 | -44.12% |
| 24h chain fees | 10,954,885.63 | 6,474,127.79 | -40.90% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 17.2s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
