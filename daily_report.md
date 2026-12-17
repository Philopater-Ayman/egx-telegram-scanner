# Telegram-First EGX Scanner Report

Scan phase: Post-close tomorrow tickets
Generated UTC: 2026-12-17T18:02:53.881490+00:00
Generated Cairo: 2026-12-17 20:02
Run timing: target 15:30 Cairo | generated Cairo 2026-12-17 20:02 | cron 30 12 * * 0-4
Trigger: scheduled cron=30 12 * * 0-4 mapped to post_close; Cairo now 2026-12-17 19:58

## Control Center
- Action tickets: 0 prioritized signal(s)
- BUY-ready candidates: 0
- Data quality issues: 5
- Tradeable price/liquidity tickers: 185/185
- Top sector: Industrial Goods & Cables

## Market Context
- Market trend: Unavailable
- Source: Market context unavailable
- As of: None
- Freshness: MISSING
- EGX30 regime: BEARISH / above MA20 5.0% / above MA50 15.0%
- EGX70 regime: BEARISH / above MA20 7.5% / above MA50 10.0%
- Sector breadth: 4.76%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- SWDY.CA: liquidity=5912769964.0 spike=18.27 score=19.4
- COMI.CA: liquidity=341975309.9 spike=1.2 score=13.82
- CCAP.CA: liquidity=320758443.66 spike=0.97 score=14.9
- ETEL.CA: liquidity=315333975.0 spike=0.67 score=23.22
- ACAMD.CA: liquidity=151966471.25 spike=1.91 score=9.08

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- SWDY.CA: spike=18.27 liquidity=5912769964.0 outlook=CONSTRUCTIVE score=53 buy_ready=False
- OCPH.CA: spike=6.42 liquidity=12127440.15 outlook=NEUTRAL score=43 buy_ready=False
- CPCI.CA: spike=6.11 liquidity=20097136.63 outlook=WEAK_OR_RISKY score=20 buy_ready=False
- ADCI.CA: spike=4.17 liquidity=6086225.5 outlook=WEAK_OR_RISKY score=23 buy_ready=False
- RUBX.CA: spike=4.03 liquidity=130148131.23 outlook=NEUTRAL score=46 buy_ready=False

