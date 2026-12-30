# Telegram-First EGX Scanner Report

Scan phase: Intraday liquidity update
Generated UTC: 2026-12-30T15:44:08.923130+00:00
Generated Cairo: 2026-12-30 17:44
Run timing: target 11:00 Cairo | generated Cairo 2026-12-30 17:44 | cron 0 8 * * 0-4
Trigger: scheduled cron=0 8 * * 0-4 mapped to intraday; Cairo now 2026-12-30 17:43

## Control Center
- Action tickets: 0 prioritized signal(s)
- BUY-ready candidates: 0
- Data quality issues: 3
- Tradeable price/liquidity tickers: 187/187
- Top sector: Agriculture & Food Production

## Market Context
- Market trend: Unavailable
- Source: Market context unavailable
- As of: None
- Freshness: MISSING
- EGX30 regime: BEARISH / above MA20 35.0% / above MA50 35.0%
- EGX70 regime: BEARISH / above MA20 50.0% / above MA50 30.0%
- Sector breadth: 33.33%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- COMI.CA: liquidity=280340096.0 spike=1.14 score=21.75
- ARAB.CA: liquidity=238272743.73 spike=2.21 score=22.59
- CCAP.CA: liquidity=193734390.63 spike=0.59 score=17.36
- LUTS.CA: liquidity=190093127.9 spike=3.93 score=22.34
- HRHO.CA: liquidity=167697071.0 spike=1.94 score=10.62

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- EGSA.CA: spike=4.08 liquidity=6458.4 outlook=CONSTRUCTIVE score=60 buy_ready=False
- LUTS.CA: spike=3.93 liquidity=190093127.9 outlook=CONSTRUCTIVE score=55.86 buy_ready=False
- NCCW.CA: spike=3.8 liquidity=81227464.9 outlook=BULLISH_WATCH score=77.86 buy_ready=False
- ICID.CA: spike=3.68 liquidity=32567025.11 outlook=CONSTRUCTIVE score=58.86 buy_ready=False
- ALCN.CA: spike=3.51 liquidity=19683493.5 outlook=BULLISH_WATCH score=72.06 buy_ready=False

