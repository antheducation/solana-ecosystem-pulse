# Solana Ecosystem Pulse

**Generated:** 2026-12-14T23:42:36Z · **Schema:** `1.0.0` · **Collection time:** 22.8s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $55.59 | -3.23% |
| Market cap | $33.04B | rank #7 |
| Total value locked | $3.98B | -1.26% |
| Stablecoin supply | $13.36B | +0.09% |
| DEX volume (24h) | $663.93M | -2.95% |
| Chain fees / REV (24h) | $5.00M | +0.28% |
| Non-vote TPS (1h avg) | 2,132 | peak 3,047 total |
| Active validators | 635 | 47 delinquent |
| Epoch 1114 | 80.50% complete | 84,227 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 141 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 2 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Delinquent validators is above its recent norm | Current 47.00 sits 3.1 sigma above the median of the last 141 runs (15.00, +213.3%). | `zscore` |

## Network performance

- **Non-vote (user) TPS:** 2,131.6 average over the last 60 minutes; 2,040.3 in the latest sample.
- **Total TPS:** 2,131.6 average, 3,047.3 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 217.1 ms average (target 400 ms), worst 1-minute bucket 223.0 ms.
- **Block height:** 459,598,875 at absolute slot 481,595,773.
- **Epoch 1114:** slot 347,773 of 432,000 (80.50% complete).
- **Client:** agave `4.5.0`, feature set `1114245175`. Inflation 3.513% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 225 ms |
| `solana-rpc.publicnode.com` | yes | 135 ms |
| `api.mainnet.solana.com` | yes | 227 ms |

## Validators & stake

- **635 active** validators, **47 delinquent** (6.89% by count, 0.246% by stake).
- **Total stake:** 414,590,813 SOL ($23.05B); stake rate 64.86% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.02% and top 33 hold 46.31% of active stake.
- **Commission:** median 5.0%, mean 13.73%; 204 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,457,490 | 3.979% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,351,297 | 3.954% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,114,374 | 2.687% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,289,150 | 2.488% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,972,248 | 2.411% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 8,979,716 | 2.171% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,868,352 | 2.144% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,055,889 | 1.948% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,913,854 | 1.672% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,471,853 | 1.565% | 5% |

## Economics

