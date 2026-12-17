# Solana Ecosystem Pulse

**Generated:** 2026-12-17T17:40:10Z · **Schema:** `1.0.0` · **Collection time:** 23.4s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $58.19 | +9.13% |
| Market cap | $34.66B | rank #7 |
| Total value locked | $4.02B | +3.38% |
| Stablecoin supply | $13.09B | -0.72% |
| DEX volume (24h) | $1.14B | +6.26% |
| Chain fees / REV (24h) | $6.02M | +2.85% |
| Non-vote TPS (1h avg) | 2,580 | peak 3,353 total |
| Active validators | 638 | 45 delinquent |
| Epoch 1117 | 34.41% complete | 283,329 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 146 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 2 · Info 0

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | SOL price moved sharply (up 9.1% in 24h) | SOL price changed +9.1% over the last day, past the 8% alert band. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 2,580.1 average over the last 60 minutes; 2,318.8 in the latest sample.
- **Total TPS:** 2,580.1 average, 3,353.0 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 215.0 ms average (target 400 ms), worst 1-minute bucket 222.2 ms.
- **Block height:** 460,694,574 at absolute slot 482,692,671.
- **Epoch 1117:** slot 148,671 of 432,000 (34.41% complete).
- **Client:** agave `4.5.1`, feature set `1114245175`. Inflation 3.508% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 152 ms |
| `solana-rpc.publicnode.com` | yes | 122 ms |
| `api.mainnet.solana.com` | yes | 153 ms |

## Validators & stake

- **638 active** validators, **45 delinquent** (6.59% by count, 0.012% by stake).
- **Total stake:** 413,133,586 SOL ($24.04B); stake rate 64.61% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 25.14% and top 33 hold 46.26% of active stake.
- **Commission:** median 5.0%, mean 13.40%; 206 validators at 0% and 62 at 100%.

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|--:|---|--:|--:|--:|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,516,919 | 3.998% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,375,158 | 3.964% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,059,286 | 2.677% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,366,289 | 2.509% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,980,527 | 2.416% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,151,826 | 2.215% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,907,483 | 2.156% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,073,209 | 1.954% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,932,691 | 1.678% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,498,498 | 1.573% | 5% |

## Economics