## Sector Leaderboard
- #1 Industrial Goods & Cables: score=10.83 5d=-4.08% 20d=-8.98% aboveMA50=0.0%
- #2 Agriculture & Food Production: score=5.18 5d=1.53% 20d=3.91% aboveMA50=50.0%
- #3 Telecommunications: score=3.04 5d=-0.18% 20d=-2.01% aboveMA50=50.0%
- #4 Banking & Financials: score=1.04 5d=-2.71% 20d=-3.0% aboveMA50=30.0%
- #5 Industrial Goods & Construction: score=0.0 5d=0.0% 20d=0.0% aboveMA50=0.0%
- #6 Food, Beverages & Tobacco: score=-0.4 5d=-4.29% 20d=-6.51% aboveMA50=42.86%
- #7 Transportation & Logistics: score=-0.69 5d=-5.36% 20d=-2.39% aboveMA50=50.0%
- #8 General / Verified EGX Expansion: score=-1.85 5d=-4.6% 20d=-7.94% aboveMA50=14.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- ETEL.CA: BULLISH_WATCH score=83.04 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- SAUD.CA: BULLISH_WATCH score=77.04 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- SUGR.CA: BULLISH_WATCH score=76 liquidity=TRADEABLE sector=NEUTRAL risk=liquidity is cooling
- GIHD.CA: BULLISH_WATCH score=70 liquidity=TRADEABLE sector=LAGGING risk=sector is not leading
- ZEOT.CA: CONSTRUCTIVE score=65 liquidity=TRADEABLE sector=LAGGING risk=liquidity is cooling; sector is not leading
- SNFC.CA: CONSTRUCTIVE score=62 liquidity=ACCUMULATION_SPIKE sector=LAGGING risk=overheated RSI; close to resistance; sector is not leading
- EBSC.CA: CONSTRUCTIVE score=60 liquidity=TRADEABLE sector=LAGGING risk=liquidity is cooling; sector is not leading
- FAIT.CA: CONSTRUCTIVE score=59.04 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling; below MA20
- CSAG.CA: CONSTRUCTIVE score=58 liquidity=TRADEABLE sector=NEUTRAL risk=liquidity is cooling; below MA20
- MPCO.CA: CONSTRUCTIVE score=53.18 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling; overheated RSI; far above support

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- EASB.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- UEFM.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=5.32 buy_ready=False sector_rank=8 price=206.51 support=201.06 resistance=238.9 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=36.44 liquidity=3057380.47 spike=0.62
- ABUK.CA: score=8.4 buy_ready=False sector_rank=20 price=68.01 support=66.87 resistance=84.6 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=32.28 liquidity=44613745.28 spike=0.31
- ACAMD.CA: score=9.08 buy_ready=False sector_rank=8 price=1.65 support=1.6 resistance=2.02 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=27.27 liquidity=151966471.25 spike=1.91
- ACGC.CA: score=-0.43 buy_ready=False sector_rank=10 price=13.36 support=12.74 resistance=14.1 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=28.31 liquidity=1336333.97 spike=0.16
- ADCI.CA: score=8.35 buy_ready=False sector_rank=8 price=216.97 support=210.5 resistance=254.75 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=14.85 liquidity=6086225.5 spike=4.17
- ADIB.CA: score=13.92 buy_ready=False sector_rank=4 price=44.32 support=44.26 resistance=48.85 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=40.5 liquidity=64232266.44 spike=1.25
- ADPC.CA: score=4.0 buy_ready=False sector_rank=8 price=2.76 support=2.71 resistance=3.13 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=37.74 liquidity=1739423.75 spike=0.47
- AFDI.CA: score=6.45 buy_ready=False sector_rank=8 price=46.31 support=40.0 resistance=54.9 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=55.58 liquidity=3187841.56 spike=0.34
- AFMC.CA: score=14.12 buy_ready=False sector_rank=8 price=120.59 support=116.0 resistance=145.13 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=39.37 liquidity=17380394.99 spike=1.43
- AJWA.CA: score=9.74 buy_ready=False sector_rank=8 price=305.0 support=249.99 resistance=327.7 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=67.71 liquidity=3481270.0 spike=0.06
- ALCN.CA: score=4.84 buy_ready=False sector_rank=7 price=29.2 support=28.03 resistance=32.69 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=38.7 liquidity=2116036.46 spike=0.27
- ALUM.CA: score=3.13 buy_ready=False sector_rank=8 price=18.32 support=17.93 resistance=22.5 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=50.91 liquidity=873479.27 spike=0.31
- AMER.CA: score=11.77 buy_ready=False sector_rank=17 price=3.53 support=3.37 resistance=4.26 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=52.27 liquidity=39161254.88 spike=0.44
- AMES.CA: score=12.26 buy_ready=False sector_rank=8 price=32.42 support=31.25 resistance=41.6 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=35.27 liquidity=38877413.4 spike=0.34
- AMIA.CA: score=7.08 buy_ready=False sector_rank=8 price=14.7 support=14.5 resistance=17.25 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=36.65 liquidity=3816002.35 spike=0.45
- AMOC.CA: score=7.9 buy_ready=False sector_rank=14 price=10.51 support=10.49 resistance=13.47 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=19.84 liquidity=46080402.34 spike=0.57
- APSW.CA: score=-0.15 buy_ready=False sector_rank=8 price=7.37 support=7.21 resistance=7.68 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=24.0 liquidity=287945.9 spike=1.15
- ARAB.CA: score=11.14 buy_ready=False sector_rank=17 price=0.29 support=0.24 resistance=0.29 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=66.36 liquidity=3365673.26 spike=0.05
- ARCC.CA: score=6.64 buy_ready=False sector_rank=19 price=59.0 support=57.8 resistance=69.5 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=24.26 liquidity=33919336.0 spike=1.12
- AREH.CA: score=9.21 buy_ready=False sector_rank=8 price=1.0 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=48.89 liquidity=6954743.0 spike=0.36
- ASCM.CA: score=12.9 buy_ready=False sector_rank=8 price=45.9 support=42.51 resistance=61.9 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=53.36 liquidity=39883475.23 spike=1.32
- ASPI.CA: score=11.76 buy_ready=False sector_rank=8 price=0.3 support=0.29 resistance=0.34 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=46.43 liquidity=9502081.45 spike=0.37
- ATLC.CA: score=5.89 buy_ready=False sector_rank=13 price=4.79 support=4.75 resistance=5.73 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=36.2 liquidity=3904669.06 spike=0.38
- ATQA.CA: score=9.62 buy_ready=False sector_rank=20 price=9.0 support=9.0 resistance=10.7 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=37.13 liquidity=8221311.0 spike=0.22
- AXPH.CA: score=2.66 buy_ready=False sector_rank=8 price=1224.86 support=1200.0 resistance=1415.42 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=5.43 liquidity=3737047.82 spike=1.33
- BINV.CA: score=-1.32 buy_ready=False sector_rank=15 price=49.06 support=48.61 resistance=54.98 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=29.71 liquidity=775638.62 spike=0.3
- BIOC.CA: score=8.26 buy_ready=False sector_rank=8 price=321.22 support=301.5 resistance=418.19 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=32.09 liquidity=77519380.45 spike=0.9
- BTFH.CA: score=11.99 buy_ready=False sector_rank=13 price=2.05 support=2.02 resistance=2.32 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=35.0 liquidity=57418600.36 spike=0.83
- CAED.CA: score=7.29 buy_ready=False sector_rank=8 price=91.06 support=88.2 resistance=108.79 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=35.08 liquidity=5034251.97 spike=0.47
- CANA.CA: score=15.42 buy_ready=False sector_rank=4 price=30.81 support=30.2 resistance=33.98 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=35.76 liquidity=12660753.08 spike=0.87
- CCAP.CA: score=14.9 buy_ready=False sector_rank=15 price=5.53 support=5.24 resistance=6.09 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=50.3 liquidity=320758443.66 spike=0.97
- CCRS.CA: score=18.26 buy_ready=False sector_rank=8 price=2.3 support=1.85 resistance=2.61 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=67.35 liquidity=16440309.96 spike=0.68
- CEFM.CA: score=-1.38 buy_ready=False sector_rank=8 price=112.68 support=109.01 resistance=129.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=34.48 liquidity=362942.28 spike=0.6
- CERA.CA: score=4.11 buy_ready=False sector_rank=8 price=0.91 support=0.9 resistance=1.07 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=29.0 liquidity=6846936.59 spike=0.47
- CFGH.CA: score=-2.74 buy_ready=False sector_rank=8 price=0.1 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=1032.34 spike=0.75
- CICH.CA: score=5.32 buy_ready=False sector_rank=13 price=9.96 support=9.25 resistance=10.4 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=43.51 liquidity=1329580.33 spike=0.59
- CIEB.CA: score=6.07 buy_ready=False sector_rank=4 price=22.79 support=22.3 resistance=24.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=52.41 liquidity=2656903.89 spike=0.34
- CIRA.CA: score=11.69 buy_ready=False sector_rank=11 price=36.23 support=36.01 resistance=39.19 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=40.73 liquidity=8491007.61 spike=0.89
- CLHO.CA: score=6.44 buy_ready=False sector_rank=18 price=12.17 support=11.77 resistance=14.97 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=18.23 liquidity=12209576.92 spike=0.58
- CNFN.CA: score=4.34 buy_ready=False sector_rank=13 price=3.78 support=3.62 resistance=4.16 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=46.88 liquidity=2356387.72 spike=0.7
- COMI.CA: score=13.82 buy_ready=False sector_rank=4 price=122.65 support=122.1 resistance=128.17 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=42.37 liquidity=341975309.9 spike=1.2
- COPR.CA: score=13.26 buy_ready=False sector_rank=8 price=0.43 support=0.36 resistance=0.54 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=54.05 liquidity=23443151.97 spike=0.51
- COSG.CA: score=8.78 buy_ready=False sector_rank=8 price=1.26 support=1.24 resistance=1.49 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=35.71 liquidity=6521849.41 spike=0.36
- CPCI.CA: score=18.26 buy_ready=False sector_rank=8 price=486.92 support=431.2 resistance=579.49 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=35.39 liquidity=20097136.63 spike=6.11
- CSAG.CA: score=9.8 buy_ready=False sector_rank=7 price=34.42 support=32.6 resistance=37.69 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=46.97 liquidity=3073740.26 spike=0.31
- DAPH.CA: score=11.43 buy_ready=False sector_rank=8 price=74.77 support=74.05 resistance=94.5 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=39.1 liquidity=9170016.7 spike=0.75
- DEIN.CA: score=0.26 buy_ready=False sector_rank=8 price=8.66 support=8.3 resistance=12.42 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=0.0 spike=0.0
- DOMT.CA: score=-1.19 buy_ready=False sector_rank=6 price=22.77 support=22.11 resistance=25.99 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=28.57 liquidity=968635.82 spike=0.89
- DSCW.CA: score=8.88 buy_ready=False sector_rank=8 price=1.35 support=1.35 resistance=1.53 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=15002405.81 spike=1.81
- DTPP.CA: score=5.7 buy_ready=False sector_rank=8 price=50.35 support=49.2 resistance=62.5 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=25.95 liquidity=6439110.25 spike=0.33
- EALR.CA: score=4.22 buy_ready=False sector_rank=8 price=280.54 support=274.0 resistance=311.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=45.41 liquidity=1956205.48 spike=0.65
- EAST.CA: score=15.84 buy_ready=False sector_rank=6 price=33.43 support=31.6 resistance=36.09 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=53.45 liquidity=21538715.19 spike=0.06
- EBSC.CA: score=11.97 buy_ready=False sector_rank=8 price=1.6 support=1.4 resistance=1.88 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=61.54 liquidity=2709281.64 spike=0.55
- ECAP.CA: score=-2.01 buy_ready=False sector_rank=8 price=26.08 support=24.8 resistance=30.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=32.1 liquidity=733473.92 spike=0.61
- EDFM.CA: score=3.32 buy_ready=False sector_rank=8 price=349.48 support=312.0 resistance=368.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=42.22 liquidity=62906.4 spike=0.16
- EEII.CA: score=5.89 buy_ready=False sector_rank=8 price=1.91 support=1.88 resistance=2.14 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=39.39 liquidity=3630109.65 spike=0.47
- EFIC.CA: score=1.65 buy_ready=False sector_rank=20 price=140.66 support=140.01 resistance=170.9 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=26.5 liquidity=5250415.96 spike=0.67
- EFID.CA: score=15.84 buy_ready=False sector_rank=6 price=20.9 support=19.35 resistance=22.03 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=45.58 liquidity=14365886.44 spike=0.37
- EFIH.CA: score=13.24 buy_ready=False sector_rank=9 price=23.45 support=23.01 resistance=26.18 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=37.34 liquidity=29352811.5 spike=0.66
- EGAL.CA: score=6.4 buy_ready=False sector_rank=20 price=269.1 support=265.01 resistance=306.99 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=25.09 liquidity=21981164.9 spike=0.62
- EGAS.CA: score=-1.47 buy_ready=False sector_rank=14 price=45.61 support=45.08 resistance=52.88 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=33.81 liquidity=1633887.05 spike=0.52
- EGBE.CA: score=4.43 buy_ready=False sector_rank=4 price=0.49 support=0.48 resistance=0.5 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=46.94 liquidity=18089.33 spike=0.31
- EGCH.CA: score=3.15 buy_ready=False sector_rank=20 price=9.2 support=9.1 resistance=10.62 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=31.73 liquidity=6747298.26 spike=0.36
- EGSA.CA: score=1.22 buy_ready=False sector_rank=3 price=8.92 support=8.9 resistance=9.12 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=89.2 spike=0.01
- EGTS.CA: score=4.87 buy_ready=False sector_rank=17 price=11.41 support=11.21 resistance=14.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=45.18 liquidity=3102070.89 spike=0.17
- EHDR.CA: score=6.68 buy_ready=False sector_rank=8 price=1.89 support=1.85 resistance=2.2 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=40.35 liquidity=4418368.26 spike=0.79
- ELEC.CA: score=17.41 buy_ready=False sector_rank=1 price=1.47 support=1.46 resistance=1.66 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=38.71 liquidity=9009281.79 spike=0.75
- ELKA.CA: score=8.11 buy_ready=False sector_rank=8 price=1.31 support=1.3 resistance=1.54 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=38.46 liquidity=5845680.86 spike=0.58
- ELNA.CA: score=8.26 buy_ready=False sector_rank=8 price=41.28 support=39.22 resistance=41.28 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ELSH.CA: score=12.64 buy_ready=False sector_rank=8 price=9.73 support=9.6 resistance=11.4 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=38.06 liquidity=14503537.32 spike=1.19
- ELWA.CA: score=-2.5 buy_ready=False sector_rank=8 price=0.93 support=0.91 resistance=1.26 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=22.22 liquidity=235604.34 spike=0.28
- EMFD.CA: score=12.77 buy_ready=False sector_rank=17 price=12.0 support=11.5 resistance=13.09 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=43.78 liquidity=20830212.0 spike=0.46
- ENGC.CA: score=-0.24 buy_ready=False sector_rank=8 price=32.84 support=32.2 resistance=40.39 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=24.39 liquidity=2499715.13 spike=0.36
- EOSB.CA: score=8.46 buy_ready=False sector_rank=8 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=58610.44 spike=1.07
- EPCO.CA: score=6.29 buy_ready=False sector_rank=8 price=8.24 support=8.03 resistance=9.24 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=50.91 liquidity=2032667.86 spike=0.6
- EPPK.CA: score=6.26 buy_ready=False sector_rank=8 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=23.22 buy_ready=False sector_rank=3 price=137.5 support=129.03 resistance=142.99 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=52.8 liquidity=315333975.0 spike=0.67
- ETRS.CA: score=10.7 buy_ready=False sector_rank=8 price=11.1 support=10.66 resistance=11.75 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=51.67 liquidity=4440344.25 spike=0.24
- EXPA.CA: score=8.42 buy_ready=False sector_rank=4 price=13.1 support=12.7 resistance=14.66 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=19.46 liquidity=12252522.06 spike=0.88
- FAIT.CA: score=9.98 buy_ready=False sector_rank=4 price=47.48 support=43.28 resistance=50.93 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=2565059.5 spike=0.76
- FAITA.CA: score=10.61 buy_ready=False sector_rank=4 price=1.02 support=1.0 resistance=1.03 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=71.74 liquidity=54418.02 spike=1.57
- FERC.CA: score=-2.72 buy_ready=False sector_rank=20 price=57.36 support=56.25 resistance=68.39 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=31.21 liquidity=879271.45 spike=0.18
- FWRY.CA: score=12.24 buy_ready=False sector_rank=9 price=17.06 support=16.73 resistance=18.94 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=48.49 liquidity=15886544.46 spike=0.2
- GBCO.CA: score=6.81 buy_ready=False sector_rank=16 price=18.4 support=18.25 resistance=22.87 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=18.74 liquidity=43722226.29 spike=0.76
- GDWA.CA: score=5.18 buy_ready=False sector_rank=8 price=0.49 support=0.45 resistance=0.56 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=44.09 liquidity=2923261.17 spike=0.53
- GGCC.CA: score=4.06 buy_ready=False sector_rank=8 price=0.47 support=0.47 resistance=0.56 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=30.7 liquidity=6801397.4 spike=0.74
- GIHD.CA: score=20.26 buy_ready=False sector_rank=8 price=50.7 support=45.17 resistance=55.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=58.75 liquidity=14954421.53 spike=0.97
- GMCI.CA: score=-2.7 buy_ready=False sector_rank=8 price=1.49 support=1.42 resistance=1.71 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=30.77 liquidity=40285.13 spike=0.22
- GRCA.CA: score=-1.18 buy_ready=False sector_rank=8 price=29.07 support=28.01 resistance=35.99 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=17.33 liquidity=1562541.55 spike=0.18
- GSSC.CA: score=2.39 buy_ready=False sector_rank=8 price=220.91 support=215.4 resistance=266.4 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=42.54 liquidity=129011.44 spike=0.12
- GTWL.CA: score=9.26 buy_ready=False sector_rank=8 price=41.81 support=37.25 resistance=142.9 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=14.79 liquidity=25898201.91 spike=0.23
- HDBK.CA: score=12.49 buy_ready=False sector_rank=4 price=92.73 support=92.0 resistance=108.89 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=35.7 liquidity=9074001.75 spike=0.2
- HELI.CA: score=11.77 buy_ready=False sector_rank=17 price=5.93 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=39.43 liquidity=23159673.63 spike=0.5
- HRHO.CA: score=6.99 buy_ready=False sector_rank=13 price=24.63 support=24.12 resistance=27.75 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=32.17 liquidity=30740406.39 spike=0.19
- ICID.CA: score=20.06 buy_ready=False sector_rank=8 price=19.05 support=16.01 resistance=19.27 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=77.09 liquidity=12686651.79 spike=3.4
- IDRE.CA: score=4.5 buy_ready=False sector_rank=8 price=38.61 support=37.41 resistance=43.99 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=49.93 liquidity=2243665.75 spike=0.67
- IFAP.CA: score=11.01 buy_ready=False sector_rank=2 price=15.67 support=15.39 resistance=17.1 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=45.3 liquidity=1933489.97 spike=0.3
- INFI.CA: score=16.82 buy_ready=False sector_rank=8 price=138.55 support=123.13 resistance=166.81 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=45.46 liquidity=73094548.01 spike=1.28
- IRON.CA: score=3.33 buy_ready=False sector_rank=20 price=23.38 support=23.2 resistance=26.52 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=46.53 liquidity=1927283.47 spike=0.31
- ISMA.CA: score=4.15 buy_ready=False sector_rank=8 price=19.09 support=18.1 resistance=22.2 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=52.41 liquidity=1885099.34 spike=0.33
- ISMQ.CA: score=6.61 buy_ready=False sector_rank=20 price=6.29 support=6.25 resistance=7.2 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=47.21 liquidity=5205761.22 spike=0.66
- ISPH.CA: score=6.6 buy_ready=False sector_rank=18 price=9.1 support=9.04 resistance=10.5 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=30.11 liquidity=38900936.43 spike=1.08
- JUFO.CA: score=7.84 buy_ready=False sector_rank=6 price=20.26 support=20.0 resistance=23.62 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=30.05 liquidity=13713285.05 spike=0.79
- KABO.CA: score=12.24 buy_ready=False sector_rank=10 price=7.01 support=6.74 resistance=8.22 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=39.11 liquidity=23676745.44 spike=0.89
- KWIN.CA: score=2.97 buy_ready=False sector_rank=8 price=62.93 support=62.02 resistance=72.5 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=39.65 liquidity=713877.92 spike=0.21
- KZPC.CA: score=5.75 buy_ready=False sector_rank=8 price=9.09 support=8.92 resistance=12.17 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=39.21 liquidity=3486987.69 spike=0.29
- LCSW.CA: score=8.9 buy_ready=False sector_rank=19 price=31.8 support=30.15 resistance=44.38 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=11.43 liquidity=38852189.67 spike=1.75
- LUTS.CA: score=7.26 buy_ready=False sector_rank=8 price=0.52 support=0.52 resistance=0.7 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=14.78 liquidity=22901957.14 spike=0.47
- MAAL.CA: score=14.26 buy_ready=False sector_rank=8 price=5.9 support=5.66 resistance=6.54 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=40.14 liquidity=25030479.0 spike=0.84
- MASR.CA: score=12.26 buy_ready=False sector_rank=8 price=5.92 support=5.91 resistance=6.8 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=35.17 liquidity=16848847.1 spike=0.77
- MBSC.CA: score=12.4 buy_ready=False sector_rank=19 price=310.0 support=295.55 resistance=362.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=37.76 liquidity=18924260.0 spike=0.76
- MCQE.CA: score=6.4 buy_ready=False sector_rank=19 price=162.01 support=160.03 resistance=183.4 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=32.5 liquidity=10359243.07 spike=0.53
- MCRO.CA: score=7.26 buy_ready=False sector_rank=8 price=1.17 support=1.16 resistance=1.4 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=25.93 liquidity=19562955.03 spike=0.71
- MENA.CA: score=-2.85 buy_ready=False sector_rank=17 price=5.88 support=5.8 resistance=7.43 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=18.7 liquidity=376349.41 spike=0.06
- MEPA.CA: score=5.75 buy_ready=False sector_rank=8 price=1.22 support=1.21 resistance=1.42 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=42.11 liquidity=3489634.4 spike=0.67
- MFPC.CA: score=11.4 buy_ready=False sector_rank=20 price=35.0 support=34.65 resistance=45.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=42.29 liquidity=63028490.0 spike=0.37
- MFSC.CA: score=2.57 buy_ready=False sector_rank=8 price=32.55 support=31.9 resistance=38.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=41.51 liquidity=306393.14 spike=0.32
- MHOT.CA: score=2.41 buy_ready=False sector_rank=12 price=15.07 support=14.22 resistance=16.99 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=49.22 liquidity=345645.51 spike=0.07
- MICH.CA: score=7.71 buy_ready=False sector_rank=8 price=41.83 support=39.5 resistance=48.5 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=35.0 liquidity=4452134.41 spike=0.35
- MILS.CA: score=4.5 buy_ready=False sector_rank=8 price=124.27 support=120.0 resistance=144.99 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=40.4 liquidity=2237357.02 spike=0.61
- MIPH.CA: score=2.65 buy_ready=False sector_rank=18 price=767.53 support=730.02 resistance=799.99 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=44.46 liquidity=211838.29 spike=0.49
- MOED.CA: score=4.86 buy_ready=False sector_rank=8 price=0.46 support=0.44 resistance=0.53 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=48.77 liquidity=2596838.45 spike=0.28
- MOIL.CA: score=5.11 buy_ready=False sector_rank=14 price=0.67 support=0.65 resistance=0.69 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=53.51 liquidity=293422.61 spike=1.96
- MOIN.CA: score=-1.35 buy_ready=False sector_rank=8 price=26.18 support=26.03 resistance=33.88 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=22.03 liquidity=1388953.74 spike=0.31
- MOSC.CA: score=12.15 buy_ready=False sector_rank=8 price=275.97 support=258.05 resistance=309.1 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=37.75 liquidity=5893063.41 spike=0.69
- MPCI.CA: score=8.26 buy_ready=False sector_rank=8 price=289.35 support=280.01 resistance=340.25 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=34.46 liquidity=63971814.15 spike=0.86
- MPCO.CA: score=20.07 buy_ready=False sector_rank=2 price=2.2 support=1.83 resistance=2.28 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=88.37 liquidity=68311717.48 spike=0.74
- MPRC.CA: score=7.26 buy_ready=False sector_rank=8 price=28.56 support=28.5 resistance=40.8 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=25.85 liquidity=10355141.81 spike=0.68
- MTIE.CA: score=13.81 buy_ready=False sector_rank=16 price=6.51 support=6.15 resistance=7.17 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=46.15 liquidity=12738638.25 spike=0.31
- NAHO.CA: score=-2.74 buy_ready=False sector_rank=8 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=1211.81 spike=0.13
- NCCW.CA: score=14.72 buy_ready=False sector_rank=8 price=5.35 support=5.07 resistance=5.83 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=56.13 liquidity=21180569.37 spike=1.23
- NEDA.CA: score=6.72 buy_ready=False sector_rank=8 price=2.46 support=2.34 resistance=2.46 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=99445.5 spike=1.18
- NHPS.CA: score=3.6 buy_ready=False sector_rank=8 price=55.97 support=53.38 resistance=63.88 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=53.49 liquidity=1342608.39 spike=0.47
- NINH.CA: score=9.22 buy_ready=False sector_rank=8 price=13.16 support=13.03 resistance=16.2 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=26.44 liquidity=13726129.88 spike=1.98
- NIPH.CA: score=7.1 buy_ready=False sector_rank=18 price=219.99 support=215.0 resistance=322.43 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=17.01 liquidity=101697639.71 spike=1.33
- OBRI.CA: score=4.08 buy_ready=False sector_rank=8 price=20.94 support=20.22 resistance=24.8 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=49.0 liquidity=1818073.67 spike=0.28
- OCDI.CA: score=8.9 buy_ready=False sector_rank=17 price=23.0 support=22.16 resistance=26.1 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=45.22 liquidity=7129908.0 spike=0.28
- OCPH.CA: score=17.26 buy_ready=False sector_rank=8 price=181.41 support=170.0 resistance=203.88 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=41.72 liquidity=12127440.15 spike=6.42
- ODIN.CA: score=4.14 buy_ready=False sector_rank=8 price=1.89 support=1.84 resistance=2.25 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=36.73 liquidity=1876422.23 spike=0.43
- OFH.CA: score=12.26 buy_ready=False sector_rank=8 price=0.64 support=0.63 resistance=0.78 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=38.86 liquidity=12335743.89 spike=0.97
- OIH.CA: score=6.9 buy_ready=False sector_rank=15 price=1.48 support=1.46 resistance=1.64 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=26.92 liquidity=16757036.78 spike=0.61
- OLFI.CA: score=0.03 buy_ready=False sector_rank=6 price=18.97 support=18.8 resistance=20.8 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=22.12 liquidity=2192078.27 spike=0.68
- ORAS.CA: score=5.0 buy_ready=False sector_rank=5 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=13.77 buy_ready=False sector_rank=17 price=9.9 support=9.52 resistance=11.41 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=40.07 liquidity=33046406.63 spike=0.36
- ORWE.CA: score=4.28 buy_ready=False sector_rank=10 price=22.3 support=22.21 resistance=25.48 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=23.27 liquidity=7040020.56 spike=0.53
- PHAR.CA: score=11.44 buy_ready=False sector_rank=18 price=93.7 support=92.6 resistance=106.65 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=37.11 liquidity=12086268.91 spike=0.51
- PHDC.CA: score=11.77 buy_ready=False sector_rank=17 price=10.76 support=10.68 resistance=11.88 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=37.17 liquidity=40153049.81 spike=0.36
- PHTV.CA: score=6.36 buy_ready=False sector_rank=8 price=335.0 support=312.0 resistance=358.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=60.17 liquidity=97150.0 spike=0.1
- POUL.CA: score=9.84 buy_ready=False sector_rank=6 price=6.04 support=5.91 resistance=7.84 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=24.84 liquidity=31679999.12 spike=0.6
- PRCL.CA: score=11.98 buy_ready=False sector_rank=19 price=17.5 support=16.52 resistance=19.88 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=47.76 liquidity=17015985.0 spike=1.29
- PRDC.CA: score=5.59 buy_ready=False sector_rank=17 price=6.16 support=5.8 resistance=7.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=49.74 liquidity=3817653.75 spike=0.42
- PRMH.CA: score=-1.35 buy_ready=False sector_rank=8 price=1.88 support=1.83 resistance=2.42 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=1390604.04 spike=0.21
- RACC.CA: score=4.49 buy_ready=False sector_rank=8 price=7.61 support=6.96 resistance=8.4 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=44.63 liquidity=2230780.22 spike=0.44
- RAKT.CA: score=6.48 buy_ready=False sector_rank=8 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=48.58 liquidity=220393.35 spike=0.91
- RAYA.CA: score=11.4 buy_ready=False sector_rank=21 price=5.6 support=5.6 resistance=6.75 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=40.34 liquidity=25578385.96 spike=0.55
- RMDA.CA: score=11.36 buy_ready=False sector_rank=18 price=4.83 support=4.65 resistance=5.5 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=38.16 liquidity=9924741.8 spike=0.76
- ROTO.CA: score=3.05 buy_ready=False sector_rank=8 price=29.72 support=29.1 resistance=34.7 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=46.13 liquidity=793078.18 spike=0.21
- RREI.CA: score=10.21 buy_ready=False sector_rank=8 price=2.6 support=2.26 resistance=2.93 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=53.03 liquidity=5950024.38 spike=0.7
- RTVC.CA: score=7.09 buy_ready=False sector_rank=8 price=3.11 support=2.96 resistance=3.11 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=30761.01 spike=1.4
- RUBX.CA: score=22.26 buy_ready=False sector_rank=8 price=13.55 support=12.02 resistance=13.99 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=63.34 liquidity=130148131.23 spike=4.03
- SAUD.CA: score=21.42 buy_ready=False sector_rank=4 price=22.85 support=21.7 resistance=24.65 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=60.89 liquidity=22641951.13 spike=0.39
- SCEM.CA: score=7.4 buy_ready=False sector_rank=19 price=84.01 support=80.5 resistance=101.7 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=26.78 liquidity=37811809.83 spike=0.97
- SCFM.CA: score=-0.56 buy_ready=False sector_rank=8 price=179.2 support=173.03 resistance=224.9 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=24.42 liquidity=1938943.97 spike=1.12
- SCTS.CA: score=4.14 buy_ready=False sector_rank=11 price=479.86 support=445.25 resistance=563.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=58.18 liquidity=1940553.78 spike=0.29
- SDTI.CA: score=13.26 buy_ready=False sector_rank=8 price=85.0 support=80.22 resistance=97.96 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=51.38 liquidity=11329905.0 spike=0.43
- SEIG.CA: score=-1.91 buy_ready=False sector_rank=8 price=202.9 support=195.05 resistance=237.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=33.36 liquidity=832295.77 spike=0.39
- SIPC.CA: score=7.68 buy_ready=False sector_rank=8 price=4.22 support=4.01 resistance=5.34 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=32.12 liquidity=16133548.72 spike=1.21
- SKPC.CA: score=11.4 buy_ready=False sector_rank=20 price=14.4 support=13.85 resistance=15.55 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=42.5 liquidity=10817610.91 spike=0.31
- SMFR.CA: score=4.4 buy_ready=False sector_rank=8 price=207.05 support=201.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=44.46 liquidity=2140689.98 spike=0.26
- SNFC.CA: score=21.34 buy_ready=False sector_rank=8 price=12.22 support=11.0 resistance=12.4 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=81.33 liquidity=27657587.7 spike=3.04
- SPIN.CA: score=2.6 buy_ready=False sector_rank=10 price=14.25 support=13.79 resistance=16.1 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=43.92 liquidity=368747.25 spike=0.11
- SPMD.CA: score=7.02 buy_ready=False sector_rank=8 price=0.31 support=0.3 resistance=0.34 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=41.18 liquidity=2761478.6 spike=0.61
- SUGR.CA: score=13.14 buy_ready=False sector_rank=6 price=52.02 support=49.01 resistance=55.98 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=61.59 liquidity=4301273.74 spike=0.21
- SVCE.CA: score=10.81 buy_ready=False sector_rank=8 price=8.12 support=8.05 resistance=9.47 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=42.18 liquidity=8549255.56 spike=0.26
- SWDY.CA: score=19.4 buy_ready=False sector_rank=1 price=109.0 support=106.5 resistance=121.06 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=32.96 liquidity=5912769964.0 spike=18.27
- TALM.CA: score=5.48 buy_ready=False sector_rank=11 price=19.25 support=19.11 resistance=20.8 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=36.22 liquidity=2282087.5 spike=0.45
- TMGH.CA: score=11.77 buy_ready=False sector_rank=17 price=81.25 support=76.6 resistance=91.54 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=53.97 liquidity=143199793.75 spike=0.49
- TRTO.CA: score=10.26 buy_ready=False sector_rank=8 price=0.06 support=0.06 resistance=0.06 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=4496.88 spike=3.98
- UEGC.CA: score=12.26 buy_ready=False sector_rank=8 price=1.32 support=1.31 resistance=1.53 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=35.71 liquidity=12547223.54 spike=0.86
- UNIP.CA: score=3.83 buy_ready=False sector_rank=8 price=0.29 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=49.51 liquidity=1572084.24 spike=0.37
- UNIT.CA: score=3.04 buy_ready=False sector_rank=17 price=15.73 support=14.16 resistance=18.23 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=52.55 liquidity=270634.64 spike=0.08
- WCDF.CA: score=4.95 buy_ready=False sector_rank=8 price=484.33 support=466.66 resistance=529.97 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=41.36 liquidity=974956.26 spike=1.86
- WKOL.CA: score=5.47 buy_ready=False sector_rank=8 price=156.44 support=155.0 resistance=178.0 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=40.25 liquidity=1212253.58 spike=0.46
- ZEOT.CA: score=18.26 buy_ready=False sector_rank=8 price=12.9 support=11.0 resistance=13.98 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=52.13 liquidity=16137190.02 spike=0.79
- ZMID.CA: score=11.77 buy_ready=False sector_rank=17 price=6.05 support=5.9 resistance=7.07 source=Yahoo Finance as_of=2026-12-15T22:00:00+00:00 freshness=FRESH RSI=44.93 liquidity=73615531.12 spike=0.89

