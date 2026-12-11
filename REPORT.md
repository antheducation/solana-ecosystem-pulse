# Solana Ecosystem Pulse

**Generated:** 2026-12-11T22:33:12Z · **Schema:** `1.0.0` · **Collection time:** 16.0s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $57.11 | -3.10% |
| Market cap | $33.94B | rank #7 |
| Total value locked | $3.99B | -6.80% |
| Stablecoin supply | $13.22B | -3.63% |
| DEX volume (24h) | $1.11B | -16.06% |
| Chain fees / REV (24h) | $5.95M | -4.84% |
| Non-vote TPS (1h avg) | 2,375 | peak 3,705 total |
| Active validators | 636 | 42 delinquent |
| Epoch 1111 | 97.05% complete | 12,727 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 142 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 3 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Solana TVL moved sharply (down 6.8% in 24h) | Solana TVL changed -6.8% over the last day, past the 6% alert band. | `threshold` |
| [WARNING] | Stablecoin supply moved sharply (down 3.6% in 24h) | Stablecoin supply changed -3.6% over the last day, past the 3% alert band. | `threshold` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,374.6 average over the last 60 minutes; 1,929.2 in the latest sample.
- **Total TPS:** 2,374.6 average, 3,704.9 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 215.0 ms average (target 400 ms), worst 1-minute bucket 220.6 ms.
- **Block height:** 458,378,743 at absolute slot 480,371,273.
- **Epoch 1111:** slot 419,273 of 432,000 (97.05% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.518% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 104 ms |
| `solana-rpc.publicnode.com` | yes | 48 ms |
| `api.mainnet.solana.com` | yes | 75 ms |

## Validators & stake

- **636 active** validators, **42 delinquent** (6.19% by count, 0.020% by stake).
- **Total stake:** 412,165,877 SOL ($23.54B); stake rate 64.49% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.11% and top 33 hold 46.32% of active stake.
- **Commission:** median 5.0%, mean 13.56%; 206 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,336,394 | 3.964% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,316,860 | 3.960% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,404,734 | 2.768% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,173,284 | 2.469% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,966,167 | 2.418% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 8,978,085 | 2.179% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,949,201 | 2.172% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,984,247 | 1.938% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,909,490 | 1.677% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,449,307 | 1.565% | 5% |

## Economics

- **SOL:** $57.11 (-3.10% 24h, -5.80% 7d, -32.40% 30d). Market cap $33.94B, 24h volume $3.26B (9.60% of cap). Price source: `coingecko`.
- **TVL:** $3.99B across 359 protocols - rank #2 of 426 chains, 6.78% of all tracked chain TVL. -11.65% over 7d, -61.9% from its ATH.
- **Stablecoins:** $13.22B circulating on Solana (+8.56% 7d) - $3.31 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.11B in 24h, $10.69B over 7d across 154 venues. Volume/TVL turnover 0.277x per day.
- **REV (chain fees):** $5.95M in 24h, $227.59M over 30d. Retained chain revenue $2.36M (39.7% of fees). Annualised fees are 6.40% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 594,180,515 SOL circulating of 639,073,347 total (92.98%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $904.25M | -2.2% | -16.2% |
| 2 | Jupiter Lend | Lending | $878.35M | -1.1% | -6.5% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $737.91M | -3.7% | -37.7% |
| 4 | Raydium AMM | Dexs | $637.98M | -4.0% | -14.2% |
| 5 | Jito Liquid Staking | Liquid Staking | $569.13M | -3.8% | -18.2% |
| 6 | Binance Staked SOL | Liquid Staking | $505.44M | -4.1% | -22.5% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $503.62M | -2.2% | -10.7% |
| 8 | Sentora Curator | Risk Curators | $353.16M | +0.2% | -0.8% |
| 9 | CCIP | Bridge | $294.59M | +0.7% | -2.8% |
| 10 | Jupiter Staked SOL | Liquid Staking | $268.37M | -4.9% | -28.9% |
| 11 | Huma | RWA | $242.71M | +0.5% | -11.9% |
| 12 | Orca DEX | Dexs | $198.47M | -0.2% | -11.1% |

The top five protocols hold 41.1% of Solana's tracked TVL. Summed across all 359 protocols the total is $9.07B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.5% · Lending 21.4% · Dexs 15.7% · Derivatives 6.2% · Risk Curators 5.3% · Bridge 4.9%

### Tokenised assets

$452.53M of tokenised real-world assets and equities are locked on Solana - 4.988% of chain TVL.

- Huma (RWA): $242.71M
- Solstice (Basis Trading): $185.41M
- BitFi Basis (Basis Trading): $10.46M
- Unitas USDu (Basis Trading): $6.73M
- Mansory (RWA): $2.18M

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

- [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) - updated 2026-12-11
- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-11
- [SIMD-0759: SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-11
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10
- [SIMD-0326: Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-09
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-09
- [SIMD-0568: SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) - updated 2026-12-08
- [SIMD-0714: SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02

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

### Change over 24h (vs run at 2026-12-11T04:53:47Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,381.56 | 2,374.61 | +71.88% |
| Average non-vote TPS | 1,381.56 | 2,374.61 | +71.88% |
| Average slot time (ms) | 214.40 | 215.00 | +0.28% |
| Active validators | 637.00 | 636.00 | -0.16% |
| Delinquent validators | 41.00 | 42.00 | +2.44% |
| Solana TVL | 4,050,810,378.00 | 3,994,285,353.00 | -1.40% |
| SOL price | 57.89 | 57.11 | -1.35% |
| Stablecoin supply | 13,215,159,958.00 | 13,216,482,367.00 | +0.01% |
| 24h DEX volume | 1,160,867,844.45 | 1,106,304,857.45 | -4.70% |
| 24h chain fees | 5,881,355.81 | 5,951,103.74 | +1.19% |

### Change over 7d (vs run at 2026-12-04T19:58:39Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,414.23 | 2,374.61 | -1.64% |
| Average non-vote TPS | 2,414.23 | 2,374.61 | -1.64% |
| Average slot time (ms) | 215.60 | 215.00 | -0.28% |
| Active validators | 637.00 | 636.00 | -0.16% |
| Delinquent validators | 36.00 | 42.00 | +16.67% |
| Solana TVL | 4,259,973,429.00 | 3,994,285,353.00 | -6.24% |
| SOL price | 62.25 | 57.11 | -8.26% |
| Stablecoin supply | 12,173,660,054.00 | 13,216,482,367.00 | +8.57% |
| 24h DEX volume | 2,532,778,955.67 | 1,106,304,857.45 | -56.32% |
| 24h chain fees | 10,718,480.96 | 5,951,103.74 | -44.48% |

### Change over 30d (vs run at 2026-11-11T23:46:14Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,538.44 | 2,374.61 | -6.45% |
| Average non-vote TPS | 2,538.44 | 2,374.61 | -6.45% |
| Average slot time (ms) | 215.30 | 215.00 | -0.14% |
| Active validators | 661.00 | 636.00 | -3.78% |
| Delinquent validators | 37.00 | 42.00 | +13.51% |
| Solana TVL | 5,112,344,922.00 | 3,994,285,353.00 | -21.87% |
| SOL price | 82.86 | 57.11 | -31.08% |
| Stablecoin supply | 14,299,520,719.00 | 13,216,482,367.00 | -7.57% |
| 24h DEX volume | 1,342,063,202.34 | 1,106,304,857.45 | -17.57% |
| 24h chain fees | 8,413,550.31 | 5,951,103.74 | -29.27% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 15.9s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
