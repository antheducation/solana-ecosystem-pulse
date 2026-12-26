# Solana Ecosystem Pulse

**Generated:** 2026-12-26T12:00:52Z · **Schema:** `1.0.0` · **Collection time:** 21.3s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $59.98 | -3.81% |
| Market cap | $35.79B | rank #7 |
| Total value locked | $4.08B | -1.05% |
| Stablecoin supply | $12.76B | -1.14% |
| DEX volume (24h) | $1.25B | -11.98% |
| Chain fees / REV (24h) | $4.53M | -15.31% |
| Non-vote TPS (1h avg) | 1,575 | peak 2,106 total |
| Active validators | 637 | 54 delinquent |
| Epoch 1125 | 43.83% complete | 242,655 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 167 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,574.6 average over the last 60 minutes; 1,599.2 in the latest sample.
- **Total TPS:** 1,574.6 average, 2,106.1 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 215.8 ms average (target 400 ms), worst 1-minute bucket 223.0 ms.
- **Block height:** 464,189,272 at absolute slot 486,189,345.
- **Epoch 1125:** slot 189,345 of 432,000 (43.83% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.496% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 92 ms |
| `solana-rpc.publicnode.com` | yes | 79 ms |
| `api.mainnet.solana.com` | yes | 129 ms |

## Validators & stake

- **637 active** validators, **54 delinquent** (7.81% by count, 0.068% by stake).
- **Total stake:** 416,799,548 SOL ($25.00B); stake rate 65.13% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.13% and top 33 hold 46.53% of active stake.
- **Commission:** median 5.0%, mean 13.61%; 204 validators at 0% and 64 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,201,335 | 4.130% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,294,941 | 3.912% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,146,122 | 2.676% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,434,028 | 2.505% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,883,305 | 2.373% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,060,603 | 2.175% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,942,295 | 2.147% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,147,841 | 1.956% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,949,443 | 1.668% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,595,915 | 1.584% | 5% |

## Economics

- **SOL:** $59.98 (-3.81% 24h, -0.78% 7d, -15.30% 30d). Market cap $35.79B, 24h volume $1.67B (4.66% of cap). Price source: `coingecko`.
- **TVL:** $4.08B across 369 protocols - rank #3 of 426 chains, 6.67% of all tracked chain TVL. +0.60% over 7d, -56.0% from its ATH.
- **Stablecoins:** $12.76B circulating on Solana (-1.69% 7d) - $3.13 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.25B in 24h, $8.02B over 7d across 161 venues. Volume/TVL turnover 0.305x per day.
- **REV (chain fees):** $4.53M in 24h, $189.66M over 30d. Retained chain revenue $2.00M (44.3% of fees). Annualised fees are 4.62% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,637,019 SOL circulating of 639,917,826 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $909.03M | -1.1% | -0.1% |
| 2 | Kamino Lend | Lending | $860.36M | -1.7% | -0.3% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $765.65M | -3.4% | +1.9% |
| 4 | Raydium AMM | Dexs | $672.24M | -3.1% | -0.2% |
| 5 | Jito Liquid Staking | Liquid Staking | $582.90M | -4.1% | +3.4% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $553.40M | -2.9% | +4.4% |
| 7 | Binance Staked SOL | Liquid Staking | $518.47M | -3.7% | +4.4% |
| 8 | Sentora Curator | Risk Curators | $357.15M | -0.3% | +0.0% |
| 9 | CCIP | Bridge | $318.51M | -0.1% | +2.6% |
| 10 | Jupiter Staked SOL | Liquid Staking | $291.07M | -3.2% | +3.5% |
| 11 | Huma | RWA | $286.80M | +3.5% | +15.2% |
| 12 | PumpSwap | Dexs | $212.69M | -4.3% | -0.3% |

The top five protocols hold 40.3% of Solana's tracked TVL. Summed across all 369 protocols the total is $9.41B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.5% · Lending 20.5% · Dexs 15.7% · Derivatives 6.5% · Risk Curators 5.1% · Bridge 5.1%

### Tokenised assets

$525.98M of tokenised real-world assets and equities are locked on Solana - 5.587% of chain TVL.

- Huma (RWA): $286.80M
- Solstice (Basis Trading): $185.10M
- Ethena USDtb (RWA): $30.29M
- BitFi Basis (Basis Trading): $10.99M
- Unitas USDu (Basis Trading): $6.35M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

### Validator client releases (Agave)

| Tag | Published | Channel |
|---|---|---|
| [v5.0.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0) | 2026-12-23 | pre-release |
| [v4.5.2](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) | 2026-12-22 | stable |
| [v4.5.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) | 2026-12-16 | stable |
| [v4.5.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | 2026-12-08 | stable |
| [v5.0.0-alpha.2](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | 2026-12-08 | pre-release |

### Open SIMD proposals (live from the SIMD repository)

- [SIMD-0385: SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) - updated 2026-12-25
- [SIMD-0433: Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) - updated 2026-12-25
- [SIMD-0791: SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-25
- [SIMD-0792: SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) - updated 2026-12-25
- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-21
- [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) - updated 2026-12-19
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10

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

### Change over 24h (vs run at 2026-12-25T12:44:49Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,358.94 | 1,574.60 | +15.87% |
| Average non-vote TPS | 1,358.94 | 1,574.60 | +15.87% |
| Average slot time (ms) | 216.10 | 215.80 | -0.14% |
| Active validators | 640.00 | 637.00 | -0.47% |
| Delinquent validators | 50.00 | 54.00 | +8.00% |
| Solana TVL | 4,167,917,431.00 | 4,079,949,805.00 | -2.11% |
| SOL price | 62.37 | 59.98 | -3.83% |
| Stablecoin supply | 12,904,954,046.00 | 12,759,149,335.00 | -1.13% |
| 24h DEX volume | 1,415,097,489.10 | 1,245,609,406.48 | -11.98% |
| 24h chain fees | 5,624,566.93 | 4,525,200.70 | -19.55% |

### Change over 7d (vs run at 2026-12-19T11:08:29Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,095.45 | 1,574.60 | +43.74% |
| Average non-vote TPS | 1,095.45 | 1,574.60 | +43.74% |
| Average slot time (ms) | 216.50 | 215.80 | -0.32% |
| Active validators | 640.00 | 637.00 | -0.47% |
| Delinquent validators | 44.00 | 54.00 | +22.73% |
| Solana TVL | 4,096,179,134.00 | 4,079,949,805.00 | -0.40% |
| SOL price | 59.91 | 59.98 | +0.12% |
| Stablecoin supply | 12,977,711,709.00 | 12,759,149,335.00 | -1.68% |
| 24h DEX volume | 1,071,488,246.67 | 1,245,609,406.48 | +16.25% |
| 24h chain fees | 6,241,538.79 | 4,525,200.70 | -27.50% |

### Change over 30d (vs run at 2026-11-26T15:54:33Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,996.59 | 1,574.60 | -21.14% |
| Average non-vote TPS | 1,996.59 | 1,574.60 | -21.14% |
| Average slot time (ms) | 216.00 | 215.80 | -0.09% |
| Active validators | 657.00 | 637.00 | -3.04% |
| Delinquent validators | 31.00 | 54.00 | +74.19% |
| Solana TVL | 4,618,435,898.00 | 4,079,949,805.00 | -11.66% |
| SOL price | 70.91 | 59.98 | -15.41% |
| Stablecoin supply | 13,335,197,886.00 | 12,759,149,335.00 | -4.32% |
| 24h DEX volume | 1,511,024,370.80 | 1,245,609,406.48 | -17.57% |
| 24h chain fees | 7,477,459.91 | 4,525,200.70 | -39.48% |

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
