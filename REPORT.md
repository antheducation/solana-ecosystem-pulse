# Solana Ecosystem Pulse

**Generated:** 2027-01-02T12:43:23Z · **Schema:** `1.0.0` · **Collection time:** 20.2s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $57.45 | -5.39% |
| Market cap | $34.30B | rank #7 |
| Total value locked | $4.00B | -2.41% |
| Stablecoin supply | $12.73B | -0.31% |
| DEX volume (24h) | $1.05B | -23.61% |
| Chain fees / REV (24h) | $5.88M | -9.89% |
| Non-vote TPS (1h avg) | 2,111 | peak 3,585 total |
| Active validators | 636 | 58 delinquent |
| Epoch 1131 | 93.80% complete | 26,792 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 179 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 17: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,111.4 average over the last 60 minutes; 2,616.6 in the latest sample.
- **Total TPS:** 2,111.4 average, 3,585.1 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.5 ms average (target 400 ms), worst 1-minute bucket 223.0 ms.
- **Block height:** 466,995,514 at absolute slot 488,997,208.
- **Epoch 1131:** slot 405,208 of 432,000 (93.80% complete).
- **Client:** agave `4.5.2`, feature set `3542326233`. Inflation 3.487% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 177 ms |
| `solana-rpc.publicnode.com` | yes | 69 ms |
| `api.mainnet.solana.com` | yes | 109 ms |

## Validators & stake

- **636 active** validators, **58 delinquent** (8.36% by count, 0.024% by stake).
- **Total stake:** 416,574,744 SOL ($23.93B); stake rate 65.06% of total supply.
- **Concentration:** Nakamoto coefficient **17**; top 10 hold 25.35% and top 33 hold 46.76% of active stake.
- **Commission:** median 5.0%, mean 13.77%; 204 validators at 0% and 65 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,311,812 | 4.157% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,165,152 | 3.881% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,608,577 | 2.787% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,494,489 | 2.520% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,924,810 | 2.383% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,232,012 | 2.217% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,033,637 | 2.169% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,217,889 | 1.973% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,958,563 | 1.671% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,619,966 | 1.590% | 5% |

## Economics

