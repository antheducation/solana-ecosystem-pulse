# Solana Ecosystem Pulse

**Generated:** 2026-12-16T08:12:15Z · **Schema:** `1.0.0` · **Collection time:** 22.4s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $55.64 | +1.04% |
| Market cap | $33.14B | rank #7 |
| Total value locked | $3.92B | -0.28% |
| Stablecoin supply | $13.18B | -0.04% |
| DEX volume (24h) | $996.63M | +3.72% |
| Chain fees / REV (24h) | $5.78M | -1.89% |
| Non-vote TPS (1h avg) | 1,562 | peak 1,949 total |
| Active validators | 635 | 47 delinquent |
| Epoch 1116 | 5.18% complete | 409,630 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 142 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 2 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Delinquent validators is above its recent norm | Current 47.00 sits 3.1 sigma above the median of the last 142 runs (15.00, +213.3%). | `zscore` |

## Network performance

- **Non-vote (user) TPS:** 1,562.2 average over the last 60 minutes; 1,809.3 in the latest sample.
- **Total TPS:** 1,562.2 average, 1,948.8 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 216.9 ms average (target 400 ms), worst 1-minute bucket 222.2 ms.
- **Block height:** 460,136,885 at absolute slot 482,134,370.
- **Epoch 1116:** slot 22,370 of 432,000 (5.18% complete).
- **Client:** agave `4.5.0`, feature set `1114245175`. Inflation 3.510% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 230 ms |
| `solana-rpc.publicnode.com` | yes | 147 ms |
| `api.mainnet.solana.com` | yes | 232 ms |

## Validators & stake

- **635 active** validators, **47 delinquent** (6.89% by count, 0.073% by stake).
- **Total stake:** 415,897,404 SOL ($23.14B); stake rate 65.05% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.97% and top 33 hold 46.36% of active stake.
- **Commission:** median 5.0%, mean 13.64%; 204 validators at 0% and 63 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,501,859 | 3.971% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,384,367 | 3.942% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,056,443 | 2.660% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,352,948 | 2.491% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,978,660 | 2.401% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,145,846 | 2.201% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,903,590 | 2.142% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,059,707 | 1.939% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,920,373 | 1.665% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,470,953 | 1.557% | 5% |

## Economics

- **SOL:** $55.64 (+1.04% 24h, -7.66% 7d, -22.02% 30d). Market cap $33.14B, 24h volume $2.57B (7.76% of cap). Price source: `coingecko`.
- **TVL:** $3.92B across 367 protocols - rank #2 of 427 chains, 6.80% of all tracked chain TVL. -6.20% over 7d, -60.8% from its ATH.
- **Stablecoins:** $13.18B circulating on Solana (-2.37% 7d) - $3.37 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $996.63M in 24h, $6.39B over 7d across 156 venues. Volume/TVL turnover 0.255x per day.
- **REV (chain fees):** $5.78M in 24h, $215.14M over 30d. Retained chain revenue $2.15M (37.3% of fees). Annualised fees are 6.36% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,596,510 SOL circulating of 639,375,262 total (93.15%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $890.06M | +1.1% | +1.0% |
| 2 | Kamino Lend | Lending | $855.26M | -1.8% | -14.3% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $711.26M | +0.5% | -24.1% |
| 4 | Raydium AMM | Dexs | $633.07M | +0.8% | -5.6% |
| 5 | Jito Liquid Staking | Liquid Staking | $554.16M | +0.0% | -7.7% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $508.88M | +1.1% | -1.6% |
| 7 | Binance Staked SOL | Liquid Staking | $489.22M | +1.8% | -7.8% |
| 8 | Sentora Curator | Risk Curators | $352.54M | +0.2% | -0.2% |
| 9 | CCIP | Bridge | $300.04M | -0.0% | +3.0% |
| 10 | Jupiter Staked SOL | Liquid Staking | $267.59M | +1.6% | -5.4% |
| 11 | Huma | RWA | $237.87M | -3.2% | -8.8% |
| 12 | Orca DEX | Dexs | $192.83M | -0.3% | -3.8% |

The top five protocols hold 40.9% of Solana's tracked TVL. Summed across all 367 protocols the total is $8.91B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.1% · Lending 21.3% · Dexs 15.7% · Derivatives 6.3% · Risk Curators 5.4% · Bridge 5.1%

### Tokenised assets

$476.13M of tokenised real-world assets and equities are locked on Solana - 5.346% of chain TVL.

- Huma (RWA): $237.87M
- Solstice (Basis Trading): $185.09M
- Ethena USDtb (RWA): $30.24M
- BitFi Basis (Basis Trading): $10.02M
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

- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-15
- [SIMD-0759: SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) - updated 2026-12-15
- [SIMD-0630: SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) - updated 2026-12-15
- [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) - updated 2026-12-14
- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12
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

### Change over 24h (vs run at 2026-12-14T23:42:36Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,131.57 | 1,562.17 | -26.71% |
| Average non-vote TPS | 2,131.57 | 1,562.16 | -26.71% |
| Average slot time (ms) | 217.10 | 216.90 | -0.09% |
| Active validators | 635.00 | 635.00 | +0.00% |
| Delinquent validators | 47.00 | 47.00 | +0.00% |
| Solana TVL | 3,976,330,795.00 | 3,915,593,377.00 | -1.53% |
| SOL price | 55.59 | 55.64 | +0.09% |
| Stablecoin supply | 13,359,628,497.00 | 13,184,720,066.00 | -1.31% |
| 24h DEX volume | 663,931,111.58 | 996,633,053.00 | +50.11% |
| 24h chain fees | 5,003,719.72 | 5,777,810.93 | +15.47% |

### Change over 7d (vs run at 2026-12-09T02:57:42Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,400.14 | 1,562.17 | +11.57% |
| Average non-vote TPS | 1,400.14 | 1,562.16 | +11.57% |
| Average slot time (ms) | 213.60 | 216.90 | +1.54% |
| Active validators | 635.00 | 635.00 | +0.00% |
| Delinquent validators | 39.00 | 47.00 | +20.51% |
| Solana TVL | 4,170,510,664.00 | 3,915,593,377.00 | -6.11% |
| SOL price | 59.23 | 55.64 | -6.06% |
| Stablecoin supply | 13,502,997,348.00 | 13,184,720,066.00 | -2.36% |
| 24h DEX volume | 1,211,550,350.04 | 996,633,053.00 | -17.74% |
| 24h chain fees | 5,733,581.35 | 5,777,810.93 | +0.77% |

### Change over 30d (vs run at 2026-11-16T14:07:40Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,536.76 | 1,562.17 | +1.65% |
| Average non-vote TPS | 1,536.76 | 1,562.16 | +1.65% |
| Average slot time (ms) | 214.90 | 216.90 | +0.93% |
| Active validators | 662.00 | 635.00 | -4.08% |
| Delinquent validators | 37.00 | 47.00 | +27.03% |
| Solana TVL | 4,696,110,297.00 | 3,915,593,377.00 | -16.62% |
| SOL price | 70.75 | 55.64 | -21.36% |
| Stablecoin supply | 14,341,479,831.00 | 13,184,720,066.00 | -8.07% |
| 24h DEX volume | 1,352,559,060.09 | 996,633,053.00 | -26.32% |
| 24h chain fees | 7,199,120.53 | 5,777,810.93 | -19.74% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 22.3s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
