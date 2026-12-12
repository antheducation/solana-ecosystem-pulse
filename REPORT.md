# Solana Ecosystem Pulse

**Generated:** 2026-12-12T12:42:25Z · **Schema:** `1.0.0` · **Collection time:** 21.7s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: DEGRADED** - serious anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $57.79 | +0.99% |
| Market cap | $34.34B | rank #7 |
| Total value locked | $4.04B | -0.30% |
| Stablecoin supply | $13.30B | +0.64% |
| DEX volume (24h) | $1.11B | +0.12% |
| Chain fees / REV (24h) | $9.15M | +60.17% |
| Non-vote TPS (1h avg) | 1,015 | peak 1,455 total |
| Active validators | 637 | 44 delinquent |
| Epoch 1112 | 52.14% complete | 206,776 slots left |

## Anomaly detection

Serious anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 142 historical runs, sigma = 3.0).

Critical 0 · Serious 1 · Warning 2 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [SERIOUS] | Throughput below normal band | Average TPS is 1,015; the healthy floor used here is 1,500. | `threshold` |
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Chain fees moved sharply (up 60.2% in 24h) | Chain fees changed +60.2% over the last day, past the 40% alert band. | `threshold` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,015.4 average over the last 60 minutes; 1,012.6 in the latest sample.
- **Total TPS:** 1,015.4 average, 1,455.5 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 214.6 ms average (target 400 ms), worst 1-minute bucket 220.6 ms.
- **Block height:** 458,616,569 at absolute slot 480,609,224.
- **Epoch 1112:** slot 225,224 of 432,000 (52.14% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.516% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 245 ms |
| `solana-rpc.publicnode.com` | yes | 118 ms |
| `api.mainnet.solana.com` | yes | 208 ms |

## Validators & stake

- **637 active** validators, **44 delinquent** (6.46% by count, 0.202% by stake).
- **Total stake:** 414,695,851 SOL ($23.97B); stake rate 64.88% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.02% and top 33 hold 46.27% of active stake.
- **Commission:** median 5.0%, mean 13.86%; 205 validators at 0% and 66 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,346,658 | 3.950% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,329,427 | 3.946% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,401,710 | 2.755% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,238,975 | 2.474% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,968,109 | 2.409% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 8,988,782 | 2.172% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,928,114 | 2.157% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,985,455 | 1.930% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,910,242 | 1.670% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,461,344 | 1.561% | 5% |

## Economics

- **SOL:** $57.79 (+0.99% 24h, +2.52% 7d, -29.84% 30d). Market cap $34.34B, 24h volume $3.18B (9.27% of cap). Price source: `coingecko`.
- **TVL:** $4.04B across 359 protocols - rank #2 of 426 chains, 6.80% of all tracked chain TVL. +0.35% over 7d, -61.4% from its ATH.
- **Stablecoins:** $13.30B circulating on Solana (+7.05% 7d) - $3.29 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.11B in 24h, $9.44B over 7d across 154 venues. Volume/TVL turnover 0.274x per day.
- **REV (chain fees):** $9.15M in 24h, $226.43M over 30d. Retained chain revenue $5.30M (57.8% of fees). Annualised fees are 9.73% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 594,235,727 SOL circulating of 639,134,085 total (92.98%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $910.79M | -0.7% | -7.5% |
| 2 | Jupiter Lend | Lending | $887.01M | +0.8% | +4.8% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $756.21M | +0.9% | -4.4% |
| 4 | Raydium AMM | Dexs | $656.42M | +1.2% | +2.5% |
| 5 | Jito Liquid Staking | Liquid Staking | $579.62M | +0.6% | +1.1% |
| 6 | Binance Staked SOL | Liquid Staking | $518.02M | +0.8% | -1.3% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $512.36M | +1.1% | +2.8% |
| 8 | Sentora Curator | Risk Curators | $354.82M | +0.7% | +0.4% |
| 9 | CCIP | Bridge | $299.99M | +2.2% | +2.4% |
| 10 | Jupiter Staked SOL | Liquid Staking | $278.09M | +1.2% | +4.2% |
| 11 | Huma | RWA | $247.05M | +1.8% | +3.8% |
| 12 | PumpSwap | Dexs | $201.49M | +0.3% | +7.2% |

The top five protocols hold 41.1% of Solana's tracked TVL. Summed across all 359 protocols the total is $9.22B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.9% · Lending 21.2% · Dexs 15.7% · Derivatives 6.2% · Risk Curators 5.3% · Bridge 4.9%

### Tokenised assets

$457.17M of tokenised real-world assets and equities are locked on Solana - 4.961% of chain TVL.

- Huma (RWA): $247.05M
- Solstice (Basis Trading): $185.43M
- BitFi Basis (Basis Trading): $10.69M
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

- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12
- [SIMD-0759: SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-12
- [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) - updated 2026-12-11
- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-11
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

### Change over 24h (vs run at 2026-12-11T04:53:47Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,381.56 | 1,015.41 | -26.50% |
| Average non-vote TPS | 1,381.56 | 1,015.41 | -26.50% |
| Average slot time (ms) | 214.40 | 214.60 | +0.09% |
| Active validators | 637.00 | 637.00 | +0.00% |
| Delinquent validators | 41.00 | 44.00 | +7.32% |
| Solana TVL | 4,050,810,378.00 | 4,038,236,666.00 | -0.31% |
| SOL price | 57.89 | 57.79 | -0.17% |
| Stablecoin supply | 13,215,159,958.00 | 13,301,740,707.00 | +0.66% |
| 24h DEX volume | 1,160,867,844.45 | 1,107,680,175.98 | -4.58% |
| 24h chain fees | 5,881,355.81 | 9,154,231.34 | +55.65% |

### Change over 7d (vs run at 2026-12-05T14:48:31Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,229.27 | 1,015.41 | -54.45% |
| Average non-vote TPS | 2,229.27 | 1,015.41 | -54.45% |
| Average slot time (ms) | 214.10 | 214.60 | +0.23% |
| Active validators | 638.00 | 637.00 | -0.16% |
| Delinquent validators | 36.00 | 44.00 | +22.22% |
| Solana TVL | 3,897,051,494.00 | 4,038,236,666.00 | +3.62% |
| SOL price | 55.63 | 57.79 | +3.88% |
| Stablecoin supply | 12,426,123,446.00 | 13,301,740,707.00 | +7.05% |
| 24h DEX volume | 2,369,211,062.91 | 1,107,680,175.98 | -53.25% |
| 24h chain fees | 8,633,561.28 | 9,154,231.34 | +6.03% |

### Change over 30d (vs run at 2026-11-12T22:55:56Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,817.36 | 1,015.41 | -44.13% |
| Average non-vote TPS | 1,817.36 | 1,015.41 | -44.13% |
| Average slot time (ms) | 215.30 | 214.60 | -0.33% |
| Active validators | 660.00 | 637.00 | -3.48% |
| Delinquent validators | 38.00 | 44.00 | +15.79% |
| Solana TVL | 5,021,601,661.00 | 4,038,236,666.00 | -19.58% |
| SOL price | 81.36 | 57.79 | -28.97% |
| Stablecoin supply | 14,223,412,853.00 | 13,301,740,707.00 | -6.48% |
| 24h DEX volume | 1,617,758,399.95 | 1,107,680,175.98 | -31.53% |
| 24h chain fees | 10,185,070.88 | 9,154,231.34 | -10.12% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 21.6s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
