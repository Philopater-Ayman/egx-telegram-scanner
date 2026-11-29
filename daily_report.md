# Telegram-First EGX Scanner Report

Scan phase: Intraday liquidity update
Generated UTC: 2026-11-29T16:42:05.263836+00:00
Generated Cairo: 2026-11-29 18:42
Run timing: target 11:00 Cairo | generated Cairo 2026-11-29 18:42 | cron 0 8 * * 0-4
Trigger: scheduled cron=0 8 * * 0-4 mapped to intraday; Cairo now 2026-11-29 18:40

## Control Center
- Action tickets: 0 prioritized signal(s)
- BUY-ready candidates: 0
- Data quality issues: 3
- Tradeable price/liquidity tickers: 187/187
- Top sector: Telecommunications

## Market Context
- Market trend: Unavailable
- Source: Market context unavailable
- As of: None
- Freshness: MISSING
- EGX30 regime: BEARISH / above MA20 30.0% / above MA50 30.0%
- EGX70 regime: BEARISH / above MA20 30.0% / above MA50 12.5%
- Sector breadth: 4.76%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- HRHO.CA: liquidity=628886225.35 spike=4.86 score=27.22
- TMGH.CA: liquidity=262262205.73 spike=1.21 score=13.36
- CCAP.CA: liquidity=246352371.71 spike=0.71 score=14.59
- ETEL.CA: liquidity=238045555.01 spike=0.88 score=26.4
- COMI.CA: liquidity=202806565.5 spike=0.5 score=13.48

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- HRHO.CA: spike=4.86 liquidity=628886225.35 outlook=CONSTRUCTIVE score=55.04 buy_ready=False
- LCSW.CA: spike=3.02 liquidity=61061032.77 outlook=CONSTRUCTIVE score=60.37 buy_ready=False
- MAAL.CA: spike=3.02 liquidity=96475655.96 outlook=WEAK_OR_RISKY score=22.13 buy_ready=False
- FAIT.CA: spike=2.79 liquidity=6658737.58 outlook=BULLISH_WATCH score=71.21 buy_ready=False
- ACGC.CA: spike=2.14 liquidity=17536710.3 outlook=BULLISH_WATCH score=91.96 buy_ready=False

