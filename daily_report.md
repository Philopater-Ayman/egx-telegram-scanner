# Telegram-First EGX Scanner Report

Scan phase: Post-close tomorrow tickets
Generated UTC: 2026-12-14T04:04:55.928425+00:00
Generated Cairo: 2026-12-14 06:04
Run timing: target 15:30 Cairo | generated Cairo 2026-12-14 06:04 | cron 30 12 * * 0-4
Trigger: scheduled cron=30 12 * * 0-4 mapped to post_close; Cairo now 2026-12-14 05:53

## Control Center
- Action tickets: 0 prioritized signal(s)
- BUY-ready candidates: 0
- Data quality issues: 5
- Tradeable price/liquidity tickers: 185/185
- Top sector: Agriculture & Food Production

## Market Context
- Market trend: Unavailable
- Source: Market context unavailable
- As of: None
- Freshness: MISSING
- EGX30 regime: BEARISH / above MA20 35.0% / above MA50 40.0%
- EGX70 regime: BEARISH / above MA20 25.0% / above MA50 30.0%
- Sector breadth: 19.05%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- MPCO.CA: liquidity=317541238.84 spike=3.02 score=25.44
- ETEL.CA: liquidity=280614640.26 spike=0.53 score=15.12
- COMI.CA: liquidity=169048625.5 spike=0.54 score=17.02
- MTIE.CA: liquidity=162993626.32 spike=3.96 score=21.25
- CCAP.CA: liquidity=112325598.86 spike=0.39 score=13.19

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- EBSC.CA: spike=8.03 liquidity=38466843.15 outlook=CONSTRUCTIVE score=59 buy_ready=False
- EALR.CA: spike=5.22 liquidity=18491490.43 outlook=NEUTRAL score=43 buy_ready=False
- EPCO.CA: spike=4.51 liquidity=17901902.93 outlook=BULLISH_WATCH score=75 buy_ready=False
- GIHD.CA: spike=4.06 liquidity=61618397.81 outlook=CONSTRUCTIVE score=64 buy_ready=False
- MTIE.CA: spike=3.96 liquidity=162993626.32 outlook=CONSTRUCTIVE score=61.12 buy_ready=False

