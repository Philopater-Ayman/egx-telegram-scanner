# Telegram-First EGX Scanner Report

Scan phase: Post-close tomorrow tickets
Generated UTC: 2026-12-15T10:15:17.771034+00:00
Generated Cairo: 2026-12-15 12:15
Run timing: target 15:30 Cairo | generated Cairo 2026-12-15 12:15 | cron 30 12 * * 0-4
Trigger: scheduled cron=30 12 * * 0-4 mapped to post_close; Cairo now 2026-12-15 12:11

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
- EGX30 regime: BEARISH / above MA20 10.0% / above MA50 20.0%
- EGX70 regime: BEARISH / above MA20 7.5% / above MA50 10.0%
- Sector breadth: 9.52%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- SAUD.CA: liquidity=736912234.74 spike=12.52 score=26.92
- CCAP.CA: liquidity=683704220.62 spike=2.01 score=17.4
- COMI.CA: liquidity=393614647.15 spike=1.31 score=14.54
- ETEL.CA: liquidity=342828800.0 spike=0.71 score=23.03
- TMGH.CA: liquidity=220050002.91 spike=0.75 score=13.83

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- SAUD.CA: spike=12.52 liquidity=736912234.74 outlook=BULLISH_WATCH score=95.29 buy_ready=False
- RTVC.CA: spike=8.85 liquidity=141166.01 outlook=WEAK_OR_RISKY score=10 buy_ready=False
- RREI.CA: spike=4.35 liquidity=35138436.31 outlook=CONSTRUCTIVE score=55 buy_ready=False
- FAITA.CA: spike=4.3 liquidity=147791.88 outlook=WEAK_OR_RISKY score=26.29 buy_ready=False
- ARCC.CA: spike=2.9 liquidity=80943187.9 outlook=WEAK_OR_RISKY score=23 buy_ready=False

