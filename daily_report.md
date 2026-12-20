# Telegram-First EGX Scanner Report

Scan phase: Post-close tomorrow tickets
Generated UTC: 2026-12-20T17:28:52.596096+00:00
Generated Cairo: 2026-12-20 19:28
Run timing: target 15:30 Cairo | generated Cairo 2026-12-20 19:28 | cron 30 12 * * 0-4
Trigger: scheduled cron=30 12 * * 0-4 mapped to post_close; Cairo now 2026-12-20 19:25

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
- EGX30 regime: BEARISH / above MA20 20.0% / above MA50 35.0%
- EGX70 regime: BEARISH / above MA20 12.5% / above MA50 12.5%
- Sector breadth: 4.76%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- COMI.CA: liquidity=464655210.93 spike=1.58 score=19.89
- ETEL.CA: liquidity=343814757.0 spike=0.72 score=28.1
- TMGH.CA: liquidity=209498164.03 spike=0.7 score=15.22
- CCAP.CA: liquidity=170705401.82 spike=0.53 score=14.76
- FWRY.CA: liquidity=168728475.2 spike=2.01 score=24.06

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- TRTO.CA: spike=8.77 liquidity=17005.22 outlook=WEAK_OR_RISKY score=9 buy_ready=False
- ELEC.CA: spike=4.73 liquidity=69961613.68 outlook=WEAK_OR_RISKY score=29.58 buy_ready=False
- RTVC.CA: spike=4.3 liquidity=120487.62 outlook=WEAK_OR_RISKY score=32 buy_ready=False
- SNFC.CA: spike=3.96 liquidity=42842515.09 outlook=CONSTRUCTIVE score=56 buy_ready=False
- UEFM.CA: spike=3.57 liquidity=2056210.73 outlook=WEAK_OR_RISKY score=23 buy_ready=False

