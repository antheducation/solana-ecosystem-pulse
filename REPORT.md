# Solana Ecosystem Pulse

**Generated:** 2026-12-13T07:07:56Z · **Schema:** `1.0.0` · **Collection time:** 17.7s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $58.01 | +0.26% |
| Market cap | $34.47B | rank #7 |
| Total value locked | $4.06B | +0.72% |
| Stablecoin supply | $13.35B | +0.34% |
| DEX volume (24h) | $888.29M | -19.81% |
| Chain fees / REV (24h) | $7.92M | -13.51% |
| Non-vote TPS (1h avg) | 1,361 | peak 1,878 total |
| Active validators | 638 | 44 delinquent |
| Epoch 1113 | 23.68% complete | 329,723 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 143 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,361; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,360.8 average over the last 60 minutes; 1,324.3 in the latest sample.
- **Total TPS:** 1,360.8 average, 1,877.8 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 214.1 ms average (target 400 ms), worst 1-minute bucket 219.8 ms.
- **Block height:** 458,925,438 at absolute slot 480,918,277.
- **Epoch 1113:** slot 102,277 of 432,000 (23.68% complete).
- **Client:** agave `4.5.0`, feature set `1114245175`. Inflation 3.515% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 136 ms |
| `solana-rpc.publicnode.com` | yes | 155 ms |
| `api.mainnet.solana.com` | yes | 107 ms |

## Validators & stake

- **638 active** validators, **44 delinquent** (6.45% by count, 0.137% by stake).
- **Total stake:** 414,632,828 SOL ($24.05B); stake rate 64.87% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.02% and top 33 hold 46.27% of active stake.
- **Commission:** median 5.0%, mean 13.68%; 205 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,370,083 | 3.954% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,344,582 | 3.947% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,392,762 | 2.751% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,265,394 | 2.479% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,970,399 | 2.408% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 8,975,460 | 2.168% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,932,297 | 2.157% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,971,463 | 1.925% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,910,641 | 1.669% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,470,768 | 1.563% | 5% |

## Economics

- **SOL:** $58.01 (+0.26% 24h, -0.82% 7d, -27.57% 30d). Market cap $34.47B, 24h volume $1.76B (5.10% of cap). Price source: `coingecko`.
- **TVL:** $4.06B across 359 protocols - rank #2 of 426 chains, 6.75% of all tracked chain TVL. -0.21% over 7d, -61.3% from its ATH.
- **Stablecoins:** $13.35B circulating on Solana (+8.20% 7d) - $3.29 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $888.29M in 24h, $7.58B over 7d across 154 venues. Volume/TVL turnover 0.219x per day.
- **REV (chain fees):** $7.92M in 24h, $222.72M over 30d. Retained chain revenue $4.84M (61.1% of fees). Annualised fees are 8.38% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 594,327,016 SOL circulating of 639,194,721 total (92.98%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $908.84M | -0.8% | -7.0% |
| 2 | Jupiter Lend | Lending | $899.86M | +1.3% | +5.0% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $756.23M | -0.1% | -6.0% |
| 4 | Raydium AMM | Dexs | $655.57M | +0.2% | -0.8% |
| 5 | Jito Liquid Staking | Liquid Staking | $582.72M | +0.6% | +0.9% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $516.69M | +1.1% | +5.0% |
| 7 | Binance Staked SOL | Liquid Staking | $516.20M | -0.0% | -0.9% |
| 8 | Sentora Curator | Risk Curators | $352.85M | -0.4% | +1.5% |
| 9 | CCIP | Bridge | $300.23M | +0.1% | +4.6% |
| 10 | Jupiter Staked SOL | Liquid Staking | $276.85M | +0.1% | +3.5% |
| 11 | Huma | RWA | $247.12M | +0.1% | +8.6% |
| 12 | PumpSwap | Dexs | $203.23M | -0.6% | +0.1% |

The top five protocols hold 41.2% of Solana's tracked TVL. Summed across all 359 protocols the total is $9.23B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.8% · Lending 21.3% · Dexs 15.8% · Derivatives 6.2% · Risk Curators 5.2% · Bridge 5.0%

### Tokenised assets

$457.40M of tokenised real-world assets and equities are locked on Solana - 4.958% of chain TVL.

- Huma (RWA): $247.12M
- Solstice (Basis Trading): $185.43M
- BitFi Basis (Basis Trading): $10.85M
- Unitas USDu (Basis Trading): $6.73M
- Mansory (RWA): $2.21M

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

- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-13
- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12
- [SIMD-0759: SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-12
- [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) - updated 2026-12-11
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10
- [SIMD-0326: Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-09
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-09
- [SIMD-0568: SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) - updated 2026-12-08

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

### Change over 24h (vs run at 2026-12-12T12:42:25Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,015.41 | 1,360.79 | +34.01% |
| Average non-vote TPS | 1,015.41 | 1,360.79 | +34.01% |
| Average slot time (ms) | 214.60 | 214.10 | -0.23% |
| Active validators | 637.00 | 638.00 | +0.16% |
| Delinquent validators | 44.00 | 44.00 | +0.00% |
| Solana TVL | 4,038,236,666.00 | 4,057,111,005.00 | +0.47% |
| SOL price | 57.79 | 58.01 | +0.38% |
| Stablecoin supply | 13,301,740,707.00 | 13,347,377,031.00 | +0.34% |
| 24h DEX volume | 1,107,680,175.98 | 888,286,320.38 | -19.81% |
| 24h chain fees | 9,154,231.34 | 7,918,332.53 | -13.50% |

### Change over 7d (vs run at 2026-12-06T04:33:36Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,520.79 | 1,360.79 | -10.52% |
| Average non-vote TPS | 1,520.79 | 1,360.79 | -10.52% |
| Average slot time (ms) | 212.90 | 214.10 | +0.56% |
| Active validators | 638.00 | 638.00 | +0.00% |
| Delinquent validators | 36.00 | 44.00 | +22.22% |
| Solana TVL | 3,985,279,602.00 | 4,057,111,005.00 | +1.80% |
| SOL price | 58.97 | 58.01 | -1.63% |
| Stablecoin supply | 12,334,536,752.00 | 13,347,377,031.00 | +8.21% |
| 24h DEX volume | 2,261,411,097.56 | 888,286,320.38 | -60.72% |
| 24h chain fees | 6,741,002.08 | 7,918,332.53 | +17.47% |

### Change over 30d (vs run at 2026-11-12T22:55:56Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,817.36 | 1,360.79 | -25.12% |
| Average non-vote TPS | 1,817.36 | 1,360.79 | -25.12% |
| Average slot time (ms) | 215.30 | 214.10 | -0.56% |
| Active validators | 660.00 | 638.00 | -3.33% |
| Delinquent validators | 38.00 | 44.00 | +15.79% |
| Solana TVL | 5,021,601,661.00 | 4,057,111,005.00 | -19.21% |
| SOL price | 81.36 | 58.01 | -28.70% |
| Stablecoin supply | 14,223,412,853.00 | 13,347,377,031.00 | -6.16% |
| 24h DEX volume | 1,617,758,399.95 | 888,286,320.38 | -45.09% |
| 24h chain fees | 10,185,070.88 | 7,918,332.53 | -22.26% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 17.6s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