## Sector Leaderboard
- #1 Agriculture & Food Production: score=7.17 5d=5.97% 20d=-3.62% aboveMA50=50.0%
- #2 Technology & Distribution: score=6.87 5d=-2.27% 20d=3.04% aboveMA50=100.0%
- #3 Transportation & Logistics: score=6.69 5d=0.99% 20d=4.54% aboveMA50=50.0%
- #4 Fintech & Payments: score=5.89 5d=1.84% 20d=-0.03% aboveMA50=100.0%
- #5 Textiles: score=3.53 5d=-0.69% 20d=-2.26% aboveMA50=50.0%
- #6 Automotive & Distribution: score=3.12 5d=-1.75% 20d=-9.04% aboveMA50=0.0%
- #7 Telecommunications: score=2.79 5d=1.65% 20d=-0.44% aboveMA50=50.0%
- #8 Tourism & Leisure: score=2.77 5d=-2.26% 20d=-7.86% aboveMA50=100.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- SAUD.CA: BULLISH_WATCH score=84.56 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- MPCO.CA: BULLISH_WATCH score=78.17 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=overheated RSI; far above support
- CSAG.CA: BULLISH_WATCH score=77.69 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=overheated RSI; close to resistance
- EPCO.CA: BULLISH_WATCH score=75 liquidity=ACCUMULATION_SPIKE sector=LAGGING risk=momentum is extended; sector is not leading
- ACGC.CA: BULLISH_WATCH score=73.53 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- HRHO.CA: BULLISH_WATCH score=71.07 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling; sector is not leading
- SDTI.CA: BULLISH_WATCH score=71 liquidity=TRADEABLE sector=LAGGING risk=liquidity is cooling; sector is not leading
- MOSC.CA: BULLISH_WATCH score=71 liquidity=TRADEABLE sector=LAGGING risk=liquidity is cooling; sector is not leading
- RAYA.CA: CONSTRUCTIVE score=67.87 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling; momentum is extended
- SPIN.CA: CONSTRUCTIVE score=66.53 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling; momentum is extended

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- INFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- MPRC.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=17.82 buy_ready=False sector_rank=15 price=222.64 support=201.06 resistance=255.37 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=71.54 liquidity=20630712.9 spike=3.41
- ABUK.CA: score=7.17 buy_ready=False sector_rank=20 price=68.79 support=67.53 resistance=84.6 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=31.9 liquidity=58750719.39 spike=0.4
- ACAMD.CA: score=13.0 buy_ready=False sector_rank=15 price=1.86 support=1.82 resistance=2.1 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=46.94 liquidity=73302868.4 spike=0.93
- ACGC.CA: score=15.8 buy_ready=False sector_rank=5 price=13.69 support=12.74 resistance=14.1 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=54.59 liquidity=5392244.41 spike=0.65
- ADCI.CA: score=-0.85 buy_ready=False sector_rank=15 price=221.14 support=217.26 resistance=264.35 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=18.76 liquidity=1153245.1 spike=0.8
- ADIB.CA: score=16.02 buy_ready=False sector_rank=10 price=46.8 support=44.5 resistance=49.89 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=56.74 liquidity=13448588.18 spike=0.27
- ADPC.CA: score=6.59 buy_ready=False sector_rank=15 price=2.9 support=2.71 resistance=3.16 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=64.81 liquidity=1593257.15 spike=0.3
- AFDI.CA: score=10.81 buy_ready=False sector_rank=15 price=50.15 support=40.0 resistance=54.9 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=75.44 liquidity=4811090.25 spike=0.51
- AFMC.CA: score=11.02 buy_ready=False sector_rank=15 price=127.82 support=125.01 resistance=166.23 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=51.95 liquidity=7022942.06 spike=0.33
- AJWA.CA: score=11.78 buy_ready=False sector_rank=15 price=305.05 support=232.0 resistance=327.7 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=74.71 liquidity=4785319.16 spike=0.08
- ALCN.CA: score=16.02 buy_ready=False sector_rank=3 price=30.58 support=30.35 resistance=33.89 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=49.84 liquidity=8620930.1 spike=0.98
- ALUM.CA: score=8.38 buy_ready=False sector_rank=15 price=19.51 support=17.93 resistance=22.5 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=61.08 liquidity=1387102.49 spike=0.44
- AMER.CA: score=16.34 buy_ready=False sector_rank=12 price=3.79 support=3.37 resistance=4.54 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=56.96 liquidity=50013165.44 spike=0.57
- AMES.CA: score=13.0 buy_ready=False sector_rank=15 price=34.18 support=33.04 resistance=54.49 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=46.65 liquidity=59955104.36 spike=0.32
- AMIA.CA: score=16.42 buy_ready=False sector_rank=15 price=15.27 support=14.5 resistance=17.75 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=46.2 liquidity=20683001.84 spike=2.21
- AMOC.CA: score=8.64 buy_ready=False sector_rank=16 price=11.29 support=11.22 resistance=13.77 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=24.9 liquidity=50752241.66 spike=0.55
- APSW.CA: score=5.19 buy_ready=False sector_rank=15 price=7.39 support=7.21 resistance=8.07 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=48.39 liquidity=193019.41 spike=0.79
- ARAB.CA: score=17.42 buy_ready=False sector_rank=12 price=0.26 support=0.24 resistance=0.29 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=62.96 liquidity=73818723.81 spike=1.04
- ARCC.CA: score=17.1 buy_ready=False sector_rank=17 price=63.33 support=62.5 resistance=74.2 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=44.01 liquidity=76387254.95 spike=2.87
- AREH.CA: score=14.95 buy_ready=False sector_rank=15 price=1.06 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=58.14 liquidity=9950722.96 spike=0.53
- ASCM.CA: score=18.06 buy_ready=False sector_rank=15 price=53.44 support=42.51 resistance=61.9 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=73.52 liquidity=9066149.21 spike=0.34
- ASPI.CA: score=13.38 buy_ready=False sector_rank=15 price=0.31 support=0.29 resistance=0.35 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=58.43 liquidity=8379765.41 spike=0.33
- ATLC.CA: score=16.37 buy_ready=False sector_rank=13 price=5.21 support=4.9 resistance=6.06 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=59.26 liquidity=15619090.37 spike=1.17
- ATQA.CA: score=14.17 buy_ready=False sector_rank=20 price=9.68 support=9.36 resistance=11.01 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=40.45 liquidity=21492562.76 spike=0.48
- AXPH.CA: score=6.09 buy_ready=False sector_rank=15 price=1285.27 support=1238.91 resistance=1415.42 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=42.3 liquidity=2093704.86 spike=0.62
- BINV.CA: score=6.3 buy_ready=False sector_rank=19 price=52.01 support=49.0 resistance=56.14 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=58.3 liquidity=1108749.14 spike=0.29
- BIOC.CA: score=17.0 buy_ready=False sector_rank=15 price=337.82 support=332.1 resistance=446.13 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=41.9 liquidity=50225051.77 spike=0.41
- BTFH.CA: score=15.03 buy_ready=False sector_rank=13 price=2.18 support=2.08 resistance=2.51 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=59.38 liquidity=24186451.1 spike=0.32
- CAED.CA: score=10.5 buy_ready=False sector_rank=15 price=97.03 support=89.03 resistance=115.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=60.58 liquidity=6508578.26 spike=0.43
- CANA.CA: score=12.88 buy_ready=False sector_rank=10 price=32.72 support=31.2 resistance=34.89 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=56.42 liquidity=6860435.38 spike=0.44
- CCAP.CA: score=13.19 buy_ready=False sector_rank=19 price=5.31 support=5.24 resistance=6.35 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=35.59 liquidity=112325598.86 spike=0.39
- CCRS.CA: score=19.52 buy_ready=False sector_rank=15 price=2.4 support=1.85 resistance=2.45 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=86.3 liquidity=36479773.45 spike=1.76
- CEFM.CA: score=4.17 buy_ready=False sector_rank=15 price=119.05 support=113.3 resistance=138.99 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=52.84 liquidity=171789.15 spike=0.14
- CERA.CA: score=15.0 buy_ready=False sector_rank=15 price=0.99 support=0.96 resistance=1.15 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=54.55 liquidity=12029171.34 spike=0.66
- CFGH.CA: score=3.0 buy_ready=False sector_rank=15 price=0.11 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=211.86 spike=0.13
- CICH.CA: score=6.12 buy_ready=False sector_rank=13 price=9.99 support=9.62 resistance=10.79 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=52.78 liquidity=1095303.57 spike=0.43
- CIEB.CA: score=14.51 buy_ready=False sector_rank=10 price=23.53 support=22.3 resistance=24.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=63.86 liquidity=2482697.43 spike=0.25
- CIRA.CA: score=9.8 buy_ready=False sector_rank=9 price=38.07 support=36.02 resistance=40.11 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=57.98 liquidity=1739037.59 spike=0.12
- CLHO.CA: score=7.1 buy_ready=False sector_rank=21 price=13.0 support=12.93 resistance=14.97 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=31.2 liquidity=18224258.0 spike=0.85
- CNFN.CA: score=4.77 buy_ready=False sector_rank=13 price=3.84 support=3.63 resistance=4.25 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=58.16 liquidity=1742972.12 spike=0.5
- COMI.CA: score=17.02 buy_ready=False sector_rank=10 price=125.5 support=123.86 resistance=130.32 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=52.23 liquidity=169048625.5 spike=0.54
- COPR.CA: score=21.0 buy_ready=False sector_rank=15 price=0.45 support=0.36 resistance=0.54 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=63.3 liquidity=27871416.11 spike=0.64
- COSG.CA: score=15.0 buy_ready=False sector_rank=15 price=1.34 support=1.27 resistance=1.49 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=56.67 liquidity=12583098.79 spike=0.69
- CPCI.CA: score=0.13 buy_ready=False sector_rank=15 price=530.96 support=530.51 resistance=580.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=16.14 liquidity=1134130.61 spike=0.51
- CSAG.CA: score=26.8 buy_ready=False sector_rank=3 price=37.5 support=32.37 resistance=37.52 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=72.37 liquidity=21958200.0 spike=2.2
- DAPH.CA: score=7.13 buy_ready=False sector_rank=15 price=83.96 support=79.01 resistance=98.1 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=59.62 liquidity=4137128.95 spike=0.26
- DEIN.CA: score=13.0 buy_ready=False sector_rank=15 price=10.35 support=7.9 resistance=12.42 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- DOMT.CA: score=4.46 buy_ready=False sector_rank=11 price=23.86 support=22.77 resistance=26.5 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=59.22 liquidity=500535.09 spike=0.33
- DSCW.CA: score=9.1 buy_ready=False sector_rank=15 price=1.39 support=1.38 resistance=1.66 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=6108986.0 spike=0.63
- DTPP.CA: score=14.84 buy_ready=False sector_rank=15 price=53.95 support=51.5 resistance=69.99 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=55.99 liquidity=9846954.14 spike=0.29
- EALR.CA: score=20.0 buy_ready=False sector_rank=15 price=292.8 support=274.0 resistance=320.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=59.71 liquidity=18491490.43 spike=5.22
- EASB.CA: score=7.73 buy_ready=False sector_rank=15 price=5.55 support=5.34 resistance=6.85 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=55.41 liquidity=2649925.29 spike=1.04
- EAST.CA: score=18.96 buy_ready=False sector_rank=11 price=33.81 support=31.6 resistance=36.09 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=63.41 liquidity=37605072.6 spike=0.1
- EBSC.CA: score=22.0 buy_ready=False sector_rank=15 price=1.74 support=1.4 resistance=1.88 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=80.77 liquidity=38466843.15 spike=8.03
- ECAP.CA: score=3.52 buy_ready=False sector_rank=15 price=27.08 support=26.86 resistance=30.4 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=47.69 liquidity=523131.44 spike=0.3
- EDFM.CA: score=-0.69 buy_ready=False sector_rank=15 price=349.48 support=312.0 resistance=375.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=26.69 liquidity=314532.01 spike=0.56
- EEII.CA: score=11.26 buy_ready=False sector_rank=15 price=2.05 support=1.84 resistance=2.29 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=78.57 liquidity=6260933.55 spike=0.55
- EFIC.CA: score=4.32 buy_ready=False sector_rank=20 price=152.1 support=146.11 resistance=172.94 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=59.7 liquidity=2152975.59 spike=0.23
- EFID.CA: score=20.96 buy_ready=False sector_rank=11 price=21.3 support=19.35 resistance=22.03 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=63.04 liquidity=19875199.69 spike=0.45
- EFIH.CA: score=19.36 buy_ready=False sector_rank=4 price=24.08 support=23.01 resistance=26.18 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=49.76 liquidity=16719008.83 spike=0.36
- EGAL.CA: score=12.17 buy_ready=False sector_rank=20 price=288.19 support=285.32 resistance=318.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=38.14 liquidity=20450827.14 spike=0.49
- EGAS.CA: score=4.27 buy_ready=False sector_rank=16 price=48.5 support=47.63 resistance=61.68 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=49.68 liquidity=1624313.5 spike=0.43
- EGBE.CA: score=7.03 buy_ready=False sector_rank=10 price=0.5 support=0.48 resistance=0.51 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=60.66 liquidity=6972.0 spike=0.11
- EGCH.CA: score=13.72 buy_ready=False sector_rank=20 price=9.81 support=9.61 resistance=11.3 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=51.52 liquidity=9552173.99 spike=0.42
- EGSA.CA: score=3.12 buy_ready=False sector_rank=7 price=8.92 support=8.85 resistance=9.12 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=16.67 liquidity=3122.0 spike=0.43
- EGTS.CA: score=15.34 buy_ready=False sector_rank=12 price=12.43 support=11.71 resistance=14.34 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=55.88 liquidity=12802639.28 spike=0.64
- EHDR.CA: score=17.1 buy_ready=False sector_rank=15 price=2.05 support=1.9 resistance=2.26 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=55.56 liquidity=11100081.44 spike=2.05
- ELEC.CA: score=12.26 buy_ready=False sector_rank=18 price=1.54 support=1.5 resistance=1.78 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=51.72 liquidity=10684719.94 spike=0.71
- ELKA.CA: score=7.26 buy_ready=False sector_rank=15 price=1.42 support=1.38 resistance=1.6 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=51.35 liquidity=4268376.45 spike=0.37
- ELNA.CA: score=7.0 buy_ready=False sector_rank=15 price=41.28 support=39.22 resistance=43.4 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=288.96 spike=0.0
- ELSH.CA: score=13.8 buy_ready=False sector_rank=15 price=10.43 support=10.01 resistance=11.76 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=53.51 liquidity=18876204.12 spike=1.4
- ELWA.CA: score=6.84 buy_ready=False sector_rank=15 price=1.02 support=1.02 resistance=1.32 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=22.22 liquidity=2548051.75 spike=3.15
- EMFD.CA: score=8.64 buy_ready=False sector_rank=12 price=12.33 support=11.5 resistance=13.09 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=57.39 liquidity=4297350.21 spike=0.07
- ENGC.CA: score=9.88 buy_ready=False sector_rank=15 price=36.93 support=36.45 resistance=43.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=45.42 liquidity=3885959.28 spike=0.28
- EOSB.CA: score=9.04 buy_ready=False sector_rank=15 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=40544.63 spike=0.71
- EPCO.CA: score=23.0 buy_ready=False sector_rank=15 price=8.73 support=8.02 resistance=9.98 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=66.15 liquidity=17901902.93 spike=4.51
- EPPK.CA: score=7.0 buy_ready=False sector_rank=15 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=15.12 buy_ready=False sector_rank=7 price=135.02 support=129.03 resistance=147.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=46.75 liquidity=280614640.26 spike=0.53
- ETRS.CA: score=21.88 buy_ready=False sector_rank=15 price=11.61 support=10.61 resistance=11.75 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=67.35 liquidity=27859761.53 spike=1.44
- EXPA.CA: score=3.12 buy_ready=False sector_rank=10 price=13.39 support=13.27 resistance=14.98 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=18.52 liquidity=4096858.07 spike=0.3
- FAIT.CA: score=9.04 buy_ready=False sector_rank=10 price=48.04 support=43.28 resistance=50.93 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=71.25 liquidity=1017583.3 spike=0.32
- FAITA.CA: score=9.05 buy_ready=False sector_rank=10 price=1.02 support=1.0 resistance=1.03 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=88.46 liquidity=23997.54 spike=0.86
- FERC.CA: score=4.66 buy_ready=False sector_rank=20 price=63.6 support=61.0 resistance=69.67 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=57.96 liquidity=490483.19 spike=0.09
- FWRY.CA: score=20.36 buy_ready=False sector_rank=4 price=18.5 support=16.65 resistance=18.94 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=71.59 liquidity=52089599.0 spike=0.52
- GBCO.CA: score=17.33 buy_ready=False sector_rank=6 price=20.45 support=20.03 resistance=23.67 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=38.48 liquidity=88762635.26 spike=1.54
- GDWA.CA: score=8.39 buy_ready=False sector_rank=15 price=0.51 support=0.45 resistance=0.58 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=54.55 liquidity=3390738.51 spike=0.54
- GGCC.CA: score=11.68 buy_ready=False sector_rank=15 price=0.5 support=0.5 resistance=0.59 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=46.3 liquidity=6684590.5 spike=0.55
- GIHD.CA: score=24.0 buy_ready=False sector_rank=15 price=54.45 support=45.17 resistance=57.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=69.96 liquidity=61618397.81 spike=4.06
- GMCI.CA: score=-1.94 buy_ready=False sector_rank=15 price=1.49 support=1.43 resistance=1.75 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=20.0 liquidity=65820.75 spike=0.24
- GRCA.CA: score=9.31 buy_ready=False sector_rank=15 price=31.22 support=28.01 resistance=36.25 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=60.78 liquidity=6309280.88 spike=0.65
- GSSC.CA: score=6.25 buy_ready=False sector_rank=15 price=231.39 support=223.0 resistance=296.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=45.07 liquidity=1258298.82 spike=0.62
- GTWL.CA: score=8.0 buy_ready=False sector_rank=15 price=49.01 support=37.25 resistance=158.8 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=21.17 liquidity=40460988.27 spike=0.26
- HDBK.CA: score=14.02 buy_ready=False sector_rank=10 price=99.24 support=98.12 resistance=111.2 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=42.14 liquidity=24480125.71 spike=0.46
- HELI.CA: score=15.34 buy_ready=False sector_rank=12 price=6.4 support=6.03 resistance=7.17 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=57.05 liquidity=23155680.35 spike=0.48
- HRHO.CA: score=19.03 buy_ready=False sector_rank=13 price=26.4 support=23.71 resistance=27.75 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=59.7 liquidity=57732971.17 spike=0.35
- ICID.CA: score=10.14 buy_ready=False sector_rank=15 price=17.67 support=16.01 resistance=18.5 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=72.22 liquidity=1144538.91 spike=0.49
- IDRE.CA: score=12.53 buy_ready=False sector_rank=15 price=40.18 support=38.01 resistance=47.25 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=56.29 liquidity=8311835.76 spike=1.61
- IFAP.CA: score=12.29 buy_ready=False sector_rank=1 price=16.05 support=15.39 resistance=18.06 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=57.98 liquidity=1894911.06 spike=0.32
- IRON.CA: score=8.51 buy_ready=False sector_rank=20 price=24.25 support=23.5 resistance=27.22 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=52.52 liquidity=4333426.5 spike=0.57
- ISMA.CA: score=17.16 buy_ready=False sector_rank=15 price=20.19 support=18.1 resistance=22.54 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=57.52 liquidity=16290948.01 spike=2.08
- ISMQ.CA: score=8.31 buy_ready=False sector_rank=20 price=6.73 support=6.32 resistance=7.34 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=58.73 liquidity=4138014.54 spike=0.48
- ISPH.CA: score=16.58 buy_ready=False sector_rank=21 price=9.88 support=9.7 resistance=10.72 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=47.06 liquidity=83264906.32 spike=2.24
- JUFO.CA: score=16.32 buy_ready=False sector_rank=11 price=21.98 support=21.57 resistance=24.97 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=54.29 liquidity=24542120.17 spike=1.18
- KABO.CA: score=15.45 buy_ready=False sector_rank=5 price=7.31 support=6.66 resistance=8.22 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=55.07 liquidity=26570921.42 spike=1.02
- KWIN.CA: score=14.14 buy_ready=False sector_rank=15 price=66.01 support=63.61 resistance=82.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=55.64 liquidity=9604191.27 spike=1.77
- KZPC.CA: score=11.93 buy_ready=False sector_rank=15 price=10.0 support=9.81 resistance=14.19 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=45.79 liquidity=8937150.0 spike=0.68
- LCSW.CA: score=15.39 buy_ready=False sector_rank=17 price=37.6 support=37.01 resistance=44.38 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=45.91 liquidity=9029376.43 spike=0.47
- LUTS.CA: score=13.0 buy_ready=False sector_rank=15 price=0.57 support=0.55 resistance=0.84 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=41.26 liquidity=45370436.37 spike=0.77
- MAAL.CA: score=15.0 buy_ready=False sector_rank=15 price=6.0 support=5.66 resistance=7.35 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=60.0 liquidity=15701094.0 spike=0.49
- MASR.CA: score=13.0 buy_ready=False sector_rank=15 price=6.28 support=6.0 resistance=6.99 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=56.03 liquidity=10044810.1 spike=0.47
- MBSC.CA: score=13.36 buy_ready=False sector_rank=17 price=320.3 support=320.03 resistance=397.9 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=42.6 liquidity=11763337.35 spike=0.27
- MCQE.CA: score=12.36 buy_ready=False sector_rank=17 price=174.1 support=167.03 resistance=205.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=60.61 liquidity=11114892.59 spike=0.36
- MCRO.CA: score=15.0 buy_ready=False sector_rank=15 price=1.27 support=1.22 resistance=1.47 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=55.56 liquidity=10987994.11 spike=0.36
- MENA.CA: score=9.36 buy_ready=False sector_rank=12 price=6.28 support=5.9 resistance=7.9 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=43.75 liquidity=2014737.11 spike=0.19
- MEPA.CA: score=12.43 buy_ready=False sector_rank=15 price=1.28 support=1.25 resistance=1.46 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=52.94 liquidity=7115638.88 spike=1.16
- MFPC.CA: score=14.17 buy_ready=False sector_rank=20 price=37.05 support=36.02 resistance=45.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=53.97 liquidity=57396525.02 spike=0.33
- MFSC.CA: score=5.71 buy_ready=False sector_rank=15 price=33.8 support=32.01 resistance=38.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=48.26 liquidity=716796.58 spike=0.63
- MHOT.CA: score=16.36 buy_ready=False sector_rank=8 price=15.59 support=14.22 resistance=16.99 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=66.12 liquidity=8252675.71 spike=1.5
- MICH.CA: score=17.34 buy_ready=False sector_rank=15 price=44.0 support=39.5 resistance=48.5 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=60.12 liquidity=14715800.0 spike=1.17
- MILS.CA: score=8.95 buy_ready=False sector_rank=15 price=133.77 support=124.0 resistance=163.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=58.93 liquidity=3949425.61 spike=0.61
- MIPH.CA: score=3.15 buy_ready=False sector_rank=21 price=767.53 support=748.0 resistance=820.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=56.37 liquidity=53727.1 spike=0.06
- MOED.CA: score=9.19 buy_ready=False sector_rank=15 price=0.5 support=0.44 resistance=0.53 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=63.52 liquidity=2198346.5 spike=0.23
- MOIL.CA: score=3.75 buy_ready=False sector_rank=16 price=0.67 support=0.65 resistance=0.7 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=43.88 liquidity=110196.24 spike=0.72
- MOIN.CA: score=5.5 buy_ready=False sector_rank=15 price=28.03 support=27.6 resistance=35.5 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=39.01 liquidity=1499913.37 spike=0.22
- MOSC.CA: score=14.55 buy_ready=False sector_rank=15 price=280.01 support=250.1 resistance=309.1 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=59.82 liquidity=5551478.45 spike=0.63
- MPCI.CA: score=17.28 buy_ready=False sector_rank=15 price=317.1 support=300.54 resistance=362.04 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=52.99 liquidity=99009086.21 spike=1.14
- MPCO.CA: score=25.44 buy_ready=False sector_rank=1 price=2.21 support=1.83 resistance=2.58 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=84.62 liquidity=317541238.84 spike=3.02
- MTIE.CA: score=21.25 buy_ready=False sector_rank=6 price=6.84 support=6.15 resistance=7.37 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=69.08 liquidity=162993626.32 spike=3.96
- NAHO.CA: score=-2.0 buy_ready=False sector_rank=15 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=6167.22 spike=0.55
- NCCW.CA: score=17.68 buy_ready=False sector_rank=15 price=5.55 support=5.07 resistance=6.34 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=64.03 liquidity=26894962.37 spike=1.34
- NEDA.CA: score=7.66 buy_ready=False sector_rank=15 price=2.46 support=2.34 resistance=2.5 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=140581.62 spike=1.26
- NHPS.CA: score=6.99 buy_ready=False sector_rank=15 price=58.02 support=53.38 resistance=67.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=60.86 liquidity=1996004.06 spike=0.54
- NINH.CA: score=4.8 buy_ready=False sector_rank=15 price=14.17 support=13.71 resistance=17.59 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=46.71 liquidity=1799207.42 spike=0.3
- NIPH.CA: score=8.1 buy_ready=False sector_rank=21 price=242.45 support=241.0 resistance=364.88 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=23.99 liquidity=34661863.81 spike=0.32
- OBRI.CA: score=9.34 buy_ready=False sector_rank=15 price=21.83 support=20.25 resistance=25.8 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=57.71 liquidity=4339825.81 spike=0.62
- OCDI.CA: score=16.34 buy_ready=False sector_rank=12 price=25.0 support=22.16 resistance=26.64 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=73.11 liquidity=16594300.0 spike=0.66
- OCPH.CA: score=5.05 buy_ready=False sector_rank=15 price=188.3 support=180.0 resistance=220.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=50.67 liquidity=2052658.33 spike=0.89
- ODIN.CA: score=5.93 buy_ready=False sector_rank=15 price=2.07 support=1.94 resistance=2.25 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=57.89 liquidity=931632.45 spike=0.2
- OFH.CA: score=16.0 buy_ready=False sector_rank=15 price=0.73 support=0.67 resistance=0.8 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=64.58 liquidity=12346966.57 spike=0.97
- OIH.CA: score=14.19 buy_ready=False sector_rank=19 price=1.57 support=1.46 resistance=1.76 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=61.54 liquidity=22533373.94 spike=0.7
- OLFI.CA: score=7.71 buy_ready=False sector_rank=11 price=19.49 support=19.44 resistance=21.18 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=42.86 liquidity=3754514.58 spike=0.7
- ORAS.CA: score=5.0 buy_ready=False sector_rank=14 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=18.34 buy_ready=False sector_rank=12 price=10.65 support=9.52 resistance=11.41 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=67.8 liquidity=47685181.59 spike=0.51
- ORWE.CA: score=11.99 buy_ready=False sector_rank=5 price=23.49 support=23.01 resistance=26.75 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=26.24 liquidity=32628807.67 spike=2.29
- PHAR.CA: score=13.1 buy_ready=False sector_rank=21 price=99.2 support=98.11 resistance=113.89 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=51.62 liquidity=16347762.7 spike=0.45
- PHDC.CA: score=15.34 buy_ready=False sector_rank=12 price=11.19 support=10.81 resistance=12.51 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=53.33 liquidity=43519844.24 spike=0.39
- PHTV.CA: score=9.48 buy_ready=False sector_rank=15 price=343.35 support=312.0 resistance=358.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=74.79 liquidity=488587.06 spike=0.43
- POUL.CA: score=16.14 buy_ready=False sector_rank=11 price=6.61 support=6.46 resistance=10.4 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=36.36 liquidity=82313512.02 spike=1.09
- PRCL.CA: score=10.17 buy_ready=False sector_rank=17 price=18.38 support=16.78 resistance=22.7 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=62.28 liquidity=5805285.97 spike=0.29
- PRDC.CA: score=17.43 buy_ready=False sector_rank=12 price=6.43 support=5.8 resistance=7.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=62.86 liquidity=7084168.72 spike=0.65
- PRMH.CA: score=10.55 buy_ready=False sector_rank=15 price=2.0 support=1.98 resistance=2.66 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=42.11 liquidity=7555820.0 spike=0.8
- RACC.CA: score=6.56 buy_ready=False sector_rank=15 price=8.12 support=6.96 resistance=8.48 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=66.19 liquidity=1559754.54 spike=0.29
- RAKT.CA: score=8.06 buy_ready=False sector_rank=15 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=48.58 liquidity=63362.25 spike=0.25
- RAYA.CA: score=22.4 buy_ready=False sector_rank=2 price=6.45 support=5.56 resistance=6.75 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=66.12 liquidity=34945434.62 spike=0.78
- RMDA.CA: score=9.53 buy_ready=False sector_rank=21 price=5.08 support=4.92 resistance=5.72 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=64.71 liquidity=5434543.28 spike=0.38
- ROTO.CA: score=8.81 buy_ready=False sector_rank=15 price=31.63 support=29.52 resistance=36.8 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=60.86 liquidity=3810371.11 spike=0.73
- RREI.CA: score=8.68 buy_ready=False sector_rank=15 price=2.7 support=2.41 resistance=2.98 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=68.0 liquidity=3681555.37 spike=0.52
- RTVC.CA: score=7.0 buy_ready=False sector_rank=15 price=3.11 support=3.11 resistance=3.11 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- RUBX.CA: score=16.0 buy_ready=False sector_rank=15 price=12.36 support=12.03 resistance=15.98 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=51.88 liquidity=21665398.44 spike=0.69
- SAUD.CA: score=24.54 buy_ready=False sector_rank=10 price=23.7 support=21.7 resistance=24.65 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=61.46 liquidity=58212818.77 spike=2.26
- SCEM.CA: score=16.36 buy_ready=False sector_rank=17 price=93.0 support=91.26 resistance=106.55 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=48.93 liquidity=18214050.0 spike=0.46
- SCFM.CA: score=0.05 buy_ready=False sector_rank=15 price=193.89 support=189.99 resistance=240.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=28.38 liquidity=2050580.63 spike=0.73
- SCTS.CA: score=15.46 buy_ready=False sector_rank=9 price=506.34 support=445.25 resistance=563.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=64.6 liquidity=4404651.63 spike=0.67
- SDTI.CA: score=21.0 buy_ready=False sector_rank=15 price=87.97 support=80.22 resistance=97.96 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=60.18 liquidity=15218370.36 spike=0.59
- SEIG.CA: score=8.14 buy_ready=False sector_rank=15 price=217.88 support=211.5 resistance=254.5 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=56.55 liquidity=1140166.07 spike=0.32
- SIPC.CA: score=13.86 buy_ready=False sector_rank=15 price=4.47 support=4.41 resistance=5.89 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=43.44 liquidity=9865253.78 spike=0.5
- SKPC.CA: score=15.31 buy_ready=False sector_rank=20 price=14.5 support=13.85 resistance=15.55 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=59.13 liquidity=53832627.5 spike=1.57
- SMFR.CA: score=14.95 buy_ready=False sector_rank=15 price=222.06 support=201.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=65.34 liquidity=5950319.69 spike=0.72
- SNFC.CA: score=19.92 buy_ready=False sector_rank=15 price=12.05 support=11.0 resistance=12.1 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=91.38 liquidity=17186373.02 spike=1.96
- SPIN.CA: score=12.9 buy_ready=False sector_rank=5 price=15.1 support=13.79 resistance=16.1 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=63.64 liquidity=1487199.04 spike=0.42
- SPMD.CA: score=20.2 buy_ready=False sector_rank=15 price=0.33 support=0.31 resistance=0.36 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=62.71 liquidity=14562895.53 spike=2.6
- SUGR.CA: score=19.02 buy_ready=False sector_rank=11 price=55.33 support=49.01 resistance=55.99 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=76.52 liquidity=24144020.92 spike=1.03
- SVCE.CA: score=15.0 buy_ready=False sector_rank=15 price=8.63 support=8.4 resistance=10.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=52.85 liquidity=20104284.3 spike=0.46
- SWDY.CA: score=13.26 buy_ready=False sector_rank=18 price=114.0 support=112.02 resistance=123.23 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=49.84 liquidity=13498626.0 spike=0.41
- TALM.CA: score=8.97 buy_ready=False sector_rank=9 price=20.01 support=19.15 resistance=20.8 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=48.56 liquidity=3906972.55 spike=0.52
- TMGH.CA: score=18.34 buy_ready=False sector_rank=12 price=87.65 support=76.6 resistance=91.54 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=70.76 liquidity=110908104.73 spike=0.38
- TRTO.CA: score=4.0 buy_ready=False sector_rank=15 price=0.06 support=0.06 resistance=0.06 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=1669.26 spike=0.93
- UEFM.CA: score=-1.64 buy_ready=False sector_rank=15 price=462.09 support=450.01 resistance=540.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=34.93 liquidity=367361.55 spike=0.44
- UEGC.CA: score=11.88 buy_ready=False sector_rank=15 price=1.39 support=1.36 resistance=1.59 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=51.61 liquidity=8881117.18 spike=0.5
- UNIP.CA: score=6.41 buy_ready=False sector_rank=15 price=0.31 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=63.46 liquidity=1418832.96 spike=0.31
- UNIT.CA: score=6.36 buy_ready=False sector_rank=12 price=16.41 support=14.16 resistance=18.3 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=73.09 liquidity=17197.68 spike=0.0
- WCDF.CA: score=5.07 buy_ready=False sector_rank=15 price=494.87 support=466.66 resistance=565.0 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=48.33 liquidity=71261.28 spike=0.11
- WKOL.CA: score=14.9 buy_ready=False sector_rank=15 price=165.91 support=160.06 resistance=187.99 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=59.56 liquidity=7681135.44 spike=2.11
- ZEOT.CA: score=19.0 buy_ready=False sector_rank=15 price=13.13 support=10.75 resistance=13.98 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=58.82 liquidity=16463602.1 spike=0.86
- ZMID.CA: score=15.34 buy_ready=False sector_rank=12 price=6.48 support=6.01 resistance=7.2 source=Yahoo Finance as_of=2026-12-09T22:00:00+00:00 freshness=FRESH RSI=55.93 liquidity=28977413.13 spike=0.36