## Sector Leaderboard
- #1 Telecommunications: score=5.26 5d=2.96% 20d=1.74% aboveMA50=50.0%
- #2 Fintech & Payments: score=5.09 5d=-2.1% 20d=-1.55% aboveMA50=100.0%
- #3 Agriculture & Food Production: score=3.21 5d=-2.46% 20d=3.03% aboveMA50=50.0%
- #4 Banking & Financials: score=1.83 5d=-2.16% 20d=-0.97% aboveMA50=40.0%
- #5 Industrial Goods & Cables: score=1.58 5d=-1.96% 20d=-6.14% aboveMA50=0.0%
- #6 Tourism & Leisure: score=0.14 5d=-2.89% 20d=-0.26% aboveMA50=0.0%
- #7 Industrial Goods & Construction: score=0.0 5d=0.0% 20d=0.0% aboveMA50=0.0%
- #8 Textiles: score=-0.23 5d=-4.28% 20d=-2.89% aboveMA50=25.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- FWRY.CA: BULLISH_WATCH score=100 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=No major short-term scanner risk flags.
- ETEL.CA: BULLISH_WATCH score=93.26 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- ARAB.CA: BULLISH_WATCH score=82 liquidity=ACCUMULATION_SPIKE sector=LAGGING risk=sector is not leading
- SAUD.CA: BULLISH_WATCH score=77.83 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- COMI.CA: BULLISH_WATCH score=77.83 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=close to resistance
- EFIH.CA: BULLISH_WATCH score=73.09 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling; below MA20
- ETRS.CA: BULLISH_WATCH score=71 liquidity=TRADEABLE sector=LAGGING risk=liquidity is cooling; sector is not leading
- INFI.CA: BULLISH_WATCH score=70 liquidity=TRADEABLE sector=LAGGING risk=sector is not leading
- COPR.CA: CONSTRUCTIVE score=66 liquidity=TRADEABLE sector=LAGGING risk=far above support; sector is not leading
- ACGC.CA: CONSTRUCTIVE score=65 liquidity=TRADEABLE sector=LAGGING risk=liquidity is cooling; sector is not leading

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=-0.17 buy_ready=False sector_rank=14 price=201.67 support=200.06 resistance=238.9 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=20.96 liquidity=2929256.72 spike=0.59
- ABUK.CA: score=13.4 buy_ready=False sector_rank=19 price=68.9 support=66.87 resistance=84.6 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=36.14 liquidity=63131211.1 spike=0.43
- ACAMD.CA: score=7.74 buy_ready=False sector_rank=14 price=1.6 support=1.59 resistance=2.02 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=21.05 liquidity=114228832.1 spike=1.42
- ACGC.CA: score=11.74 buy_ready=False sector_rank=8 price=13.6 support=12.74 resistance=14.1 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=42.51 liquidity=2831166.48 spike=0.35
- ADCI.CA: score=-1.96 buy_ready=False sector_rank=14 price=210.49 support=210.0 resistance=254.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=12.46 liquidity=1146118.08 spike=0.79
- ADIB.CA: score=13.73 buy_ready=False sector_rank=4 price=46.25 support=44.26 resistance=48.85 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=49.22 liquidity=39150763.75 spike=0.76
- ADPC.CA: score=-0.41 buy_ready=False sector_rank=14 price=2.77 support=2.65 resistance=3.13 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=26.67 liquidity=2694204.47 spike=0.73
- AFDI.CA: score=8.82 buy_ready=False sector_rank=14 price=46.69 support=40.0 resistance=54.9 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=56.49 liquidity=2921299.83 spike=0.31
- AFMC.CA: score=4.63 buy_ready=False sector_rank=14 price=118.07 support=116.0 resistance=142.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=31.51 liquidity=6732823.66 spike=0.59
- AJWA.CA: score=16.75 buy_ready=False sector_rank=14 price=304.68 support=249.99 resistance=327.7 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=53.22 liquidity=8856742.71 spike=0.18
- ALCN.CA: score=7.65 buy_ready=False sector_rank=9 price=29.22 support=27.98 resistance=32.3 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=36.47 liquidity=5287767.96 spike=0.68
- ALUM.CA: score=2.99 buy_ready=False sector_rank=14 price=18.19 support=17.93 resistance=22.5 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=46.25 liquidity=1089199.04 spike=0.39
- AMER.CA: score=12.22 buy_ready=False sector_rank=11 price=3.42 support=3.37 resistance=4.26 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=41.36 liquidity=62236395.31 spike=0.71
- AMES.CA: score=6.9 buy_ready=False sector_rank=14 price=32.16 support=31.25 resistance=41.6 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=24.76 liquidity=23885392.69 spike=0.24
- AMIA.CA: score=3.78 buy_ready=False sector_rank=14 price=14.3 support=14.25 resistance=16.75 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=30.57 liquidity=5886623.68 spike=0.69
- AMOC.CA: score=7.48 buy_ready=False sector_rank=18 price=10.5 support=10.48 resistance=12.97 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=20.16 liquidity=31650948.0 spike=0.4
- APSW.CA: score=2.3 buy_ready=False sector_rank=14 price=7.33 support=7.21 resistance=7.6 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=20.69 liquidity=659912.56 spike=2.37
- ARAB.CA: score=22.0 buy_ready=False sector_rank=11 price=0.28 support=0.24 resistance=0.29 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=54.0 liquidity=147859731.61 spike=1.89
- ARCC.CA: score=6.48 buy_ready=False sector_rank=17 price=59.24 support=57.8 resistance=69.5 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=17.71 liquidity=25376698.76 spike=0.82
- AREH.CA: score=2.02 buy_ready=False sector_rank=14 price=1.01 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=11.54 liquidity=5124147.08 spike=0.27
- ASCM.CA: score=11.9 buy_ready=False sector_rank=14 price=45.16 support=42.51 resistance=61.9 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=48.08 liquidity=18557418.1 spike=0.6
- ASPI.CA: score=8.11 buy_ready=False sector_rank=14 price=0.3 support=0.29 resistance=0.34 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=38.36 liquidity=6214362.44 spike=0.24
- ATLC.CA: score=3.75 buy_ready=False sector_rank=12 price=4.78 support=4.75 resistance=5.73 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=29.05 liquidity=6632393.69 spike=0.65
- ATQA.CA: score=3.84 buy_ready=False sector_rank=19 price=8.95 support=8.82 resistance=10.7 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=34.65 liquidity=7435087.04 spike=0.21
- AXPH.CA: score=-0.96 buy_ready=False sector_rank=14 price=1223.9 support=1200.0 resistance=1415.42 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=5.46 liquidity=1143122.62 spike=0.42
- BINV.CA: score=-1.67 buy_ready=False sector_rank=15 price=48.62 support=48.11 resistance=54.98 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=30.14 liquidity=570652.93 spike=0.23
- BIOC.CA: score=7.9 buy_ready=False sector_rank=14 price=312.5 support=301.5 resistance=408.8 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=25.6 liquidity=36885625.0 spike=0.48
- BTFH.CA: score=7.38 buy_ready=False sector_rank=12 price=2.04 support=2.01 resistance=2.26 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=28.95 liquidity=75139751.07 spike=1.13
- CAED.CA: score=0.28 buy_ready=False sector_rank=14 price=90.3 support=88.2 resistance=108.79 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=31.85 liquidity=3386521.01 spike=0.33
- CANA.CA: score=2.9 buy_ready=False sector_rank=4 price=30.88 support=30.2 resistance=33.98 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=32.2 liquidity=2168455.3 spike=0.15
- CCAP.CA: score=14.76 buy_ready=False sector_rank=15 price=5.55 support=5.24 resistance=5.94 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=49.4 liquidity=170705401.82 spike=0.53
- CCRS.CA: score=19.9 buy_ready=False sector_rank=14 price=2.26 support=1.85 resistance=2.61 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=63.64 liquidity=10627837.54 spike=0.44
- CEFM.CA: score=-1.93 buy_ready=False sector_rank=14 price=112.68 support=109.01 resistance=129.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=22.02 liquidity=171386.28 spike=0.29
- CERA.CA: score=2.39 buy_ready=False sector_rank=14 price=0.9 support=0.9 resistance=1.07 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=13.5 liquidity=5490175.42 spike=0.39
- CFGH.CA: score=-3.1 buy_ready=False sector_rank=14 price=0.1 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=0.0 spike=0.0
- CICH.CA: score=0.74 buy_ready=False sector_rank=12 price=9.75 support=9.25 resistance=10.4 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=34.93 liquidity=1621834.5 spike=0.74
- CIEB.CA: score=5.45 buy_ready=False sector_rank=4 price=22.77 support=22.3 resistance=24.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=48.55 liquidity=1722482.22 spike=0.25
- CIRA.CA: score=3.22 buy_ready=False sector_rank=13 price=35.96 support=35.11 resistance=39.19 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=30.24 liquidity=5222542.59 spike=0.54
- CLHO.CA: score=7.05 buy_ready=False sector_rank=16 price=12.2 support=11.77 resistance=14.97 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=11.42 liquidity=27075142.38 spike=1.28
- CNFN.CA: score=3.67 buy_ready=False sector_rank=12 price=3.85 support=3.62 resistance=4.16 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=47.96 liquidity=1549247.66 spike=0.51
- COMI.CA: score=19.89 buy_ready=False sector_rank=4 price=126.47 support=122.1 resistance=128.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=55.03 liquidity=464655210.93 spike=1.58
- COPR.CA: score=17.9 buy_ready=False sector_rank=14 price=0.45 support=0.36 resistance=0.54 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=52.78 liquidity=39757788.92 spike=0.83
- COSG.CA: score=1.62 buy_ready=False sector_rank=14 price=1.26 support=1.24 resistance=1.45 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=28.0 liquidity=4719251.84 spike=0.34
- CPCI.CA: score=1.95 buy_ready=False sector_rank=14 price=471.66 support=431.2 resistance=576.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=31.63 liquidity=3792146.43 spike=1.13
- CSAG.CA: score=10.11 buy_ready=False sector_rank=9 price=33.47 support=32.6 resistance=37.69 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=43.84 liquidity=3745259.67 spike=0.38
- DAPH.CA: score=2.93 buy_ready=False sector_rank=14 price=73.68 support=72.5 resistance=94.5 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=27.18 liquidity=6032034.26 spike=0.5
- DEIN.CA: score=-3.1 buy_ready=False sector_rank=14 price=8.66 support=8.3 resistance=12.42 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=0.0 spike=0.0
- DOMT.CA: score=-1.4 buy_ready=False sector_rank=10 price=21.8 support=21.8 resistance=25.49 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=24.42 liquidity=1134624.56 spike=1.1
- DSCW.CA: score=3.11 buy_ready=False sector_rank=14 price=1.34 support=1.33 resistance=1.51 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=21.05 liquidity=6214516.81 spike=0.78
- DTPP.CA: score=3.61 buy_ready=False sector_rank=14 price=49.71 support=49.2 resistance=62.5 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=11.79 liquidity=4711712.55 spike=0.25
- EALR.CA: score=-1.12 buy_ready=False sector_rank=14 price=274.13 support=271.25 resistance=311.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=30.45 liquidity=1984701.24 spike=0.66
- EASB.CA: score=3.18 buy_ready=False sector_rank=14 price=4.18 support=4.1 resistance=5.98 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=16.11 liquidity=4760739.74 spike=1.76
- EAST.CA: score=15.27 buy_ready=False sector_rank=10 price=33.11 support=31.6 resistance=36.09 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=42.48 liquidity=57700831.17 spike=0.16
- EBSC.CA: score=8.35 buy_ready=False sector_rank=14 price=1.56 support=1.4 resistance=1.88 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=55.56 liquidity=1456288.03 spike=0.29
- ECAP.CA: score=-2.84 buy_ready=False sector_rank=14 price=26.08 support=24.8 resistance=30.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=28.92 liquidity=267685.12 spike=0.23
- EDFM.CA: score=3.06 buy_ready=False sector_rank=14 price=349.48 support=312.0 resistance=366.71 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=42.22 liquidity=168798.85 spike=0.42
- EEII.CA: score=1.01 buy_ready=False sector_rank=14 price=1.9 support=1.88 resistance=2.14 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=27.59 liquidity=4114577.25 spike=0.59
- EFIC.CA: score=-0.07 buy_ready=False sector_rank=19 price=140.57 support=140.01 resistance=170.9 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=14.21 liquidity=3531540.29 spike=0.45
- EFID.CA: score=17.27 buy_ready=False sector_rank=10 price=21.6 support=19.35 resistance=22.03 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=56.1 liquidity=14739991.46 spike=0.42
- EFIH.CA: score=21.04 buy_ready=False sector_rank=2 price=23.85 support=23.01 resistance=25.5 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=42.45 liquidity=12581089.85 spike=0.31
- EGAL.CA: score=6.4 buy_ready=False sector_rank=19 price=269.73 support=265.01 resistance=306.2 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=13.33 liquidity=16411992.25 spike=0.47
- EGAS.CA: score=-0.96 buy_ready=False sector_rank=18 price=45.36 support=45.08 resistance=52.88 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=12.11 liquidity=2564609.07 spike=0.85
- EGBE.CA: score=4.74 buy_ready=False sector_rank=4 price=0.48 support=0.48 resistance=0.5 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=41.07 liquidity=12273.03 spike=0.22
- EGCH.CA: score=5.57 buy_ready=False sector_rank=19 price=9.14 support=9.1 resistance=10.62 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=25.42 liquidity=9166963.34 spike=0.5
- EGSA.CA: score=4.11 buy_ready=False sector_rank=1 price=8.92 support=8.9 resistance=9.12 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=1784.0 spike=0.25
- EGTS.CA: score=11.84 buy_ready=False sector_rank=11 price=11.46 support=11.01 resistance=14.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=37.66 liquidity=9622652.61 spike=0.58
- EHDR.CA: score=-1.21 buy_ready=False sector_rank=14 price=1.87 support=1.85 resistance=2.2 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=25.0 liquidity=1893367.52 spike=0.34
- ELEC.CA: score=13.63 buy_ready=False sector_rank=5 price=1.52 support=1.46 resistance=1.64 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=34.48 liquidity=69961613.68 spike=4.73
- ELKA.CA: score=1.89 buy_ready=False sector_rank=14 price=1.32 support=1.28 resistance=1.54 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=20.0 liquidity=4992652.04 spike=0.51
- ELNA.CA: score=7.9 buy_ready=False sector_rank=14 price=41.28 support=39.22 resistance=41.28 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=4210.56 spike=0.24
- ELSH.CA: score=7.8 buy_ready=False sector_rank=14 price=9.5 support=9.5 resistance=11.4 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=28.14 liquidity=17234358.5 spike=1.45
- ELWA.CA: score=-0.31 buy_ready=False sector_rank=14 price=0.97 support=0.91 resistance=1.21 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=30.0 liquidity=798536.03 spike=0.92
- EMFD.CA: score=13.22 buy_ready=False sector_rank=11 price=12.0 support=11.5 resistance=13.09 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=35.8 liquidity=10742424.0 spike=0.24
- ENGC.CA: score=2.15 buy_ready=False sector_rank=14 price=32.86 support=32.2 resistance=39.7 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=17.9 liquidity=5255924.24 spike=0.8
- EOSB.CA: score=7.9 buy_ready=False sector_rank=14 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=1658.3 spike=0.03
- EPCO.CA: score=3.23 buy_ready=False sector_rank=14 price=8.09 support=8.03 resistance=9.24 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=40.29 liquidity=1329017.14 spike=0.39
- EPPK.CA: score=5.9 buy_ready=False sector_rank=14 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=28.1 buy_ready=False sector_rank=1 price=143.0 support=129.03 resistance=143.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=59.11 liquidity=343814757.0 spike=0.72
- ETRS.CA: score=17.9 buy_ready=False sector_rank=14 price=11.14 support=10.75 resistance=11.75 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=50.97 liquidity=10263159.78 spike=0.67
- EXPA.CA: score=4.59 buy_ready=False sector_rank=4 price=12.94 support=12.7 resistance=14.48 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=15.38 liquidity=5862220.95 spike=0.42
- FAIT.CA: score=4.9 buy_ready=False sector_rank=4 price=47.41 support=43.28 resistance=50.93 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=29.56 liquidity=2170572.02 spike=0.63
- FAITA.CA: score=9.76 buy_ready=False sector_rank=4 price=1.02 support=1.0 resistance=1.03 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=71.74 liquidity=31816.86 spike=1.0
- FERC.CA: score=-2.33 buy_ready=False sector_rank=19 price=58.15 support=56.1 resistance=68.39 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=34.05 liquidity=1269181.93 spike=0.26
- FWRY.CA: score=24.06 buy_ready=False sector_rank=2 price=17.9 support=16.73 resistance=18.94 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=55.99 liquidity=168728475.2 spike=2.01
- GBCO.CA: score=7.22 buy_ready=False sector_rank=20 price=18.01 support=17.85 resistance=22.85 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=10.25 liquidity=83217385.27 spike=1.41
- GDWA.CA: score=-0.12 buy_ready=False sector_rank=14 price=0.49 support=0.45 resistance=0.56 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=33.64 liquidity=2986813.79 spike=0.54
- GGCC.CA: score=2.75 buy_ready=False sector_rank=14 price=0.49 support=0.46 resistance=0.55 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=26.85 liquidity=5852583.72 spike=0.65
- GIHD.CA: score=20.4 buy_ready=False sector_rank=14 price=53.0 support=45.17 resistance=55.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=60.1 liquidity=19641270.0 spike=1.25
- GMCI.CA: score=-3.04 buy_ready=False sector_rank=14 price=1.49 support=1.42 resistance=1.68 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=30.77 liquidity=64384.39 spike=0.35
- GRCA.CA: score=-1.16 buy_ready=False sector_rank=14 price=28.78 support=28.01 resistance=35.99 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=12.66 liquidity=1941124.71 spike=0.23
- GSSC.CA: score=2.13 buy_ready=False sector_rank=14 price=220.91 support=215.4 resistance=260.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=41.7 liquidity=235269.15 spike=0.23
- GTWL.CA: score=13.9 buy_ready=False sector_rank=14 price=42.3 support=37.25 resistance=137.7 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=50.76 liquidity=50888294.98 spike=0.48
- HDBK.CA: score=9.11 buy_ready=False sector_rank=4 price=93.11 support=91.5 resistance=107.88 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=38.05 liquidity=5375892.11 spike=0.12
- HELI.CA: score=7.22 buy_ready=False sector_rank=11 price=6.0 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=31.61 liquidity=21685950.0 spike=0.47
- HRHO.CA: score=12.12 buy_ready=False sector_rank=12 price=24.88 support=24.12 resistance=27.75 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=35.48 liquidity=37235605.78 spike=0.23
- ICID.CA: score=11.3 buy_ready=False sector_rank=14 price=19.0 support=16.01 resistance=19.27 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=72.73 liquidity=3401551.0 spike=0.9
- IDRE.CA: score=2.83 buy_ready=False sector_rank=14 price=37.86 support=37.41 resistance=43.99 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=40.72 liquidity=933438.32 spike=0.29
- IFAP.CA: score=10.13 buy_ready=False sector_rank=3 price=15.48 support=15.31 resistance=17.1 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=40.96 liquidity=2847391.12 spike=0.43
- INFI.CA: score=18.16 buy_ready=False sector_rank=14 price=140.1 support=123.13 resistance=159.86 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=47.13 liquidity=59403943.69 spike=1.13
- IRON.CA: score=6.39 buy_ready=False sector_rank=19 price=23.2 support=22.51 resistance=26.52 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=42.79 liquidity=4987675.36 spike=0.84
- ISMA.CA: score=4.88 buy_ready=False sector_rank=14 price=18.52 support=18.02 resistance=22.2 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=37.7 liquidity=2983238.71 spike=0.52
- ISMQ.CA: score=3.75 buy_ready=False sector_rank=19 price=6.25 support=6.18 resistance=7.2 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=41.62 liquidity=2346525.0 spike=0.3
- ISPH.CA: score=6.49 buy_ready=False sector_rank=16 price=9.21 support=9.04 resistance=10.49 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=33.21 liquidity=24049225.78 spike=0.67
- JUFO.CA: score=7.73 buy_ready=False sector_rank=10 price=19.85 support=19.54 resistance=22.99 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=17.96 liquidity=21555214.66 spike=1.23
- KABO.CA: score=12.26 buy_ready=False sector_rank=8 price=6.9 support=6.74 resistance=8.22 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=37.61 liquidity=9352660.33 spike=0.35
- KWIN.CA: score=-1.98 buy_ready=False sector_rank=14 price=61.28 support=60.0 resistance=72.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=24.92 liquidity=1121117.58 spike=0.35
- KZPC.CA: score=2.28 buy_ready=False sector_rank=14 price=8.89 support=8.85 resistance=11.96 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=32.88 liquidity=5384975.47 spike=0.48
- LCSW.CA: score=7.06 buy_ready=False sector_rank=17 price=29.99 support=29.72 resistance=44.38 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=6.75 liquidity=29977463.95 spike=1.29
- LUTS.CA: score=6.9 buy_ready=False sector_rank=14 price=0.51 support=0.5 resistance=0.69 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=13.76 liquidity=34445151.34 spike=0.7
- MAAL.CA: score=8.9 buy_ready=False sector_rank=14 price=5.73 support=5.66 resistance=6.54 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=28.17 liquidity=13686643.67 spike=0.46
- MASR.CA: score=6.9 buy_ready=False sector_rank=14 price=5.86 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=23.66 liquidity=13548115.21 spike=0.63
- MBSC.CA: score=7.48 buy_ready=False sector_rank=17 price=312.73 support=295.55 resistance=354.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=29.69 liquidity=11215749.11 spike=0.5
- MCQE.CA: score=1.74 buy_ready=False sector_rank=17 price=163.57 support=160.03 resistance=183.4 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=26.79 liquidity=5263682.84 spike=0.28
- MCRO.CA: score=5.04 buy_ready=False sector_rank=14 price=1.14 support=1.13 resistance=1.35 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=17.86 liquidity=8141739.68 spike=0.3
- MENA.CA: score=-1.02 buy_ready=False sector_rank=11 price=5.92 support=5.8 resistance=7.18 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=17.36 liquidity=1763911.38 spike=0.35
- MEPA.CA: score=-1.17 buy_ready=False sector_rank=14 price=1.2 support=1.2 resistance=1.42 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=27.27 liquidity=1936058.48 spike=0.38
- MFPC.CA: score=11.4 buy_ready=False sector_rank=19 price=35.17 support=34.65 resistance=45.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=43.12 liquidity=27774697.14 spike=0.16
- MFSC.CA: score=-2.12 buy_ready=False sector_rank=14 price=32.03 support=31.14 resistance=35.97 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=29.68 liquidity=783838.13 spike=1.1
- MHOT.CA: score=6.98 buy_ready=False sector_rank=6 price=15.14 support=14.22 resistance=16.99 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=48.22 liquidity=3925877.79 spike=0.9
- MICH.CA: score=-0.28 buy_ready=False sector_rank=14 price=41.17 support=39.5 resistance=48.5 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=22.44 liquidity=1824777.83 spike=0.15
- MILS.CA: score=3.5 buy_ready=False sector_rank=14 price=123.73 support=120.0 resistance=141.72 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=36.29 liquidity=1603540.84 spike=0.46
- MIPH.CA: score=2.69 buy_ready=False sector_rank=16 price=767.53 support=730.0 resistance=799.99 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=40.73 liquidity=198022.75 spike=0.48
- MOED.CA: score=4.62 buy_ready=False sector_rank=14 price=0.45 support=0.44 resistance=0.53 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=35.86 liquidity=2726168.05 spike=0.3
- MOIL.CA: score=2.56 buy_ready=False sector_rank=18 price=0.67 support=0.65 resistance=0.69 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=46.53 liquidity=88567.58 spike=0.58
- MOIN.CA: score=1.41 buy_ready=False sector_rank=14 price=25.31 support=24.89 resistance=33.2 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=21.44 liquidity=4237577.28 spike=1.14
- MOSC.CA: score=6.23 buy_ready=False sector_rank=14 price=275.85 support=261.0 resistance=309.1 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=39.27 liquidity=332399.26 spike=0.06
- MPCI.CA: score=7.9 buy_ready=False sector_rank=14 price=281.73 support=280.01 resistance=332.31 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=29.33 liquidity=45273167.58 spike=0.65
- MPCO.CA: score=18.28 buy_ready=False sector_rank=3 price=2.18 support=1.83 resistance=2.28 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=81.58 liquidity=31949501.1 spike=0.35
- MPRC.CA: score=2.35 buy_ready=False sector_rank=14 price=29.07 support=28.0 resistance=40.8 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=14.38 liquidity=5451991.23 spike=0.37
- MTIE.CA: score=8.4 buy_ready=False sector_rank=20 price=6.35 support=6.15 resistance=7.17 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=34.97 liquidity=14092319.84 spike=0.34
- NAHO.CA: score=-3.1 buy_ready=False sector_rank=14 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=2672.28 spike=0.28
- NCCW.CA: score=13.25 buy_ready=False sector_rank=14 price=5.27 support=5.07 resistance=5.83 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=47.59 liquidity=9354439.69 spike=0.55
- NEDA.CA: score=5.91 buy_ready=False sector_rank=14 price=2.46 support=2.34 resistance=2.46 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=13923.6 spike=0.17
- NHPS.CA: score=1.36 buy_ready=False sector_rank=14 price=53.13 support=53.0 resistance=63.88 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=32.29 liquidity=3863029.25 spike=1.3
- NINH.CA: score=1.66 buy_ready=False sector_rank=14 price=13.14 support=12.91 resistance=16.2 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=19.47 liquidity=4763907.12 spike=0.71
- NIPH.CA: score=6.49 buy_ready=False sector_rank=16 price=212.61 support=210.0 resistance=300.49 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=12.82 liquidity=33660415.3 spike=0.46
- OBRI.CA: score=-0.55 buy_ready=False sector_rank=14 price=20.48 support=20.01 resistance=24.8 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=28.39 liquidity=2554859.46 spike=0.39
- OCDI.CA: score=5.39 buy_ready=False sector_rank=11 price=22.6 support=22.16 resistance=26.1 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=40.47 liquidity=3174192.65 spike=0.13
- OCPH.CA: score=5.3 buy_ready=False sector_rank=14 price=176.92 support=170.0 resistance=199.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=35.97 liquidity=2644069.37 spike=1.38
- ODIN.CA: score=3.78 buy_ready=False sector_rank=14 price=1.95 support=1.84 resistance=2.25 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=38.0 liquidity=1884653.6 spike=0.44
- OFH.CA: score=6.9 buy_ready=False sector_rank=14 price=0.65 support=0.62 resistance=0.78 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=33.96 liquidity=10175713.23 spike=0.79
- OIH.CA: score=6.76 buy_ready=False sector_rank=15 price=1.44 support=1.42 resistance=1.64 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=23.33 liquidity=17310423.57 spike=0.63
- OLFI.CA: score=-0.89 buy_ready=False sector_rank=10 price=18.9 support=18.8 resistance=20.7 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=15.28 liquidity=1842598.76 spike=0.61
- ORAS.CA: score=5.0 buy_ready=False sector_rank=7 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=9.22 buy_ready=False sector_rank=11 price=10.0 support=9.52 resistance=11.41 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=31.97 liquidity=25475410.0 spike=0.28
- ORWE.CA: score=10.41 buy_ready=False sector_rank=8 price=22.8 support=22.0 resistance=25.48 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=27.6 liquidity=32176316.52 spike=2.25
- PHAR.CA: score=3.73 buy_ready=False sector_rank=16 price=93.16 support=92.5 resistance=105.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=33.43 liquidity=7244121.88 spike=0.32
- PHDC.CA: score=12.22 buy_ready=False sector_rank=11 price=10.86 support=10.68 resistance=11.83 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=44.13 liquidity=38166838.91 spike=0.36
- PHTV.CA: score=5.97 buy_ready=False sector_rank=14 price=335.0 support=312.0 resistance=358.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=60.17 liquidity=69010.0 spike=0.07
- POUL.CA: score=9.27 buy_ready=False sector_rank=10 price=6.01 support=5.91 resistance=7.48 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=15.38 liquidity=23202681.67 spike=0.47
- PRCL.CA: score=3.19 buy_ready=False sector_rank=17 price=17.29 support=16.52 resistance=19.88 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=41.68 liquidity=1706263.74 spike=0.13
- PRDC.CA: score=7.55 buy_ready=False sector_rank=11 price=6.18 support=5.8 resistance=7.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=35.81 liquidity=5334934.29 spike=0.61
- PRMH.CA: score=6.68 buy_ready=False sector_rank=14 price=1.98 support=1.83 resistance=2.22 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=40.91 liquidity=4786558.97 spike=0.83
- RACC.CA: score=-0.62 buy_ready=False sector_rank=14 price=7.68 support=6.96 resistance=8.4 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=26.87 liquidity=2486292.42 spike=0.49
- RAKT.CA: score=8.92 buy_ready=False sector_rank=14 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=48.58 liquidity=23713.35 spike=0.1
- RAYA.CA: score=11.4 buy_ready=False sector_rank=21 price=5.66 support=5.43 resistance=6.75 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=38.26 liquidity=18234538.51 spike=0.4
- RMDA.CA: score=5.43 buy_ready=False sector_rank=16 price=4.8 support=4.65 resistance=5.5 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=30.56 liquidity=8945750.76 spike=0.7
- ROTO.CA: score=-0.06 buy_ready=False sector_rank=14 price=29.06 support=28.7 resistance=34.7 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=33.02 liquidity=3047464.02 spike=0.78
- RREI.CA: score=9.62 buy_ready=False sector_rank=14 price=2.43 support=2.26 resistance=2.93 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=25.0 liquidity=12123700.44 spike=1.36
- RTVC.CA: score=11.02 buy_ready=False sector_rank=14 price=3.11 support=2.96 resistance=3.11 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=120487.62 spike=4.3
- RUBX.CA: score=10.84 buy_ready=False sector_rank=14 price=8.81 support=7.65 resistance=13.94 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=28.91 liquidity=105680439.32 spike=2.97
- SAUD.CA: score=21.73 buy_ready=False sector_rank=4 price=23.39 support=21.7 resistance=24.65 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=61.96 liquidity=40846096.27 spike=0.7
- SCEM.CA: score=7.48 buy_ready=False sector_rank=17 price=84.0 support=80.5 resistance=101.7 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=14.13 liquidity=33673416.0 spike=0.86
- SCFM.CA: score=-2.07 buy_ready=False sector_rank=14 price=177.81 support=173.03 resistance=223.6 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=18.05 liquidity=1031475.8 spike=0.59
- SCTS.CA: score=3.66 buy_ready=False sector_rank=13 price=477.22 support=445.25 resistance=563.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=56.6 liquidity=1665497.8 spike=0.24
- SDTI.CA: score=10.31 buy_ready=False sector_rank=14 price=84.47 support=80.22 resistance=97.96 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=47.6 liquidity=7418577.86 spike=0.28
- SEIG.CA: score=-2.8 buy_ready=False sector_rank=14 price=202.9 support=195.05 resistance=237.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=33.09 liquidity=302726.79 spike=0.14
- SIPC.CA: score=3.35 buy_ready=False sector_rank=14 price=4.13 support=4.01 resistance=5.09 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=25.0 liquidity=6457032.16 spike=0.5
- SKPC.CA: score=2.36 buy_ready=False sector_rank=19 price=14.42 support=13.85 resistance=15.55 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=33.14 liquidity=5959829.29 spike=0.17
- SMFR.CA: score=5.08 buy_ready=False sector_rank=14 price=202.75 support=200.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=41.81 liquidity=3186621.75 spike=0.38
- SNFC.CA: score=21.9 buy_ready=False sector_rank=14 price=12.36 support=11.0 resistance=12.44 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=83.44 liquidity=42842515.09 spike=3.96
- SPIN.CA: score=-0.8 buy_ready=False sector_rank=8 price=14.01 support=13.79 resistance=16.1 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=24.6 liquidity=1289620.52 spike=0.39
- SPMD.CA: score=2.24 buy_ready=False sector_rank=14 price=0.3 support=0.3 resistance=0.34 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=32.84 liquidity=5121281.0 spike=1.11
- SUGR.CA: score=13.42 buy_ready=False sector_rank=10 price=51.25 support=49.01 resistance=55.98 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=56.53 liquidity=7148042.5 spike=0.37
- SVCE.CA: score=11.9 buy_ready=False sector_rank=14 price=8.15 support=8.05 resistance=9.21 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=35.45 liquidity=18558844.98 spike=0.58
- SWDY.CA: score=14.63 buy_ready=False sector_rank=5 price=111.0 support=106.5 resistance=121.06 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=37.65 liquidity=19001757.0 spike=0.06
- TALM.CA: score=1.61 buy_ready=False sector_rank=13 price=19.01 support=18.86 resistance=20.8 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=31.37 liquidity=3614447.38 spike=0.71
- TMGH.CA: score=15.22 buy_ready=False sector_rank=11 price=83.8 support=76.6 resistance=91.54 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=55.36 liquidity=209498164.03 spike=0.7
- TRTO.CA: score=2.91 buy_ready=False sector_rank=14 price=0.06 support=0.05 resistance=0.06 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=17005.22 spike=8.77
- UEFM.CA: score=3.95 buy_ready=False sector_rank=14 price=445.26 support=432.44 resistance=488.17 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=24.79 liquidity=2056210.73 spike=3.57
- UEGC.CA: score=5.72 buy_ready=False sector_rank=14 price=1.32 support=1.3 resistance=1.51 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=18.18 liquidity=8822682.35 spike=0.62
- UNIP.CA: score=5.82 buy_ready=False sector_rank=14 price=0.3 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=43.48 liquidity=3919248.42 spike=0.9
- UNIT.CA: score=0.62 buy_ready=False sector_rank=11 price=16.16 support=14.16 resistance=18.23 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=33.01 liquidity=405777.6 spike=0.13
- WCDF.CA: score=-2.7 buy_ready=False sector_rank=14 price=484.99 support=466.66 resistance=529.97 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=18.94 liquidity=404481.65 spike=0.76
- WKOL.CA: score=4.71 buy_ready=False sector_rank=14 price=156.05 support=154.26 resistance=178.0 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=35.3 liquidity=818950.42 spike=0.32
- ZEOT.CA: score=9.89 buy_ready=False sector_rank=14 price=12.86 support=11.7 resistance=13.98 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=49.32 liquidity=3991962.51 spike=0.22
- ZMID.CA: score=12.22 buy_ready=False sector_rank=11 price=6.11 support=5.9 resistance=7.07 source=Yahoo Finance as_of=2026-12-16T22:00:00+00:00 freshness=FRESH RSI=40.48 liquidity=54385844.39 spike=0.65