## Sector Leaderboard
- #1 Agriculture & Food Production: score=7.99 5d=2.39% 20d=4.1% aboveMA50=50.0%
- #2 Telecommunications: score=5.08 5d=1.25% 20d=-2.9% aboveMA50=100.0%
- #3 Transportation & Logistics: score=2.65 5d=-2.5% 20d=-3.23% aboveMA50=50.0%
- #4 Banking & Financials: score=2.29 5d=-2.68% 20d=-2.47% aboveMA50=30.0%
- #5 Food, Beverages & Tobacco: score=0.9 5d=-3.15% 20d=-6.16% aboveMA50=42.86%
- #6 Education: score=0.34 5d=-1.9% 20d=-2.49% aboveMA50=0.0%
- #7 Industrial Goods & Construction: score=0.0 5d=0.0% 20d=0.0% aboveMA50=0.0%
- #8 Textiles: score=-0.1 5d=-5.88% 20d=-3.98% aboveMA50=25.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- SAUD.CA: BULLISH_WATCH score=95.29 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- CSAG.CA: BULLISH_WATCH score=93.65 liquidity=TRADEABLE sector=LEADING risk=No major short-term scanner risk flags.
- ETEL.CA: BULLISH_WATCH score=91.08 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- FAIT.CA: BULLISH_WATCH score=87.29 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=momentum is extended
- SUGR.CA: BULLISH_WATCH score=81.9 liquidity=TRADEABLE sector=IMPROVING risk=No major short-term scanner risk flags.
- GIHD.CA: BULLISH_WATCH score=76 liquidity=TRADEABLE sector=LAGGING risk=sector is not leading
- PHTV.CA: BULLISH_WATCH score=76 liquidity=TRADEABLE sector=LAGGING risk=sector is not leading
- IFAP.CA: BULLISH_WATCH score=71.99 liquidity=TRADEABLE sector=LEADING risk=below MA50
- EFID.CA: BULLISH_WATCH score=70.9 liquidity=TRADEABLE sector=IMPROVING risk=No major short-term scanner risk flags.
- MPCO.CA: CONSTRUCTIVE score=68.99 liquidity=TRADEABLE sector=LEADING risk=overheated RSI; far above support

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=-0.83 buy_ready=False sector_rank=14 price=207.14 support=201.06 resistance=245.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=34.1 liquidity=2237319.13 spike=0.42
- ABUK.CA: score=8.4 buy_ready=False sector_rank=19 price=68.0 support=67.53 resistance=84.6 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=28.3 liquidity=58977284.0 spike=0.41
- ACAMD.CA: score=11.94 buy_ready=False sector_rank=14 price=1.79 support=1.78 resistance=2.06 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=38.3 liquidity=38356706.3 spike=0.51
- ACGC.CA: score=19.44 buy_ready=False sector_rank=8 price=13.5 support=12.74 resistance=14.1 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=19162305.0 spike=2.24
- ADCI.CA: score=-2.5 buy_ready=False sector_rank=14 price=214.33 support=210.53 resistance=257.16 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=4.73 liquidity=564545.22 spike=0.46
- ADIB.CA: score=13.92 buy_ready=False sector_rank=4 price=45.2 support=44.5 resistance=48.85 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=43.69 liquidity=28348807.68 spike=0.58
- ADPC.CA: score=4.41 buy_ready=False sector_rank=14 price=2.78 support=2.71 resistance=3.13 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=44.64 liquidity=2473112.99 spike=0.59
- AFDI.CA: score=5.86 buy_ready=False sector_rank=14 price=46.06 support=40.0 resistance=54.9 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=55.03 liquidity=2926422.19 spike=0.31
- AFMC.CA: score=7.94 buy_ready=False sector_rank=14 price=118.34 support=116.11 resistance=151.34 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=32.52 liquidity=10679592.97 spike=0.78
- AJWA.CA: score=15.94 buy_ready=False sector_rank=14 price=305.01 support=232.0 resistance=327.7 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=70.5 liquidity=14004534.6 spike=0.23
- ALCN.CA: score=6.63 buy_ready=False sector_rank=3 price=28.9 support=28.03 resistance=33.33 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=31.02 liquidity=6572929.21 spike=0.82
- ALUM.CA: score=3.53 buy_ready=False sector_rank=14 price=18.36 support=17.93 resistance=22.5 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=47.11 liquidity=1590820.61 spike=0.54
- AMER.CA: score=12.25 buy_ready=False sector_rank=16 price=3.45 support=3.37 resistance=4.28 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=44.03 liquidity=106173233.97 spike=1.21
- AMES.CA: score=6.94 buy_ready=False sector_rank=14 price=31.89 support=31.25 resistance=50.1 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=29.01 liquidity=58350535.04 spike=0.36
- AMIA.CA: score=13.98 buy_ready=False sector_rank=14 price=14.99 support=14.5 resistance=17.55 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=37.29 liquidity=14222182.0 spike=1.52
- AMOC.CA: score=8.42 buy_ready=False sector_rank=10 price=10.77 support=10.65 resistance=13.76 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=22.18 liquidity=87913144.34 spike=0.98
- APSW.CA: score=5.58 buy_ready=False sector_rank=14 price=7.38 support=7.21 resistance=7.73 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=47.06 liquidity=424165.51 spike=1.61
- ARAB.CA: score=13.01 buy_ready=False sector_rank=16 price=0.26 support=0.24 resistance=0.29 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=54.88 liquidity=81260457.34 spike=1.09
- ARCC.CA: score=10.2 buy_ready=False sector_rank=21 price=59.67 support=58.25 resistance=70.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=22.58 liquidity=80943187.9 spike=2.9
- AREH.CA: score=10.39 buy_ready=False sector_rank=14 price=1.01 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=48.89 liquidity=8449735.67 spike=0.45
- ASCM.CA: score=18.02 buy_ready=False sector_rank=14 price=49.97 support=42.51 resistance=61.9 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=62.34 liquidity=9087494.45 spike=0.33
- ASPI.CA: score=13.3 buy_ready=False sector_rank=14 price=0.3 support=0.29 resistance=0.34 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=40.7 liquidity=44422920.51 spike=1.68
- ATLC.CA: score=11.21 buy_ready=False sector_rank=17 price=4.87 support=4.85 resistance=5.8 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=40.12 liquidity=9422850.77 spike=0.81
- ATQA.CA: score=6.4 buy_ready=False sector_rank=19 price=9.14 support=9.04 resistance=10.7 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=30.13 liquidity=18619359.76 spike=0.46
- AXPH.CA: score=1.83 buy_ready=False sector_rank=14 price=1229.29 support=1200.0 resistance=1415.42 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=2.29 liquidity=3551418.92 spike=1.17
- BINV.CA: score=10.59 buy_ready=False sector_rank=11 price=49.5 support=48.85 resistance=55.44 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=31.05 liquidity=9018900.0 spike=2.6
- BIOC.CA: score=8.0 buy_ready=False sector_rank=14 price=304.8 support=301.5 resistance=424.18 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=18.57 liquidity=97772825.68 spike=1.03
- BTFH.CA: score=13.78 buy_ready=False sector_rank=17 price=2.09 support=2.07 resistance=2.41 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=40.54 liquidity=57482237.4 spike=0.83
- CAED.CA: score=2.19 buy_ready=False sector_rank=14 price=90.17 support=88.2 resistance=108.79 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=28.48 liquidity=5254115.62 spike=0.43
- CANA.CA: score=11.78 buy_ready=False sector_rank=4 price=31.47 support=31.0 resistance=33.98 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=33.21 liquidity=21542976.85 spike=1.43
- CCAP.CA: score=17.4 buy_ready=False sector_rank=11 price=5.59 support=5.24 resistance=6.35 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=47.37 liquidity=683704220.62 spike=2.01
- CCRS.CA: score=20.0 buy_ready=False sector_rank=14 price=2.42 support=1.85 resistance=2.61 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=73.33 liquidity=46043265.09 spike=2.03
- CEFM.CA: score=3.3 buy_ready=False sector_rank=14 price=113.87 support=111.0 resistance=132.7 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=39.81 liquidity=362448.22 spike=0.55
- CERA.CA: score=6.94 buy_ready=False sector_rank=14 price=0.91 support=0.9 resistance=1.08 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=25.21 liquidity=15475092.34 spike=0.98
- CFGH.CA: score=3.28 buy_ready=False sector_rank=14 price=0.11 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=1916.37 spike=1.67
- CICH.CA: score=5.3 buy_ready=False sector_rank=17 price=9.93 support=9.25 resistance=10.66 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=43.68 liquidity=1514404.49 spike=0.66
- CIEB.CA: score=7.78 buy_ready=False sector_rank=4 price=22.95 support=22.3 resistance=24.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=46.65 liquidity=3859065.58 spike=0.45
- CIRA.CA: score=8.38 buy_ready=False sector_rank=6 price=36.78 support=36.02 resistance=40.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=37.44 liquidity=4243014.22 spike=0.4
- CLHO.CA: score=6.4 buy_ready=False sector_rank=20 price=12.21 support=12.1 resistance=14.97 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=21.08 liquidity=19240005.24 spike=0.9
- CNFN.CA: score=3.31 buy_ready=False sector_rank=17 price=3.7 support=3.62 resistance=4.16 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=43.3 liquidity=1530345.92 spike=0.45
- COMI.CA: score=14.54 buy_ready=False sector_rank=4 price=124.98 support=122.99 resistance=129.49 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=42.82 liquidity=393614647.15 spike=1.31
- COPR.CA: score=12.94 buy_ready=False sector_rank=14 price=0.43 support=0.36 resistance=0.54 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=49.8 liquidity=22053877.92 spike=0.49
- COSG.CA: score=7.99 buy_ready=False sector_rank=14 price=1.27 support=1.27 resistance=1.49 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=41.18 liquidity=6053696.21 spike=0.33
- CPCI.CA: score=6.09 buy_ready=False sector_rank=14 price=473.56 support=460.22 resistance=580.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=6.54 liquidity=5610265.29 spike=2.27
- CSAG.CA: score=22.21 buy_ready=False sector_rank=3 price=35.0 support=32.6 resistance=37.69 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.01 liquidity=9147950.0 spike=0.91
- DAPH.CA: score=11.37 buy_ready=False sector_rank=14 price=77.92 support=76.03 resistance=94.5 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=40.88 liquidity=9429176.9 spike=0.73
- DEIN.CA: score=1.94 buy_ready=False sector_rank=14 price=8.66 support=8.3 resistance=12.42 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=54.8 liquidity=0.0 spike=0.0
- DOMT.CA: score=-0.83 buy_ready=False sector_rank=5 price=23.48 support=22.77 resistance=25.99 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=34.67 liquidity=805270.06 spike=0.68
- DSCW.CA: score=8.42 buy_ready=False sector_rank=14 price=1.37 support=1.36 resistance=1.58 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=34.78 liquidity=14917525.9 spike=1.74
- DTPP.CA: score=8.94 buy_ready=False sector_rank=14 price=49.92 support=49.2 resistance=63.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=19.9 liquidity=11112990.31 spike=0.51
- EALR.CA: score=4.35 buy_ready=False sector_rank=14 price=280.21 support=274.0 resistance=311.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=36.86 liquidity=2415129.92 spike=0.76
- EASB.CA: score=2.7 buy_ready=False sector_rank=14 price=5.21 support=5.19 resistance=6.29 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=30.43 liquidity=3142255.22 spike=1.31
- EAST.CA: score=16.36 buy_ready=False sector_rank=5 price=33.29 support=31.6 resistance=36.09 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.85 liquidity=47829675.14 spike=0.14
- EBSC.CA: score=12.73 buy_ready=False sector_rank=14 price=1.62 support=1.4 resistance=1.88 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=61.4 liquidity=3795387.85 spike=0.77
- ECAP.CA: score=-2.42 buy_ready=False sector_rank=14 price=25.71 support=24.8 resistance=30.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=19.27 liquidity=640873.15 spike=0.52
- EDFM.CA: score=-1.92 buy_ready=False sector_rank=14 price=349.48 support=312.0 resistance=374.75 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=26.69 liquidity=143985.76 spike=0.34
- EEII.CA: score=10.09 buy_ready=False sector_rank=14 price=1.94 support=1.84 resistance=2.14 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=45.16 liquidity=5151474.21 spike=0.6
- EFIC.CA: score=1.86 buy_ready=False sector_rank=19 price=145.16 support=145.0 resistance=170.9 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=28.19 liquidity=5459322.58 spike=0.66
- EFID.CA: score=18.36 buy_ready=False sector_rank=5 price=21.2 support=19.35 resistance=22.03 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=58.44 liquidity=33325532.0 spike=0.83
- EFIH.CA: score=8.72 buy_ready=False sector_rank=9 price=23.59 support=23.01 resistance=26.18 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=31.11 liquidity=18451579.14 spike=0.41
- EGAL.CA: score=7.56 buy_ready=False sector_rank=19 price=277.05 support=276.0 resistance=318.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=24.28 liquidity=57555472.66 spike=1.58
- EGAS.CA: score=4.42 buy_ready=False sector_rank=10 price=46.96 support=46.6 resistance=52.88 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=35.34 liquidity=1999509.8 spike=0.64
- EGBE.CA: score=9.68 buy_ready=False sector_rank=4 price=0.49 support=0.48 resistance=0.5 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=141468.68 spike=2.31
- EGCH.CA: score=11.4 buy_ready=False sector_rank=19 price=9.33 support=9.26 resistance=10.85 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=39.16 liquidity=15807921.5 spike=0.8
- EGSA.CA: score=6.03 buy_ready=False sector_rank=2 price=8.92 support=8.9 resistance=9.12 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=1204.2 spike=0.17
- EGTS.CA: score=11.83 buy_ready=False sector_rank=16 price=11.37 support=11.21 resistance=14.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=38.89 liquidity=13616905.15 spike=0.75
- EHDR.CA: score=9.53 buy_ready=False sector_rank=14 price=1.95 support=1.9 resistance=2.2 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=40.35 liquidity=6978613.37 spike=1.31
- ELEC.CA: score=11.68 buy_ready=False sector_rank=18 price=1.48 support=1.48 resistance=1.75 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=39.39 liquidity=13919376.5 spike=1.05
- ELKA.CA: score=11.96 buy_ready=False sector_rank=14 price=1.33 support=1.31 resistance=1.55 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=38.46 liquidity=11217943.88 spike=1.01
- ELNA.CA: score=7.94 buy_ready=False sector_rank=14 price=41.28 support=39.22 resistance=41.3 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ELSH.CA: score=11.94 buy_ready=False sector_rank=14 price=9.8 support=9.77 resistance=11.4 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=37.64 liquidity=10162071.0 spike=0.82
- ELWA.CA: score=-0.43 buy_ready=False sector_rank=14 price=0.93 support=0.93 resistance=1.26 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=21.43 liquidity=1434903.52 spike=1.6
- EMFD.CA: score=15.83 buy_ready=False sector_rank=16 price=12.36 support=11.5 resistance=13.09 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=53.92 liquidity=25690531.21 spike=0.54
- ENGC.CA: score=3.75 buy_ready=False sector_rank=14 price=33.89 support=33.14 resistance=40.95 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=21.91 liquidity=6810263.16 spike=0.82
- EOSB.CA: score=7.96 buy_ready=False sector_rank=14 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=27853.0 spike=0.49
- EPCO.CA: score=9.94 buy_ready=False sector_rank=14 price=8.36 support=8.02 resistance=9.24 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=52.09 liquidity=5028840.75 spike=1.49
- EPPK.CA: score=5.94 buy_ready=False sector_rank=14 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=23.03 buy_ready=False sector_rank=2 price=136.0 support=129.03 resistance=147.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=42.22 liquidity=342828800.0 spike=0.71
- ETRS.CA: score=17.94 buy_ready=False sector_rank=14 price=10.95 support=10.61 resistance=11.75 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=47.6 liquidity=18368241.43 spike=0.99
- EXPA.CA: score=4.92 buy_ready=False sector_rank=4 price=12.8 support=12.7 resistance=14.77 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=3.43 liquidity=6008537.69 spike=0.42
- FAIT.CA: score=18.49 buy_ready=False sector_rank=4 price=47.72 support=43.28 resistance=50.93 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=63.98 liquidity=6570232.93 spike=2.0
- FAITA.CA: score=15.06 buy_ready=False sector_rank=4 price=1.02 support=1.0 resistance=1.03 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=71.74 liquidity=147791.88 spike=4.3
- FERC.CA: score=0.71 buy_ready=False sector_rank=19 price=58.11 support=57.76 resistance=68.39 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=29.58 liquidity=4306938.92 spike=0.85
- FWRY.CA: score=14.72 buy_ready=False sector_rank=9 price=17.5 support=16.65 resistance=18.94 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=52.94 liquidity=68383962.5 spike=0.78
- GBCO.CA: score=8.54 buy_ready=False sector_rank=13 price=19.29 support=18.9 resistance=22.9 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=23.61 liquidity=98431647.08 spike=1.71
- GDWA.CA: score=8.47 buy_ready=False sector_rank=14 price=0.49 support=0.45 resistance=0.56 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=41.41 liquidity=6374651.2 spike=1.08
- GGCC.CA: score=11.97 buy_ready=False sector_rank=14 price=0.49 support=0.47 resistance=0.57 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=35.58 liquidity=8038801.61 spike=0.8
- GIHD.CA: score=20.36 buy_ready=False sector_rank=14 price=50.05 support=45.17 resistance=55.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=55.47 liquidity=19151732.31 spike=1.21
- GMCI.CA: score=-3.05 buy_ready=False sector_rank=14 price=1.49 support=1.43 resistance=1.75 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=20.0 liquidity=12879.56 spike=0.06
- GRCA.CA: score=-0.08 buy_ready=False sector_rank=14 price=29.31 support=28.01 resistance=35.99 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=22.48 liquidity=2985751.03 spike=0.33
- GSSC.CA: score=4.37 buy_ready=False sector_rank=14 price=225.46 support=223.0 resistance=268.99 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=36.1 liquidity=433108.67 spike=0.39
- GTWL.CA: score=6.94 buy_ready=False sector_rank=14 price=44.58 support=37.25 resistance=144.98 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=14.48 liquidity=95178749.71 spike=0.72
- HDBK.CA: score=8.92 buy_ready=False sector_rank=4 price=95.06 support=92.6 resistance=109.4 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=34.12 liquidity=20210230.78 spike=0.42
- HELI.CA: score=12.57 buy_ready=False sector_rank=16 price=6.1 support=5.93 resistance=6.96 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=42.33 liquidity=65765837.47 spike=1.37
- HRHO.CA: score=6.78 buy_ready=False sector_rank=17 price=24.41 support=23.71 resistance=27.75 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=34.91 liquidity=89835072.81 spike=0.52
- ICID.CA: score=14.59 buy_ready=False sector_rank=14 price=18.34 support=16.01 resistance=18.5 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=77.27 liquidity=5672231.93 spike=1.99
- IDRE.CA: score=4.94 buy_ready=False sector_rank=14 price=38.19 support=37.82 resistance=43.99 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=44.57 liquidity=3007462.39 spike=0.79
- IFAP.CA: score=21.07 buy_ready=False sector_rank=1 price=16.13 support=15.39 resistance=17.1 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=58.59 liquidity=8230412.72 spike=1.22
- INFI.CA: score=10.94 buy_ready=False sector_rank=14 price=130.78 support=123.13 resistance=176.99 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=30.46 liquidity=31543351.03 spike=0.43
- IRON.CA: score=6.55 buy_ready=False sector_rank=19 price=23.36 support=23.2 resistance=26.52 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=41.44 liquidity=5148590.85 spike=0.75
- ISMA.CA: score=5.8 buy_ready=False sector_rank=14 price=19.0 support=18.1 resistance=22.2 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=46.19 liquidity=3859375.0 spike=0.62
- ISMQ.CA: score=7.3 buy_ready=False sector_rank=19 price=6.44 support=6.32 resistance=7.2 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=46.5 liquidity=5896959.93 spike=0.72
- ISPH.CA: score=9.14 buy_ready=False sector_rank=20 price=9.15 support=9.05 resistance=10.67 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=28.93 liquidity=85879453.37 spike=2.37
- JUFO.CA: score=8.36 buy_ready=False sector_rank=5 price=21.05 support=20.73 resistance=24.08 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=34.92 liquidity=11816185.52 spike=0.72
- KABO.CA: score=12.96 buy_ready=False sector_rank=8 price=7.1 support=6.66 resistance=8.22 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=44.57 liquidity=18609227.55 spike=0.71
- KWIN.CA: score=-1.23 buy_ready=False sector_rank=14 price=63.34 support=62.02 resistance=74.9 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=32.34 liquidity=1829259.2 spike=0.46
- KZPC.CA: score=4.15 buy_ready=False sector_rank=14 price=9.13 support=9.03 resistance=12.8 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=34.05 liquidity=7214736.08 spike=0.58
- LCSW.CA: score=8.5 buy_ready=False sector_rank=21 price=32.77 support=31.32 resistance=44.38 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=25.87 liquidity=30944875.28 spike=1.55
- LUTS.CA: score=6.94 buy_ready=False sector_rank=14 price=0.55 support=0.53 resistance=0.76 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=27.73 liquidity=45082956.19 spike=0.87
- MAAL.CA: score=15.92 buy_ready=False sector_rank=14 price=5.94 support=5.66 resistance=6.73 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=60068262.46 spike=1.99
- MASR.CA: score=12.48 buy_ready=False sector_rank=14 price=6.03 support=5.91 resistance=6.8 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=38.3 liquidity=26899541.5 spike=1.27
- MBSC.CA: score=7.4 buy_ready=False sector_rank=21 price=302.11 support=300.51 resistance=365.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=26.53 liquidity=20203303.16 spike=0.58
- MCQE.CA: score=7.4 buy_ready=False sector_rank=21 price=163.37 support=161.0 resistance=188.29 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=29.49 liquidity=34870018.5 spike=1.5
- MCRO.CA: score=6.94 buy_ready=False sector_rank=14 price=1.17 support=1.17 resistance=1.4 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=25.0 liquidity=22800133.14 spike=0.82
- MENA.CA: score=-2.66 buy_ready=False sector_rank=16 price=5.84 support=5.8 resistance=7.5 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=20.0 liquidity=506812.73 spike=0.06
- MEPA.CA: score=6.21 buy_ready=False sector_rank=14 price=1.21 support=1.21 resistance=1.42 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=37.84 liquidity=4269423.42 spike=0.78
- MFPC.CA: score=13.4 buy_ready=False sector_rank=19 price=36.16 support=35.91 resistance=45.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=48.01 liquidity=48999077.87 spike=0.29
- MFSC.CA: score=-2.57 buy_ready=False sector_rank=14 price=32.21 support=31.9 resistance=38.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=33.59 liquidity=496678.19 spike=0.46
- MHOT.CA: score=2.96 buy_ready=False sector_rank=15 price=15.05 support=14.22 resistance=16.99 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=51.25 liquidity=1104414.16 spike=0.22
- MICH.CA: score=13.42 buy_ready=False sector_rank=14 price=41.86 support=39.5 resistance=48.5 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=43.39 liquidity=16029031.43 spike=1.24
- MILS.CA: score=4.11 buy_ready=False sector_rank=14 price=124.49 support=122.5 resistance=153.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=39.86 liquidity=2178948.43 spike=0.51
- MIPH.CA: score=2.55 buy_ready=False sector_rank=20 price=767.53 support=730.02 resistance=820.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=46.13 liquidity=145830.71 spike=0.2
- MOED.CA: score=8.97 buy_ready=False sector_rank=14 price=0.45 support=0.44 resistance=0.53 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=41.95 liquidity=7036716.89 spike=0.75
- MOIL.CA: score=4.83 buy_ready=False sector_rank=10 price=0.65 support=0.65 resistance=0.69 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=37.04 liquidity=213809.68 spike=1.6
- MOIN.CA: score=-0.41 buy_ready=False sector_rank=14 price=26.96 support=26.5 resistance=33.88 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=33.93 liquidity=2656988.79 spike=0.55
- MOSC.CA: score=11.58 buy_ready=False sector_rank=14 price=276.36 support=250.1 resistance=309.1 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=48.45 liquidity=5639954.58 spike=0.65
- MPCI.CA: score=7.94 buy_ready=False sector_rank=14 price=285.02 support=280.01 resistance=342.14 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=29.15 liquidity=76917489.38 spike=0.99
- MPCO.CA: score=23.52 buy_ready=False sector_rank=1 price=2.22 support=1.83 resistance=2.28 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=82.61 liquidity=99961137.87 spike=1.06
- MPRC.CA: score=7.0 buy_ready=False sector_rank=14 price=29.96 support=29.72 resistance=40.8 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=27.1 liquidity=17792404.58 spike=1.03
- MTIE.CA: score=14.12 buy_ready=False sector_rank=13 price=6.63 support=6.15 resistance=7.17 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=51.03 liquidity=30250290.46 spike=0.72
- NAHO.CA: score=-3.06 buy_ready=False sector_rank=14 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=30.0 liquidity=8626.69 spike=0.89
- NCCW.CA: score=13.94 buy_ready=False sector_rank=14 price=5.27 support=5.07 resistance=5.89 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=49.07 liquidity=14935174.68 spike=0.88
- NEDA.CA: score=6.0 buy_ready=False sector_rank=14 price=2.46 support=2.34 resistance=2.46 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=60796.44 spike=0.64
- NHPS.CA: score=5.59 buy_ready=False sector_rank=14 price=56.9 support=53.38 resistance=63.88 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=47.62 liquidity=1658350.54 spike=0.53
- NINH.CA: score=2.86 buy_ready=False sector_rank=14 price=13.3 support=13.2 resistance=16.2 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=21.65 liquidity=5921718.68 spike=0.95
- NIPH.CA: score=6.66 buy_ready=False sector_rank=20 price=218.0 support=215.49 resistance=324.44 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=9.09 liquidity=102517770.0 spike=1.13
- OBRI.CA: score=9.22 buy_ready=False sector_rank=14 price=20.91 support=20.22 resistance=24.8 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=45.28 liquidity=7164623.26 spike=1.06
- OCDI.CA: score=11.83 buy_ready=False sector_rank=16 price=23.16 support=22.16 resistance=26.1 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=44.75 liquidity=19945646.63 spike=0.78
- OCPH.CA: score=-2.06 buy_ready=False sector_rank=14 price=170.7 support=170.0 resistance=208.03 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=20.16 liquidity=1004569.48 spike=0.64
- ODIN.CA: score=5.33 buy_ready=False sector_rank=14 price=1.95 support=1.92 resistance=2.25 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=3398263.13 spike=0.77
- OFH.CA: score=14.24 buy_ready=False sector_rank=14 price=0.66 support=0.66 resistance=0.78 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=39.42 liquidity=26528200.81 spike=2.15
- OIH.CA: score=7.38 buy_ready=False sector_rank=11 price=1.47 support=1.46 resistance=1.69 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=32.0 liquidity=21299122.94 spike=0.72
- OLFI.CA: score=1.4 buy_ready=False sector_rank=5 price=19.07 support=19.0 resistance=20.8 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=20.89 liquidity=3037603.04 spike=0.9
- ORAS.CA: score=5.0 buy_ready=False sector_rank=7 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=14.95 buy_ready=False sector_rank=16 price=10.0 support=9.52 resistance=11.41 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.35 liquidity=146919160.0 spike=1.56
- ORWE.CA: score=9.28 buy_ready=False sector_rank=8 price=22.34 support=22.29 resistance=26.19 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=19.27 liquidity=23108831.26 spike=1.66
- PHAR.CA: score=6.4 buy_ready=False sector_rank=20 price=93.85 support=93.12 resistance=108.9 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=31.72 liquidity=20288492.67 spike=0.7
- PHDC.CA: score=13.83 buy_ready=False sector_rank=16 price=11.0 support=10.81 resistance=11.89 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=38.53 liquidity=73454436.0 spike=0.66
- PHTV.CA: score=11.14 buy_ready=False sector_rank=14 price=335.0 support=312.0 resistance=358.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=1060275.0 spike=1.07
- POUL.CA: score=10.36 buy_ready=False sector_rank=5 price=6.16 support=6.13 resistance=8.09 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=25.52 liquidity=51151948.81 spike=0.9
- PRCL.CA: score=13.4 buy_ready=False sector_rank=21 price=16.8 support=16.78 resistance=19.88 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=39.45 liquidity=14046462.56 spike=0.98
- PRDC.CA: score=8.51 buy_ready=False sector_rank=16 price=6.15 support=5.8 resistance=7.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.28 liquidity=6678512.65 spike=0.66
- PRMH.CA: score=1.04 buy_ready=False sector_rank=14 price=1.87 support=1.86 resistance=2.44 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=26.67 liquidity=4106677.09 spike=0.47
- RACC.CA: score=11.63 buy_ready=False sector_rank=14 price=7.92 support=6.96 resistance=8.4 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=54.27 liquidity=7033213.51 spike=1.33
- RAKT.CA: score=6.01 buy_ready=False sector_rank=14 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=48.58 liquidity=75654.75 spike=0.31
- RAYA.CA: score=12.32 buy_ready=False sector_rank=12 price=5.9 support=5.56 resistance=6.75 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=47.91 liquidity=39237584.83 spike=0.88
- RMDA.CA: score=6.86 buy_ready=False sector_rank=20 price=4.85 support=4.78 resistance=5.5 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=33.87 liquidity=15908770.84 spike=1.23
- ROTO.CA: score=3.38 buy_ready=False sector_rank=14 price=29.84 support=29.3 resistance=34.7 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=46.47 liquidity=1447001.29 spike=0.34
- RREI.CA: score=20.94 buy_ready=False sector_rank=14 price=2.73 support=2.41 resistance=2.93 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=60.0 liquidity=35138436.31 spike=4.35
- RTVC.CA: score=11.08 buy_ready=False sector_rank=14 price=3.11 support=2.96 resistance=3.11 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=141166.01 spike=8.85
- RUBX.CA: score=14.12 buy_ready=False sector_rank=14 price=12.14 support=12.02 resistance=14.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=45.65 liquidity=39868052.49 spike=1.59
- SAUD.CA: score=26.92 buy_ready=False sector_rank=4 price=23.29 support=21.7 resistance=24.65 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=60.28 liquidity=736912234.74 spike=12.52
- SCEM.CA: score=7.4 buy_ready=False sector_rank=21 price=83.62 support=82.02 resistance=101.7 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=23.82 liquidity=21349524.62 spike=0.56
- SCFM.CA: score=-2.44 buy_ready=False sector_rank=14 price=180.89 support=178.22 resistance=227.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=20.5 liquidity=625155.84 spike=0.33
- SCTS.CA: score=9.59 buy_ready=False sector_rank=6 price=487.48 support=445.25 resistance=563.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=58.62 liquidity=2458849.18 spike=0.37
- SDTI.CA: score=12.94 buy_ready=False sector_rank=14 price=85.21 support=80.22 resistance=97.96 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.29 liquidity=12129472.95 spike=0.46
- SEIG.CA: score=-1.23 buy_ready=False sector_rank=14 price=201.65 support=201.01 resistance=250.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=34.06 liquidity=1834208.34 spike=0.66
- SIPC.CA: score=6.94 buy_ready=False sector_rank=14 price=4.09 support=4.01 resistance=5.4 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=17.05 liquidity=12528946.55 spike=0.88
- SKPC.CA: score=13.4 buy_ready=False sector_rank=19 price=14.53 support=13.85 resistance=15.55 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=57.09 liquidity=35302494.19 spike=1.0
- SMFR.CA: score=7.49 buy_ready=False sector_rank=14 price=208.5 support=201.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=47.2 liquidity=5553397.5 spike=0.67
- SNFC.CA: score=14.09 buy_ready=False sector_rank=14 price=11.93 support=11.0 resistance=12.18 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=81.03 liquidity=9031272.69 spike=1.06
- SPIN.CA: score=8.75 buy_ready=False sector_rank=8 price=14.32 support=13.79 resistance=16.1 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.44 liquidity=4994400.61 spike=1.4
- SPMD.CA: score=6.65 buy_ready=False sector_rank=14 price=0.31 support=0.31 resistance=0.34 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=42.42 liquidity=2718389.71 spike=0.56
- SUGR.CA: score=21.36 buy_ready=False sector_rank=5 price=52.89 support=49.01 resistance=55.98 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=56.34 liquidity=17013443.44 spike=0.85
- SVCE.CA: score=11.94 buy_ready=False sector_rank=14 price=8.21 support=8.05 resistance=9.47 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=37.85 liquidity=33683364.2 spike=0.87
- SWDY.CA: score=9.1 buy_ready=False sector_rank=18 price=107.55 support=106.5 resistance=123.23 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=25.72 liquidity=55383949.57 spike=1.76
- TALM.CA: score=4.34 buy_ready=False sector_rank=6 price=19.6 support=19.15 resistance=20.8 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=5203172.9 spike=0.77
- TMGH.CA: score=13.83 buy_ready=False sector_rank=16 price=84.01 support=76.6 resistance=91.54 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=63.2 liquidity=220050002.91 spike=0.75
- TRTO.CA: score=4.94 buy_ready=False sector_rank=14 price=0.06 support=0.06 resistance=0.06 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- UEFM.CA: score=-2.76 buy_ready=False sector_rank=14 price=459.83 support=450.01 resistance=516.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=6.1 liquidity=303947.62 spike=0.46
- UEGC.CA: score=7.4 buy_ready=False sector_rank=14 price=1.34 support=1.31 resistance=1.58 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=34.62 liquidity=20357586.03 spike=1.23
- UNIP.CA: score=6.27 buy_ready=False sector_rank=14 price=0.29 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=45.37 liquidity=4329298.23 spike=0.97
- UNIT.CA: score=4.31 buy_ready=False sector_rank=16 price=15.55 support=14.16 resistance=18.23 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=55.89 liquidity=1482599.22 spike=0.38
- WCDF.CA: score=-1.16 buy_ready=False sector_rank=14 price=482.16 support=466.66 resistance=545.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=33.75 liquidity=867888.01 spike=1.52
- WKOL.CA: score=6.29 buy_ready=False sector_rank=14 price=158.58 support=155.31 resistance=182.0 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=39.89 liquidity=2354913.03 spike=0.76
- ZEOT.CA: score=17.94 buy_ready=False sector_rank=14 price=12.97 support=10.75 resistance=13.98 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=57.21 liquidity=14577216.76 spike=0.74
- ZMID.CA: score=12.71 buy_ready=False sector_rank=16 price=6.02 support=6.01 resistance=7.07 source=Yahoo Finance as_of=2026-12-13T22:00:00+00:00 freshness=FRESH RSI=44.93 liquidity=115714224.27 spike=1.44

