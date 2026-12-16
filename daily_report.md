# Telegram-First EGX Scanner Report

Scan phase: Open liquidity confirmation
Generated UTC: 2026-12-16T17:09:13.859672+00:00
Generated Cairo: 2026-12-16 19:09
Run timing: target 09:15 Cairo | generated Cairo 2026-12-16 19:09 | cron 15 6 * * 0-4
Trigger: scheduled cron=15 6 * * 0-4 mapped to open_confirm; Cairo now 2026-12-16 19:04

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
- EGX30 regime: BEARISH / above MA20 20.0% / above MA50 30.0%
- EGX70 regime: BEARISH / above MA20 10.0% / above MA50 10.0%
- Sector breadth: 9.52%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- COMI.CA: liquidity=375709775.27 spike=1.31 score=13.88
- CCAP.CA: liquidity=265430713.02 spike=0.81 score=15.24
- ETEL.CA: liquidity=212592274.32 spike=0.46 score=24.89
- TMGH.CA: liquidity=133115472.46 spike=0.45 score=19.38
- BIOC.CA: liquidity=119583200.54 spike=1.27 score=13.82

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- CFGH.CA: spike=7.59 liquidity=10011.5 outlook=WEAK_OR_RISKY score=0 buy_ready=False
- RTVC.CA: spike=4.39 liquidity=89627.09 outlook=WEAK_OR_RISKY score=10 buy_ready=False
- ICID.CA: spike=2.71 liquidity=8551737.94 outlook=CONSTRUCTIVE score=56 buy_ready=False
- RUBX.CA: spike=2.51 liquidity=67301759.79 outlook=CONSTRUCTIVE score=66 buy_ready=False
- MOIL.CA: spike=2.47 liquidity=349893.41 outlook=WEAK_OR_RISKY score=29 buy_ready=False