- **SOL:** $57.45 (-5.39% 24h, -4.21% 7d, -10.40% 30d). Market cap $34.30B, 24h volume $1.88B (5.48% of cap). Price source: `coingecko`.
- **TVL:** $4.00B across 368 protocols - rank #3 of 427 chains, 6.77% of all tracked chain TVL. -3.26% over 7d, -56.9% from its ATH.
- **Stablecoins:** $12.73B circulating on Solana (-0.19% 7d) - $3.18 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.05B in 24h, $7.74B over 7d across 160 venues. Volume/TVL turnover 0.263x per day.
- **REV (chain fees):** $5.88M in 24h, $186.18M over 30d. Retained chain revenue $2.37M (40.4% of fees). Annualised fees are 6.25% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 596,999,692 SOL circulating of 640,277,689 total (93.24%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $905.47M | -3.1% | -1.5% |
| 2 | Kamino Lend | Lending | $845.21M | -1.7% | -2.7% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $733.18M | -5.0% | -6.0% |
| 4 | Raydium AMM | Dexs | $648.65M | -4.8% | -5.5% |
| 5 | Jito Liquid Staking | Liquid Staking | $559.24M | -5.2% | -6.5% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $537.88M | -3.7% | -4.6% |
| 7 | Binance Staked SOL | Liquid Staking | $508.17M | -5.0% | -4.3% |
| 8 | Sentora Curator | Risk Curators | $358.92M | -0.2% | +0.2% |
| 9 | CCIP | Bridge | $316.82M | -0.6% | -0.6% |
| 10 | Huma | RWA | $278.00M | -0.4% | -3.0% |
| 11 | Jupiter Staked SOL | Liquid Staking | $276.73M | -5.0% | -6.5% |
| 12 | PumpSwap | Dexs | $206.49M | -4.9% | -4.6% |

The top five protocols hold 40.2% of Solana's tracked TVL. Summed across all 368 protocols the total is $9.18B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.0% · Lending 20.7% · Dexs 15.7% · Derivatives 6.5% · Risk Curators 5.2% · Bridge 5.2%

### Tokenised assets

$517.05M of tokenised real-world assets and equities are locked on Solana - 5.635% of chain TVL.

- Huma (RWA): $278.00M
- Solstice (Basis Trading): $185.20M
- Ethena USDtb (RWA): $30.30M
- BitFi Basis (Basis Trading): $10.58M
- Unitas USDu (Basis Trading): $6.36M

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

- [SIMD-0706: Amend SIMD-0706: clarify that ExtendProgram and core program migrations are unaffected](https://github.com/solana-foundation/solana-improvement-documents/pull/800) - updated 2026-12-31
- [SIMD-XXXX: Native Signer Policy](https://github.com/solana-foundation/solana-improvement-documents/pull/798) - updated 2026-12-30
- [SIMD-0792: SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) - updated 2026-12-26
- [SIMD-0385: SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) - updated 2026-12-25
- [SIMD-0433: Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) - updated 2026-12-25
- [SIMD-0791: SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) - updated 2026-12-25
- [SIMD-0602: withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) - updated 2026-12-24
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-21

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

### Change over 24h (vs run at 2027-01-01T14:02:50Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,221.80 | 2,111.43 | -4.97% |
| Average non-vote TPS | 2,221.80 | 2,111.43 | -4.97% |
| Average slot time (ms) | 215.80 | 216.50 | +0.32% |
| Active validators | 636.00 | 636.00 | +0.00% |
| Delinquent validators | 58.00 | 58.00 | +0.00% |
| Solana TVL | 4,124,924,284.00 | 3,999,729,822.00 | -3.04% |
| SOL price | 61.00 | 57.45 | -5.82% |
| Stablecoin supply | 12,773,280,932.00 | 12,734,868,944.00 | -0.30% |
| 24h DEX volume | 1,376,495,948.06 | 1,051,522,271.67 | -23.61% |
| 24h chain fees | 6,335,864.69 | 5,876,584.59 | -7.25% |

### Change over 7d (vs run at 2026-12-26T12:00:52Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,574.60 | 2,111.43 | +34.09% |
| Average non-vote TPS | 1,574.60 | 2,111.43 | +34.09% |
| Average slot time (ms) | 215.80 | 216.50 | +0.32% |
| Active validators | 637.00 | 636.00 | -0.16% |
| Delinquent validators | 54.00 | 58.00 | +7.41% |
| Solana TVL | 4,079,949,805.00 | 3,999,729,822.00 | -1.97% |
| SOL price | 59.98 | 57.45 | -4.22% |
| Stablecoin supply | 12,759,149,335.00 | 12,734,868,944.00 | -0.19% |
| 24h DEX volume | 1,245,609,406.48 | 1,051,522,271.67 | -15.58% |
| 24h chain fees | 4,525,200.70 | 5,876,584.59 | +29.86% |

### Change over 30d (vs run at 2026-12-03T13:59:23Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,198.52 | 2,111.43 | -3.96% |
| Average non-vote TPS | 2,198.52 | 2,111.43 | -3.96% |
| Average slot time (ms) | 214.20 | 216.50 | +1.07% |
| Active validators | 642.00 | 636.00 | -0.93% |
| Delinquent validators | 31.00 | 58.00 | +87.10% |
| Solana TVL | 4,334,752,953.00 | 3,999,729,822.00 | -7.73% |
| SOL price | 65.17 | 57.45 | -11.85% |
| Stablecoin supply | 12,795,384,560.00 | 12,734,868,944.00 | -0.47% |
| 24h DEX volume | 1,163,749,300.96 | 1,051,522,271.67 | -9.64% |
| 24h chain fees | 7,207,513.62 | 5,876,584.59 | -18.47% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 20.1s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