## Sector Leaderboard
- #1 Agriculture & Food Production: score=12.09 5d=3.88% 20d=10.07% aboveMA50=100.0%
- #2 Telecommunications: score=10.2 5d=-0.47% 20d=4.45% aboveMA50=100.0%
- #3 Tourism & Leisure: score=8.95 5d=2.59% 20d=-2.64% aboveMA50=100.0%
- #4 Textiles: score=7.65 5d=4.38% 20d=-0.02% aboveMA50=75.0%
- #5 Technology & Distribution: score=7.29 5d=6.01% 20d=-8.18% aboveMA50=100.0%
- #6 Transportation & Logistics: score=6.06 5d=2.21% 20d=-2.96% aboveMA50=50.0%
- #7 Fintech & Payments: score=5.88 5d=1.09% 20d=-1.16% aboveMA50=100.0%
- #8 Banking & Financials: score=3.67 5d=0.64% 20d=-1.64% aboveMA50=60.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- MHOT.CA: BULLISH_WATCH score=100 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=No major short-term scanner risk flags.
- IFAP.CA: BULLISH_WATCH score=96 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=momentum is extended; close to resistance
- MPCO.CA: BULLISH_WATCH score=84 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- ETEL.CA: BULLISH_WATCH score=82 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling; momentum is extended
- NCCW.CA: BULLISH_WATCH score=77.86 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- ACGC.CA: BULLISH_WATCH score=77.65 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- ARAB.CA: BULLISH_WATCH score=76.92 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=momentum is extended; sector is not leading
- GIHD.CA: BULLISH_WATCH score=76.86 liquidity=TRADEABLE sector=IMPROVING risk=sector is not leading
- COPR.CA: BULLISH_WATCH score=76.86 liquidity=TRADEABLE sector=IMPROVING risk=sector is not leading
- EFIH.CA: BULLISH_WATCH score=74.88 liquidity=TRADEABLE sector=IMPROVING risk=close to resistance

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=2.64 buy_ready=False sector_rank=17 price=201.02 support=200.06 resistance=238.9 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=26.78 liquidity=4238707.81 spike=1.03
- ABUK.CA: score=17.27 buy_ready=False sector_rank=18 price=69.9 support=66.87 resistance=84.6 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=60.05 liquidity=18862655.21 spike=0.18
- ACAMD.CA: score=11.68 buy_ready=False sector_rank=17 price=1.71 support=1.57 resistance=2.02 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=155498644.85 spike=1.67
- ACGC.CA: score=14.98 buy_ready=False sector_rank=4 price=13.55 support=12.81 resistance=13.98 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=1579279.62 spike=0.25
- ADCI.CA: score=0.62 buy_ready=False sector_rank=17 price=209.96 support=204.67 resistance=241.46 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=26.41 liquidity=271268.33 spike=0.24
- ADIB.CA: score=16.47 buy_ready=False sector_rank=8 price=45.65 support=44.26 resistance=48.8 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=41.55 liquidity=17071091.97 spike=0.64
- ADPC.CA: score=12.19 buy_ready=False sector_rank=17 price=2.97 support=2.65 resistance=3.04 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=56.1 liquidity=1845457.04 spike=0.71
- AFDI.CA: score=8.36 buy_ready=False sector_rank=17 price=47.17 support=45.4 resistance=54.9 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=40.67 liquidity=1011324.76 spike=0.21
- AFMC.CA: score=9.88 buy_ready=False sector_rank=17 price=121.21 support=116.0 resistance=137.66 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=42.97 liquidity=3537998.66 spike=0.42
- AJWA.CA: score=10.31 buy_ready=False sector_rank=17 price=307.01 support=298.18 resistance=327.7 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=51.38 liquidity=2961418.55 spike=0.14
- ALCN.CA: score=24.4 buy_ready=False sector_rank=6 price=30.25 support=27.98 resistance=32.3 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=46.17 liquidity=19683493.5 spike=3.51
- ALUM.CA: score=5.85 buy_ready=False sector_rank=17 price=18.8 support=18.01 resistance=21.08 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=47.26 liquidity=501753.18 spike=0.35
- AMER.CA: score=19.61 buy_ready=False sector_rank=12 price=3.91 support=3.38 resistance=4.26 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=54.3 liquidity=98540177.97 spike=1.22
- AMES.CA: score=15.34 buy_ready=False sector_rank=17 price=32.7 support=31.25 resistance=39.4 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=41.34 liquidity=23545864.45 spike=0.37
- AMIA.CA: score=10.34 buy_ready=False sector_rank=17 price=14.22 support=13.86 resistance=16.56 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=34.47 liquidity=8999639.09 spike=0.96
- AMOC.CA: score=19.16 buy_ready=False sector_rank=13 price=11.22 support=10.48 resistance=12.53 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=46.03 liquidity=16108296.32 spike=0.31
- APSW.CA: score=7.47 buy_ready=False sector_rank=17 price=7.47 support=7.21 resistance=7.69 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=59.52 liquidity=128551.23 spike=0.36
- ARAB.CA: score=22.59 buy_ready=False sector_rank=12 price=0.29 support=0.26 resistance=0.32 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=65.63 liquidity=238272743.73 spike=2.21
- ARCC.CA: score=7.56 buy_ready=False sector_rank=20 price=55.7 support=53.69 resistance=64.56 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=28.18 liquidity=19353633.67 spike=0.52
- AREH.CA: score=23.14 buy_ready=False sector_rank=17 price=1.23 support=0.98 resistance=1.24 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=70.73 liquidity=39222069.64 spike=2.4
- ASCM.CA: score=8.06 buy_ready=False sector_rank=17 price=47.9 support=44.7 resistance=59.95 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=31.29 liquidity=6712897.81 spike=0.34
- ASPI.CA: score=10.52 buy_ready=False sector_rank=17 price=0.31 support=0.29 resistance=0.34 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=5179138.15 spike=0.24
- ATLC.CA: score=8.33 buy_ready=False sector_rank=15 price=4.97 support=4.75 resistance=5.72 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=35.54 liquidity=2585080.78 spike=0.29
- ATQA.CA: score=15.27 buy_ready=False sector_rank=18 price=9.2 support=8.82 resistance=10.35 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=40.64 liquidity=14713320.49 spike=0.59
- AXPH.CA: score=0.01 buy_ready=False sector_rank=17 price=1208.15 support=1200.0 resistance=1320.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=4.43 liquidity=662066.21 spike=0.33
- BINV.CA: score=3.45 buy_ready=False sector_rank=10 price=49.5 support=48.0 resistance=54.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=33.13 liquidity=1089000.0 spike=0.68
- BIOC.CA: score=14.34 buy_ready=False sector_rank=17 price=315.66 support=301.5 resistance=408.8 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=41.98 liquidity=20433303.36 spike=0.39
- BTFH.CA: score=10.74 buy_ready=False sector_rank=15 price=2.05 support=2.01 resistance=2.26 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=20.83 liquidity=50743470.47 spike=0.86
- CAED.CA: score=0.4 buy_ready=False sector_rank=17 price=90.1 support=88.2 resistance=105.8 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=28.4 liquidity=2059055.27 spike=0.4
- CANA.CA: score=11.47 buy_ready=False sector_rank=8 price=30.4 support=29.9 resistance=33.98 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=17.58 liquidity=14161353.42 spike=0.75
- CCAP.CA: score=17.36 buy_ready=False sector_rank=10 price=5.77 support=5.24 resistance=5.94 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=65.28 liquidity=193734390.63 spike=0.59
- CCRS.CA: score=12.61 buy_ready=False sector_rank=17 price=2.21 support=2.1 resistance=2.61 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=41.89 liquidity=5263384.71 spike=0.21
- CEFM.CA: score=-0.39 buy_ready=False sector_rank=17 price=112.8 support=109.01 resistance=123.99 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=30.84 liquidity=265531.21 spike=0.56
- CERA.CA: score=12.02 buy_ready=False sector_rank=17 price=0.94 support=0.9 resistance=1.05 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=35.98 liquidity=6671716.25 spike=0.67
- CFGH.CA: score=-1.66 buy_ready=False sector_rank=17 price=0.1 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=614.04 spike=0.5
- CICH.CA: score=13.47 buy_ready=False sector_rank=15 price=10.28 support=9.25 resistance=10.3 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=61.68 liquidity=732881.74 spike=0.37
- CIEB.CA: score=8.79 buy_ready=False sector_rank=8 price=23.0 support=22.58 resistance=24.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=38.76 liquidity=1317854.0 spike=0.17
- CIRA.CA: score=15.28 buy_ready=False sector_rank=11 price=37.7 support=34.6 resistance=38.9 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=49.27 liquidity=2950251.26 spike=0.52
- CLHO.CA: score=17.96 buy_ready=False sector_rank=14 price=13.56 support=11.77 resistance=14.7 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=57.35 liquidity=24081787.83 spike=1.1
- CNFN.CA: score=12.16 buy_ready=False sector_rank=15 price=3.96 support=3.62 resistance=4.16 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=58.21 liquidity=1419770.89 spike=0.56
- COMI.CA: score=21.75 buy_ready=False sector_rank=8 price=128.0 support=122.1 resistance=129.97 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=55.67 liquidity=280340096.0 spike=1.14
- COPR.CA: score=19.34 buy_ready=False sector_rank=17 price=0.46 support=0.42 resistance=0.54 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=60.76 liquidity=33991147.26 spike=0.82
- COSG.CA: score=20.76 buy_ready=False sector_rank=17 price=1.83 support=1.24 resistance=1.85 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=87.14 liquidity=105797203.22 spike=2.21
- CPCI.CA: score=0.54 buy_ready=False sector_rank=17 price=463.31 support=431.2 resistance=543.99 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=30.53 liquidity=1195803.1 spike=0.38
- CSAG.CA: score=10.55 buy_ready=False sector_rank=6 price=34.49 support=33.3 resistance=37.69 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=35.32 liquidity=1149379.31 spike=0.18
- DAPH.CA: score=4.12 buy_ready=False sector_rank=17 price=77.4 support=72.5 resistance=92.25 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=30.62 liquidity=3780448.27 spike=0.45
- DEIN.CA: score=3.34 buy_ready=False sector_rank=17 price=8.66 support=8.66 resistance=12.42 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- DOMT.CA: score=16.59 buy_ready=False sector_rank=9 price=23.14 support=21.6 resistance=25.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=43.51 liquidity=7448511.26 spike=2.36
- DSCW.CA: score=11.76 buy_ready=False sector_rank=17 price=1.39 support=1.32 resistance=1.51 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=4418333.18 spike=0.53
- DTPP.CA: score=15.34 buy_ready=False sector_rank=17 price=52.81 support=49.2 resistance=59.98 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=45.8 liquidity=11936327.75 spike=0.88
- EALR.CA: score=4.26 buy_ready=False sector_rank=17 price=275.05 support=261.09 resistance=311.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=36.62 liquidity=914266.16 spike=0.35
- EASB.CA: score=9.63 buy_ready=False sector_rank=17 price=4.6 support=4.1 resistance=5.87 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=55.37 liquidity=4265170.51 spike=1.01
- EAST.CA: score=9.42 buy_ready=False sector_rank=9 price=32.36 support=32.02 resistance=34.5 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=30.59 liquidity=14142064.55 spike=0.07
- EBSC.CA: score=5.09 buy_ready=False sector_rank=17 price=1.6 support=1.51 resistance=1.88 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=3742452.86 spike=0.72
- ECAP.CA: score=-1.25 buy_ready=False sector_rank=17 price=25.9 support=24.8 resistance=29.89 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=32.13 liquidity=401708.99 spike=0.27
- EDFM.CA: score=7.15 buy_ready=False sector_rank=17 price=357.7 support=344.02 resistance=362.8 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=77.2 liquidity=443190.32 spike=1.18
- EEII.CA: score=2.45 buy_ready=False sector_rank=17 price=1.91 support=1.88 resistance=2.13 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=4108448.13 spike=0.58
- EFIC.CA: score=6.29 buy_ready=False sector_rank=18 price=143.58 support=140.01 resistance=170.9 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=21.47 liquidity=6022606.76 spike=0.83
- EFID.CA: score=21.6 buy_ready=False sector_rank=9 price=22.57 support=20.4 resistance=23.1 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=66.58 liquidity=44859634.85 spike=2.09
- EFIH.CA: score=23.45 buy_ready=False sector_rank=7 price=24.65 support=22.9 resistance=25.03 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=58.12 liquidity=25149383.96 spike=1.05
- EGAL.CA: score=15.27 buy_ready=False sector_rank=18 price=279.04 support=265.01 resistance=303.48 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=37.7 liquidity=20435774.07 spike=0.71
- EGAS.CA: score=1.93 buy_ready=False sector_rank=13 price=45.52 support=45.03 resistance=52.88 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=19.72 liquidity=2671705.39 spike=1.05
- EGBE.CA: score=10.48 buy_ready=False sector_rank=8 price=0.5 support=0.48 resistance=0.5 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=49.09 liquidity=10888.18 spike=0.18
- EGCH.CA: score=11.66 buy_ready=False sector_rank=18 price=9.6 support=9.1 resistance=10.62 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=43.82 liquidity=6392947.45 spike=0.41
- EGSA.CA: score=20.41 buy_ready=False sector_rank=2 price=8.97 support=8.88 resistance=9.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=6458.4 spike=4.08
- EGTS.CA: score=16.17 buy_ready=False sector_rank=12 price=12.37 support=11.01 resistance=13.99 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=48.29 liquidity=15265247.84 spike=0.67
- EHDR.CA: score=7.29 buy_ready=False sector_rank=17 price=1.98 support=1.85 resistance=2.17 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=38.24 liquidity=1941740.48 spike=0.37
- ELEC.CA: score=10.38 buy_ready=False sector_rank=21 price=0.89 support=0.87 resistance=1.64 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=19.94 liquidity=68688653.83 spike=2.99
- ELKA.CA: score=7.65 buy_ready=False sector_rank=17 price=1.36 support=1.28 resistance=1.49 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=43.33 liquidity=2307551.46 spike=0.38
- ELNA.CA: score=9.34 buy_ready=False sector_rank=17 price=41.28 support=39.22 resistance=41.28 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ELSH.CA: score=15.78 buy_ready=False sector_rank=17 price=10.4 support=9.5 resistance=11.5 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=46.49 liquidity=23761180.73 spike=1.22
- ELWA.CA: score=11.04 buy_ready=False sector_rank=17 price=1.05 support=0.91 resistance=1.14 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=46.53 liquidity=1559592.23 spike=2.07
- EMFD.CA: score=10.17 buy_ready=False sector_rank=12 price=11.9 support=11.7 resistance=13.09 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=29.51 liquidity=10815707.35 spike=0.57
- ENGC.CA: score=0.12 buy_ready=False sector_rank=17 price=33.91 support=32.2 resistance=38.6 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=33.14 liquidity=1778918.59 spike=0.42
- EOSB.CA: score=6.35 buy_ready=False sector_rank=17 price=1.61 support=1.56 resistance=1.69 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=1704.99 spike=0.06
- EPCO.CA: score=11.03 buy_ready=False sector_rank=17 price=8.4 support=8.04 resistance=9.24 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=54.03 liquidity=688774.77 spike=0.22
- EPPK.CA: score=7.34 buy_ready=False sector_rank=17 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=25.4 buy_ready=False sector_rank=2 price=144.02 support=129.03 resistance=147.45 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=63.05 liquidity=121072576.89 spike=0.58
- ETRS.CA: score=13.53 buy_ready=False sector_rank=17 price=11.47 support=10.76 resistance=11.77 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=53.74 liquidity=2182442.83 spike=0.09
- EXPA.CA: score=18.0 buy_ready=False sector_rank=8 price=13.31 support=12.7 resistance=14.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=46.15 liquidity=9529534.38 spike=0.92
- FAIT.CA: score=13.97 buy_ready=False sector_rank=8 price=48.58 support=45.05 resistance=49.96 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=54.21 liquidity=2817008.57 spike=1.34
- FAITA.CA: score=12.48 buy_ready=False sector_rank=8 price=1.03 support=1.0 resistance=1.03 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=66.67 liquidity=9548.1 spike=0.26
- FERC.CA: score=-0.3 buy_ready=False sector_rank=18 price=56.36 support=50.6 resistance=68.39 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=28.69 liquidity=1429853.22 spike=0.42
- FWRY.CA: score=18.35 buy_ready=False sector_rank=7 price=17.87 support=17.04 resistance=18.94 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=40.49 liquidity=32605675.01 spike=0.51
- GBCO.CA: score=15.7 buy_ready=False sector_rank=16 price=19.3 support=17.85 resistance=22.79 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=35.75 liquidity=33060416.19 spike=0.54
- GDWA.CA: score=7.53 buy_ready=False sector_rank=17 price=0.5 support=0.49 resistance=0.55 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=39.39 liquidity=2186385.16 spike=0.58
- GGCC.CA: score=9.37 buy_ready=False sector_rank=17 price=0.49 support=0.46 resistance=0.54 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=43.62 liquidity=4022668.18 spike=0.53
- GIHD.CA: score=21.44 buy_ready=False sector_rank=17 price=52.2 support=47.0 resistance=55.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=56.08 liquidity=15010110.22 spike=1.05
- GMCI.CA: score=3.41 buy_ready=False sector_rank=17 price=1.46 support=1.39 resistance=1.61 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=38.46 liquidity=62772.7 spike=0.35
- GRCA.CA: score=20.24 buy_ready=False sector_rank=17 price=30.79 support=28.56 resistance=33.8 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=46.68 liquidity=10043698.3 spike=1.95
- GSSC.CA: score=5.41 buy_ready=False sector_rank=17 price=226.15 support=215.4 resistance=239.85 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=40.95 liquidity=64226.6 spike=0.12
- GTWL.CA: score=10.56 buy_ready=False sector_rank=17 price=39.91 support=37.25 resistance=57.99 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=16.85 liquidity=82196759.92 spike=1.11
- HDBK.CA: score=14.41 buy_ready=False sector_rank=8 price=97.02 support=91.5 resistance=103.44 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=40.75 liquidity=7942736.07 spike=0.35
- HELI.CA: score=18.31 buy_ready=False sector_rank=12 price=6.4 support=5.85 resistance=6.74 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=47.59 liquidity=44641031.07 spike=1.07
- HRHO.CA: score=10.62 buy_ready=False sector_rank=15 price=24.6 support=24.25 resistance=27.75 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=32.64 liquidity=167697071.0 spike=1.94
- ICID.CA: score=23.34 buy_ready=False sector_rank=17 price=22.27 support=17.25 resistance=22.89 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=81.76 liquidity=32567025.11 spike=3.68
- IDRE.CA: score=5.49 buy_ready=False sector_rank=17 price=37.99 support=37.41 resistance=43.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=42.31 liquidity=2149094.39 spike=1.0
- IFAP.CA: score=29.12 buy_ready=False sector_rank=1 price=17.1 support=15.31 resistance=17.3 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=67.37 liquidity=21781980.49 spike=2.86
- INFI.CA: score=15.97 buy_ready=False sector_rank=17 price=140.0 support=128.5 resistance=149.84 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=41.49 liquidity=6626060.0 spike=0.16
- IRON.CA: score=6.41 buy_ready=False sector_rank=18 price=23.91 support=22.51 resistance=26.52 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=42.22 liquidity=1134912.05 spike=0.21
- ISMA.CA: score=6.29 buy_ready=False sector_rank=17 price=19.34 support=18.02 resistance=22.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=46.72 liquidity=942399.53 spike=0.24
- ISMQ.CA: score=9.54 buy_ready=False sector_rank=18 price=6.55 support=6.18 resistance=7.2 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=42.48 liquidity=4263670.22 spike=0.6
- ISPH.CA: score=14.84 buy_ready=False sector_rank=14 price=9.62 support=9.04 resistance=10.49 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=37.1 liquidity=9087927.31 spike=0.31
- JUFO.CA: score=16.42 buy_ready=False sector_rank=9 price=20.75 support=19.54 resistance=22.5 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=38.72 liquidity=12912559.0 spike=0.78
- KABO.CA: score=22.46 buy_ready=False sector_rank=4 price=9.29 support=6.81 resistance=9.34 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=76.86 liquidity=61738450.56 spike=2.03
- KWIN.CA: score=6.14 buy_ready=False sector_rank=17 price=63.96 support=60.0 resistance=70.99 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=45.97 liquidity=800907.11 spike=0.23
- KZPC.CA: score=10.1 buy_ready=False sector_rank=17 price=9.57 support=8.85 resistance=11.7 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=43.45 liquidity=4752088.62 spike=0.52
- LCSW.CA: score=10.46 buy_ready=False sector_rank=20 price=29.5 support=28.86 resistance=40.6 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=20.07 liquidity=63989128.5 spike=2.45
- LUTS.CA: score=22.34 buy_ready=False sector_rank=17 price=0.57 support=0.49 resistance=0.64 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=54.95 liquidity=190093127.9 spike=3.93
- MAAL.CA: score=13.95 buy_ready=False sector_rank=17 price=5.75 support=5.7 resistance=6.45 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=39.52 liquidity=8603667.5 spike=0.43
- MASR.CA: score=16.04 buy_ready=False sector_rank=17 price=6.05 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=41.23 liquidity=27543085.67 spike=1.35
- MBSC.CA: score=15.56 buy_ready=False sector_rank=20 price=316.98 support=295.55 resistance=347.7 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=46.66 liquidity=16308621.57 spike=0.95
- MCQE.CA: score=16.82 buy_ready=False sector_rank=20 price=170.18 support=160.03 resistance=182.28 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=42.2 liquidity=15707953.68 spike=1.13
- MCRO.CA: score=18.56 buy_ready=False sector_rank=17 price=1.25 support=1.13 resistance=1.31 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=46.67 liquidity=34827352.5 spike=1.61
- MENA.CA: score=15.38 buy_ready=False sector_rank=12 price=6.55 support=5.8 resistance=7.07 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=58.04 liquidity=3208766.49 spike=0.68
- MEPA.CA: score=11.76 buy_ready=False sector_rank=17 price=1.32 support=1.2 resistance=1.37 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=55.17 liquidity=1417796.22 spike=0.23
- MFPC.CA: score=15.27 buy_ready=False sector_rank=18 price=35.8 support=34.65 resistance=45.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=42.72 liquidity=11681933.55 spike=0.1
- MFSC.CA: score=6.71 buy_ready=False sector_rank=17 price=32.59 support=31.14 resistance=35.75 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=37.77 liquidity=669170.47 spike=1.35
- MHOT.CA: score=23.25 buy_ready=False sector_rank=3 price=15.86 support=14.85 resistance=16.48 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=55.34 liquidity=8586350.05 spike=1.63
- MICH.CA: score=15.08 buy_ready=False sector_rank=17 price=42.2 support=40.0 resistance=48.5 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=44.46 liquidity=15813015.49 spike=1.37
- MILS.CA: score=5.7 buy_ready=False sector_rank=17 price=125.66 support=120.0 resistance=138.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=46.28 liquidity=358256.67 spike=0.14
- MIPH.CA: score=0.05 buy_ready=False sector_rank=14 price=750.0 support=730.0 resistance=790.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=25.12 liquidity=255000.0 spike=1.02
- MOED.CA: score=3.34 buy_ready=False sector_rank=17 price=0.45 support=0.44 resistance=0.52 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=29.91 liquidity=4992860.62 spike=0.78
- MOIL.CA: score=14.23 buy_ready=False sector_rank=13 price=0.69 support=0.65 resistance=0.69 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=53.42 liquidity=70204.28 spike=0.46
- MOIN.CA: score=8.15 buy_ready=False sector_rank=17 price=26.32 support=24.89 resistance=33.15 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=40.87 liquidity=2806580.53 spike=0.47
- MOSC.CA: score=5.24 buy_ready=False sector_rank=17 price=261.44 support=255.0 resistance=293.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=34.5 liquidity=5397167.41 spike=1.75
- MPCI.CA: score=16.92 buy_ready=False sector_rank=17 price=298.99 support=280.01 resistance=328.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=40.02 liquidity=94616279.38 spike=1.29
- MPCO.CA: score=24.4 buy_ready=False sector_rank=1 price=2.2 support=1.92 resistance=2.28 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=61.36 liquidity=47365000.03 spike=0.51
- MPRC.CA: score=15.68 buy_ready=False sector_rank=17 price=30.09 support=28.0 resistance=33.32 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=38.53 liquidity=13658061.7 spike=1.17
- MTIE.CA: score=17.7 buy_ready=False sector_rank=16 price=6.61 support=6.21 resistance=7.17 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=54.48 liquidity=11068200.65 spike=0.54
- NAHO.CA: score=7.35 buy_ready=False sector_rank=17 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=57.14 liquidity=5625.0 spike=0.28
- NCCW.CA: score=25.34 buy_ready=False sector_rank=17 price=5.59 support=5.12 resistance=5.83 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=54.43 liquidity=81227464.9 spike=3.8
- NEDA.CA: score=-0.47 buy_ready=False sector_rank=17 price=2.36 support=2.3 resistance=2.44 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=123579.03 spike=1.53
- NHPS.CA: score=18.9 buy_ready=False sector_rank=17 price=57.3 support=53.0 resistance=61.49 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=50.05 liquidity=8539017.79 spike=2.51
- NINH.CA: score=16.48 buy_ready=False sector_rank=17 price=13.82 support=12.91 resistance=15.37 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=42.97 liquidity=13780612.7 spike=1.57
- NIPH.CA: score=11.4 buy_ready=False sector_rank=14 price=219.0 support=210.0 resistance=279.99 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=34.22 liquidity=89178114.0 spike=1.32
- OBRI.CA: score=10.4 buy_ready=False sector_rank=17 price=22.17 support=20.01 resistance=23.97 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=50.65 liquidity=3057531.22 spike=0.61
- OCDI.CA: score=9.17 buy_ready=False sector_rank=12 price=23.15 support=22.2 resistance=26.1 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=24.51 liquidity=10560219.58 spike=0.53
- OCPH.CA: score=3.95 buy_ready=False sector_rank=17 price=174.36 support=170.0 resistance=193.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=38.84 liquidity=601367.64 spike=0.37
- ODIN.CA: score=10.12 buy_ready=False sector_rank=17 price=2.01 support=1.84 resistance=2.17 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=40.91 liquidity=4191087.16 spike=1.29
- OFH.CA: score=20.34 buy_ready=False sector_rank=17 price=0.73 support=0.62 resistance=0.77 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=46.91 liquidity=12856318.12 spike=0.81
- OIH.CA: score=20.96 buy_ready=False sector_rank=10 price=1.56 support=1.42 resistance=1.62 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=68014137.99 spike=2.3
- OLFI.CA: score=9.79 buy_ready=False sector_rank=9 price=19.59 support=18.5 resistance=20.69 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=51.26 liquidity=1369791.58 spike=0.36
- ORAS.CA: score=5.0 buy_ready=False sector_rank=19 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=16.17 buy_ready=False sector_rank=12 price=10.27 support=9.7 resistance=11.41 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=39.02 liquidity=51595588.81 spike=0.83
- ORWE.CA: score=11.65 buy_ready=False sector_rank=4 price=23.28 support=22.0 resistance=25.3 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=48.87 liquidity=2250361.27 spike=0.17
- PHAR.CA: score=15.76 buy_ready=False sector_rank=14 price=96.47 support=92.5 resistance=104.85 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=40.78 liquidity=16196927.32 spike=0.82
- PHDC.CA: score=16.17 buy_ready=False sector_rank=12 price=11.1 support=10.68 resistance=11.7 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=43.67 liquidity=55247021.8 spike=0.85
- PHTV.CA: score=-0.62 buy_ready=False sector_rank=17 price=330.1 support=316.16 resistance=358.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=16.93 liquidity=39281.9 spike=0.06
- POUL.CA: score=16.42 buy_ready=False sector_rank=9 price=6.33 support=5.91 resistance=7.1 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=40.91 liquidity=18005387.27 spike=0.51
- PRCL.CA: score=4.77 buy_ready=False sector_rank=20 price=17.26 support=16.52 resistance=19.76 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=34.62 liquidity=5210794.07 spike=0.53
- PRDC.CA: score=13.72 buy_ready=False sector_rank=12 price=6.38 support=5.98 resistance=6.87 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=49.38 liquidity=2551049.43 spike=0.37
- PRMH.CA: score=11.89 buy_ready=False sector_rank=17 price=2.06 support=1.83 resistance=2.12 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=55.0 liquidity=1543869.02 spike=0.36
- RACC.CA: score=11.78 buy_ready=False sector_rank=17 price=8.24 support=7.4 resistance=8.39 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=57.14 liquidity=1439816.36 spike=0.47
- RAKT.CA: score=11.69 buy_ready=False sector_rank=17 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=301479.16 spike=1.52
- RAYA.CA: score=22.4 buy_ready=False sector_rank=5 price=6.17 support=5.43 resistance=6.74 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=45.0 liquidity=11715707.2 spike=0.35
- RMDA.CA: score=17.76 buy_ready=False sector_rank=14 price=5.0 support=4.65 resistance=5.3 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=43.42 liquidity=11738800.0 spike=0.87
- ROTO.CA: score=8.65 buy_ready=False sector_rank=17 price=30.29 support=28.7 resistance=33.72 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=40.87 liquidity=3127715.2 spike=1.09
- RREI.CA: score=8.97 buy_ready=False sector_rank=17 price=2.53 support=2.26 resistance=2.93 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=39.73 liquidity=3628488.01 spike=0.5
- RTVC.CA: score=-0.32 buy_ready=False sector_rank=17 price=2.59 support=2.43 resistance=3.11 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=6.67 liquidity=776072.75 spike=1.28
- RUBX.CA: score=8.34 buy_ready=False sector_rank=17 price=7.1 support=6.73 resistance=13.94 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=17.82 liquidity=19345632.44 spike=0.49
- SAUD.CA: score=18.47 buy_ready=False sector_rank=8 price=22.96 support=21.7 resistance=24.65 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=38.05 liquidity=11445100.34 spike=0.18
- SCEM.CA: score=8.56 buy_ready=False sector_rank=20 price=79.4 support=79.25 resistance=99.93 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=4.91 liquidity=32204005.42 spike=0.84
- SCFM.CA: score=5.9 buy_ready=False sector_rank=17 price=182.06 support=173.03 resistance=217.98 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=40.62 liquidity=556739.47 spike=0.37
- SCTS.CA: score=0.25 buy_ready=False sector_rank=11 price=469.32 support=461.55 resistance=555.61 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=26.57 liquidity=921275.17 spike=0.16
- SDTI.CA: score=11.59 buy_ready=False sector_rank=17 price=86.07 support=83.01 resistance=96.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=37.82 liquidity=4243078.84 spike=0.23
- SEIG.CA: score=-1.07 buy_ready=False sector_rank=17 price=202.88 support=192.51 resistance=231.99 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=31.21 liquidity=584700.17 spike=0.37
- SIPC.CA: score=13.93 buy_ready=False sector_rank=17 price=4.31 support=4.01 resistance=4.86 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=42.28 liquidity=7581565.74 spike=0.67
- SKPC.CA: score=17.53 buy_ready=False sector_rank=18 price=14.21 support=13.78 resistance=15.02 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=53.54 liquidity=28595919.88 spike=1.13
- SMFR.CA: score=0.28 buy_ready=False sector_rank=17 price=205.55 support=200.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=26.66 liquidity=1931553.38 spike=0.27
- SNFC.CA: score=19.68 buy_ready=False sector_rank=17 price=12.98 support=11.18 resistance=13.59 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=68.75 liquidity=21767160.69 spike=1.17
- SPIN.CA: score=16.78 buy_ready=False sector_rank=4 price=15.62 support=13.8 resistance=15.93 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=56.56 liquidity=1380198.81 spike=0.62
- SPMD.CA: score=10.52 buy_ready=False sector_rank=17 price=0.32 support=0.3 resistance=0.34 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=53.42 liquidity=3177270.73 spike=0.66
- SUGR.CA: score=22.42 buy_ready=False sector_rank=9 price=58.01 support=49.12 resistance=59.69 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=60.12 liquidity=13187877.0 spike=0.46
- SVCE.CA: score=17.34 buy_ready=False sector_rank=17 price=8.65 support=8.05 resistance=9.21 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=49.72 liquidity=20035518.37 spike=0.58
- SWDY.CA: score=12.4 buy_ready=False sector_rank=21 price=110.5 support=106.5 resistance=120.2 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=38.88 liquidity=20185808.5 spike=0.06
- TALM.CA: score=12.09 buy_ready=False sector_rank=11 price=19.72 support=18.86 resistance=20.69 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=45.78 liquidity=2755771.3 spike=0.7
- TMGH.CA: score=17.17 buy_ready=False sector_rank=12 price=85.51 support=81.25 resistance=91.54 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=40.96 liquidity=146042874.69 spike=0.77
- TRTO.CA: score=6.35 buy_ready=False sector_rank=17 price=0.06 support=0.05 resistance=0.06 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=1966.5 spike=0.81
- UEFM.CA: score=0.17 buy_ready=False sector_rank=17 price=390.4 support=388.0 resistance=468.09 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=21.62 liquidity=1386700.78 spike=1.22
- UEGC.CA: score=17.25 buy_ready=False sector_rank=17 price=1.4 support=1.3 resistance=1.51 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=53.57 liquidity=9907097.03 spike=0.7
- UNIP.CA: score=10.54 buy_ready=False sector_rank=17 price=0.31 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=40.35 liquidity=2199858.26 spike=0.6
- UNIT.CA: score=9.33 buy_ready=False sector_rank=12 price=16.63 support=15.21 resistance=17.45 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=54.51 liquidity=164537.21 spike=0.09
- WCDF.CA: score=5.55 buy_ready=False sector_rank=17 price=491.7 support=479.0 resistance=505.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=46.52 liquidity=204055.51 spike=0.41
- WKOL.CA: score=6.3 buy_ready=False sector_rank=17 price=158.83 support=154.26 resistance=178.0 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=41.91 liquidity=954727.14 spike=0.44
- ZEOT.CA: score=10.93 buy_ready=False sector_rank=17 price=12.9 support=11.7 resistance=13.9 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=56.13 liquidity=3586870.69 spike=0.3
- ZMID.CA: score=16.17 buy_ready=False sector_rank=12 price=6.23 support=5.9 resistance=7.07 source=Yahoo Finance as_of=2026-12-28T22:00:00+00:00 freshness=FRESH RSI=39.33 liquidity=72705028.49 spike=1.0

