# Solana Ecosystem Pulse

**Generated:** 2026-12-14T02:46:01Z · **Schema:** `1.0.0` · **Collection time:** 21.3s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $57.89 | +0.40% |
| Market cap | $34.40B | rank #7 |
| Total value locked | $4.04B | +0.16% |
| Stablecoin supply | $13.36B | +0.09% |
| DEX volume (24h) | $675.95M | -1.20% |
| Chain fees / REV (24h) | $5.14M | +2.93% |
| Non-vote TPS (1h avg) | 1,492 | peak 1,892 total |
| Active validators | 638 | 44 delinquent |
| Epoch 1113 | 99.87% complete | 581 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 142 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 1 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,492; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,492.0 average over the last 60 minutes; 1,398.2 in the latest sample.
- **Total TPS:** 1,492.0 average, 1,891.9 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 214.7 ms average (target 400 ms), worst 1-minute bucket 222.2 ms.
- **Block height:** 459,254,444 at absolute slot 481,247,419.
- **Epoch 1113:** slot 431,419 of 432,000 (99.87% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.515% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 206 ms |
| `solana-rpc.publicnode.com` | yes | 150 ms |
| `api.mainnet.solana.com` | yes | 181 ms |

## Validators & stake

- **638 active** validators, **44 delinquent** (6.45% by count, 0.091% by stake).
- **Total stake:** 414,632,828 SOL ($24.00B); stake rate 64.87% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.01% and top 33 hold 46.25% of active stake.
- **Commission:** median 5.0%, mean 13.84%; 203 validators at 0% and 65 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,370,083 | 3.952% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,344,582 | 3.946% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,392,762 | 2.750% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,265,394 | 2.478% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,970,399 | 2.407% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 8,975,460 | 2.167% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,932,297 | 2.156% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,971,463 | 1.924% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,910,641 | 1.668% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,470,768 | 1.562% | 5% |

## Economics

- **SOL:** $57.89 (+0.40% 24h, -5.15% 7d, -24.80% 30d). Market cap $34.40B, 24h volume $1.66B (4.82% of cap). Price source: `coingecko`.
- **TVL:** $4.04B across 362 protocols - rank #2 of 426 chains, 6.80% of all tracked chain TVL. -4.11% over 7d, -61.5% from its ATH.
- **Stablecoins:** $13.36B circulating on Solana (+7.25% 7d) - $3.31 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $675.95M in 24h, $7.05B over 7d across 154 venues. Volume/TVL turnover 0.167x per day.
- **REV (chain fees):** $5.14M in 24h, $218.60M over 30d. Retained chain revenue $1.94M (37.7% of fees). Annualised fees are 5.45% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 594,326,732 SOL circulating of 639,194,440 total (92.98%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $904.56M | -0.1% | -10.9% |
| 2 | Jupiter Lend | Lending | $896.19M | +0.2% | +0.7% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $748.02M | +0.3% | -10.8% |
| 4 | Raydium AMM | Dexs | $650.33M | +0.2% | -4.2% |
| 5 | Jito Liquid Staking | Liquid Staking | $575.88M | +0.3% | -6.2% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $514.16M | +0.6% | -0.4% |
| 7 | Binance Staked SOL | Liquid Staking | $497.36M | -2.9% | -11.3% |
| 8 | Sentora Curator | Risk Curators | $352.23M | -0.2% | +1.3% |
| 9 | CCIP | Bridge | $300.16M | +0.0% | +4.5% |
| 10 | Jupiter Staked SOL | Liquid Staking | $275.33M | +0.2% | -4.7% |
| 11 | Huma | RWA | $247.09M | -0.0% | +8.5% |
| 12 | PumpSwap | Dexs | $205.15M | +1.4% | -1.1% |

The top five protocols hold 41.1% of Solana's tracked TVL. Summed across all 362 protocols the total is $9.19B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.5% · Lending 21.3% · Dexs 15.8% · Derivatives 6.2% · Risk Curators 5.2% · Bridge 5.0%

### Tokenised assets

$487.54M of tokenised real-world assets and equities are locked on Solana - 5.307% of chain TVL.

- Huma (RWA): $247.09M
- Solstice (Basis Trading): $185.43M
- Ethena USDtb (RWA): $30.26M
- BitFi Basis (Basis Trading): $10.72M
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

- [SIMD-0630: SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) - updated 2026-12-14
- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-13
- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12
- [SIMD-0759: SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-12
- [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) - updated 2026-12-11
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

### Change over 24h (vs run at 2026-12-13T07:07:56Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,360.79 | 1,492.01 | +9.64% |
| Average non-vote TPS | 1,360.79 | 1,492.01 | +9.64% |
| Average slot time (ms) | 214.10 | 214.70 | +0.28% |
| Active validators | 638.00 | 638.00 | +0.00% |
| Delinquent validators | 44.00 | 44.00 | +0.00% |
| Solana TVL | 4,057,111,005.00 | 4,037,778,832.00 | -0.48% |
| SOL price | 58.01 | 57.89 | -0.21% |
| Stablecoin supply | 13,347,377,031.00 | 13,359,267,777.00 | +0.09% |
| 24h DEX volume | 888,286,320.38 | 675,952,737.58 | -23.90% |
| 24h chain fees | 7,918,332.53 | 5,135,794.88 | -35.14% |

### Change over 7d (vs run at 2026-12-07T04:53:28Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,515.45 | 1,492.01 | -1.55% |
| Average non-vote TPS | 1,515.45 | 1,492.01 | -1.55% |
| Average slot time (ms) | 212.50 | 214.70 | +1.04% |
| Active validators | 639.00 | 638.00 | -0.16% |
| Delinquent validators | 35.00 | 44.00 | +25.71% |
| Solana TVL | 4,166,255,603.00 | 4,037,778,832.00 | -3.08% |
| SOL price | 61.64 | 57.89 | -6.08% |
| Stablecoin supply | 12,451,480,897.00 | 13,359,267,777.00 | +7.29% |
| 24h DEX volume | 1,729,372,367.45 | 675,952,737.58 | -60.91% |
| 24h chain fees | 5,907,544.39 | 5,135,794.88 | -13.06% |

### Change over 30d (vs run at 2026-11-13T22:57:36Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,140.34 | 1,492.01 | -30.29% |
| Average non-vote TPS | 2,140.34 | 1,492.01 | -30.29% |
| Average slot time (ms) | 215.20 | 214.70 | -0.23% |
| Active validators | 661.00 | 638.00 | -3.48% |
| Delinquent validators | 38.00 | 44.00 | +15.79% |
| Solana TVL | 4,958,650,115.00 | 4,037,778,832.00 | -18.57% |
| SOL price | 78.20 | 57.89 | -25.97% |
| Stablecoin supply | 14,376,185,613.00 | 13,359,267,777.00 | -7.07% |
| 24h DEX volume | 1,503,485,412.77 | 675,952,737.58 | -55.04% |
| 24h chain fees | 8,074,998.20 | 5,135,794.88 | -36.40% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 21.3s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