## Sector Leaderboard
- #1 Agriculture & Food Production: score=5.41 5d=2.0% 20d=4.81% aboveMA50=50.0%
- #2 Telecommunications: score=4.72 5d=0.8% 20d=-2.28% aboveMA50=100.0%
- #3 Fintech & Payments: score=1.03 5d=-1.62% 20d=-0.55% aboveMA50=50.0%
- #4 Banking & Financials: score=0.66 5d=-3.23% 20d=-2.88% aboveMA50=30.0%
- #5 Transportation & Logistics: score=0.65 5d=-3.06% 20d=-1.55% aboveMA50=50.0%
- #6 Food, Beverages & Tobacco: score=0.47 5d=-5.32% 20d=-4.15% aboveMA50=42.86%
- #7 Industrial Goods & Construction: score=0.0 5d=0.0% 20d=0.0% aboveMA50=0.0%
- #8 Energy & Petrochemicals: score=-0.84 5d=-4.99% 20d=-6.13% aboveMA50=33.33%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- ETEL.CA: BULLISH_WATCH score=84.72 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- SUGR.CA: BULLISH_WATCH score=76.47 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- SAUD.CA: BULLISH_WATCH score=73.66 liquidity=TRADEABLE sector=IMPROVING risk=momentum is extended
- EAST.CA: BULLISH_WATCH score=71.47 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- ETRS.CA: BULLISH_WATCH score=71 liquidity=TRADEABLE sector=LAGGING risk=liquidity is cooling; sector is not leading
- RUBX.CA: CONSTRUCTIVE score=66 liquidity=ACCUMULATION_SPIKE sector=LAGGING risk=below MA50; sector is not leading
- EFID.CA: CONSTRUCTIVE score=65.47 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- ARAB.CA: CONSTRUCTIVE score=65 liquidity=TRADEABLE sector=LAGGING risk=liquidity is cooling; sector is not leading
- FAIT.CA: CONSTRUCTIVE score=63.66 liquidity=TRADEABLE sector=IMPROVING risk=below MA20
- CSAG.CA: CONSTRUCTIVE score=58.65 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling; below MA20

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=3.81 buy_ready=False sector_rank=13 price=208.42 support=201.06 resistance=239.79 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=36.67 liquidity=1538348.01 spike=0.3
- ABUK.CA: score=8.66 buy_ready=False sector_rank=18 price=67.2 support=66.87 resistance=84.6 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=28.4 liquidity=45163370.75 spike=0.32
- ACAMD.CA: score=8.16 buy_ready=False sector_rank=13 price=1.7 support=1.67 resistance=2.02 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=33.96 liquidity=108913034.35 spike=1.44
- ACGC.CA: score=0.2 buy_ready=False sector_rank=15 price=13.32 support=12.74 resistance=14.1 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=30.41 liquidity=1950261.08 spike=0.24
- ADCI.CA: score=-2.11 buy_ready=False sector_rank=13 price=214.09 support=210.53 resistance=255.71 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=5.56 liquidity=618720.09 spike=0.52
- ADIB.CA: score=14.3 buy_ready=False sector_rank=4 price=45.5 support=44.5 resistance=48.85 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=47.17 liquidity=76655033.0 spike=1.52
- ADPC.CA: score=4.29 buy_ready=False sector_rank=13 price=2.76 support=2.71 resistance=3.13 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=2015324.39 spike=0.53
- AFDI.CA: score=4.24 buy_ready=False sector_rank=13 price=46.44 support=40.0 resistance=54.9 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=54.81 liquidity=963537.09 spike=0.1
- AFMC.CA: score=10.25 buy_ready=False sector_rank=13 price=123.98 support=116.0 resistance=146.37 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=44.52 liquidity=6975486.93 spike=0.56
- AJWA.CA: score=16.28 buy_ready=False sector_rank=13 price=308.18 support=246.01 resistance=327.7 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=70.46 liquidity=12145681.69 spike=0.2
- ALCN.CA: score=7.14 buy_ready=False sector_rank=5 price=29.61 support=28.03 resistance=32.8 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=38.81 liquidity=3877459.19 spike=0.49
- ALUM.CA: score=3.74 buy_ready=False sector_rank=13 price=18.38 support=17.93 resistance=22.5 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=49.7 liquidity=1465951.97 spike=0.51
- AMER.CA: score=13.38 buy_ready=False sector_rank=10 price=3.67 support=3.37 resistance=4.26 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=54.44 liquidity=74425014.2 spike=0.84
- AMES.CA: score=12.28 buy_ready=False sector_rank=13 price=33.19 support=31.25 resistance=43.9 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=36.17 liquidity=80233436.3 spike=0.56
- AMIA.CA: score=7.7 buy_ready=False sector_rank=13 price=14.83 support=14.5 resistance=17.28 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=4419265.83 spike=0.49
- AMOC.CA: score=8.66 buy_ready=False sector_rank=8 price=10.74 support=10.49 resistance=13.68 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=25.21 liquidity=57451813.72 spike=0.7
- APSW.CA: score=0.81 buy_ready=False sector_rank=13 price=7.37 support=7.21 resistance=7.68 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=24.0 liquidity=429339.34 spike=1.55
- ARAB.CA: score=18.38 buy_ready=False sector_rank=10 price=0.27 support=0.24 resistance=0.29 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=59.34 liquidity=53385814.09 spike=0.72
- ARCC.CA: score=8.76 buy_ready=False sector_rank=21 price=58.71 support=57.8 resistance=69.7 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=22.78 liquidity=64413734.21 spike=2.18
- AREH.CA: score=8.76 buy_ready=False sector_rank=13 price=1.02 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=52.27 liquidity=6481194.12 spike=0.34
- ASCM.CA: score=12.28 buy_ready=False sector_rank=13 price=47.8 support=42.51 resistance=61.9 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=56.21 liquidity=22040436.25 spike=0.78
- ASPI.CA: score=9.88 buy_ready=False sector_rank=13 price=0.3 support=0.29 resistance=0.34 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=47.56 liquidity=7600665.39 spike=0.29
- ATLC.CA: score=10.17 buy_ready=False sector_rank=12 price=4.95 support=4.85 resistance=5.8 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=46.01 liquidity=7890735.3 spike=0.75
- ATQA.CA: score=11.66 buy_ready=False sector_rank=18 price=9.2 support=9.0 resistance=10.7 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=36.76 liquidity=14624687.7 spike=0.37
- AXPH.CA: score=0.22 buy_ready=False sector_rank=13 price=1230.15 support=1200.0 resistance=1415.42 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=5.63 liquidity=1939946.59 spike=0.68
- BINV.CA: score=4.54 buy_ready=False sector_rank=16 price=49.87 support=48.85 resistance=54.98 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=35.26 liquidity=1291832.45 spike=0.49
- BIOC.CA: score=13.82 buy_ready=False sector_rank=13 price=330.48 support=301.5 resistance=424.18 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=35.83 liquidity=119583200.54 spike=1.27
- BTFH.CA: score=14.64 buy_ready=False sector_rank=12 price=2.07 support=2.02 resistance=2.36 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=36.84 liquidity=83813084.28 spike=1.18
- CAED.CA: score=2.67 buy_ready=False sector_rank=13 price=93.01 support=88.2 resistance=108.79 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=34.2 liquidity=4395280.66 spike=0.38
- CANA.CA: score=8.52 buy_ready=False sector_rank=4 price=30.82 support=30.2 resistance=33.98 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=31.55 liquidity=8258835.32 spike=0.56
- CCAP.CA: score=15.24 buy_ready=False sector_rank=16 price=5.63 support=5.24 resistance=6.3 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=50.3 liquidity=265430713.02 spike=0.81
- CCRS.CA: score=19.2 buy_ready=False sector_rank=13 price=2.35 support=1.85 resistance=2.61 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=68.04 liquidity=34605318.4 spike=1.46
- CEFM.CA: score=-1.03 buy_ready=False sector_rank=13 price=111.11 support=109.01 resistance=129.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=23.1 liquidity=631327.02 spike=1.03
- CERA.CA: score=8.48 buy_ready=False sector_rank=13 price=0.93 support=0.9 resistance=1.07 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=34.22 liquidity=24515289.56 spike=1.6
- CFGH.CA: score=2.29 buy_ready=False sector_rank=13 price=0.1 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=10011.5 spike=7.59
- CICH.CA: score=-2.24 buy_ready=False sector_rank=12 price=9.68 support=9.25 resistance=10.4 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=30.19 liquidity=476827.14 spike=0.22
- CIEB.CA: score=4.68 buy_ready=False sector_rank=4 price=22.89 support=22.3 resistance=24.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=53.05 liquidity=1418539.04 spike=0.17
- CIRA.CA: score=11.21 buy_ready=False sector_rank=11 price=36.51 support=36.01 resistance=39.19 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=45.52 liquidity=7909014.9 spike=0.83
- CLHO.CA: score=6.66 buy_ready=False sector_rank=20 price=12.42 support=11.77 resistance=14.97 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=24.28 liquidity=22017381.26 spike=1.02
- CNFN.CA: score=4.89 buy_ready=False sector_rank=12 price=3.72 support=3.62 resistance=4.16 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=46.32 liquidity=2606659.82 spike=0.78
- COMI.CA: score=13.88 buy_ready=False sector_rank=4 price=123.58 support=122.81 resistance=128.4 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=39.29 liquidity=375709775.27 spike=1.31
- COPR.CA: score=16.28 buy_ready=False sector_rank=13 price=0.44 support=0.36 resistance=0.54 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=54.9 liquidity=28213753.04 spike=0.62
- COSG.CA: score=1.38 buy_ready=False sector_rank=13 price=1.27 support=1.24 resistance=1.49 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=4105874.38 spike=0.23
- CPCI.CA: score=4.38 buy_ready=False sector_rank=13 price=434.13 support=431.2 resistance=580.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=4.81 liquidity=4481089.91 spike=1.81
- CSAG.CA: score=11.38 buy_ready=False sector_rank=5 price=34.96 support=32.6 resistance=37.69 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=50.18 liquidity=4123427.01 spike=0.42
- DAPH.CA: score=12.72 buy_ready=False sector_rank=13 price=77.44 support=75.05 resistance=94.5 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=41.64 liquidity=15293780.96 spike=1.22
- DEIN.CA: score=0.28 buy_ready=False sector_rank=13 price=8.66 support=8.3 resistance=12.42 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=0.0 spike=0.0
- DOMT.CA: score=-1.4 buy_ready=False sector_rank=6 price=23.3 support=22.77 resistance=25.99 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=30.61 liquidity=411268.29 spike=0.35
- DSCW.CA: score=7.63 buy_ready=False sector_rank=13 price=1.37 support=1.36 resistance=1.54 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=5352780.45 spike=0.67
- DTPP.CA: score=9.28 buy_ready=False sector_rank=13 price=50.89 support=49.2 resistance=62.5 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=26.24 liquidity=19734429.3 spike=0.94
- EALR.CA: score=2.85 buy_ready=False sector_rank=13 price=279.76 support=274.0 resistance=311.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=42.96 liquidity=578543.7 spike=0.19
- EASB.CA: score=5.99 buy_ready=False sector_rank=13 price=5.29 support=5.19 resistance=6.2 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=38.71 liquidity=1709077.32 spike=0.73
- EAST.CA: score=18.19 buy_ready=False sector_rank=6 price=34.0 support=31.6 resistance=36.09 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=59.27 liquidity=30933506.0 spike=0.09
- EBSC.CA: score=10.75 buy_ready=False sector_rank=13 price=1.6 support=1.4 resistance=1.88 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=63.64 liquidity=1478216.02 spike=0.3
- ECAP.CA: score=-1.5 buy_ready=False sector_rank=13 price=26.52 support=24.8 resistance=30.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=34.3 liquidity=1220079.14 spike=0.99
- EDFM.CA: score=-1.61 buy_ready=False sector_rank=13 price=349.48 support=312.0 resistance=374.75 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=32.99 liquidity=114279.96 spike=0.28
- EEII.CA: score=9.22 buy_ready=False sector_rank=13 price=1.94 support=1.88 resistance=2.14 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=45.16 liquidity=3944646.74 spike=0.48
- EFIC.CA: score=1.5 buy_ready=False sector_rank=18 price=144.25 support=140.01 resistance=170.9 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=29.24 liquidity=4838866.25 spike=0.6
- EFID.CA: score=18.19 buy_ready=False sector_rank=6 price=21.39 support=19.35 resistance=22.03 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=57.45 liquidity=20934542.13 spike=0.53
- EFIH.CA: score=18.41 buy_ready=False sector_rank=3 price=23.9 support=23.01 resistance=26.18 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=37.83 liquidity=12315144.0 spike=0.28
- EGAL.CA: score=9.0 buy_ready=False sector_rank=18 price=271.15 support=265.01 resistance=310.07 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=25.74 liquidity=78581166.28 spike=2.17
- EGAS.CA: score=0.54 buy_ready=False sector_rank=8 price=46.1 support=45.08 resistance=52.88 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=33.77 liquidity=2880097.4 spike=0.92
- EGBE.CA: score=4.29 buy_ready=False sector_rank=4 price=0.49 support=0.48 resistance=0.5 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=43.14 liquidity=21784.95 spike=0.38
- EGCH.CA: score=11.66 buy_ready=False sector_rank=18 price=9.51 support=9.1 resistance=10.62 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=46.54 liquidity=19370234.75 spike=0.99
- EGSA.CA: score=5.89 buy_ready=False sector_rank=2 price=8.92 support=8.9 resistance=9.12 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=89.2 spike=0.01
- EGTS.CA: score=12.38 buy_ready=False sector_rank=10 price=11.61 support=11.21 resistance=14.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=45.98 liquidity=15598707.92 spike=0.85
- EHDR.CA: score=13.75 buy_ready=False sector_rank=13 price=1.93 support=1.85 resistance=2.2 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=42.59 liquidity=9938943.89 spike=1.77
- ELEC.CA: score=11.66 buy_ready=False sector_rank=19 price=1.47 support=1.46 resistance=1.69 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=40.63 liquidity=11983504.91 spike=0.96
- ELKA.CA: score=8.88 buy_ready=False sector_rank=13 price=1.34 support=1.3 resistance=1.55 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=43.24 liquidity=6604119.14 spike=0.61
- ELNA.CA: score=8.28 buy_ready=False sector_rank=13 price=41.28 support=39.22 resistance=41.28 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ELSH.CA: score=6.28 buy_ready=False sector_rank=13 price=9.79 support=9.6 resistance=11.4 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=37.92 liquidity=3999547.84 spike=0.34
- ELWA.CA: score=-2.58 buy_ready=False sector_rank=13 price=0.93 support=0.91 resistance=1.26 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=21.43 liquidity=140695.05 spike=0.16
- EMFD.CA: score=13.38 buy_ready=False sector_rank=10 price=12.01 support=11.5 resistance=13.09 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=49.55 liquidity=28017937.37 spike=0.6
- ENGC.CA: score=0.84 buy_ready=False sector_rank=13 price=33.41 support=32.2 resistance=40.95 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=24.97 liquidity=3565815.87 spike=0.45
- EOSB.CA: score=8.29 buy_ready=False sector_rank=13 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=15090.53 spike=0.29
- EPCO.CA: score=7.74 buy_ready=False sector_rank=13 price=8.22 support=8.03 resistance=9.24 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=48.46 liquidity=3443982.83 spike=1.01
- EPPK.CA: score=6.28 buy_ready=False sector_rank=13 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=24.89 buy_ready=False sector_rank=2 price=136.9 support=129.03 resistance=143.5 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=46.32 liquidity=212592274.32 spike=0.46
- ETRS.CA: score=18.28 buy_ready=False sector_rank=13 price=11.14 support=10.61 resistance=11.75 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=49.77 liquidity=13947603.49 spike=0.73
- EXPA.CA: score=2.75 buy_ready=False sector_rank=4 price=13.0 support=12.7 resistance=14.69 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=13.4 liquidity=4484688.0 spike=0.33
- FAIT.CA: score=10.02 buy_ready=False sector_rank=4 price=47.15 support=43.28 resistance=50.93 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=57.18 liquidity=2757614.99 spike=0.82
- FAITA.CA: score=10.34 buy_ready=False sector_rank=4 price=1.02 support=1.0 resistance=1.03 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=71.74 liquidity=53927.4 spike=1.51
- FERC.CA: score=-0.81 buy_ready=False sector_rank=18 price=57.09 support=56.25 resistance=68.39 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=30.14 liquidity=2531028.07 spike=0.51
- FWRY.CA: score=12.42 buy_ready=False sector_rank=3 price=17.45 support=16.65 resistance=18.94 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=52.33 liquidity=8011906.1 spike=0.1
- GBCO.CA: score=7.63 buy_ready=False sector_rank=9 price=18.73 support=18.68 resistance=22.87 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=18.74 liquidity=56697057.17 spike=0.99
- GDWA.CA: score=5.21 buy_ready=False sector_rank=13 price=0.49 support=0.45 resistance=0.56 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=44.09 liquidity=2937505.01 spike=0.53
- GGCC.CA: score=8.65 buy_ready=False sector_rank=13 price=0.49 support=0.47 resistance=0.56 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=35.92 liquidity=4370904.19 spike=0.46
- GIHD.CA: score=20.28 buy_ready=False sector_rank=13 price=52.4 support=45.17 resistance=55.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=62.54 liquidity=11027161.12 spike=0.7
- GMCI.CA: score=-2.53 buy_ready=False sector_rank=13 price=1.49 support=1.42 resistance=1.75 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=20.0 liquidity=198217.68 spike=0.97
- GRCA.CA: score=-1.05 buy_ready=False sector_rank=13 price=29.39 support=28.01 resistance=35.99 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=25.7 liquidity=1670586.35 spike=0.19
- GSSC.CA: score=4.81 buy_ready=False sector_rank=13 price=220.91 support=215.4 resistance=268.5 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=41.66 liquidity=531509.47 spike=0.49
- GTWL.CA: score=7.28 buy_ready=False sector_rank=13 price=43.55 support=37.25 resistance=142.9 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=14.47 liquidity=39989090.0 spike=0.32
- HDBK.CA: score=8.26 buy_ready=False sector_rank=4 price=93.92 support=92.6 resistance=108.96 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=34.09 liquidity=14075790.13 spike=0.3
- HELI.CA: score=12.38 buy_ready=False sector_rank=10 price=6.17 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=48.1 liquidity=46188096.12 spike=0.96
- HRHO.CA: score=15.28 buy_ready=False sector_rank=12 price=25.24 support=23.84 resistance=27.75 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=41.78 liquidity=80627866.79 spike=0.46
- ICID.CA: score=19.25 buy_ready=False sector_rank=13 price=19.2 support=16.01 resistance=19.27 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=81.91 liquidity=8551737.94 spike=2.71
- IDRE.CA: score=3.11 buy_ready=False sector_rank=13 price=38.17 support=37.41 resistance=43.99 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=49.61 liquidity=829548.57 spike=0.24
- IFAP.CA: score=12.74 buy_ready=False sector_rank=1 price=15.77 support=15.39 resistance=17.1 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=48.92 liquidity=2579120.49 spike=0.39
- INFI.CA: score=16.28 buy_ready=False sector_rank=13 price=131.6 support=123.13 resistance=176.99 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=35.32 liquidity=14745649.08 spike=0.22
- IRON.CA: score=5.3 buy_ready=False sector_rank=18 price=23.48 support=23.2 resistance=26.52 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=47.21 liquidity=3641912.29 spike=0.56
- ISMA.CA: score=5.77 buy_ready=False sector_rank=13 price=19.5 support=18.1 resistance=22.2 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=53.84 liquidity=3497520.0 spike=0.58
- ISMQ.CA: score=10.96 buy_ready=False sector_rank=18 price=6.41 support=6.31 resistance=7.2 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=48.95 liquidity=9019215.93 spike=1.14
- ISPH.CA: score=11.62 buy_ready=False sector_rank=20 price=9.4 support=9.04 resistance=10.51 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=37.55 liquidity=25943980.15 spike=0.74
- JUFO.CA: score=9.21 buy_ready=False sector_rank=6 price=20.3 support=20.0 resistance=23.65 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=29.33 liquidity=25763094.43 spike=1.51
- KABO.CA: score=4.87 buy_ready=False sector_rank=15 price=7.04 support=6.66 resistance=8.22 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=35.63 liquidity=2617422.71 spike=0.1
- KWIN.CA: score=4.5 buy_ready=False sector_rank=13 price=63.74 support=62.02 resistance=74.9 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=40.36 liquidity=2222103.94 spike=0.58
- KZPC.CA: score=8.52 buy_ready=False sector_rank=13 price=9.33 support=8.92 resistance=12.6 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=39.12 liquidity=6239325.49 spike=0.5
- LCSW.CA: score=8.18 buy_ready=False sector_rank=21 price=31.3 support=30.15 resistance=44.38 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=19.26 liquidity=29132317.79 spike=1.39
- LUTS.CA: score=7.28 buy_ready=False sector_rank=13 price=0.54 support=0.52 resistance=0.74 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=31.0 liquidity=30661119.75 spike=0.6
- MAAL.CA: score=16.28 buy_ready=False sector_rank=13 price=6.12 support=5.66 resistance=6.64 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=58.82 liquidity=24643348.46 spike=0.83
- MASR.CA: score=12.86 buy_ready=False sector_rank=13 price=6.12 support=5.91 resistance=6.8 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=45.99 liquidity=27876220.04 spike=1.29
- MBSC.CA: score=7.4 buy_ready=False sector_rank=21 price=305.29 support=295.55 resistance=365.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=32.5 liquidity=10510219.12 spike=0.39
- MCQE.CA: score=6.4 buy_ready=False sector_rank=21 price=164.97 support=160.03 resistance=183.4 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=34.77 liquidity=13649122.99 spike=0.65
- MCRO.CA: score=7.28 buy_ready=False sector_rank=13 price=1.19 support=1.16 resistance=1.4 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=28.0 liquidity=24395293.91 spike=0.88
- MENA.CA: score=-0.31 buy_ready=False sector_rank=10 price=5.89 support=5.8 resistance=7.5 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=24.43 liquidity=2309516.07 spike=0.29
- MEPA.CA: score=4.96 buy_ready=False sector_rank=13 price=1.23 support=1.21 resistance=1.42 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=42.11 liquidity=2683778.86 spike=0.51
- MFPC.CA: score=11.66 buy_ready=False sector_rank=18 price=35.21 support=34.65 resistance=45.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=42.25 liquidity=65148286.69 spike=0.38
- MFSC.CA: score=2.6 buy_ready=False sector_rank=13 price=32.84 support=31.9 resistance=38.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=38.21 liquidity=320157.16 spike=0.32
- MHOT.CA: score=5.43 buy_ready=False sector_rank=17 price=15.0 support=14.22 resistance=16.99 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=52.19 liquidity=3211830.0 spike=0.66
- MICH.CA: score=8.28 buy_ready=False sector_rank=13 price=41.07 support=39.5 resistance=48.5 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=31.18 liquidity=11589214.65 spike=0.9
- MILS.CA: score=3.86 buy_ready=False sector_rank=13 price=124.36 support=120.0 resistance=146.9 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=40.8 liquidity=1587206.69 spike=0.41
- MIPH.CA: score=-2.28 buy_ready=False sector_rank=20 price=767.53 support=730.02 resistance=800.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=33.5 liquidity=101313.96 spike=0.22
- MOED.CA: score=8.09 buy_ready=False sector_rank=13 price=0.46 support=0.44 resistance=0.53 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=46.2 liquidity=5813660.61 spike=0.62
- MOIL.CA: score=9.95 buy_ready=False sector_rank=8 price=0.68 support=0.65 resistance=0.69 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=56.76 liquidity=349893.41 spike=2.47
- MOIN.CA: score=-0.94 buy_ready=False sector_rank=13 price=26.51 support=26.31 resistance=33.88 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=33.01 liquidity=1782267.32 spike=0.39
- MOSC.CA: score=2.03 buy_ready=False sector_rank=13 price=276.36 support=250.1 resistance=309.1 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=29.41 liquidity=751975.52 spike=0.09
- MPCI.CA: score=8.28 buy_ready=False sector_rank=13 price=289.22 support=280.01 resistance=342.14 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=33.05 liquidity=68913317.35 spike=0.93
- MPCO.CA: score=21.16 buy_ready=False sector_rank=1 price=2.21 support=1.83 resistance=2.28 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=88.37 liquidity=45184381.19 spike=0.48
- MPRC.CA: score=7.28 buy_ready=False sector_rank=13 price=30.49 support=29.01 resistance=40.8 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=31.08 liquidity=11093512.01 spike=0.74
- MTIE.CA: score=16.63 buy_ready=False sector_rank=9 price=6.7 support=6.15 resistance=7.17 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=48.18 liquidity=14030054.2 spike=0.34
- NAHO.CA: score=-2.72 buy_ready=False sector_rank=13 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=30.0 liquidity=3347.22 spike=0.35
- NCCW.CA: score=14.27 buy_ready=False sector_rank=13 price=5.29 support=5.07 resistance=5.83 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=54.0 liquidity=9998941.04 spike=0.6
- NEDA.CA: score=6.31 buy_ready=False sector_rank=13 price=2.46 support=2.34 resistance=2.46 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=35793.0 spike=0.4
- NHPS.CA: score=5.32 buy_ready=False sector_rank=13 price=56.28 support=53.38 resistance=63.88 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=51.75 liquidity=1043543.74 spike=0.36
- NINH.CA: score=7.49 buy_ready=False sector_rank=13 price=13.46 support=13.03 resistance=16.2 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=27.97 liquidity=9318331.11 spike=1.45
- NIPH.CA: score=7.62 buy_ready=False sector_rank=20 price=224.0 support=215.0 resistance=322.43 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=17.63 liquidity=56144032.0 spike=0.69
- OBRI.CA: score=7.61 buy_ready=False sector_rank=13 price=21.55 support=20.22 resistance=24.8 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=50.57 liquidity=5333344.66 spike=0.8
- OCDI.CA: score=12.38 buy_ready=False sector_rank=10 price=22.8 support=22.16 resistance=26.1 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=43.42 liquidity=24510295.58 spike=0.93
- OCPH.CA: score=-1.99 buy_ready=False sector_rank=13 price=171.35 support=170.0 resistance=203.89 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=23.85 liquidity=730807.78 spike=0.5
- ODIN.CA: score=11.92 buy_ready=False sector_rank=13 price=1.9 support=1.84 resistance=2.25 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=36.73 liquidity=8047919.2 spike=1.8
- OFH.CA: score=13.38 buy_ready=False sector_rank=13 price=0.67 support=0.66 resistance=0.78 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=42.79 liquidity=19567883.81 spike=1.55
- OIH.CA: score=12.24 buy_ready=False sector_rank=16 price=1.5 support=1.46 resistance=1.68 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=39.29 liquidity=24721395.0 spike=0.83
- OLFI.CA: score=0.03 buy_ready=False sector_rank=6 price=18.94 support=18.8 resistance=20.8 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=19.75 liquidity=1843013.57 spike=0.57
- ORAS.CA: score=5.0 buy_ready=False sector_rank=7 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=14.38 buy_ready=False sector_rank=10 price=10.15 support=9.52 resistance=11.41 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=45.56 liquidity=63282710.12 spike=0.68
- ORWE.CA: score=7.25 buy_ready=False sector_rank=15 price=22.31 support=22.21 resistance=25.48 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=23.34 liquidity=11714646.07 spike=0.88
- PHAR.CA: score=11.62 buy_ready=False sector_rank=20 price=95.0 support=92.6 resistance=108.9 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=38.81 liquidity=16702805.0 spike=0.61
- PHDC.CA: score=14.38 buy_ready=False sector_rank=10 price=11.0 support=10.68 resistance=11.88 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=41.38 liquidity=91013307.0 spike=0.81
- PHTV.CA: score=10.39 buy_ready=False sector_rank=13 price=335.0 support=312.0 resistance=358.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=114235.0 spike=0.12
- POUL.CA: score=10.19 buy_ready=False sector_rank=6 price=6.14 support=5.91 resistance=7.86 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=31.21 liquidity=53606988.03 spike=0.98
- PRCL.CA: score=10.27 buy_ready=False sector_rank=21 price=17.13 support=16.52 resistance=19.88 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=44.19 liquidity=8867566.76 spike=0.67
- PRDC.CA: score=6.88 buy_ready=False sector_rank=10 price=6.18 support=5.8 resistance=7.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=52.79 liquidity=4492625.04 spike=0.48
- PRMH.CA: score=-0.85 buy_ready=False sector_rank=13 price=1.87 support=1.83 resistance=2.44 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=28.57 liquidity=1876105.55 spike=0.25
- RACC.CA: score=4.0 buy_ready=False sector_rank=13 price=7.8 support=6.96 resistance=8.4 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=57.75 liquidity=1720508.44 spike=0.33
- RAKT.CA: score=6.29 buy_ready=False sector_rank=13 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=48.58 liquidity=16762.5 spike=0.07
- RAYA.CA: score=12.45 buy_ready=False sector_rank=14 price=5.76 support=5.6 resistance=6.75 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=50979475.31 spike=1.1
- RMDA.CA: score=8.52 buy_ready=False sector_rank=20 price=4.75 support=4.65 resistance=5.5 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=29.17 liquidity=26171431.25 spike=1.95
- ROTO.CA: score=4.21 buy_ready=False sector_rank=13 price=29.98 support=29.1 resistance=34.7 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=48.94 liquidity=1938266.93 spike=0.47
- RREI.CA: score=17.72 buy_ready=False sector_rank=13 price=2.71 support=2.26 resistance=2.93 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=64.29 liquidity=14585561.67 spike=1.72
- RTVC.CA: score=11.37 buy_ready=False sector_rank=13 price=3.11 support=2.96 resistance=3.11 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=89627.09 spike=4.39
- RUBX.CA: score=20.3 buy_ready=False sector_rank=13 price=13.03 support=12.02 resistance=13.94 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=57.92 liquidity=67301759.79 spike=2.51
- SAUD.CA: score=21.26 buy_ready=False sector_rank=4 price=23.29 support=21.7 resistance=24.65 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=64.26 liquidity=54593532.19 spike=0.95
- SCEM.CA: score=7.72 buy_ready=False sector_rank=21 price=84.0 support=80.5 resistance=101.7 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=25.81 liquidity=44505720.0 spike=1.16
- SCFM.CA: score=-2.19 buy_ready=False sector_rank=13 price=177.2 support=173.03 resistance=226.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=21.04 liquidity=536738.79 spike=0.31
- SCTS.CA: score=6.37 buy_ready=False sector_rank=11 price=482.21 support=445.25 resistance=563.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=56.88 liquidity=2063376.55 spike=0.31
- SDTI.CA: score=13.28 buy_ready=False sector_rank=13 price=84.93 support=80.22 resistance=97.96 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=52.0 liquidity=16647384.15 spike=0.63
- SEIG.CA: score=-1.11 buy_ready=False sector_rank=13 price=199.1 support=195.05 resistance=238.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=27.02 liquidity=1610519.95 spike=0.71
- SIPC.CA: score=13.56 buy_ready=False sector_rank=13 price=4.36 support=4.01 resistance=5.34 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=38.28 liquidity=15500515.51 spike=1.14
- SKPC.CA: score=13.66 buy_ready=False sector_rank=18 price=14.55 support=13.85 resistance=15.55 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=44.5 liquidity=16001362.71 spike=0.45
- SMFR.CA: score=10.24 buy_ready=False sector_rank=13 price=210.78 support=201.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=45.91 liquidity=4960074.93 spike=0.59
- SNFC.CA: score=12.31 buy_ready=False sector_rank=13 price=11.84 support=11.0 resistance=12.18 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=73.04 liquidity=4030087.41 spike=0.5
- SPIN.CA: score=3.52 buy_ready=False sector_rank=15 price=14.03 support=13.79 resistance=16.1 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=36.09 liquidity=1276575.65 spike=0.37
- SPMD.CA: score=8.45 buy_ready=False sector_rank=13 price=0.31 support=0.3 resistance=0.34 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=42.42 liquidity=4173197.01 spike=0.89
- SUGR.CA: score=21.19 buy_ready=False sector_rank=6 price=52.07 support=49.01 resistance=55.98 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=61.59 liquidity=13362567.81 spike=0.66
- SVCE.CA: score=11.25 buy_ready=False sector_rank=13 price=8.29 support=8.05 resistance=9.47 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=45.64 liquidity=8970857.66 spike=0.25
- SWDY.CA: score=7.66 buy_ready=False sector_rank=19 price=107.3 support=106.5 resistance=121.06 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=26.71 liquidity=28542873.81 spike=0.98
- TALM.CA: score=1.4 buy_ready=False sector_rank=11 price=19.3 support=19.11 resistance=20.8 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=34.59 liquidity=3097514.78 spike=0.6
- TMGH.CA: score=19.38 buy_ready=False sector_rank=10 price=84.62 support=76.6 resistance=91.54 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=62.74 liquidity=133115472.46 spike=0.45
- TRTO.CA: score=5.76 buy_ready=False sector_rank=13 price=0.06 support=0.06 resistance=0.06 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=1200.0 spike=1.24
- UEFM.CA: score=-2.52 buy_ready=False sector_rank=13 price=459.83 support=450.01 resistance=516.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=6.1 liquidity=203704.68 spike=0.35
- UEGC.CA: score=12.58 buy_ready=False sector_rank=13 price=1.35 support=1.31 resistance=1.54 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=17379723.46 spike=1.15
- UNIP.CA: score=4.24 buy_ready=False sector_rank=13 price=0.29 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=50.96 liquidity=1962696.08 spike=0.46
- UNIT.CA: score=3.77 buy_ready=False sector_rank=10 price=15.73 support=14.16 resistance=18.23 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=52.42 liquidity=384472.65 spike=0.1
- WCDF.CA: score=-2.54 buy_ready=False sector_rank=13 price=482.16 support=466.66 resistance=529.97 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=33.75 liquidity=187560.24 spike=0.37
- WKOL.CA: score=5.1 buy_ready=False sector_rank=13 price=155.27 support=155.0 resistance=178.0 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=35.19 liquidity=828054.93 spike=0.29
- ZEOT.CA: score=14.1 buy_ready=False sector_rank=13 price=12.78 support=10.77 resistance=13.98 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=42.36 liquidity=7827046.94 spike=0.4
- ZMID.CA: score=12.38 buy_ready=False sector_rank=10 price=6.3 support=5.9 resistance=7.07 source=Yahoo Finance as_of=2026-12-14T22:00:00+00:00 freshness=FRESH RSI=54.75 liquidity=76075286.9 spike=0.94