## Backtesting Lite
- IFAP.CA: 180d return=-10.89%, max drawdown=-30.14%, MA20>MA50 days last20=0, as_of=2026-12-28T22:00:00+00:00
- ETEL.CA: 180d return=66.46%, max drawdown=-22.52%, MA20>MA50 days last20=19, as_of=2026-12-28T22:00:00+00:00
- NCCW.CA: 180d return=18.18%, max drawdown=-49.82%, MA20>MA50 days last20=3, as_of=2026-12-28T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- IFAP.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=International Agricultural Products summary=Evidence rejected for IFAP.CA: source text did not clearly match IFAP.CA / International Agricultural Products.
- ETEL.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Telecom Egypt summary=Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- NCCW.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Nasr Company for Civil Works summary=Evidence rejected for NCCW.CA: source text did not clearly match NCCW.CA / Nasr Company for Civil Works.
- ALCN.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Alexandria Containers and Cargo Handling summary=Evidence rejected for ALCN.CA: source text did not clearly match ALCN.CA / Alexandria Containers and Cargo Handling.
- MPCO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Mansoura Poultry summary=Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- EFIH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=E-Finance For Digital and Financial Investments summary=Evidence rejected for EFIH.CA: source text did not clearly match EFIH.CA / E-Finance For Digital and Financial Investments.
- ICID.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=International Co. For Investment & Development summary=Evidence rejected for ICID.CA: source text did not clearly match ICID.CA / International Co. For Investment & Development.
- MHOT.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Misr Hotels summary=Evidence rejected for MHOT.CA: source text did not clearly match MHOT.CA / Misr Hotels.