## Sector Leaderboard
- #1 Telecommunications: score=8.09 5d=-0.41% 20d=6.72% aboveMA50=100.0%
- #2 Technology & Distribution: score=7.74 5d=1.34% 20d=10.99% aboveMA50=0.0%
- #3 Textiles: score=6.96 5d=2.45% 20d=7.12% aboveMA50=25.0%
- #4 Transportation & Logistics: score=5.72 5d=0.67% 20d=8.84% aboveMA50=50.0%
- #5 Fintech & Payments: score=5.58 5d=-2.09% 20d=6.47% aboveMA50=50.0%
- #6 Tourism & Leisure: score=3.59 5d=-0.46% 20d=7.7% aboveMA50=0.0%
- #7 Building Materials: score=3.37 5d=-2.39% 20d=8.62% aboveMA50=33.33%
- #8 Non-bank Financial Services: score=3.04 5d=-0.78% 20d=3.78% aboveMA50=20.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- ETEL.CA: BULLISH_WATCH score=93.09 liquidity=TRADEABLE sector=LEADING risk=No major short-term scanner risk flags.
- ACGC.CA: BULLISH_WATCH score=91.96 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=momentum is extended; close to resistance
- ZEOT.CA: BULLISH_WATCH score=79.13 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=far above support; sector is not leading
- MENA.CA: BULLISH_WATCH score=78 liquidity=ACCUMULATION_SPIKE sector=LAGGING risk=far above support; sector is not leading
- KABO.CA: BULLISH_WATCH score=75.96 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=below MA50
- EFIH.CA: BULLISH_WATCH score=75.58 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- SCEM.CA: BULLISH_WATCH score=73.37 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- FAIT.CA: BULLISH_WATCH score=71.21 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=momentum is extended; close to resistance; sector is not leading
- ETRS.CA: BULLISH_WATCH score=71.13 liquidity=TRADEABLE sector=IMPROVING risk=sector is not leading
- MPRC.CA: CONSTRUCTIVE score=62.13 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling; far above support; sector is not leading

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=5.78 buy_ready=False sector_rank=14 price=217.98 support=201.06 resistance=269.99 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=38.75 liquidity=2326282.51 spike=0.13
- ABUK.CA: score=7.87 buy_ready=False sector_rank=19 price=73.49 support=73.01 resistance=91.6 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=26.75 liquidity=29256441.64 spike=0.27
- ACAMD.CA: score=13.45 buy_ready=False sector_rank=14 price=1.9 support=1.86 resistance=2.16 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=40.38 liquidity=41278800.98 spike=0.59
- ACGC.CA: score=28.68 buy_ready=False sector_rank=3 price=14.08 support=12.2 resistance=14.2 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=62.95 liquidity=17536710.3 spike=2.14
- ADCI.CA: score=8.21 buy_ready=False sector_rank=14 price=239.08 support=217.26 resistance=269.17 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=39.26 liquidity=3198173.18 spike=1.28
- ADIB.CA: score=8.48 buy_ready=False sector_rank=13 price=45.98 support=44.5 resistance=50.49 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=33.3 liquidity=18969278.71 spike=0.33
- ADPC.CA: score=7.38 buy_ready=False sector_rank=14 price=2.89 support=2.71 resistance=3.25 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=38.46 liquidity=1927020.28 spike=0.3
- AFDI.CA: score=9.2 buy_ready=False sector_rank=14 price=44.33 support=40.0 resistance=48.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=44.5 liquidity=743990.42 spike=0.23
- AFMC.CA: score=14.45 buy_ready=False sector_rank=14 price=130.71 support=109.44 resistance=166.23 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=44.16 liquidity=19297763.97 spike=0.63
- AJWA.CA: score=17.45 buy_ready=False sector_rank=14 price=268.12 support=200.0 resistance=294.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=70.71 liquidity=26163953.48 spike=0.54
- ALCN.CA: score=9.92 buy_ready=False sector_rank=4 price=30.87 support=30.0 resistance=33.89 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=35.27 liquidity=3628027.72 spike=0.4
- ALUM.CA: score=-0.24 buy_ready=False sector_rank=14 price=18.2 support=17.13 resistance=21.8 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=32.45 liquidity=1303720.65 spike=0.5
- AMER.CA: score=7.94 buy_ready=False sector_rank=18 price=3.45 support=3.37 resistance=4.74 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=19.32 liquidity=68629005.2 spike=0.93
- AMES.CA: score=13.45 buy_ready=False sector_rank=14 price=36.92 support=31.21 resistance=54.49 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=48.3 liquidity=65391260.88 spike=0.25
- AMIA.CA: score=1.88 buy_ready=False sector_rank=14 price=15.45 support=15.02 resistance=18.77 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=18.33 liquidity=2423193.42 spike=0.2
- AMOC.CA: score=9.03 buy_ready=False sector_rank=16 price=12.0 support=11.54 resistance=15.15 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=26.91 liquidity=95617464.0 spike=0.65
- APSW.CA: score=5.49 buy_ready=False sector_rank=14 price=7.5 support=7.18 resistance=8.07 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=47.53 liquidity=34342.5 spike=0.09
- ARAB.CA: score=15.94 buy_ready=False sector_rank=18 price=0.25 support=0.22 resistance=0.26 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=52.38 liquidity=35828145.94 spike=0.55
- ARCC.CA: score=15.03 buy_ready=False sector_rank=7 price=65.98 support=61.05 resistance=74.2 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=43.5 liquidity=9681839.71 spike=0.39
- AREH.CA: score=2.4 buy_ready=False sector_rank=14 price=1.01 support=0.97 resistance=1.17 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=3946647.68 spike=0.58
- ASCM.CA: score=8.09 buy_ready=False sector_rank=14 price=44.0 support=41.0 resistance=50.4 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=40.29 liquidity=2640352.0 spike=0.51
- ASPI.CA: score=9.86 buy_ready=False sector_rank=14 price=0.31 support=0.28 resistance=0.36 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=45.53 liquidity=4408713.57 spike=0.21
- ATLC.CA: score=19.52 buy_ready=False sector_rank=8 price=5.24 support=4.5 resistance=6.06 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=52.87 liquidity=12716939.72 spike=1.15
- ATQA.CA: score=14.87 buy_ready=False sector_rank=19 price=9.52 support=8.67 resistance=11.01 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=45.88 liquidity=32800895.02 spike=0.76
- AXPH.CA: score=10.81 buy_ready=False sector_rank=14 price=1312.41 support=1217.09 resistance=1415.42 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=55.43 liquidity=4361138.54 spike=0.95
- BINV.CA: score=10.22 buy_ready=False sector_rank=11 price=52.76 support=49.0 resistance=57.98 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=48.78 liquidity=1628806.67 spike=0.22
- BIOC.CA: score=19.45 buy_ready=False sector_rank=14 price=373.3 support=259.51 resistance=446.13 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=59.72 liquidity=111258328.36 spike=0.55
- BTFH.CA: score=9.22 buy_ready=False sector_rank=8 price=2.17 support=2.08 resistance=2.59 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=30.91 liquidity=55073085.11 spike=0.47
- CAED.CA: score=18.45 buy_ready=False sector_rank=14 price=99.2 support=75.1 resistance=116.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=49.69 liquidity=11176268.46 spike=0.39
- CANA.CA: score=15.78 buy_ready=False sector_rank=13 price=32.22 support=29.33 resistance=48.49 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=53.34 liquidity=23764377.42 spike=1.15
- CCAP.CA: score=14.59 buy_ready=False sector_rank=11 price=5.52 support=5.47 resistance=6.35 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=38.0 liquidity=246352371.71 spike=0.71
- CCRS.CA: score=14.75 buy_ready=False sector_rank=14 price=1.96 support=1.54 resistance=2.49 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=46.43 liquidity=7294616.42 spike=0.38
- CEFM.CA: score=8.24 buy_ready=False sector_rank=14 price=120.06 support=106.0 resistance=138.99 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=51.62 liquidity=1792255.64 spike=0.65
- CERA.CA: score=15.45 buy_ready=False sector_rank=14 price=1.01 support=0.96 resistance=1.19 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=42.5 liquidity=12779381.41 spike=0.3
- CFGH.CA: score=2.45 buy_ready=False sector_rank=14 price=0.11 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=88.89 liquidity=0.0 spike=0.0
- CICH.CA: score=-0.32 buy_ready=False sector_rank=8 price=10.13 support=9.88 resistance=10.98 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=32.42 liquidity=461664.63 spike=0.19
- CIEB.CA: score=8.43 buy_ready=False sector_rank=13 price=22.63 support=21.9 resistance=23.95 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=46.44 liquidity=2944954.94 spike=0.35
- CIRA.CA: score=14.2 buy_ready=False sector_rank=15 price=37.25 support=33.84 resistance=40.11 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=50.73 liquidity=15770197.25 spike=0.85
- CLHO.CA: score=17.6 buy_ready=False sector_rank=10 price=14.4 support=12.88 resistance=15.15 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=63.33 liquidity=28561160.84 spike=0.87
- CNFN.CA: score=7.53 buy_ready=False sector_rank=8 price=3.84 support=3.47 resistance=4.32 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=43.55 liquidity=3310644.41 spike=0.53
- COMI.CA: score=13.48 buy_ready=False sector_rank=13 price=124.25 support=117.41 resistance=131.36 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=36.84 liquidity=202806565.5 spike=0.5
- COPR.CA: score=15.13 buy_ready=False sector_rank=14 price=0.41 support=0.36 resistance=0.46 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=8681460.46 spike=0.41
- COSG.CA: score=17.61 buy_ready=False sector_rank=14 price=1.34 support=1.21 resistance=1.49 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=19184541.96 spike=1.08
- CPCI.CA: score=2.11 buy_ready=False sector_rank=14 price=535.58 support=530.51 resistance=597.07 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=17.53 liquidity=2655405.72 spike=0.8
- CSAG.CA: score=13.97 buy_ready=False sector_rank=4 price=38.18 support=32.0 resistance=39.7 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=79.71 liquidity=3683644.61 spike=0.51
- DAPH.CA: score=12.58 buy_ready=False sector_rank=14 price=81.1 support=75.13 resistance=98.1 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=38.1 liquidity=7126013.57 spike=0.36
- DEIN.CA: score=13.45 buy_ready=False sector_rank=14 price=10.35 support=7.9 resistance=10.35 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- DOMT.CA: score=11.56 buy_ready=False sector_rank=9 price=24.51 support=22.31 resistance=26.5 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=53.33 liquidity=618044.17 spike=0.22
- DSCW.CA: score=7.23 buy_ready=False sector_rank=14 price=1.42 support=1.38 resistance=1.66 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=43.18 liquidity=3774888.13 spike=0.29
- DTPP.CA: score=17.45 buy_ready=False sector_rank=14 price=57.32 support=42.7 resistance=69.99 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=60.68 liquidity=14162052.32 spike=0.27
- EALR.CA: score=6.36 buy_ready=False sector_rank=14 price=285.66 support=247.0 resistance=337.99 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=46.68 liquidity=906684.85 spike=0.11
- EASB.CA: score=-0.01 buy_ready=False sector_rank=14 price=5.47 support=5.34 resistance=7.2 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=23.86 liquidity=1537928.73 spike=0.25
- EAST.CA: score=16.94 buy_ready=False sector_rank=9 price=33.03 support=29.31 resistance=35.2 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=47.76 liquidity=29109635.19 spike=0.66
- EBSC.CA: score=6.71 buy_ready=False sector_rank=14 price=1.48 support=1.33 resistance=1.7 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=45.45 liquidity=1256525.94 spike=0.38
- ECAP.CA: score=6.06 buy_ready=False sector_rank=14 price=27.92 support=25.51 resistance=30.4 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=50.34 liquidity=607371.68 spike=0.25
- EDFM.CA: score=0.03 buy_ready=False sector_rank=14 price=352.28 support=312.0 resistance=378.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=34.97 liquidity=579500.6 spike=0.5
- EEII.CA: score=18.09 buy_ready=False sector_rank=14 price=1.98 support=1.55 resistance=2.29 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=58.88 liquidity=7638511.39 spike=0.51
- EFIC.CA: score=5.43 buy_ready=False sector_rank=19 price=152.49 support=130.04 resistance=174.88 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=35.23 liquidity=2564881.89 spike=0.11
- EFID.CA: score=21.48 buy_ready=False sector_rank=9 price=21.3 support=17.5 resistance=21.35 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=69.73 liquidity=48695099.76 spike=1.27
- EFIH.CA: score=23.23 buy_ready=False sector_rank=5 price=24.61 support=21.4 resistance=26.18 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=60.15 liquidity=36056530.26 spike=0.59
- EGAL.CA: score=13.87 buy_ready=False sector_rank=19 price=292.5 support=276.75 resistance=318.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=35.59 liquidity=58191120.0 spike=0.83
- EGAS.CA: score=6.5 buy_ready=False sector_rank=16 price=48.08 support=43.81 resistance=61.68 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=51.09 liquidity=1472209.66 spike=0.36
- EGBE.CA: score=6.51 buy_ready=False sector_rank=13 price=0.49 support=0.48 resistance=0.51 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=52.46 liquidity=27562.15 spike=0.47
- EGCH.CA: score=15.13 buy_ready=False sector_rank=19 price=10.11 support=9.61 resistance=11.3 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=43.48 liquidity=37632067.54 spike=1.13
- EGSA.CA: score=11.4 buy_ready=False sector_rank=1 price=9.0 support=8.7 resistance=9.12 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=93.94 liquidity=3690.0 spike=0.34
- EGTS.CA: score=12.94 buy_ready=False sector_rank=18 price=11.85 support=11.31 resistance=14.45 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=35.31 liquidity=12308678.35 spike=0.56
- EHDR.CA: score=8.27 buy_ready=False sector_rank=14 price=2.0 support=1.86 resistance=2.28 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=2820064.0 spike=0.37
- ELEC.CA: score=8.58 buy_ready=False sector_rank=12 price=1.54 support=1.45 resistance=1.78 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=12980250.04 spike=0.5
- ELKA.CA: score=10.61 buy_ready=False sector_rank=14 price=1.4 support=1.36 resistance=1.63 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=39.22 liquidity=7162587.48 spike=0.61
- ELNA.CA: score=9.5 buy_ready=False sector_rank=14 price=41.28 support=37.26 resistance=44.2 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=49.88 liquidity=44912.64 spike=0.12
- ELSH.CA: score=14.15 buy_ready=False sector_rank=14 price=10.37 support=9.51 resistance=11.8 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=46.82 liquidity=19908792.43 spike=1.35
- ELWA.CA: score=-1.22 buy_ready=False sector_rank=14 price=1.08 support=1.06 resistance=1.57 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=21.43 liquidity=331220.89 spike=0.21
- EMFD.CA: score=13.94 buy_ready=False sector_rank=18 price=12.25 support=11.41 resistance=12.96 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=22059542.75 spike=0.29
- ENGC.CA: score=15.76 buy_ready=False sector_rank=14 price=36.6 support=32.5 resistance=43.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=54.25 liquidity=9307782.21 spike=0.45
- EOSB.CA: score=11.19 buy_ready=False sector_rank=14 price=1.61 support=1.55 resistance=1.69 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=137254.11 spike=1.8
- EPCO.CA: score=4.16 buy_ready=False sector_rank=14 price=8.2 support=7.73 resistance=9.98 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=43.54 liquidity=706388.98 spike=0.15
- EPPK.CA: score=7.45 buy_ready=False sector_rank=14 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=26.4 buy_ready=False sector_rank=1 price=135.9 support=116.83 resistance=147.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=60.95 liquidity=238045555.01 spike=0.88
- ETRS.CA: score=21.45 buy_ready=False sector_rank=14 price=11.03 support=10.25 resistance=11.58 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=51.32 liquidity=15944603.62 spike=0.93
- EXPA.CA: score=8.21 buy_ready=False sector_rank=13 price=14.23 support=13.13 resistance=15.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=46.7 liquidity=2725201.44 spike=0.2
- FAIT.CA: score=21.72 buy_ready=False sector_rank=13 price=47.48 support=42.03 resistance=47.8 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=67.23 liquidity=6658737.58 spike=2.79
- FAITA.CA: score=7.96 buy_ready=False sector_rank=13 price=1.0 support=0.98 resistance=1.03 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=39349.0 spike=1.22
- FERC.CA: score=0.71 buy_ready=False sector_rank=19 price=63.02 support=56.0 resistance=72.69 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=31.15 liquidity=838102.99 spike=0.08
- FWRY.CA: score=19.23 buy_ready=False sector_rank=5 price=17.2 support=15.27 resistance=18.5 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=47.79 liquidity=23970488.66 spike=0.24
- GBCO.CA: score=14.67 buy_ready=False sector_rank=21 price=21.47 support=20.9 resistance=23.7 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=38.78 liquidity=53128951.79 spike=0.6
- GDWA.CA: score=6.98 buy_ready=False sector_rank=14 price=0.5 support=0.45 resistance=0.59 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=24.82 liquidity=8528723.22 spike=0.92
- GGCC.CA: score=12.67 buy_ready=False sector_rank=14 price=0.52 support=0.5 resistance=0.62 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=36.25 liquidity=7217228.25 spike=0.38
- GIHD.CA: score=15.45 buy_ready=False sector_rank=14 price=46.0 support=38.0 resistance=57.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=48.1 liquidity=11036412.0 spike=0.64
- GMCI.CA: score=6.36 buy_ready=False sector_rank=14 price=1.54 support=1.34 resistance=1.75 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=60.71 liquidity=503535.33 spike=1.2
- GRCA.CA: score=20.45 buy_ready=False sector_rank=14 price=34.35 support=24.18 resistance=37.32 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=55.96 liquidity=14214269.82 spike=0.93
- GSSC.CA: score=-0.21 buy_ready=False sector_rank=14 price=225.25 support=223.0 resistance=296.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=23.59 liquidity=1336408.25 spike=0.55
- GTWL.CA: score=16.45 buy_ready=False sector_rank=14 price=124.0 support=93.0 resistance=158.99 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=50.25 liquidity=147242808.0 spike=0.54
- HDBK.CA: score=13.48 buy_ready=False sector_rank=13 price=100.27 support=92.9 resistance=111.2 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=50.57 liquidity=22872288.12 spike=0.74
- HELI.CA: score=7.94 buy_ready=False sector_rank=18 price=6.3 support=5.93 resistance=7.2 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=28.38 liquidity=49524490.5 spike=0.81
- HRHO.CA: score=27.22 buy_ready=False sector_rank=8 price=26.98 support=21.87 resistance=27.19 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=72.79 liquidity=628886225.35 spike=4.86
- ICID.CA: score=6.01 buy_ready=False sector_rank=14 price=17.04 support=16.01 resistance=17.98 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=40.86 liquidity=1561954.64 spike=0.63
- IDRE.CA: score=4.69 buy_ready=False sector_rank=14 price=38.63 support=33.3 resistance=47.25 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=46.06 liquidity=1234267.16 spike=0.17
- IFAP.CA: score=-0.9 buy_ready=False sector_rank=20 price=15.89 support=15.12 resistance=19.4 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=20.05 liquidity=1415052.2 spike=0.21
- INFI.CA: score=19.45 buy_ready=False sector_rank=14 price=144.72 support=109.02 resistance=178.25 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=67.76 liquidity=41290208.27 spike=0.62
- IRON.CA: score=10.38 buy_ready=False sector_rank=19 price=23.81 support=23.13 resistance=27.22 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=47.7 liquidity=5508181.47 spike=0.74
- ISMA.CA: score=7.26 buy_ready=False sector_rank=14 price=18.67 support=18.1 resistance=22.54 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=37.06 liquidity=1809963.16 spike=0.17
- ISMQ.CA: score=4.57 buy_ready=False sector_rank=19 price=6.4 support=6.2 resistance=7.34 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=26.62 liquidity=6703052.9 spike=0.62
- ISPH.CA: score=17.6 buy_ready=False sector_rank=10 price=10.17 support=9.02 resistance=10.72 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=47.22 liquidity=48601006.56 spike=0.77
- JUFO.CA: score=8.94 buy_ready=False sector_rank=9 price=21.72 support=21.54 resistance=25.51 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=29.27 liquidity=24640405.26 spike=0.89
- KABO.CA: score=23.08 buy_ready=False sector_rank=3 price=7.5 support=6.34 resistance=7.87 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=58.48 liquidity=37917157.5 spike=1.84
- KWIN.CA: score=5.23 buy_ready=False sector_rank=14 price=65.63 support=50.52 resistance=85.83 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=45.38 liquidity=1777457.22 spike=0.13
- KZPC.CA: score=8.45 buy_ready=False sector_rank=14 price=10.07 support=9.9 resistance=14.77 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=20.97 liquidity=10636950.75 spike=0.94
- LCSW.CA: score=26.39 buy_ready=False sector_rank=7 price=43.34 support=34.0 resistance=43.35 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=73.62 liquidity=61061032.77 spike=3.02
- LUTS.CA: score=13.57 buy_ready=False sector_rank=14 price=0.67 support=0.6 resistance=0.84 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=39.47 liquidity=67132161.54 spike=1.06
- MAAL.CA: score=19.49 buy_ready=False sector_rank=14 price=6.18 support=5.66 resistance=7.55 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=35.71 liquidity=96475655.96 spike=3.02
- MASR.CA: score=13.45 buy_ready=False sector_rank=14 price=6.35 support=6.0 resistance=7.11 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=37.5 liquidity=17600580.49 spike=0.61
- MBSC.CA: score=17.35 buy_ready=False sector_rank=7 price=330.0 support=293.6 resistance=397.9 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=53.89 liquidity=28764450.0 spike=0.49
- MCQE.CA: score=16.35 buy_ready=False sector_rank=7 price=173.49 support=157.11 resistance=205.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=51.89 liquidity=16035334.23 spike=0.37
- MCRO.CA: score=13.45 buy_ready=False sector_rank=14 price=1.3 support=1.21 resistance=1.48 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=44.74 liquidity=25824731.75 spike=0.56
- MENA.CA: score=22.16 buy_ready=False sector_rank=18 price=6.65 support=5.5 resistance=7.9 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=59.5 liquidity=16973500.14 spike=1.61
- MEPA.CA: score=7.38 buy_ready=False sector_rank=14 price=1.28 support=1.19 resistance=1.5 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=41.03 liquidity=1926906.84 spike=0.16
- MFPC.CA: score=7.87 buy_ready=False sector_rank=19 price=36.79 support=36.02 resistance=46.29 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=27.19 liquidity=25681811.99 spike=0.33
- MFSC.CA: score=5.96 buy_ready=False sector_rank=14 price=33.63 support=31.12 resistance=39.48 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=42.61 liquidity=504550.91 spike=0.27
- MHOT.CA: score=14.4 buy_ready=False sector_rank=6 price=15.11 support=14.05 resistance=17.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=42.3 liquidity=8985387.95 spike=1.49
- MICH.CA: score=14.74 buy_ready=False sector_rank=14 price=45.02 support=39.0 resistance=48.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=66.02 liquidity=5283277.13 spike=0.64
- MILS.CA: score=10.01 buy_ready=False sector_rank=14 price=132.44 support=109.05 resistance=163.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=47.82 liquidity=4554214.36 spike=0.45
- MIPH.CA: score=7.3 buy_ready=False sector_rank=10 price=772.8 support=730.0 resistance=820.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=45.63 liquidity=704793.59 spike=0.58
- MOED.CA: score=9.82 buy_ready=False sector_rank=14 price=0.46 support=0.44 resistance=0.54 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=41.24 liquidity=4368813.98 spike=0.37
- MOIL.CA: score=8.1 buy_ready=False sector_rank=16 price=0.67 support=0.61 resistance=0.71 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=60.0 liquidity=71762.81 spike=0.36
- MOIN.CA: score=13.67 buy_ready=False sector_rank=14 price=31.41 support=27.01 resistance=35.5 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=56.51 liquidity=5213588.82 spike=0.53
- MOSC.CA: score=17.93 buy_ready=False sector_rank=14 price=283.41 support=227.0 resistance=309.1 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=55.32 liquidity=6475635.17 spike=0.56
- MPCI.CA: score=14.89 buy_ready=False sector_rank=14 price=314.33 support=276.75 resistance=362.04 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=55.43 liquidity=139128738.66 spike=1.22
- MPCO.CA: score=12.69 buy_ready=False sector_rank=20 price=1.87 support=1.67 resistance=2.58 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=48.57 liquidity=38916661.73 spike=0.4
- MPRC.CA: score=19.45 buy_ready=False sector_rank=14 price=36.71 support=30.58 resistance=40.7 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=57.35 liquidity=11490339.84 spike=0.54
- MTIE.CA: score=14.67 buy_ready=False sector_rank=21 price=6.62 support=6.15 resistance=7.72 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=39.42 liquidity=31227492.74 spike=0.79
- NAHO.CA: score=5.15 buy_ready=False sector_rank=14 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=46.15 liquidity=20987.0 spike=1.84
- NCCW.CA: score=7.97 buy_ready=False sector_rank=14 price=5.16 support=4.87 resistance=6.34 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=43.64 liquidity=4518854.39 spike=0.24
- NEDA.CA: score=7.62 buy_ready=False sector_rank=14 price=2.46 support=2.26 resistance=2.54 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=171971.22 spike=0.88
- NHPS.CA: score=0.12 buy_ready=False sector_rank=14 price=55.16 support=53.09 resistance=69.97 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=34.78 liquidity=1669196.76 spike=0.23
- NINH.CA: score=6.62 buy_ready=False sector_rank=14 price=14.71 support=13.71 resistance=18.5 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=40.68 liquidity=3167548.44 spike=0.3
- NIPH.CA: score=14.6 buy_ready=False sector_rank=10 price=276.0 support=254.57 resistance=364.88 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=48.6 liquidity=97216032.0 spike=0.63
- OBRI.CA: score=0.95 buy_ready=False sector_rank=14 price=21.12 support=20.25 resistance=26.2 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=32.58 liquidity=2498559.46 spike=0.37
- OCDI.CA: score=12.94 buy_ready=False sector_rank=18 price=23.6 support=21.6 resistance=26.64 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=40.67 liquidity=24531138.4 spike=0.96
- OCPH.CA: score=6.4 buy_ready=False sector_rank=14 price=188.63 support=163.01 resistance=224.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=51.02 liquidity=951449.74 spike=0.19
- ODIN.CA: score=7.42 buy_ready=False sector_rank=14 price=2.02 support=1.84 resistance=2.28 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=40.48 liquidity=1967179.0 spike=0.25
- OFH.CA: score=9.48 buy_ready=False sector_rank=14 price=0.69 support=0.67 resistance=0.81 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=40.34 liquidity=4032304.47 spike=0.23
- OIH.CA: score=9.59 buy_ready=False sector_rank=11 price=1.6 support=1.46 resistance=1.84 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=33.85 liquidity=15702582.63 spike=0.4
- OLFI.CA: score=9.43 buy_ready=False sector_rank=9 price=20.23 support=18.17 resistance=21.24 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=58.86 liquidity=1489939.47 spike=0.22
- ORAS.CA: score=5.0 buy_ready=False sector_rank=17 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=16.94 buy_ready=False sector_rank=18 price=10.45 support=9.16 resistance=10.71 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=52.68 liquidity=43839598.85 spike=0.51
- ORWE.CA: score=14.43 buy_ready=False sector_rank=3 price=24.0 support=22.2 resistance=26.75 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=38.88 liquidity=7028304.0 spike=0.36
- PHAR.CA: score=14.6 buy_ready=False sector_rank=10 price=99.11 support=92.11 resistance=113.97 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=44.94 liquidity=20624592.91 spike=0.33
- PHDC.CA: score=14.94 buy_ready=False sector_rank=18 price=11.34 support=10.33 resistance=12.8 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=41.12 liquidity=35183904.05 spike=0.28
- PHTV.CA: score=6.91 buy_ready=False sector_rank=14 price=330.0 support=307.0 resistance=349.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=67.53 liquidity=462660.0 spike=0.36
- POUL.CA: score=10.94 buy_ready=False sector_rank=9 price=6.83 support=6.63 resistance=10.4 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=13.36 liquidity=54909640.96 spike=0.49
- PRCL.CA: score=9.35 buy_ready=False sector_rank=7 price=17.81 support=16.78 resistance=23.06 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=26.1 liquidity=11365344.3 spike=0.41
- PRDC.CA: score=9.33 buy_ready=False sector_rank=18 price=6.17 support=5.62 resistance=7.08 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=46.49 liquidity=6391200.75 spike=0.39
- PRMH.CA: score=8.6 buy_ready=False sector_rank=14 price=2.01 support=1.78 resistance=2.66 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=52.99 liquidity=5147636.11 spike=0.46
- RACC.CA: score=13.49 buy_ready=False sector_rank=14 price=7.8 support=6.9 resistance=8.55 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=44.5 liquidity=7379782.98 spike=1.33
- RAKT.CA: score=7.59 buy_ready=False sector_rank=14 price=22.47 support=20.4 resistance=23.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=87.5 liquidity=141516.06 spike=0.8
- RAYA.CA: score=22.08 buy_ready=False sector_rank=2 price=6.06 support=5.02 resistance=6.33 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=58.1 liquidity=44510239.02 spike=1.34
- RMDA.CA: score=6.79 buy_ready=False sector_rank=10 price=5.01 support=4.86 resistance=5.72 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=28.32 liquidity=8192247.16 spike=0.31
- ROTO.CA: score=6.64 buy_ready=False sector_rank=14 price=30.45 support=28.7 resistance=36.8 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=42.69 liquidity=3189089.48 spike=0.36
- RREI.CA: score=7.34 buy_ready=False sector_rank=14 price=2.56 support=2.4 resistance=3.06 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=35.05 liquidity=1889098.2 spike=0.19
- RTVC.CA: score=9.45 buy_ready=False sector_rank=14 price=3.11 support=2.66 resistance=3.15 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- RUBX.CA: score=14.45 buy_ready=False sector_rank=14 price=12.16 support=11.75 resistance=15.98 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=40.07 liquidity=14595745.1 spike=0.34
- SAUD.CA: score=13.85 buy_ready=False sector_rank=13 price=21.77 support=19.3 resistance=24.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=58.25 liquidity=7366793.99 spike=0.33
- SCEM.CA: score=20.35 buy_ready=False sector_rank=7 price=96.53 support=82.0 resistance=106.55 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=54.49 liquidity=15508220.01 spike=0.35
- SCFM.CA: score=7.02 buy_ready=False sector_rank=14 price=208.9 support=186.0 resistance=240.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=38.21 liquidity=1571972.45 spike=0.44
- SCTS.CA: score=-1.12 buy_ready=False sector_rank=15 price=450.62 support=445.25 resistance=547.9 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=11.52 liquidity=681788.05 spike=0.21
- SDTI.CA: score=14.45 buy_ready=False sector_rank=14 price=84.08 support=79.5 resistance=90.99 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=38.6 liquidity=6998651.19 spike=0.37
- SEIG.CA: score=3.59 buy_ready=False sector_rank=14 price=218.54 support=149.57 resistance=280.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=33.17 liquidity=1140560.22 spike=0.1
- SIPC.CA: score=14.18 buy_ready=False sector_rank=14 price=4.71 support=4.2 resistance=5.89 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=42.91 liquidity=9726776.51 spike=0.26
- SKPC.CA: score=15.09 buy_ready=False sector_rank=19 price=14.7 support=13.85 resistance=15.46 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=43.29 liquidity=33528127.06 spike=1.11
- SMFR.CA: score=14.06 buy_ready=False sector_rank=14 price=214.38 support=178.0 resistance=264.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=40.93 liquidity=2612005.98 spike=0.29
- SNFC.CA: score=15.4 buy_ready=False sector_rank=14 price=11.28 support=10.28 resistance=11.48 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=57.02 liquidity=3951304.95 spike=0.39
- SPIN.CA: score=14.91 buy_ready=False sector_rank=3 price=14.71 support=13.3 resistance=16.48 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=52.09 liquidity=6027628.46 spike=1.24
- SPMD.CA: score=0.62 buy_ready=False sector_rank=14 price=0.32 support=0.31 resistance=0.37 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=28.57 liquidity=2164063.59 spike=0.19
- SUGR.CA: score=10.43 buy_ready=False sector_rank=9 price=49.63 support=46.5 resistance=55.99 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=55.82 liquidity=3489485.38 spike=0.17
- SVCE.CA: score=13.45 buy_ready=False sector_rank=14 price=8.45 support=7.97 resistance=10.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=41.77 liquidity=34025512.83 spike=0.61
- SWDY.CA: score=17.58 buy_ready=False sector_rank=12 price=115.93 support=106.0 resistance=123.45 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=49.55 liquidity=17390775.28 spike=0.38
- TALM.CA: score=12.25 buy_ready=False sector_rank=15 price=19.95 support=17.9 resistance=21.5 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=43.42 liquidity=8055012.31 spike=0.5
- TMGH.CA: score=13.36 buy_ready=False sector_rank=18 price=79.24 support=76.5 resistance=86.48 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=35.48 liquidity=262262205.73 spike=1.21
- TRTO.CA: score=4.45 buy_ready=False sector_rank=14 price=0.06 support=0.05 resistance=0.06 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=66.67 liquidity=706.62 spike=0.2
- UEFM.CA: score=3.97 buy_ready=False sector_rank=14 price=476.07 support=422.11 resistance=540.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=48.59 liquidity=516535.96 spike=0.28
- UEGC.CA: score=9.48 buy_ready=False sector_rank=14 price=1.4 support=1.3 resistance=1.59 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=6028849.3 spike=0.24
- UNIP.CA: score=9.17 buy_ready=False sector_rank=14 price=0.29 support=0.27 resistance=0.33 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=48.51 liquidity=3721091.26 spike=0.65
- UNIT.CA: score=0.03 buy_ready=False sector_rank=18 price=15.51 support=14.16 resistance=19.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=28.28 liquidity=1094292.56 spike=0.45
- WCDF.CA: score=3.77 buy_ready=False sector_rank=14 price=493.52 support=481.0 resistance=565.0 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=39.41 liquidity=316346.31 spike=0.28
- WKOL.CA: score=1.29 buy_ready=False sector_rank=14 price=162.39 support=154.37 resistance=194.85 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=34.0 liquidity=841017.81 spike=0.09
- ZEOT.CA: score=22.85 buy_ready=False sector_rank=14 price=12.77 support=9.87 resistance=13.98 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=61.66 liquidity=32848872.37 spike=1.7
- ZMID.CA: score=8.2 buy_ready=False sector_rank=18 price=6.28 support=6.01 resistance=7.2 source=Yahoo Finance as_of=2026-11-25T22:00:00+00:00 freshness=FRESH RSI=34.69 liquidity=101331087.83 spike=1.13