## Backtesting Lite
- ETEL.CA: 180d return=75.78%, max drawdown=-22.52%, MA20>MA50 days last20=11, as_of=2026-12-16T22:00:00+00:00
- FWRY.CA: 180d return=1.3%, max drawdown=-25.88%, MA20>MA50 days last20=2, as_of=2026-12-16T22:00:00+00:00
- ARAB.CA: 180d return=55.11%, max drawdown=-25.96%, MA20>MA50 days last20=15, as_of=2026-12-16T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- ETEL.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Telecom Egypt summary=Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- FWRY.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Fawry For Banking Technology and Electronic Payments summary=Evidence rejected for FWRY.CA: source text did not clearly match FWRY.CA / Fawry For Banking Technology and Electronic Payments.
- ARAB.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Arab Developers Holding summary=Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- SNFC.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Sharkia National Company for Food Security summary=Evidence rejected for SNFC.CA: source text did not clearly match SNFC.CA / Sharkia National Company for Food Security.
- SAUD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Al Baraka Bank Egypt summary=Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- EFIH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=E-Finance For Digital and Financial Investments summary=Evidence rejected for EFIH.CA: source text did not clearly match EFIH.CA / E-Finance For Digital and Financial Investments.
- GIHD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Gharbia Islamic Housing Development Company summary=Evidence rejected for GIHD.CA: source text did not clearly match GIHD.CA / Gharbia Islamic Housing Development Company.
- CCRS.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Gulf Canadian Company for Arab Real Estate Investment summary=Evidence rejected for CCRS.CA: source text did not clearly match CCRS.CA / Gulf Canadian Company for Arab Real Estate Investment.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for ETEL.CA.
- No Yahoo or Mubasher evidence found for ETEL.CA.
- Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for FWRY.CA.
- No Yahoo or Mubasher evidence found for FWRY.CA.
- Evidence rejected for FWRY.CA: source text did not clearly match FWRY.CA / Fawry For Banking Technology and Electronic Payments.
- Mubasher stock page returned no evidence titles for ARAB.CA.
- No Yahoo or Mubasher evidence found for ARAB.CA.
- Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- Mubasher stock page returned no evidence titles for SNFC.CA.
- No Yahoo or Mubasher evidence found for SNFC.CA.
- Evidence rejected for SNFC.CA: source text did not clearly match SNFC.CA / Sharkia National Company for Food Security.
- Mubasher stock page returned no evidence titles for SAUD.CA.
- No Yahoo or Mubasher evidence found for SAUD.CA.
- Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- Mubasher stock page returned no evidence titles for EFIH.CA.
- No Yahoo or Mubasher evidence found for EFIH.CA.
- Evidence rejected for EFIH.CA: source text did not clearly match EFIH.CA / E-Finance For Digital and Financial Investments.
- Mubasher stock page returned no evidence titles for GIHD.CA.
- No Yahoo or Mubasher evidence found for GIHD.CA.
- Evidence rejected for GIHD.CA: source text did not clearly match GIHD.CA / Gharbia Islamic Housing Development Company.
- Mubasher stock page returned no evidence titles for CCRS.CA.
- No Yahoo or Mubasher evidence found for CCRS.CA.
- Evidence rejected for CCRS.CA: source text did not clearly match CCRS.CA / Gulf Canadian Company for Arab Real Estate Investment.