## Warnings
- OpenRouter API error: 404
- Mubasher stock-page evidence failed for IFAP.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/IFAP
- No Yahoo or Mubasher evidence found for IFAP.CA.
- Evidence rejected for IFAP.CA: source text did not clearly match IFAP.CA / International Agricultural Products.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock-page evidence failed for ETEL.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/ETEL
- No Yahoo or Mubasher evidence found for ETEL.CA.
- Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- Mubasher stock-page evidence failed for NCCW.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/NCCW
- No Yahoo or Mubasher evidence found for NCCW.CA.
- Evidence rejected for NCCW.CA: source text did not clearly match NCCW.CA / Nasr Company for Civil Works.
- Mubasher stock-page evidence failed for ALCN.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/ALCN
- No Yahoo or Mubasher evidence found for ALCN.CA.
- Evidence rejected for ALCN.CA: source text did not clearly match ALCN.CA / Alexandria Containers and Cargo Handling.
- Mubasher stock-page evidence failed for MPCO.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/MPCO
- No Yahoo or Mubasher evidence found for MPCO.CA.
- Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- Mubasher stock-page evidence failed for EFIH.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/EFIH
- No Yahoo or Mubasher evidence found for EFIH.CA.
- Evidence rejected for EFIH.CA: source text did not clearly match EFIH.CA / E-Finance For Digital and Financial Investments.
- Mubasher stock-page evidence failed for ICID.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/ICID
- No Yahoo or Mubasher evidence found for ICID.CA.
- Evidence rejected for ICID.CA: source text did not clearly match ICID.CA / International Co. For Investment & Development.
- Mubasher stock-page evidence failed for MHOT.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/MHOT
- No Yahoo or Mubasher evidence found for MHOT.CA.
- Evidence rejected for MHOT.CA: source text did not clearly match MHOT.CA / Misr Hotels.