## Backtesting Lite
- ACGC.CA: 180d return=86.49%, max drawdown=-21.17%, MA20>MA50 days last20=0, as_of=2026-11-25T22:00:00+00:00
- HRHO.CA: 180d return=3.25%, max drawdown=-24.55%, MA20>MA50 days last20=0, as_of=2026-11-25T22:00:00+00:00
- ETEL.CA: 180d return=55.43%, max drawdown=-22.52%, MA20>MA50 days last20=7, as_of=2026-11-25T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- ACGC.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Arab Cotton Ginning summary=Evidence rejected for ACGC.CA: source text did not clearly match ACGC.CA / Arab Cotton Ginning.
- HRHO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=EFG Holding summary=Evidence rejected for HRHO.CA: source text did not clearly match HRHO.CA / EFG Holding.
- ETEL.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Telecom Egypt summary=Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- LCSW.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Lecico Egypt summary=Evidence rejected for LCSW.CA: source text did not clearly match LCSW.CA / Lecico Egypt.
- EFIH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=E-Finance For Digital and Financial Investments summary=Evidence rejected for EFIH.CA: source text did not clearly match EFIH.CA / E-Finance For Digital and Financial Investments.
- KABO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=El Nasr Clothing and Textiles summary=Evidence rejected for KABO.CA: source text did not clearly match KABO.CA / El Nasr Clothing and Textiles.
- ZEOT.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Extracted Oil & Derivatives Co. summary=Evidence rejected for ZEOT.CA: source text did not clearly match ZEOT.CA / Extracted Oil & Derivatives Co..
- MENA.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Mena Touristic and Real Estate Investment summary=Evidence rejected for MENA.CA: source text did not clearly match MENA.CA / Mena Touristic and Real Estate Investment.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for ACGC.CA.
- No Yahoo or Mubasher evidence found for ACGC.CA.
- Evidence rejected for ACGC.CA: source text did not clearly match ACGC.CA / Arab Cotton Ginning.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for HRHO.CA.
- No Yahoo or Mubasher evidence found for HRHO.CA.
- Evidence rejected for HRHO.CA: source text did not clearly match HRHO.CA / EFG Holding.
- Mubasher stock page returned no evidence titles for ETEL.CA.
- No Yahoo or Mubasher evidence found for ETEL.CA.
- Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- Mubasher stock page returned no evidence titles for LCSW.CA.
- No Yahoo or Mubasher evidence found for LCSW.CA.
- Evidence rejected for LCSW.CA: source text did not clearly match LCSW.CA / Lecico Egypt.
- Mubasher stock page returned no evidence titles for EFIH.CA.
- No Yahoo or Mubasher evidence found for EFIH.CA.
- Evidence rejected for EFIH.CA: source text did not clearly match EFIH.CA / E-Finance For Digital and Financial Investments.
- Mubasher stock page returned no evidence titles for KABO.CA.
- No Yahoo or Mubasher evidence found for KABO.CA.
- Evidence rejected for KABO.CA: source text did not clearly match KABO.CA / El Nasr Clothing and Textiles.
- Mubasher stock page returned no evidence titles for ZEOT.CA.
- No Yahoo or Mubasher evidence found for ZEOT.CA.
- Evidence rejected for ZEOT.CA: source text did not clearly match ZEOT.CA / Extracted Oil & Derivatives Co..
- Mubasher stock page returned no evidence titles for MENA.CA.
- No Yahoo or Mubasher evidence found for MENA.CA.
- Evidence rejected for MENA.CA: source text did not clearly match MENA.CA / Mena Touristic and Real Estate Investment.
