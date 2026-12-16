# Solana Ecosystem Pulse

**Generated:** 2026-12-16T20:29:36Z · **Schema:** `1.0.0` · **Collection time:** 23.2s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $53.82 | -3.85% |
| Market cap | $32.05B | rank #7 |
| Total value locked | $3.80B | -3.21% |
| Stablecoin supply | $13.18B | -0.04% |
| DEX volume (24h) | $1.07B | +9.96% |
| Chain fees / REV (24h) | $5.86M | -0.53% |
| Non-vote TPS (1h avg) | 2,106 | peak 2,884 total |
| Active validators | 637 | 45 delinquent |
| Epoch 1116 | 52.19% complete | 206,528 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 143 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,106.4 average over the last 60 minutes; 2,148.7 in the latest sample.
- **Total TPS:** 2,106.4 average, 2,883.9 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 217.7 ms average (target 400 ms), worst 1-minute bucket 223.9 ms.
- **Block height:** 460,339,818 at absolute slot 482,337,472.
- **Epoch 1116:** slot 225,472 of 432,000 (52.19% complete).
- **Client:** agave `4.5.0`, feature set `1114245175`. Inflation 3.510% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 168 ms |
| `solana-rpc.publicnode.com` | yes | 147 ms |
| `api.mainnet.solana.com` | yes | 199 ms |

## Validators & stake

- **637 active** validators, **45 delinquent** (6.60% by count, 0.035% by stake).
- **Total stake:** 415,897,404 SOL ($22.38B); stake rate 65.05% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.96% and top 33 hold 46.34% of active stake.
- **Commission:** median 5.0%, mean 13.92%; 203 validators at 0% and 65 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,501,859 | 3.969% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,384,367 | 3.941% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,056,443 | 2.659% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,352,948 | 2.490% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,978,660 | 2.400% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,145,846 | 2.200% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,903,590 | 2.142% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,059,707 | 1.939% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,920,373 | 1.665% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,470,953 | 1.556% | 5% |

## Economics

- **SOL:** $53.82 (-3.85% 24h, -12.63% 7d, -24.69% 30d). Market cap $32.05B, 24h volume $2.20B (6.86% of cap). Price source: `coingecko`.
- **TVL:** $3.80B across 367 protocols - rank #2 of 427 chains, 6.75% of all tracked chain TVL. -8.97% over 7d, -61.9% from its ATH.
- **Stablecoins:** $13.18B circulating on Solana (-2.37% 7d) - $3.47 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.07B in 24h, $6.92B over 7d across 156 venues. Volume/TVL turnover 0.281x per day.
- **REV (chain fees):** $5.86M in 24h, $217.01M over 30d. Retained chain revenue $2.18M (37.3% of fees). Annualised fees are 6.67% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,596,272 SOL circulating of 639,375,040 total (93.15%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $865.25M | -3.3% | -1.8% |
| 2 | Kamino Lend | Lending | $838.78M | -3.9% | -16.0% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $677.60M | -5.8% | -27.7% |
| 4 | Raydium AMM | Dexs | $618.87M | -1.6% | -7.7% |
| 5 | Jito Liquid Staking | Liquid Staking | $535.85M | -4.9% | -10.7% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $498.26M | -2.9% | -3.7% |
| 7 | Binance Staked SOL | Liquid Staking | $462.01M | -5.8% | -12.9% |
| 8 | Sentora Curator | Risk Curators | $352.30M | +0.2% | -0.3% |
| 9 | CCIP | Bridge | $299.87M | +0.1% | +2.9% |
| 10 | Jupiter Staked SOL | Liquid Staking | $255.79M | -4.5% | -9.6% |
| 11 | Huma | RWA | $239.09M | -2.7% | -8.3% |
| 12 | Orca DEX | Dexs | $193.92M | -0.4% | -3.3% |

The top five protocols hold 40.9% of Solana's tracked TVL. Summed across all 367 protocols the total is $8.65B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 33.6% · Lending 21.4% · Dexs 15.4% · Derivatives 6.4% · Risk Curators 5.5% · Bridge 5.2%

### Tokenised assets

$476.84M of tokenised real-world assets and equities are locked on Solana - 5.512% of chain TVL.

- Huma (RWA): $239.09M
- Solstice (Basis Trading): $185.09M
- Ethena USDtb (RWA): $30.25M
- BitFi Basis (Basis Trading): $9.54M
- Unitas USDu (Basis Trading): $6.74M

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

- [SIMD-0759: SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-16
- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-16
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-16
- [SIMD-0630: SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) - updated 2026-12-15
- [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) - updated 2026-12-14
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

### Change over 24h (vs run at 2026-12-15T17:18:02Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,123.10 | 2,106.39 | -0.79% |
| Average non-vote TPS | 2,123.10 | 2,106.39 | -0.79% |
| Average slot time (ms) | 216.80 | 217.70 | +0.42% |
| Active validators | 636.00 | 637.00 | +0.16% |
| Delinquent validators | 46.00 | 45.00 | -2.17% |
| Solana TVL | 3,933,886,719.00 | 3,801,417,997.00 | -3.37% |
| SOL price | 55.50 | 53.82 | -3.03% |
| Stablecoin supply | 13,192,625,221.00 | 13,184,681,594.00 | -0.06% |
| 24h DEX volume | 972,037,112.11 | 1,068,802,513.00 | +9.95% |
| 24h chain fees | 5,889,308.94 | 5,858,433.76 | -0.52% |

### Change over 7d (vs run at 2026-12-09T19:31:42Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,251.77 | 2,106.39 | -6.46% |
| Average non-vote TPS | 2,251.77 | 2,106.39 | -6.46% |
| Average slot time (ms) | 214.40 | 217.70 | +1.54% |
| Active validators | 635.00 | 637.00 | +0.31% |
| Delinquent validators | 39.00 | 45.00 | +15.38% |
| Solana TVL | 4,360,488,373.00 | 3,801,417,997.00 | -12.82% |
| SOL price | 61.20 | 53.82 | -12.06% |
| Stablecoin supply | 13,505,003,113.00 | 13,184,681,594.00 | -2.37% |
| 24h DEX volume | 1,036,986,871.04 | 1,068,802,513.00 | +3.07% |
| 24h chain fees | 5,862,247.94 | 5,858,433.76 | -0.07% |

### Change over 30d (vs run at 2026-11-16T14:07:40Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,536.76 | 2,106.39 | +37.07% |
| Average non-vote TPS | 1,536.76 | 2,106.39 | +37.07% |
| Average slot time (ms) | 214.90 | 217.70 | +1.30% |
| Active validators | 662.00 | 637.00 | -3.78% |
| Delinquent validators | 37.00 | 45.00 | +21.62% |
| Solana TVL | 4,696,110,297.00 | 3,801,417,997.00 | -19.05% |
| SOL price | 70.75 | 53.82 | -23.93% |
| Stablecoin supply | 14,341,479,831.00 | 13,184,681,594.00 | -8.07% |
| 24h DEX volume | 1,352,559,060.09 | 1,068,802,513.00 | -20.98% |
| 24h chain fees | 7,199,120.53 | 5,858,433.76 | -18.62% |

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