- **SOL:** $55.59 (-3.23% 24h, -6.09% 7d, -19.54% 30d). Market cap $33.04B, 24h volume $2.29B (6.92% of cap). Price source: `coingecko`.
- **TVL:** $3.98B across 362 protocols - rank #2 of 426 chains, 6.86% of all tracked chain TVL. -5.44% over 7d, -62.0% from its ATH.
- **Stablecoins:** $13.36B circulating on Solana (+7.25% 7d) - $3.36 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $663.93M in 24h, $7.35B over 7d across 154 venues. Volume/TVL turnover 0.167x per day.
- **REV (chain fees):** $5.00M in 24h, $219.52M over 30d. Retained chain revenue $1.88M (37.6% of fees). Annualised fees are 5.53% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 594,381,371 SOL circulating of 639,254,955 total (92.98%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $891.51M | -0.4% | +0.2% |
| 2 | Kamino Lend | Lending | $882.30M | -2.6% | -13.1% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $725.17M | -3.3% | -13.5% |
| 4 | Raydium AMM | Dexs | $641.67M | -1.7% | -5.5% |
| 5 | Jito Liquid Staking | Liquid Staking | $566.15M | -1.6% | -7.8% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $510.58M | -0.6% | -1.1% |
| 7 | Binance Staked SOL | Liquid Staking | $490.23M | -2.1% | -12.6% |
| 8 | Sentora Curator | Risk Curators | $352.01M | -0.0% | +1.2% |
| 9 | CCIP | Bridge | $298.38M | -0.6% | +3.9% |
| 10 | Jupiter Staked SOL | Liquid Staking | $263.29M | -4.4% | -8.8% |
| 11 | Huma | RWA | $246.43M | -0.3% | +8.2% |
| 12 | PumpSwap | Dexs | $200.13M | -2.5% | -3.5% |

The top five protocols hold 41.1% of Solana's tracked TVL. Summed across all 362 protocols the total is $9.01B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.1% · Lending 21.4% · Dexs 15.8% · Derivatives 6.3% · Risk Curators 5.3% · Bridge 5.0%

### Tokenised assets

$486.00M of tokenised real-world assets and equities are locked on Solana - 5.395% of chain TVL.

- Huma (RWA): $246.43M
- Solstice (Basis Trading): $185.08M
- Ethena USDtb (RWA): $30.25M
- BitFi Basis (Basis Trading): $10.14M
- Unitas USDu (Basis Trading): $6.74M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

### Validator client releases (Agave)

| Tag | Published | Channel |
|---|---|---|
| [v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | 2026-12-08 | stable |
| [v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | 2026-12-08 | pre-release |
| [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | 2026-11-27 | stable |
| [v4.4.2](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | 2026-11-27 | stable |
| [v4.5.0-rc.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) | 2026-11-25 | pre-release |

### Open SIMD proposals (live from the SIMD repository)

- [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) - updated 2026-12-14
- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-14
- [SIMD-0630: SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) - updated 2026-12-14
- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12
- [SIMD-0759: SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-12
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10
- [SIMD-0326: Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-09
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-09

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

### Change over 24h (vs run at 2026-12-14T02:46:01Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,492.01 | 2,131.57 | +42.87% |
| Average non-vote TPS | 1,492.01 | 2,131.57 | +42.87% |
| Average slot time (ms) | 214.70 | 217.10 | +1.12% |
| Active validators | 638.00 | 635.00 | -0.47% |
| Delinquent validators | 44.00 | 47.00 | +6.82% |
| Solana TVL | 4,037,778,832.00 | 3,976,330,795.00 | -1.52% |
| SOL price | 57.89 | 55.59 | -3.97% |
| Stablecoin supply | 13,359,267,777.00 | 13,359,628,497.00 | +0.00% |
| 24h DEX volume | 675,952,737.58 | 663,931,111.58 | -1.78% |
| 24h chain fees | 5,135,794.88 | 5,003,719.72 | -2.57% |

### Change over 7d (vs run at 2026-12-07T17:42:49Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,502.22 | 2,131.57 | -14.81% |
| Average non-vote TPS | 2,502.22 | 2,131.57 | -14.81% |
| Average slot time (ms) | 212.80 | 217.10 | +2.02% |
| Active validators | 637.00 | 635.00 | -0.31% |
| Delinquent validators | 37.00 | 47.00 | +27.03% |
| Solana TVL | 4,175,576,615.00 | 3,976,330,795.00 | -4.77% |
| SOL price | 59.90 | 55.59 | -7.20% |
| Stablecoin supply | 12,453,540,771.00 | 13,359,628,497.00 | +7.28% |
| 24h DEX volume | 1,201,280,813.45 | 663,931,111.58 | -44.73% |
| 24h chain fees | 5,807,283.01 | 5,003,719.72 | -13.84% |

### Change over 30d (vs run at 2026-11-14T21:44:56Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,639.46 | 2,131.57 | -19.24% |
| Average non-vote TPS | 2,639.46 | 2,131.57 | -19.24% |
| Average slot time (ms) | 215.80 | 217.10 | +0.60% |
| Active validators | 663.00 | 635.00 | -4.22% |
| Delinquent validators | 36.00 | 47.00 | +30.56% |
| Solana TVL | 4,728,855,740.00 | 3,976,330,795.00 | -15.91% |
| SOL price | 70.58 | 55.59 | -21.24% |
| Stablecoin supply | 14,226,361,055.00 | 13,359,628,497.00 | -6.09% |
| 24h DEX volume | 1,560,618,093.20 | 663,931,111.58 | -57.46% |
| 24h chain fees | 9,227,351.07 | 5,003,719.72 | -45.77% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 22.8s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