## Backtesting Lite
- SAUD.CA: 180d return=30.35%, max drawdown=-22.66%, MA20>MA50 days last20=10, as_of=2026-12-13T22:00:00+00:00
- MPCO.CA: 180d return=46.05%, max drawdown=-42.18%, MA20>MA50 days last20=0, as_of=2026-12-13T22:00:00+00:00
- ETEL.CA: 180d return=63.72%, max drawdown=-22.52%, MA20>MA50 days last20=8, as_of=2026-12-13T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- SAUD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Al Baraka Bank Egypt summary=Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- MPCO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Mansoura Poultry summary=Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- ETEL.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Telecom Egypt summary=Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- CSAG.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Canal Shipping Agencies summary=Evidence rejected for CSAG.CA: source text did not clearly match CSAG.CA / Canal Shipping Agencies.
- SUGR.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Delta Sugar summary=Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- IFAP.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=International Agricultural Products summary=Evidence rejected for IFAP.CA: source text did not clearly match IFAP.CA / International Agricultural Products.
- RREI.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Arab Real Estate Investment Co. summary=Evidence rejected for RREI.CA: source text did not clearly match RREI.CA / Arab Real Estate Investment Co..
- GIHD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Gharbia Islamic Housing Development Company summary=Evidence rejected for GIHD.CA: source text did not clearly match GIHD.CA / Gharbia Islamic Housing Development Company.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for SAUD.CA.
- No Yahoo or Mubasher evidence found for SAUD.CA.
- Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for MPCO.CA.
- No Yahoo or Mubasher evidence found for MPCO.CA.
- Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- Mubasher stock page returned no evidence titles for ETEL.CA.
- No Yahoo or Mubasher evidence found for ETEL.CA.
- Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- Mubasher stock page returned no evidence titles for CSAG.CA.
- No Yahoo or Mubasher evidence found for CSAG.CA.
- Evidence rejected for CSAG.CA: source text did not clearly match CSAG.CA / Canal Shipping Agencies.
- Mubasher stock page returned no evidence titles for SUGR.CA.
- No Yahoo or Mubasher evidence found for SUGR.CA.
- Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- Mubasher stock-page evidence failed for IFAP.CA: 404 Client Error: Not Found for url: https://english.mubasher.info/markets/EGX/stocks/IFAP
- No Yahoo or Mubasher evidence found for IFAP.CA.
- Evidence rejected for IFAP.CA: source text did not clearly match IFAP.CA / International Agricultural Products.
- Mubasher stock page returned no evidence titles for RREI.CA.
- No Yahoo or Mubasher evidence found for RREI.CA.
- Evidence rejected for RREI.CA: source text did not clearly match RREI.CA / Arab Real Estate Investment Co..
- Mubasher stock page returned no evidence titles for GIHD.CA.
- No Yahoo or Mubasher evidence found for GIHD.CA.
- Evidence rejected for GIHD.CA: source text did not clearly match GIHD.CA / Gharbia Islamic Housing Development Company.
