# Solana Ecosystem Pulse

**Generated:** 2026-12-05T23:32:13Z · **Schema:** `1.0.0` · **Collection time:** 14.7s · **Sources OK:** 40/41

> This file is regenerated end-to-end by `python run.py`. Nothing in it is hand-written; every number below carries its source in [Data sources](#data-sources).

**Network status: WATCH** - minor anomalies detected.

## At a glance

| Metric | Value | 24h |
|---|---:|---:|
| SOL price | $55.94 | -2.11% |
| Market cap | $33.18B | rank #7 |
| Total value locked | $4.00B | -10.50% |
| Stablecoin supply | $12.43B | +2.08% |
| DEX volume (24h) | $2.36B | -6.95% |
| Chain fees / REV (24h) | $8.63M | -19.48% |
| Non-vote TPS (1h avg) | 1,936 | peak 2,549 total |
| Active validators | 638 | 36 delinquent |
| Epoch 1106 | 39.68% complete | 260,571 slots left |

## Anomaly detection

Minor anomalies detected. 17 rules evaluated across two engines (threshold + robust z-score over 137 historical runs, sigma = 3.0).

Critical 0 · Serious 0 · Warning 3 · Info 1

| Severity | Finding | Detail | Engine |
|---|---|---|---|
| [WARNING] | Stake concentration is high | Nakamoto coefficient is 18: that many validators together control over a third of active stake. | `threshold` |
| [WARNING] | Solana TVL moved sharply (down 10.5% in 24h) | Solana TVL changed -10.5% over the last day, past the 6% alert band. | `threshold` |
| [WARNING] | Stablecoin supply is below its recent norm | Current 12,426,480,568.00 sits 4.0 sigma below the median of the last 137 runs (15,965,866,149.00, -22.2%). | `zscore` |
| [INFO] | Answering RPC node runs a release candidate | The endpoint that served this run reports agave 4.5.0-rc.1. | `threshold` |

## Network performance

- **Non-vote (user) TPS:** 1,936.3 average over the last 60 minutes; 1,743.8 in the latest sample.
- **Total TPS:** 1,936.3 average, 2,549.2 peak. Consensus votes account for 0.0% of all transactions.
- **Slot time:** 213.4 ms average (target 400 ms), worst 1-minute bucket 219.0 ms.
- **Block height:** 455,973,071 at absolute slot 477,963,429.
- **Epoch 1106:** slot 171,429 of 432,000 (39.68% complete).
- **Client:** agave `4.5.0-rc.1`, feature set `1114245175`. Inflation 3.526% annualised.

**Public RPC endpoint health this run**

| Endpoint | Healthy | Latency |
|---|:--:|---:|
| `api.mainnet-beta.solana.com` | yes | 113 ms |
| `solana-rpc.publicnode.com` | yes | 39 ms |
| `api.mainnet.solana.com` | yes | 45 ms |

## Validators & stake

- **638 active** validators, **36 delinquent** (5.34% by count, 0.060% by stake).
- **Total stake:** 416,118,878 SOL ($23.28B); stake rate 65.14% of total supply.
- **Concentration:** Nakamoto coefficient **18**; top 10 hold 24.77% and top 33 hold 46.39% of active stake.
- **Commission:** median 5.0%, mean 13.22%; 210 validators at 0% and 62 at 100%.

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

- **SOL:** $55.94 (-2.11% 24h, -20.70% 7d, -37.52% 30d). Market cap $33.18B, 24h volume $7.71B (23.25% of cap). Price source: `coingecko`.
- **TVL:** $4.00B across 349 protocols - rank #2 of 426 chains, 7.07% of all tracked chain TVL. -13.74% over 7d, -64.7% from its ATH.
- **Stablecoins:** $12.43B circulating on Solana (-7.19% 7d) - $3.10 of stablecoin per dollar locked in DeFi (stablecoins are not a subset of DeFi TVL, so this ratio can exceed 1).
- **DEX volume:** $2.36B in 24h, $10.37B over 7d across 151 venues. Volume/TVL turnover 0.589x per day.
- **REV (chain fees):** $8.63M in 24h, $242.52M over 30d. Retained chain revenue $2.94M (34.1% of fees). Annualised fees are 9.50% of market cap.
- **Transaction fees:** base fee 5,000 lamports; median priority fee 0.00 micro-lamports/CU across 150 recent slots (0.0% of slots carried one). A modelled 200k-CU transaction costs 0.000005000 SOL (~$0.00).
- **Supply:** 593,057,087 SOL circulating of 638,771,007 total (92.84%).

## Ecosystem

### Top protocols by TVL on Solana

| # | Protocol | Category | TVL | 1d | 7d |
|--:|---|---|--:|--:|--:|
| 1 | Kamino Lend | Lending | $979.26M | +1.8% | -13.5% |
| 2 | Jupiter Lend | Lending | $863.17M | +4.5% | -10.2% |
| 3 | Sanctum Validator LSTs | Liquid Staking | $796.35M | -23.0% | -37.4% |
| 4 | Raydium AMM | Dexs | $644.50M | +1.6% | -18.5% |
| 5 | Jito Liquid Staking | Liquid Staking | $575.47M | -5.4% | -20.4% |
| 6 | Binance Staked SOL | Liquid Staking | $524.94M | +1.7% | -28.6% |
| 7 | Jupiter Perpetual Exchange | Derivatives | $492.69M | -5.3% | -13.6% |
| 8 | Sentora Curator | Risk Curators | $347.65M | -2.0% | -3.0% |
| 9 | CCIP | Bridge | $286.94M | -1.9% | +4.0% |
| 10 | Jupiter Staked SOL | Liquid Staking | $265.38M | +1.6% | -29.7% |
| 11 | Huma | RWA | $230.50M | -3.2% | -6.7% |
| 12 | Orca DEX | Dexs | $201.65M | -7.2% | -12.3% |

The top five protocols hold 41.9% of Solana's tracked TVL. Summed across all 349 protocols the total is $9.21B. The per-protocol sum runs higher than the headline chain TVL because DeFiLlama strips double-counted value (liquid-staking tokens redeposited as lending collateral, and similar) from chain totals but reports it in each protocol's own figure. Both numbers are correct; they answer different questions.

**TVL by category:** Liquid Staking 35.5% · Lending 21.7% · Dexs 15.6% · Derivatives 6.0% · Risk Curators 4.8% · Bridge 4.7%

### Tokenised assets

$479.38M of tokenised real-world assets and equities are locked on Solana - 5.206% of chain TVL.

- Huma (RWA): $230.50M
- Solstice (Basis Trading): $187.52M
- JupUSD (Basis Trading): $35.99M
- Solomon USDv (Basis Trading): $9.60M
- Unitas USDu (Basis Trading): $6.82M

*Tokenised real-world assets and equities on Solana, summed from DeFiLlama categories Basis Trading, RWA, RWA Lending, Tokenized Equities, Treasury Bonds. This is locked value, not traded volume - keyless per-venue equity volume is not published.*

## News, releases & upcoming upgrades

### Validator client releases (Agave)

| Tag | Published | Channel |
|---|---|---|
| [v4.5.0-rc.1](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | 2026-11-27 | stable |
| [v4.4.2](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | 2026-11-27 | stable |
| [v4.5.0-rc.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) | 2026-11-25 | pre-release |
| [v5.0.0-alpha.1](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.1) | 2026-11-19 | pre-release |
| [v4.5.0-beta.0](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-beta.0) | 2026-11-06 | pre-release |

### Open SIMD proposals (live from the SIMD repository)

- [SIMD-0674: SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) - updated 2026-12-03
- [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) - updated 2026-12-03
- [SIMD-0714: SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) - updated 2026-12-02
- [Bump picomatch from 2.3.1 to 2.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/679) - updated 2026-12-02
- [Bump js-yaml from 4.1.0 to 4.3.2](https://github.com/solana-foundation/solana-improvement-documents/pull/680) - updated 2026-12-02
- [Bump uuid and @actions/core](https://github.com/solana-foundation/solana-improvement-documents/pull/681) - updated 2026-12-02
- [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) - updated 2026-12-01
- [SIMD-0675: SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) - updated 2026-12-01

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

### Change over 24h (vs run at 2026-12-04T19:58:39Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 2,414.23 | 1,936.29 | -19.80% |
| Average non-vote TPS | 2,414.23 | 1,936.29 | -19.80% |
| Average slot time (ms) | 215.60 | 213.40 | -1.02% |
| Active validators | 637.00 | 638.00 | +0.16% |
| Delinquent validators | 36.00 | 36.00 | +0.00% |
| Solana TVL | 4,259,973,429.00 | 4,002,461,792.00 | -6.04% |
| SOL price | 62.25 | 55.94 | -10.14% |
| Stablecoin supply | 12,173,660,054.00 | 12,426,480,568.00 | +2.08% |
| 24h DEX volume | 2,532,778,955.67 | 2,356,731,885.91 | -6.95% |
| 24h chain fees | 10,718,480.96 | 8,633,563.50 | -19.45% |

### Change over 7d (vs run at 2026-11-28T23:01:43Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,693.94 | 1,936.29 | +14.31% |
| Average non-vote TPS | 1,693.94 | 1,936.29 | +14.31% |
| Average slot time (ms) | 212.80 | 213.40 | +0.28% |
| Active validators | 655.00 | 638.00 | -2.60% |
| Delinquent validators | 10.00 | 36.00 | +260.00% |
| Solana TVL | 4,572,857,662.00 | 4,002,461,792.00 | -12.47% |
| SOL price | 70.55 | 55.94 | -20.71% |
| Stablecoin supply | 13,388,667,279.00 | 12,426,480,568.00 | -7.19% |
| 24h DEX volume | 1,031,541,693.38 | 2,356,731,885.91 | +128.47% |
| 24h chain fees | 5,787,664.67 | 8,633,563.50 | +49.17% |

### Change over 30d (vs run at 2026-11-05T22:57:47Z)

| Metric | Then | Now | Change |
|---|--:|--:|--:|
| Average TPS | 1,837.49 | 1,936.29 | +5.38% |
| Average non-vote TPS | 1,837.49 | 1,936.29 | +5.38% |
| Average slot time (ms) | 213.90 | 213.40 | -0.23% |
| Active validators | 662.00 | 638.00 | -3.63% |
| Delinquent validators | 32.00 | 36.00 | +12.50% |
| Solana TVL | 5,293,425,753.00 | 4,002,461,792.00 | -24.39% |
| SOL price | 89.52 | 55.94 | -37.51% |
| Stablecoin supply | 15,182,475,286.00 | 12,426,480,568.00 | -18.15% |
| 24h DEX volume | 2,385,538,829.94 | 2,356,731,885.91 | -1.21% |
| 24h chain fees | 11,227,806.64 | 8,633,563.50 | -23.11% |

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

This run made 41 HTTP calls (40 succeeded, 1 failed) in 14.6s of wall time.

<details><summary>Failed calls this run (the report degrades, it does not break)</summary>

- `solana.com:news_rss` - HTTP 429 (3 attempts)

</details>

---

Generated by [solana-ecosystem-pulse](https://github.com/antheducation/solana-ecosystem-pulse) - Python standard library only, zero API keys, zero installed packages.