## Backtesting Lite
- CSAG.CA: 180d return=45.53%, max drawdown=-31.09%, MA20>MA50 days last20=10, as_of=2026-12-09T22:00:00+00:00
- MPCO.CA: 180d return=46.36%, max drawdown=-42.18%, MA20>MA50 days last20=0, as_of=2026-12-09T22:00:00+00:00
- SAUD.CA: 180d return=38.84%, max drawdown=-22.66%, MA20>MA50 days last20=8, as_of=2026-12-09T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- CSAG.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Canal Shipping Agencies summary=Evidence rejected for CSAG.CA: source text did not clearly match CSAG.CA / Canal Shipping Agencies.
- MPCO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Mansoura Poultry summary=Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- SAUD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Al Baraka Bank Egypt summary=Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- GIHD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Gharbia Islamic Housing Development Company summary=Evidence rejected for GIHD.CA: source text did not clearly match GIHD.CA / Gharbia Islamic Housing Development Company.
- EPCO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Egypt for Poultry summary=Evidence rejected for EPCO.CA: source text did not clearly match EPCO.CA / Egypt for Poultry.
- RAYA.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Raya Holding summary=Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- EBSC.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Osool ESB Securities Brokerage summary=Evidence rejected for EBSC.CA: source text did not clearly match EBSC.CA / Osool ESB Securities Brokerage.
- ETRS.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Egyptian Transport and Commercial Services Company S.A.E. summary=Evidence rejected for ETRS.CA: source text did not clearly match ETRS.CA / Egyptian Transport and Commercial Services Company S.A.E..

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for CSAG.CA.
- No Yahoo or Mubasher evidence found for CSAG.CA.
- Evidence rejected for CSAG.CA: source text did not clearly match CSAG.CA / Canal Shipping Agencies.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for MPCO.CA.
- No Yahoo or Mubasher evidence found for MPCO.CA.
- Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- Mubasher stock page returned no evidence titles for SAUD.CA.
- No Yahoo or Mubasher evidence found for SAUD.CA.
- Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- Mubasher stock page returned no evidence titles for GIHD.CA.
- No Yahoo or Mubasher evidence found for GIHD.CA.
- Evidence rejected for GIHD.CA: source text did not clearly match GIHD.CA / Gharbia Islamic Housing Development Company.
- Mubasher stock page returned no evidence titles for EPCO.CA.
- No Yahoo or Mubasher evidence found for EPCO.CA.
- Evidence rejected for EPCO.CA: source text did not clearly match EPCO.CA / Egypt for Poultry.
- Mubasher stock page returned no evidence titles for RAYA.CA.
- No Yahoo or Mubasher evidence found for RAYA.CA.
- Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- Mubasher stock page returned no evidence titles for EBSC.CA.
- No Yahoo or Mubasher evidence found for EBSC.CA.
- Evidence rejected for EBSC.CA: source text did not clearly match EBSC.CA / Osool ESB Securities Brokerage.
- Mubasher stock page returned no evidence titles for ETRS.CA.
- No Yahoo or Mubasher evidence found for ETRS.CA.
- Evidence rejected for ETRS.CA: source text did not clearly match ETRS.CA / Egyptian Transport and Commercial Services Company S.A.E..
