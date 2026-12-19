# Solana Ecosystem Pulse

**Generated:** 2026-12-19T20:39:02Z · **Schema:** `1.0.0` · **Collection time:** 17.3s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.84 | +4.23% |
| Market cap | $35.64B | rank #7 |
| Total value locked | $4.09B | +3.91% |
| Stablecoin supply | $12.98B | -0.96% |
| DEX volume (24h) | $1.01B | -4.94% |
| Chain fees / REV (24h) | $6.47M | +4.79% |
| Non-vote TPS (1h avg) | 1,724 | peak 2,312 total |
| Active validators | 637 | 48 delinquent |
| Epoch 1119 | 30.10% complete | 301,966 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 153 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,723.7 average over the last 60 minutes; 1,485.0 in the latest sample.
- **Total TPS:** 1,723.7 average, 2,312.0 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.9 ms average (target 400 ms), worst 1-minute bucket 221.4 ms.
- **Block height:** 461,539,695 at absolute slot 483,538,034.
- **Epoch 1119:** slot 130,034 of 432,000 (30.10% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.505% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 93 ms |
| `solana-rpc.publicnode.com` | yes | 30 ms |
| `api.mainnet.solana.com` | yes | 65 ms |

## Validators & stake

- **637 active** validators, **48 delinquent** (7.01% by count, 0.099% by stake).
- **Total stake:** 413,653,595 SOL ($24.75B); stake rate 64.68% of total supply.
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

- **SOL:** $59.84 (+4.23% 24h, +3.81% 7d, -18.54% 30d). Market cap $35.64B, 24h volume $2.77B (7.78% of cap). Price source: `coingecko`.
- **TVL:** $4.09B across 365 protocols - rank #2 of 427 chains, 6.75% of all tracked chain TVL. +1.57% over 7d, -56.8% from its ATH.
- **Stablecoins:** $12.98B circulating on Solana (-2.44% 7d) - $3.17 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.01B in 24h, $6.67B over 7d across 159 venues. Volume/TVL turnover 0.248x per day.
- **REV (chain fees):** $6.47M in 24h, $205.04M over 30d. Retained chain revenue $2.56M (39.6% of fees). Annualised fees are 6.63% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,758,361 SOL circulating of 639,556,124 total (93.15%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $912.85M | +1.8% | +3.0% |
| 2 | Kamino Lend | Lending | $870.86M | +1.6% | -4.3% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $773.34M | +3.7% | +3.0% |
| 4 | Raydium AMM | Dexs | $677.41M | +4.5% | +4.0% |
| 5 | Jito Liquid Staking | Liquid Staking | $580.78M | +3.3% | +1.3% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $542.17M | +2.5% | +6.5% |
| 7 | Binance Staked SOL | Liquid Staking | $513.49M | +3.4% | -0.1% |
| 8 | Sentora Curator | Risk Curators | $356.90M | -0.0% | +1.1% |
| 9 | CCIP | Bridge | $310.59M | +0.1% | +4.9% |
| 10 | Jupiter Staked SOL | Liquid Staking | $289.16M | +2.8% | +5.0% |
| 11 | Huma | RWA | $249.12M | +0.2% | +1.9% |
| 12 | PumpSwap | Dexs | $214.63M | +21.6% | +5.9% |

The top five protocols hold 40.8% of Solana's tracked TVL. Summed across all 365 protocols the total is $9.35B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.8% · Lending 20.8% · Dexs 15.9% · Derivatives 6.4% · Risk Curators 5.1% · Bridge 5.0%

### Tokenised assets

$487.88M of tokenised real-world assets and equities are locked on Solana - 5.216% of chain TVL.

- Huma (RWA): $249.12M
- Solstice (Basis Trading): $185.13M
- Ethena USDtb (RWA): $30.27M
- BitFi Basis (Basis Trading): $10.53M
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

### Change over 24h (vs run at 2026-12-18T21:22:21Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,000.08 | 1,723.71 | -13.82% |
| Average non-vote TPS | 2,000.08 | 1,723.71 | -13.82% |
| Average slot time (ms) | 217.00 | 216.90 | -0.05% |
| Active validators | 640.00 | 637.00 | -0.47% |
| Delinquent validators | 44.00 | 48.00 | +9.09% |
| Solana TVL | 3,960,158,476.00 | 4,090,368,564.00 | +3.29% |
| SOL price | 57.13 | 59.84 | +4.74% |
| Stablecoin supply | 13,102,337,166.00 | 12,977,495,768.00 | -0.95% |
| 24h DEX volume | 1,067,263,875.59 | 1,014,526,170.67 | -4.94% |
| 24h chain fees | 6,127,752.33 | 6,474,127.79 | +5.65% |

### Change over 7d (vs run at 2026-12-12T12:42:25Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,015.41 | 1,723.71 | +69.76% |
| Average non-vote TPS | 1,015.41 | 1,723.71 | +69.76% |
| Average slot time (ms) | 214.60 | 216.90 | +1.07% |
| Active validators | 637.00 | 637.00 | +0.00% |
| Delinquent validators | 44.00 | 48.00 | +9.09% |
| Solana TVL | 4,038,236,666.00 | 4,090,368,564.00 | +1.29% |
| SOL price | 57.79 | 59.84 | +3.55% |
| Stablecoin supply | 13,301,740,707.00 | 12,977,495,768.00 | -2.44% |
| 24h DEX volume | 1,107,680,175.98 | 1,014,526,170.67 | -8.41% |
| 24h chain fees | 9,154,231.34 | 6,474,127.79 | -29.28% |

### Change over 30d (vs run at 2026-11-19T23:57:50Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,928.85 | 1,723.71 | -10.64% |
| Average non-vote TPS | 1,928.85 | 1,723.71 | -10.64% |
| Average slot time (ms) | 215.70 | 216.90 | +0.56% |
| Active validators | 659.00 | 637.00 | -3.34% |
| Delinquent validators | 26.00 | 48.00 | +84.62% |
| Solana TVL | 4,721,393,649.00 | 4,090,368,564.00 | -13.37% |
| SOL price | 73.08 | 59.84 | -18.12% |
| Stablecoin supply | 13,055,005,144.00 | 12,977,495,768.00 | -0.59% |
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