## Backtesting Lite
- ETEL.CA: 180d return=67.29%, max drawdown=-22.52%, MA20>MA50 days last20=10, as_of=2026-12-15T22:00:00+00:00
- RUBX.CA: 180d return=49.56%, max drawdown=-36.54%, MA20>MA50 days last20=0, as_of=2026-12-15T22:00:00+00:00
- SAUD.CA: 180d return=25.17%, max drawdown=-22.66%, MA20>MA50 days last20=12, as_of=2026-12-15T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- ETEL.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Telecom Egypt summary=Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- RUBX.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Rubex International for Plastic and Acrylic Manufacturing summary=Evidence rejected for RUBX.CA: source text did not clearly match RUBX.CA / Rubex International for Plastic and Acrylic Manufacturing.
- SAUD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Al Baraka Bank Egypt summary=Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- SNFC.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Sharkia National Company for Food Security summary=Evidence rejected for SNFC.CA: source text did not clearly match SNFC.CA / Sharkia National Company for Food Security.
- GIHD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Gharbia Islamic Housing Development Company summary=Evidence rejected for GIHD.CA: source text did not clearly match GIHD.CA / Gharbia Islamic Housing Development Company.
- MPCO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Mansoura Poultry summary=Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- ICID.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=International Co. For Investment & Development summary=Evidence rejected for ICID.CA: source text did not clearly match ICID.CA / International Co. For Investment & Development.
- SWDY.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Elsewedy Electric summary=Evidence rejected for SWDY.CA: source text did not clearly match SWDY.CA / Elsewedy Electric.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for ETEL.CA.
- No Yahoo or Mubasher evidence found for ETEL.CA.
- Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for RUBX.CA.
- No Yahoo or Mubasher evidence found for RUBX.CA.
- Evidence rejected for RUBX.CA: source text did not clearly match RUBX.CA / Rubex International for Plastic and Acrylic Manufacturing.
- Mubasher stock page returned no evidence titles for SAUD.CA.
- No Yahoo or Mubasher evidence found for SAUD.CA.
- Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- Mubasher stock page returned no evidence titles for SNFC.CA.
- No Yahoo or Mubasher evidence found for SNFC.CA.
- Evidence rejected for SNFC.CA: source text did not clearly match SNFC.CA / Sharkia National Company for Food Security.
- Mubasher stock page returned no evidence titles for GIHD.CA.
- No Yahoo or Mubasher evidence found for GIHD.CA.
- Evidence rejected for GIHD.CA: source text did not clearly match GIHD.CA / Gharbia Islamic Housing Development Company.
- Mubasher stock page returned no evidence titles for MPCO.CA.
- No Yahoo or Mubasher evidence found for MPCO.CA.
- Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- Mubasher stock page returned no evidence titles for ICID.CA.
- No Yahoo or Mubasher evidence found for ICID.CA.
- Evidence rejected for ICID.CA: source text did not clearly match ICID.CA / International Co. For Investment & Development.
- Mubasher stock page returned no evidence titles for SWDY.CA.
- No Yahoo or Mubasher evidence found for SWDY.CA.
- Evidence rejected for SWDY.CA: source text did not clearly match SWDY.CA / Elsewedy Electric.