- **SOL:** $58.19 (+9.13% 24h, -1.83% 7d, -19.18% 30d). Market cap $34.66B, 24h volume $2.28B (6.57% of cap). Price source: `coingecko`.
- **TVL:** $4.02B across 367 protocols - rank #2 of 427 chains, 6.80% of all tracked chain TVL. -6.17% over 7d, -59.5% from its ATH.
- **Stablecoins:** $13.09B circulating on Solana (-4.56% 7d) - $3.26 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $1.14B in 24h, $6.74B over 7d across 156 venues. Volume/TVL turnover 0.282x per day.
- **REV (chain fees):** $6.02M in 24h, $213.73M over 30d. Retained chain revenue $2.29M (38.1% of fees). Annualised fees are 6.34% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 595,652,473 SOL circulating of 639,435,398 total (93.15%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Jupiter Lend | Lending | $911.23M | +5.3% | -0.1% |
| 2 | Kamino Lend | Lending | $874.33M | +4.2% | -14.9% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $728.42M | +6.1% | -9.0% |
| 4 | Raydium AMM | Dexs | $648.38M | +4.8% | -4.9% |
| 5 | Jito Liquid Staking | Liquid Staking | $571.50M | +6.3% | -8.5% |
| 6 | Jupiter Perpetual Exchange | Derivatives | $521.34M | +5.6% | -3.2% |
| 7 | Binance Staked SOL | Liquid Staking | $492.05M | +6.6% | -12.3% |
| 8 | Sentora Curator | Risk Curators | $355.48M | +0.8% | +0.9% |
| 9 | CCIP | Bridge | $308.68M | +3.0% | +6.1% |
| 10 | Jupiter Staked SOL | Liquid Staking | $275.96M | +6.8% | -6.5% |
| 11 | Huma | RWA | $246.66M | +3.8% | -7.0% |
| 12 | PumpSwap | Dexs | $205.02M | +21.3% | -4.2% |

The top five protocols hold 41.0% of Solana's tracked TVL. Summed across all 367 protocols the total is $9.11B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 34.2% · Lending 21.3% · Dexs 15.8% · Derivatives 6.3% · Risk Curators 5.2% · Bridge 5.1%

### Tokenised assets

$484.77M of tokenised real-world assets and equities are locked on Solana - 5.321% of chain TVL.

- Huma (RWA): $246.66M
- Solstice (Basis Trading): $185.11M
- Ethena USDtb (RWA): $30.27M
- BitFi Basis (Basis Trading): $10.19M
- Unitas USDu (Basis Trading): $6.34M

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

- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-17
- [SIMD-0772: SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) - updated 2026-12-17
- [SIMD-0676: Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) - updated 2026-12-16
- [SIMD-0630: SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) - updated 2026-12-15
- [amend 558: support multiple leaders](https://github.com/solana-foundation/solana-improvement-documents/pull/767) - updated 2026-12-14
- [SIMD-0723: SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) - updated 2026-12-12
- [SIMD-0503: SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) - updated 2026-12-10
- [SIMD-0326: Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) - updated 2026-12-09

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

### Change over 24h (vs run at 2026-12-16T20:29:36Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,106.39 | 2,580.05 | +22.49% |
| Average non-vote TPS | 2,106.39 | 2,580.05 | +22.49% |
| Average slot time (ms) | 217.70 | 215.00 | -1.24% |
| Active validators | 637.00 | 638.00 | +0.16% |
| Delinquent validators | 45.00 | 45.00 | +0.00% |
| Solana TVL | 3,801,417,997.00 | 4,020,921,074.00 | +5.77% |
| SOL price | 53.82 | 58.19 | +8.12% |
| Stablecoin supply | 13,184,681,594.00 | 13,089,034,821.00 | -0.73% |
| 24h DEX volume | 1,068,802,513.00 | 1,135,754,118.76 | +6.26% |
| 24h chain fees | 5,858,433.76 | 6,019,063.05 | +2.74% |

### Change over 7d (vs run at 2026-12-10T11:47:30Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,174.74 | 2,580.05 | +119.63% |
| Average non-vote TPS | 1,174.74 | 2,580.05 | +119.63% |
| Average slot time (ms) | 214.50 | 215.00 | +0.23% |
| Active validators | 635.00 | 638.00 | +0.47% |
| Delinquent validators | 40.00 | 45.00 | +12.50% |
| Solana TVL | 4,210,219,892.00 | 4,020,921,074.00 | -4.50% |
| SOL price | 59.89 | 58.19 | -2.84% |
| Stablecoin supply | 13,716,900,722.00 | 13,089,034,821.00 | -4.58% |
| 24h DEX volume | 1,244,939,418.38 | 1,135,754,118.76 | -8.77% |
| 24h chain fees | 6,186,821.57 | 6,019,063.05 | -2.71% |

### Change over 30d (vs run at 2026-11-17T15:00:27Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,920.75 | 2,580.05 | +34.33% |
| Average non-vote TPS | 1,920.75 | 2,580.05 | +34.33% |
| Average slot time (ms) | 215.30 | 215.00 | -0.14% |
| Active validators | 661.00 | 638.00 | -3.48% |
| Delinquent validators | 5.00 | 45.00 | +800.00% |
| Solana TVL | 4,802,561,637.00 | 4,020,921,074.00 | -16.28% |
| SOL price | 73.69 | 58.19 | -21.03% |
| Stablecoin supply | 14,334,215,667.00 | 13,089,034,821.00 | -8.69% |
| 24h DEX volume | 1,479,923,822.31 | 1,135,754,118.76 | -23.26% |
| 24h chain fees | 8,328,280.55 | 6,019,063.05 | -27.73% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 23.4s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