## Backtesting Lite
- ETEL.CA: 180d return=68.38%, max drawdown=-22.52%, MA20>MA50 days last20=9, as_of=2026-12-14T22:00:00+00:00
- SAUD.CA: 180d return=29.8%, max drawdown=-22.66%, MA20>MA50 days last20=11, as_of=2026-12-14T22:00:00+00:00
- SUGR.CA: 180d return=15.08%, max drawdown=-22.61%, MA20>MA50 days last20=8, as_of=2026-12-14T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- ETEL.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Telecom Egypt summary=Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- SAUD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Al Baraka Bank Egypt summary=Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- SUGR.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Delta Sugar summary=Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- MPCO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Mansoura Poultry summary=Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- RUBX.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Rubex International for Plastic and Acrylic Manufacturing summary=Evidence rejected for RUBX.CA: source text did not clearly match RUBX.CA / Rubex International for Plastic and Acrylic Manufacturing.
- GIHD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Gharbia Islamic Housing Development Company summary=Evidence rejected for GIHD.CA: source text did not clearly match GIHD.CA / Gharbia Islamic Housing Development Company.
- TMGH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Talaat Moustafa Group Holding summary=Evidence rejected for TMGH.CA: source text did not clearly match TMGH.CA / Talaat Moustafa Group Holding.
- ICID.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=International Co. For Investment & Development summary=Evidence rejected for ICID.CA: source text did not clearly match ICID.CA / International Co. For Investment & Development.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for ETEL.CA.
- No Yahoo or Mubasher evidence found for ETEL.CA.
- Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for SAUD.CA.
- No Yahoo or Mubasher evidence found for SAUD.CA.
- Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- Mubasher stock page returned no evidence titles for SUGR.CA.
- No Yahoo or Mubasher evidence found for SUGR.CA.
- Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- Mubasher stock page returned no evidence titles for MPCO.CA.
- No Yahoo or Mubasher evidence found for MPCO.CA.
- Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- Mubasher stock page returned no evidence titles for RUBX.CA.
- No Yahoo or Mubasher evidence found for RUBX.CA.
- Evidence rejected for RUBX.CA: source text did not clearly match RUBX.CA / Rubex International for Plastic and Acrylic Manufacturing.
- Mubasher stock page returned no evidence titles for GIHD.CA.
- No Yahoo or Mubasher evidence found for GIHD.CA.
- Evidence rejected for GIHD.CA: source text did not clearly match GIHD.CA / Gharbia Islamic Housing Development Company.
- Mubasher stock page returned no evidence titles for TMGH.CA.
- No Yahoo or Mubasher evidence found for TMGH.CA.
- Evidence rejected for TMGH.CA: source text did not clearly match TMGH.CA / Talaat Moustafa Group Holding.
- Mubasher stock page returned no evidence titles for ICID.CA.
- No Yahoo or Mubasher evidence found for ICID.CA.
- Evidence rejected for ICID.CA: source text did not clearly match ICID.CA / International Co. For Investment & Development.
