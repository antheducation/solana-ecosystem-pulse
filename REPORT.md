# Solana Ecosystem Pulse

**Generated:** 2026-12-06T14:46:57Z · **Schema:** `1.0.0` · **Collection time:** 13.7s · **Sources OK:** 38/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $60.97 | +9.66% |
| Market cap | $36.16B | rank #7 |
| Total value locked | $4.13B | +3.77% |
| Stablecoin supply | $12.34B | -0.73% |
| DEX volume (24h) | $2.23B | -5.40% |
| Chain fees / REV (24h) | $6.81M | -21.15% |
| Non-vote TPS (1h avg) | 1,806 | peak 2,469 total |
| Active validators | 639 | 35 delinquent |
| Epoch 1106 | 99.20% complete | 3,459 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 138 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 3 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | SOL price moved sharply (up 9.7% in 24h) | SOL price changed +9.7% over the last day, past the 8% alert band. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 12,335,075,762.00 sits 4.1 sigma below the median of the last 138 runs (15,964,734,473.50, -22.7%). | `zscore` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,805.7 average over the last 60 minutes; 2,106.6 in the latest sample.
- **Total TPS:** 1,805.7 average, 2,468.9 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 214.1 ms average (target 400 ms), worst 1-minute bucket 219.0 ms.
- **Block height:** 456,229,704 at absolute slot 478,220,541.
- **Epoch 1106:** slot 428,541 of 432,000 (99.20% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.526% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 112 ms |
| `solana-rpc.publicnode.com` | yes | 38 ms |
| `api.mainnet.solana.com` | yes | 37 ms |

## Validators & stake

- **639 active** validators, **35 delinquent** (5.19% by count, 0.059% by stake).
- **Total stake:** 416,118,878 SOL ($25.37B); stake rate 65.14% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.77% and top 33 hold 46.39% of active stake.
- **Commission:** median 5.0%, mean 13.37%; 209 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,348,281 | 3.931% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,113,945 | 3.875% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,313,499 | 2.720% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,150,719 | 2.441% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,001,630 | 2.405% | 10% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,016,646 | 2.168% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,863,798 | 2.131% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,924,552 | 1.906% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,929,095 | 1.666% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,367,830 | 1.531% | 5% |

## Economics

- **SOL:** $60.97 (+9.66% 24h, -14.85% 7d, -32.48% 30d). Market cap $36.16B, 24h volume $5.36B (14.83% of cap). Price source: `coingecko`.
- **TVL:** $4.13B across 349 protocols - rank #2 of 426 chains, 7.04% of all tracked chain TVL. -9.67% over 7d, -63.3% from its ATH.
- **Stablecoins:** $12.34B circulating on Solana (-6.61% 7d) - $2.98 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $2.23B in 24h, $11.79B over 7d across 151 venues. Volume/TVL turnover 0.539x per day.
- **REV (chain fees):** $6.81M in 24h, $240.08M over 30d. Retained chain revenue $2.67M (39.2% of fees). Annualised fees are 6.87% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 593,056,870 SOL circulating of 638,770,791 total (92.84%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $1.00B | +3.1% | -10.8% |
| 2 | Jupiter Lend | Lending | $886.93M | +5.1% | -6.5% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $846.91M | +12.6% | -31.9% |
| 4 | Raydium AMM | Dexs | $672.02M | +9.1% | -13.0% |
| 5 | Jito Liquid Staking | Liquid Staking | $616.08M | +14.8% | -12.9% |
| 6 | Binance Staked SOL | Liquid Staking | $558.26M | +13.1% | -22.7% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $512.43M | +7.4% | -8.9% |
| 8 | Sentora Curator | Risk Curators | $347.55M | -0.3% | -3.4% |
| 9 | Jupiter Staked SOL | Liquid Staking | $287.12M | +12.6% | -22.4% |
| 10 | CCIP | Bridge | $287.07M | +0.1% | +4.1% |
| 11 | Huma | RWA | $227.14M | -4.6% | +0.2% |
| 12 | PumpSwap | Dexs | $207.12M | +14.2% | -14.0% |

The top five protocols hold 41.9% of Solana's tracked TVL. Summed across all 349 protocols the total is $9.59B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 36.5% · Lending 21.4% · Dexs 15.5% · Derivatives 6.0% · Risk Curators 4.6% · Bridge 4.6%

### Tokenised assets

$476.08M of tokenised real-world assets and equities are locked on Solana - 4.964% of chain TVL.

- Huma (RWA): $227.14M
- Solstice (Basis Trading): $187.51M
- JupUSD (Basis Trading): $35.99M
- Solomon USDv (Basis Trading): $9.60M
- Unitas USDu (Basis Trading): $6.84M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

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

### Change over 24h (vs run at 2026-12-05T14:48:31Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,229.27 | 1,805.68 | -19.00% |
| Average non-vote TPS | 2,229.27 | 1,805.68 | -19.00% |
| Average slot time (ms) | 214.10 | 214.10 | +0.00% |
| Active validators | 638.00 | 639.00 | +0.16% |
| Delinquent validators | 36.00 | 35.00 | -2.78% |
| Solana TVL | 3,897,051,494.00 | 4,132,476,860.00 | +6.04% |
| SOL price | 55.63 | 60.97 | +9.60% |
| Stablecoin supply | 12,426,123,446.00 | 12,335,075,762.00 | -0.73% |
| 24h DEX volume | 2,369,211,062.91 | 2,229,386,374.56 | -5.90% |
| 24h chain fees | 8,633,561.28 | 6,809,738.64 | -21.12% |

### Change over 7d (vs run at 2026-11-29T14:39:45Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,574.53 | 1,805.68 | +14.68% |
| Average non-vote TPS | 1,574.53 | 1,805.68 | +14.68% |
| Average slot time (ms) | 214.50 | 214.10 | -0.19% |
| Active validators | 651.00 | 639.00 | -1.84% |
| Delinquent validators | 19.00 | 35.00 | +84.21% |
| Solana TVL | 4,574,288,418.00 | 4,132,476,860.00 | -9.66% |
| SOL price | 71.93 | 60.97 | -15.24% |
| Stablecoin supply | 13,208,359,934.00 | 12,335,075,762.00 | -6.61% |
| 24h DEX volume | 806,617,725.78 | 2,229,386,374.56 | +176.39% |
| 24h chain fees | 5,486,309.60 | 6,809,738.64 | +24.12% |

### Change over 30d (vs run at 2026-11-06T22:28:12Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,010.28 | 1,805.68 | -10.18% |
| Average non-vote TPS | 2,010.28 | 1,805.68 | -10.18% |
| Average slot time (ms) | 214.70 | 214.10 | -0.28% |
| Active validators | 659.00 | 639.00 | -3.03% |
| Delinquent validators | 37.00 | 35.00 | -5.41% |
| Solana TVL | 5,241,110,141.00 | 4,132,476,860.00 | -21.15% |
| SOL price | 90.17 | 60.97 | -32.38% |
| Stablecoin supply | 15,033,474,849.00 | 12,335,075,762.00 | -17.95% |
| 24h DEX volume | 2,198,364,299.20 | 2,229,386,374.56 | +1.41% |
| 24h chain fees | 9,708,551.35 | 6,809,738.64 | -29.86% |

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

This run made 41 HTTP calls (38 succeeded, 3 failed) in 13.7s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)
- `github:agave_releases` - HTTP 403 (1 attempts)
- `github:simd_prs` - HTTP 403 (1 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
