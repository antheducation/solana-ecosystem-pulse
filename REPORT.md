# Solana Ecosystem Pulse

**Generated:** 2026-12-17T03:42:23Z · **Schema:** `1.0.0` · **Collection time:** 22.0s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $55.37 | -0.77% |
| Market cap | $32.98B | rank #7 |
| Total value locked | $3.84B | -0.00% |
| Stablecoin supply | $13.09B | -0.74% |
| DEX volume (24h) | $1.08B | +0.98% |
| Chain fees / REV (24h) | $5.97M | +1.92% |
| Non-vote TPS (1h avg) | 1,601 | peak 2,147 total |
| Active validators | 637 | 45 delinquent |
| Epoch 1116 | 80.17% complete | 85,684 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 144 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 1 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,601.0 average over the last 60 minutes; 1,936.2 in the latest sample.
- **Total TPS:** 1,601.0 average, 2,146.6 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 214.5 ms average (target 400 ms), worst 1-minute bucket 219.0 ms.
- **Block height:** 460,460,416 at absolute slot 482,458,316.
- **Epoch 1116:** slot 346,316 of 432,000 (80.17% complete).
- **Client:** agave `4.5.0`, feature set `1114245175`. Inflation 3.510% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 208 ms |
| `solana-rpc.publicnode.com` | yes | 100 ms |
| `api.mainnet.solana.com` | yes | 106 ms |

## Validators & stake

- **637 active** validators, **45 delinquent** (6.60% by count, 0.034% by stake).
- **Total stake:** 415,897,404 SOL ($23.03B); stake rate 65.05% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.96% and top 33 hold 46.34% of active stake.
- **Commission:** median 5.0%, mean 13.77%; 204 validators at 0% and 64 at 100%.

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

- **SOL:** $55.37 (-0.77% 24h, -9.35% 7d, -22.76% 30d). Market cap $32.98B, 24h volume $2.11B (6.41% of cap). Price source: `coingecko`.
- **TVL:** $3.84B across 367 protocols - rank #2 of 427 chains, 6.74% of all tracked chain TVL. -10.34% over 7d, -61.3% from its ATH.
- **Stablecoins:** $13.09B circulating on Solana (-4.58% 7d) - $3.41 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.08B in 24h, $6.05B over 7d across 156 venues. Volume/TVL turnover 0.281x per day.
- **REV (chain fees):** $5.97M in 24h, $210.01M over 30d. Retained chain revenue $2.26M (37.8% of fees). Annualised fees are 6.61% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,597,486 SOL circulating of 639,374,905 total (93.15%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $876.31M | -1.6% | -4.0% |
| 2 | Kamino Lend | Lending | $843.26M | -0.9% | -17.9% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $691.26M | -1.5% | -13.6% |
| 4 | Raydium AMM | Dexs | $616.71M | -2.7% | -9.5% |
| 5 | Jito Liquid Staking | Liquid Staking | $542.37M | -1.1% | -13.2% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $502.57M | +0.0% | -6.7% |
| 7 | Binance Staked SOL | Liquid Staking | $466.63M | -2.5% | -16.8% |
| 8 | Sentora Curator | Risk Curators | $353.82M | +0.7% | +0.4% |
| 9 | CCIP | Bridge | $307.16M | +2.5% | +5.5% |
| 10 | Jupiter Staked SOL | Liquid Staking | $261.10M | -0.8% | -11.5% |
| 11 | Huma | RWA | $246.95M | +0.7% | -6.9% |
| 12 | Orca DEX | Dexs | $196.46M | +1.6% | -3.1% |

The top five protocols hold 40.8% of Solana's tracked TVL. Summed across all 367 protocols the total is $8.76B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 33.7% · Lending 21.3% · Dexs 15.5% · Derivatives 6.4% · Risk Curators 5.4% · Bridge 5.3%

### Tokenised assets

$485.02M of tokenised real-world assets and equities are locked on Solana - 5.537% of chain TVL.

- Huma (RWA): $246.95M
- Solstice (Basis Trading): $185.09M
- Ethena USDtb (RWA): $30.25M
- BitFi Basis (Basis Trading): $9.84M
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

- [SIMD-0772: SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-16
- [SIMD-0759: SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-16
- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-16
- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-16
- [SIMD-0630: SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) - updated 2026-12-15
- [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) - updated 2026-12-14
- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12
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

### Change over 24h (vs run at 2026-12-16T08:12:15Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,562.17 | 1,601.02 | +2.49% |
| Average non-vote TPS | 1,562.16 | 1,601.02 | +2.49% |
| Average slot time (ms) | 216.90 | 214.50 | -1.11% |
| Active validators | 635.00 | 637.00 | +0.31% |
| Delinquent validators | 47.00 | 45.00 | -4.26% |
| Solana TVL | 3,915,593,377.00 | 3,843,453,102.00 | -1.84% |
| SOL price | 55.64 | 55.37 | -0.49% |
| Stablecoin supply | 13,184,720,066.00 | 13,087,142,193.00 | -0.74% |
| 24h DEX volume | 996,633,053.00 | 1,079,328,804.32 | +8.30% |
| 24h chain fees | 5,777,810.93 | 5,970,961.22 | +3.34% |

### Change over 7d (vs run at 2026-12-10T11:47:30Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,174.74 | 1,601.02 | +36.29% |
| Average non-vote TPS | 1,174.74 | 1,601.02 | +36.29% |
| Average slot time (ms) | 214.50 | 214.50 | +0.00% |
| Active validators | 635.00 | 637.00 | +0.31% |
| Delinquent validators | 40.00 | 45.00 | +12.50% |
| Solana TVL | 4,210,219,892.00 | 3,843,453,102.00 | -8.71% |
| SOL price | 59.89 | 55.37 | -7.55% |
| Stablecoin supply | 13,716,900,722.00 | 13,087,142,193.00 | -4.59% |
| 24h DEX volume | 1,244,939,418.38 | 1,079,328,804.32 | -13.30% |
| 24h chain fees | 6,186,821.57 | 5,970,961.22 | -3.49% |

### Change over 30d (vs run at 2026-11-17T15:00:27Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,920.75 | 1,601.02 | -16.65% |
| Average non-vote TPS | 1,920.75 | 1,601.02 | -16.65% |
| Average slot time (ms) | 215.30 | 214.50 | -0.37% |
| Active validators | 661.00 | 637.00 | -3.63% |
| Delinquent validators | 5.00 | 45.00 | +800.00% |
| Solana TVL | 4,802,561,637.00 | 3,843,453,102.00 | -19.97% |
| SOL price | 73.69 | 55.37 | -24.86% |
| Stablecoin supply | 14,334,215,667.00 | 13,087,142,193.00 | -8.70% |
| 24h DEX volume | 1,479,923,822.31 | 1,079,328,804.32 | -27.07% |
| 24h chain fees | 8,328,280.55 | 5,970,961.22 | -28.30% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 21.9s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
