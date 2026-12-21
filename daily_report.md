# Telegram-First EGX Scanner Report

Scan phase: Pre-market risk check
Generated UTC: 2026-12-21T13:33:53.120751+00:00
Generated Cairo: 2026-12-21 15:33
Run timing: target 08:45 Cairo | generated Cairo 2026-12-21 15:33 | cron 45 5 * * 0-4
Trigger: scheduled cron=45 5 * * 0-4 mapped to pre_market; Cairo now 2026-12-21 15:30

## Control Center
- Action tickets: 0 prioritized signal(s)
- BUY-ready candidates: 0
- Data quality issues: 4
- Tradeable price/liquidity tickers: 186/186
- Top sector: Fintech & Payments

## Market Context
- Market trend: Unavailable
- Source: Market context unavailable
- As of: None
- Freshness: MISSING
- EGX30 regime: BEARISH / above MA20 30.0% / above MA50 40.0%
- EGX70 regime: BEARISH / above MA20 10.26% / above MA50 12.82%
- Sector breadth: 9.52%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- CCAP.CA: liquidity=197423406.52 spike=0.61 score=15.35
- ETEL.CA: liquidity=143997563.62 spike=0.31 score=25.32
- TMGH.CA: liquidity=136524690.0 spike=0.46 score=18.76
- ACAMD.CA: liquidity=128668822.88 spike=1.54 score=9.66
- CANA.CA: liquidity=118283643.6 spike=6.2 score=16.08

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- DEIN.CA: spike=18.62 liquidity=19017.36 outlook=WEAK_OR_RISKY score=16.45 buy_ready=False
- CANA.CA: spike=6.2 liquidity=118283643.6 outlook=WEAK_OR_RISKY score=24.7 buy_ready=False
- ETRS.CA: spike=5.53 liquidity=113956725.53 outlook=BULLISH_WATCH score=82.45 buy_ready=False
- KWIN.CA: spike=4.65 liquidity=18348037.05 outlook=BULLISH_WATCH score=83.45 buy_ready=False
- EGTS.CA: spike=4.31 liquidity=85138642.47 outlook=WEAK_OR_RISKY score=29.9 buy_ready=False

## Sector Leaderboard
- #1 Fintech & Payments: score=6.41 5d=2.27% 20d=3.04% aboveMA50=100.0%
- #2 Telecommunications: score=5.81 5d=4.84% 20d=2.66% aboveMA50=50.0%
- #3 Agriculture & Food Production: score=3.65 5d=-4.08% 20d=7.87% aboveMA50=50.0%
- #4 Banking & Financials: score=2.7 5d=-1.44% 20d=0.32% aboveMA50=50.0%
- #5 Industrial Goods & Cables: score=1.95 5d=1.97% 20d=0.17% aboveMA50=0.0%
- #6 Real Estate: score=1.9 5d=-0.96% 20d=1.75% aboveMA50=15.38%
- #7 General / Verified EGX Expansion: score=1.45 5d=-1.73% 20d=-0.47% aboveMA50=22.55%
- #8 Food, Beverages & Tobacco: score=1.04 5d=-2.63% 20d=-4.01% aboveMA50=42.86%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- GRCA.CA: BULLISH_WATCH score=89.45 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- KWIN.CA: BULLISH_WATCH score=83.45 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- ETRS.CA: BULLISH_WATCH score=82.45 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=close to resistance
- ELSH.CA: BULLISH_WATCH score=82.45 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- FWRY.CA: BULLISH_WATCH score=81.41 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- SAUD.CA: BULLISH_WATCH score=78.7 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- ZEOT.CA: BULLISH_WATCH score=77.45 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- PRMH.CA: BULLISH_WATCH score=77.45 liquidity=TRADEABLE sector=IMPROVING risk=No major short-term scanner risk flags.
- ARAB.CA: BULLISH_WATCH score=76.9 liquidity=TRADEABLE sector=IMPROVING risk=No major short-term scanner risk flags.
- INFI.CA: BULLISH_WATCH score=76.45 liquidity=TRADEABLE sector=IMPROVING risk=No major short-term scanner risk flags.

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARCC.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=3.36 buy_ready=False sector_rank=7 price=212.3 support=200.06 resistance=238.9 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=33.56 liquidity=4781208.37 spike=0.96
- ABUK.CA: score=14.38 buy_ready=False sector_rank=19 price=69.59 support=66.87 resistance=84.6 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=42.25 liquidity=20731903.76 spike=0.14
- ACAMD.CA: score=9.66 buy_ready=False sector_rank=7 price=1.64 support=1.59 resistance=2.02 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=23.73 liquidity=128668822.88 spike=1.54
- ACGC.CA: score=6.9 buy_ready=False sector_rank=11 price=13.25 support=12.81 resistance=14.1 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=39.23 liquidity=2813783.25 spike=0.36
- ADCI.CA: score=-0.66 buy_ready=False sector_rank=7 price=208.99 support=207.0 resistance=254.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=9.57 liquidity=760514.63 spike=0.55
- ADIB.CA: score=14.08 buy_ready=False sector_rank=4 price=46.0 support=44.26 resistance=48.85 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=35.35 liquidity=18409154.0 spike=0.37
- ADPC.CA: score=0.15 buy_ready=False sector_rank=7 price=2.8 support=2.65 resistance=3.13 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=1574985.97 spike=0.44
- AFDI.CA: score=9.27 buy_ready=False sector_rank=7 price=47.3 support=41.45 resistance=54.9 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=39.66 liquidity=1688941.07 spike=0.18
- AFMC.CA: score=11.9 buy_ready=False sector_rank=7 price=123.38 support=116.0 resistance=142.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=31.44 liquidity=25672663.07 spike=2.16
- AJWA.CA: score=19.58 buy_ready=False sector_rank=7 price=306.72 support=249.99 resistance=327.7 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=45.78 liquidity=33266237.89 spike=0.7
- ALCN.CA: score=0.46 buy_ready=False sector_rank=15 price=29.24 support=27.98 resistance=32.3 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=30.09 liquidity=2581862.74 spike=0.34
- ALUM.CA: score=4.22 buy_ready=False sector_rank=7 price=18.55 support=18.01 resistance=22.5 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=42.49 liquidity=638528.07 spike=0.24
- AMER.CA: score=13.76 buy_ready=False sector_rank=6 price=3.55 support=3.37 resistance=4.26 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=44.77 liquidity=47370748.51 spike=0.56
- AMES.CA: score=8.58 buy_ready=False sector_rank=7 price=33.85 support=31.25 resistance=41.6 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=25.64 liquidity=82375325.29 spike=0.86
- AMIA.CA: score=0.97 buy_ready=False sector_rank=7 price=14.52 support=14.25 resistance=16.56 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=26.1 liquidity=1394791.24 spike=0.17
- AMOC.CA: score=9.19 buy_ready=False sector_rank=9 price=10.72 support=10.48 resistance=12.77 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=25.1 liquidity=17435522.99 spike=0.24
- APSW.CA: score=0.58 buy_ready=False sector_rank=7 price=7.33 support=7.21 resistance=7.6 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=30.0 liquidity=4867.12 spike=0.02
- ARAB.CA: score=21.8 buy_ready=False sector_rank=6 price=0.28 support=0.24 resistance=0.29 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=43.9 liquidity=82339565.0 spike=1.02
- AREH.CA: score=6.36 buy_ready=False sector_rank=7 price=1.03 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=20.0 liquidity=7778778.14 spike=0.41
- ASCM.CA: score=8.31 buy_ready=False sector_rank=7 price=46.6 support=42.62 resistance=61.9 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=28.37 liquidity=9730266.08 spike=0.31
- ASPI.CA: score=6.71 buy_ready=False sector_rank=7 price=0.31 support=0.29 resistance=0.34 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=32.84 liquidity=8132437.75 spike=0.33
- ATLC.CA: score=9.35 buy_ready=False sector_rank=10 price=5.0 support=4.75 resistance=5.73 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=38.24 liquidity=6158980.0 spike=0.6
- ATQA.CA: score=11.3 buy_ready=False sector_rank=19 price=9.16 support=8.82 resistance=10.35 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=40.54 liquidity=8917479.69 spike=0.28
- AXPH.CA: score=1.05 buy_ready=False sector_rank=7 price=1217.0 support=1200.0 resistance=1415.42 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=1.18 liquidity=1471353.0 spike=0.58
- BINV.CA: score=-0.56 buy_ready=False sector_rank=20 price=48.69 support=48.11 resistance=54.98 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=22.85 liquidity=1087296.36 spike=0.53
- BIOC.CA: score=9.58 buy_ready=False sector_rank=7 price=324.0 support=301.5 resistance=408.8 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=28.75 liquidity=33701832.0 spike=0.45
- BTFH.CA: score=8.19 buy_ready=False sector_rank=10 price=2.06 support=2.01 resistance=2.26 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=27.03 liquidity=44284103.05 spike=0.71
- CAED.CA: score=4.87 buy_ready=False sector_rank=7 price=92.24 support=88.2 resistance=108.79 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=25.91 liquidity=5293653.48 spike=0.52
- CANA.CA: score=16.08 buy_ready=False sector_rank=4 price=30.76 support=30.2 resistance=33.98 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=27.63 liquidity=118283643.6 spike=6.2
- CCAP.CA: score=15.35 buy_ready=False sector_rank=20 price=5.52 support=5.24 resistance=5.94 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=39.99 liquidity=197423406.52 spike=0.61
- CCRS.CA: score=21.58 buy_ready=False sector_rank=7 price=2.3 support=1.88 resistance=2.61 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=62.89 liquidity=22606828.33 spike=0.9
- CEFM.CA: score=4.86 buy_ready=False sector_rank=7 price=116.14 support=109.01 resistance=129.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=26.61 liquidity=1717710.59 spike=2.78
- CERA.CA: score=3.26 buy_ready=False sector_rank=7 price=0.92 support=0.9 resistance=1.07 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=14.78 liquidity=4679487.66 spike=0.36
- CFGH.CA: score=-1.42 buy_ready=False sector_rank=7 price=0.1 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=510.0 spike=0.41
- CICH.CA: score=5.71 buy_ready=False sector_rank=10 price=9.8 support=9.25 resistance=10.4 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=37.09 liquidity=524574.41 spike=0.24
- CIEB.CA: score=11.27 buy_ready=False sector_rank=4 price=23.28 support=22.4 resistance=24.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=2187854.46 spike=0.32
- CIRA.CA: score=10.6 buy_ready=False sector_rank=13 price=37.23 support=35.11 resistance=39.19 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=41.07 liquidity=3712687.24 spike=0.39
- CLHO.CA: score=7.46 buy_ready=False sector_rank=17 price=12.2 support=11.77 resistance=14.97 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=10.03 liquidity=15490815.56 spike=0.73
- CNFN.CA: score=6.77 buy_ready=False sector_rank=10 price=3.86 support=3.62 resistance=4.16 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=42.7 liquidity=3346843.79 spike=1.12
- COMI.CA: score=19.08 buy_ready=False sector_rank=4 price=125.5 support=122.1 resistance=128.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=55.65 liquidity=78043179.0 spike=0.27
- COPR.CA: score=19.58 buy_ready=False sector_rank=7 price=0.46 support=0.37 resistance=0.54 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=49.79 liquidity=39309900.34 spike=0.79
- COSG.CA: score=2.11 buy_ready=False sector_rank=7 price=1.29 support=1.24 resistance=1.45 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=28.0 liquidity=3529441.19 spike=0.29
- CPCI.CA: score=2.85 buy_ready=False sector_rank=7 price=463.24 support=431.2 resistance=562.95 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=29.22 liquidity=3269547.85 spike=0.98
- CSAG.CA: score=8.12 buy_ready=False sector_rank=15 price=33.94 support=33.26 resistance=37.69 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=47.63 liquidity=1238131.15 spike=0.13
- DAPH.CA: score=7.79 buy_ready=False sector_rank=7 price=76.65 support=72.5 resistance=94.5 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=13.66 liquidity=9211950.48 spike=0.79
- DEIN.CA: score=3.6 buy_ready=False sector_rank=7 price=8.66 support=8.3 resistance=12.42 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=0.21 liquidity=19017.36 spike=18.62
- DOMT.CA: score=-0.96 buy_ready=False sector_rank=8 price=22.04 support=21.6 resistance=25.49 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=21.62 liquidity=623379.39 spike=0.74
- DSCW.CA: score=2.36 buy_ready=False sector_rank=7 price=1.36 support=1.33 resistance=1.51 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=16.67 liquidity=3775694.6 spike=0.5
- DTPP.CA: score=11.34 buy_ready=False sector_rank=7 price=52.18 support=49.2 resistance=62.5 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=26.56 liquidity=26165817.69 spike=1.38
- EALR.CA: score=6.39 buy_ready=False sector_rank=7 price=283.75 support=271.25 resistance=311.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=41.63 liquidity=2805720.0 spike=0.93
- EASB.CA: score=4.3 buy_ready=False sector_rank=7 price=4.22 support=4.1 resistance=5.98 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=16.11 liquidity=4504837.12 spike=1.61
- EAST.CA: score=8.55 buy_ready=False sector_rank=8 price=33.29 support=32.5 resistance=36.09 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=42.03 liquidity=2135420.4 spike=0.01
- EBSC.CA: score=11.81 buy_ready=False sector_rank=7 price=1.59 support=1.42 resistance=1.88 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=55.56 liquidity=1233630.15 spike=0.25
- ECAP.CA: score=-0.95 buy_ready=False sector_rank=7 price=26.24 support=24.8 resistance=30.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=24.78 liquidity=471165.44 spike=0.44
- EDFM.CA: score=10.75 buy_ready=False sector_rank=7 price=356.54 support=312.0 resistance=366.71 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=58.45 liquidity=731976.64 spike=1.72
- EEII.CA: score=12.46 buy_ready=False sector_rank=7 price=1.96 support=1.88 resistance=2.14 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=34.38 liquidity=10340821.04 spike=1.44
- EFIC.CA: score=1.44 buy_ready=False sector_rank=19 price=141.95 support=140.01 resistance=170.9 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=16.49 liquidity=4059060.16 spike=0.53
- EFID.CA: score=16.65 buy_ready=False sector_rank=8 price=21.6 support=20.2 resistance=22.03 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=51.13 liquidity=8236123.35 spike=0.24
- EFIH.CA: score=20.07 buy_ready=False sector_rank=1 price=24.02 support=23.01 resistance=25.4 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=42.11 liquidity=7673309.25 spike=0.24
- EGAL.CA: score=7.38 buy_ready=False sector_rank=19 price=275.0 support=265.01 resistance=306.2 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=19.44 liquidity=24452450.0 spike=0.73
- EGAS.CA: score=-0.67 buy_ready=False sector_rank=9 price=46.13 support=45.08 resistance=52.88 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=21.25 liquidity=1141625.27 spike=0.39
- EGBE.CA: score=5.08 buy_ready=False sector_rank=4 price=0.48 support=0.48 resistance=0.5 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=44.23 liquidity=96.6 spike=0.0
- EGCH.CA: score=4.68 buy_ready=False sector_rank=19 price=9.27 support=9.1 resistance=10.62 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=30.04 liquidity=7299745.29 spike=0.41
- EGSA.CA: score=3.32 buy_ready=False sector_rank=2 price=8.92 support=8.9 resistance=9.12 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=999.04 spike=0.15
- EGTS.CA: score=13.76 buy_ready=False sector_rank=6 price=11.9 support=11.01 resistance=14.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=34.38 liquidity=85138642.47 spike=4.31
- EHDR.CA: score=6.72 buy_ready=False sector_rank=7 price=1.9 support=1.85 resistance=2.2 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=18.18 liquidity=7464571.71 spike=1.34
- ELEC.CA: score=16.62 buy_ready=False sector_rank=5 price=1.55 support=1.46 resistance=1.64 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=38.71 liquidity=20922663.51 spike=1.42
- ELKA.CA: score=3.27 buy_ready=False sector_rank=7 price=1.35 support=1.28 resistance=1.54 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=25.0 liquidity=4693457.33 spike=0.5
- ELNA.CA: score=9.59 buy_ready=False sector_rank=7 price=41.28 support=39.22 resistance=41.28 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=12260.16 spike=0.68
- ELSH.CA: score=24.58 buy_ready=False sector_rank=7 price=10.88 support=9.5 resistance=11.4 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=45.06 liquidity=55117895.62 spike=3.88
- ELWA.CA: score=0.71 buy_ready=False sector_rank=7 price=0.97 support=0.91 resistance=1.19 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=19.23 liquidity=131125.57 spike=0.16
- EMFD.CA: score=14.76 buy_ready=False sector_rank=6 price=12.2 support=11.7 resistance=13.09 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=39.25 liquidity=14276451.98 spike=0.38
- ENGC.CA: score=2.22 buy_ready=False sector_rank=7 price=33.46 support=32.2 resistance=39.7 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=18.74 liquidity=3637704.18 spike=0.57
- EOSB.CA: score=9.58 buy_ready=False sector_rank=7 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=107.87 spike=0.0
- EPCO.CA: score=4.29 buy_ready=False sector_rank=7 price=8.23 support=8.03 resistance=9.24 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=40.58 liquidity=705096.98 spike=0.21
- EPPK.CA: score=7.58 buy_ready=False sector_rank=7 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=25.32 buy_ready=False sector_rank=2 price=145.51 support=129.03 resistance=145.84 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=67.73 liquidity=143997563.62 spike=0.31
- ETRS.CA: score=26.58 buy_ready=False sector_rank=7 price=11.55 support=10.75 resistance=11.77 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=61.6 liquidity=113956725.53 spike=5.53
- EXPA.CA: score=7.54 buy_ready=False sector_rank=4 price=12.98 support=12.7 resistance=14.45 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=20.12 liquidity=8463465.92 spike=0.66
- FAIT.CA: score=3.66 buy_ready=False sector_rank=4 price=47.07 support=44.4 resistance=50.93 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=23.13 liquidity=579572.91 spike=0.18
- FAITA.CA: score=10.08 buy_ready=False sector_rank=4 price=1.02 support=1.0 resistance=1.03 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=67.5 liquidity=88.74 spike=0.0
- FERC.CA: score=4.35 buy_ready=False sector_rank=19 price=56.09 support=50.6 resistance=68.39 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=22.03 liquidity=6481087.34 spike=1.24
- FWRY.CA: score=23.4 buy_ready=False sector_rank=1 price=18.07 support=16.93 resistance=18.94 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=50.72 liquidity=23852056.27 spike=0.29
- GBCO.CA: score=8.91 buy_ready=False sector_rank=21 price=18.47 support=17.85 resistance=22.85 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=17.51 liquidity=115655330.88 spike=1.87
- GDWA.CA: score=1.14 buy_ready=False sector_rank=7 price=0.5 support=0.49 resistance=0.56 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=23.16 liquidity=2556997.82 spike=0.5
- GGCC.CA: score=7.56 buy_ready=False sector_rank=7 price=0.49 support=0.46 resistance=0.55 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=27.52 liquidity=6976691.68 spike=0.8
- GIHD.CA: score=21.58 buy_ready=False sector_rank=7 price=52.35 support=45.17 resistance=55.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=50.94 liquidity=11793093.56 spike=0.74
- GMCI.CA: score=-1.31 buy_ready=False sector_rank=7 price=1.49 support=1.42 resistance=1.68 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=30.77 liquidity=112517.35 spike=0.65
- GRCA.CA: score=20.4 buy_ready=False sector_rank=7 price=31.98 support=28.56 resistance=35.99 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=41.89 liquidity=17576111.81 spike=1.91
- GSSC.CA: score=5.91 buy_ready=False sector_rank=7 price=225.32 support=215.4 resistance=245.15 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=46.24 liquidity=325362.09 spike=0.36
- GTWL.CA: score=15.58 buy_ready=False sector_rank=7 price=43.0 support=37.25 resistance=137.7 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=51.81 liquidity=24656415.0 spike=0.24
- HDBK.CA: score=9.24 buy_ready=False sector_rank=4 price=94.69 support=91.5 resistance=107.88 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=26.31 liquidity=48376080.66 spike=1.08
- HELI.CA: score=8.76 buy_ready=False sector_rank=6 price=6.05 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=26.39 liquidity=15919238.45 spike=0.35
- HRHO.CA: score=13.19 buy_ready=False sector_rank=10 price=25.08 support=24.25 resistance=27.75 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=40.41 liquidity=23764102.49 spike=0.16
- ICID.CA: score=15.8 buy_ready=False sector_rank=7 price=19.13 support=16.01 resistance=19.29 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=71.25 liquidity=5501424.29 spike=1.36
- IDRE.CA: score=-0.58 buy_ready=False sector_rank=7 price=39.0 support=37.41 resistance=43.99 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=28.2 liquidity=835653.0 spike=0.27
- IFAP.CA: score=10.51 buy_ready=False sector_rank=3 price=15.59 support=15.31 resistance=17.1 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=41.43 liquidity=3054268.11 spike=0.47
- INFI.CA: score=19.58 buy_ready=False sector_rank=7 price=144.1 support=123.13 resistance=158.36 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=57.84 liquidity=39812814.29 spike=0.84
- IRON.CA: score=5.61 buy_ready=False sector_rank=19 price=23.51 support=22.51 resistance=26.52 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=42.41 liquidity=3228393.23 spike=0.56
- ISMA.CA: score=-0.14 buy_ready=False sector_rank=7 price=19.18 support=18.02 resistance=22.2 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=27.31 liquidity=1284216.1 spike=0.23
- ISMQ.CA: score=2.99 buy_ready=False sector_rank=19 price=6.39 support=6.18 resistance=7.2 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=30.32 liquidity=5605569.87 spike=0.73
- ISPH.CA: score=12.46 buy_ready=False sector_rank=17 price=9.32 support=9.04 resistance=10.49 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=35.09 liquidity=12601124.23 spike=0.36
- JUFO.CA: score=8.68 buy_ready=False sector_rank=8 price=20.0 support=19.54 resistance=22.82 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=17.27 liquidity=19436840.0 spike=1.13
- KABO.CA: score=14.08 buy_ready=False sector_rank=11 price=7.26 support=6.81 resistance=8.22 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=46.44 liquidity=23667615.27 spike=0.88
- KWIN.CA: score=23.58 buy_ready=False sector_rank=7 price=68.08 support=60.0 resistance=72.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=46.96 liquidity=18348037.05 spike=4.65
- KZPC.CA: score=2.68 buy_ready=False sector_rank=7 price=9.01 support=8.85 resistance=11.96 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=25.25 liquidity=4096081.25 spike=0.37
- LCSW.CA: score=7.92 buy_ready=False sector_rank=14 price=30.8 support=29.72 resistance=44.38 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=12.96 liquidity=24294392.6 spike=1.02
- LUTS.CA: score=8.78 buy_ready=False sector_rank=7 price=0.52 support=0.5 resistance=0.69 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=18.87 liquidity=55180522.13 spike=1.1
- MAAL.CA: score=10.58 buy_ready=False sector_rank=7 price=5.84 support=5.7 resistance=6.54 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=31.54 liquidity=15032101.99 spike=0.51
- MASR.CA: score=9.0 buy_ready=False sector_rank=7 price=5.97 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=18.7 liquidity=26159315.23 spike=1.21
- MBSC.CA: score=8.88 buy_ready=False sector_rank=14 price=324.74 support=295.55 resistance=354.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=30.8 liquidity=18487772.38 spike=0.87
- MCQE.CA: score=7.88 buy_ready=False sector_rank=14 price=165.19 support=160.03 resistance=183.4 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=26.69 liquidity=11868240.92 spike=0.66
- MCRO.CA: score=9.8 buy_ready=False sector_rank=7 price=1.19 support=1.13 resistance=1.35 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=31.25 liquidity=45230025.54 spike=1.61
- MENA.CA: score=0.29 buy_ready=False sector_rank=6 price=6.15 support=5.8 resistance=7.13 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=31.21 liquidity=1526553.02 spike=0.32
- MEPA.CA: score=2.78 buy_ready=False sector_rank=7 price=1.23 support=1.2 resistance=1.42 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=20.0 liquidity=4200371.35 spike=0.85
- MFPC.CA: score=12.38 buy_ready=False sector_rank=19 price=35.61 support=34.65 resistance=45.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=39.69 liquidity=20476961.09 spike=0.12
- MFSC.CA: score=-1.19 buy_ready=False sector_rank=7 price=32.03 support=31.14 resistance=35.97 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=14.52 liquidity=231128.47 spike=0.37
- MHOT.CA: score=2.96 buy_ready=False sector_rank=16 price=15.14 support=14.6 resistance=16.99 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=43.53 liquidity=217561.8 spike=0.05
- MICH.CA: score=0.98 buy_ready=False sector_rank=7 price=41.77 support=40.0 resistance=48.5 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=29.46 liquidity=1404599.81 spike=0.11
- MILS.CA: score=13.4 buy_ready=False sector_rank=7 price=127.25 support=120.0 resistance=141.72 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=35.34 liquidity=7563994.5 spike=2.13
- MIPH.CA: score=0.02 buy_ready=False sector_rank=17 price=741.15 support=730.0 resistance=799.99 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=523993.07 spike=1.52
- MOED.CA: score=5.54 buy_ready=False sector_rank=7 price=0.45 support=0.44 resistance=0.53 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=16.96 liquidity=6957411.57 spike=0.75
- MOIL.CA: score=9.31 buy_ready=False sector_rank=9 price=0.68 support=0.65 resistance=0.69 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=49.51 liquidity=122018.68 spike=0.8
- MOIN.CA: score=2.68 buy_ready=False sector_rank=7 price=25.96 support=24.89 resistance=33.2 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=16.76 liquidity=3940260.58 spike=1.08
- MOSC.CA: score=7.92 buy_ready=False sector_rank=7 price=278.23 support=261.12 resistance=309.1 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=41.46 liquidity=341666.45 spike=0.08
- MPCI.CA: score=9.58 buy_ready=False sector_rank=7 price=289.27 support=280.01 resistance=332.31 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=24.6 liquidity=35031463.48 spike=0.52
- MPCO.CA: score=18.46 buy_ready=False sector_rank=3 price=2.16 support=1.85 resistance=2.28 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=79.49 liquidity=42102250.79 spike=0.47
- MPRC.CA: score=1.65 buy_ready=False sector_rank=7 price=29.57 support=28.0 resistance=40.8 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=18.16 liquidity=3065078.32 spike=0.22
- MTIE.CA: score=13.04 buy_ready=False sector_rank=21 price=6.46 support=6.18 resistance=7.17 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=38.0 liquidity=8863481.81 spike=0.22
- NAHO.CA: score=3.58 buy_ready=False sector_rank=7 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=3025.0 spike=0.43
- NCCW.CA: score=17.58 buy_ready=False sector_rank=7 price=5.4 support=5.1 resistance=5.83 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=50.97 liquidity=10999465.39 spike=0.65
- NEDA.CA: score=7.63 buy_ready=False sector_rank=7 price=2.46 support=2.34 resistance=2.46 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=53564.04 spike=0.7
- NHPS.CA: score=13.58 buy_ready=False sector_rank=7 price=55.08 support=53.0 resistance=63.88 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=32.13 liquidity=12535657.62 spike=3.62
- NINH.CA: score=1.41 buy_ready=False sector_rank=7 price=13.32 support=12.91 resistance=16.2 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=12.23 liquidity=2833963.14 spike=0.43
- NIPH.CA: score=7.46 buy_ready=False sector_rank=17 price=216.0 support=210.0 resistance=300.49 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=15.08 liquidity=48701952.0 spike=0.71
- OBRI.CA: score=2.12 buy_ready=False sector_rank=7 price=21.25 support=20.01 resistance=24.8 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=24.44 liquidity=3537551.25 spike=0.55
- OCDI.CA: score=14.4 buy_ready=False sector_rank=6 price=23.06 support=22.2 resistance=26.1 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=38.06 liquidity=31587610.33 spike=1.32
- OCPH.CA: score=4.54 buy_ready=False sector_rank=7 price=178.8 support=170.0 resistance=199.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=36.04 liquidity=963016.82 spike=0.58
- ODIN.CA: score=3.75 buy_ready=False sector_rank=7 price=1.99 support=1.84 resistance=2.25 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=31.11 liquidity=4773494.61 spike=1.2
- OFH.CA: score=4.06 buy_ready=False sector_rank=7 price=0.66 support=0.62 resistance=0.78 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=31.71 liquidity=5484501.88 spike=0.45
- OIH.CA: score=6.16 buy_ready=False sector_rank=20 price=1.47 support=1.42 resistance=1.64 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=32.26 liquidity=8807659.52 spike=0.35
- OLFI.CA: score=3.72 buy_ready=False sector_rank=8 price=18.91 support=18.5 resistance=20.7 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=13.68 liquidity=4443225.93 spike=1.43
- ORAS.CA: score=5.0 buy_ready=False sector_rank=12 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=15.76 buy_ready=False sector_rank=6 price=10.2 support=9.7 resistance=11.41 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=37.55 liquidity=46718171.73 spike=0.52
- ORWE.CA: score=9.08 buy_ready=False sector_rank=11 price=22.9 support=22.0 resistance=25.48 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=24.22 liquidity=21908521.24 spike=1.5
- PHAR.CA: score=7.45 buy_ready=False sector_rank=17 price=94.69 support=92.5 resistance=105.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=24.79 liquidity=9992446.58 spike=0.47
- PHDC.CA: score=15.76 buy_ready=False sector_rank=6 price=11.16 support=10.68 resistance=11.83 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=49.79 liquidity=49918076.68 spike=0.49
- PHTV.CA: score=10.15 buy_ready=False sector_rank=7 price=338.48 support=314.0 resistance=358.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=55.44 liquidity=574400.58 spike=0.66
- POUL.CA: score=10.42 buy_ready=False sector_rank=8 price=6.1 support=5.91 resistance=7.23 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=12.32 liquidity=22621447.05 spike=0.49
- PRCL.CA: score=5.2 buy_ready=False sector_rank=14 price=17.53 support=16.52 resistance=19.88 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=31.66 liquidity=5312168.7 spike=0.43
- PRDC.CA: score=3.82 buy_ready=False sector_rank=6 price=6.29 support=5.8 resistance=7.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=24.0 liquidity=5060135.14 spike=0.6
- PRMH.CA: score=11.25 buy_ready=False sector_rank=7 price=2.02 support=1.83 resistance=2.15 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=46.81 liquidity=5567727.97 spike=1.05
- RACC.CA: score=6.06 buy_ready=False sector_rank=7 price=7.84 support=7.4 resistance=8.4 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=36.36 liquidity=2477988.85 spike=0.51
- RAKT.CA: score=10.64 buy_ready=False sector_rank=7 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=48.58 liquidity=57975.9 spike=0.25
- RAYA.CA: score=12.4 buy_ready=False sector_rank=18 price=5.83 support=5.43 resistance=6.75 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=35.16 liquidity=19013641.1 spike=0.42
- RMDA.CA: score=7.46 buy_ready=False sector_rank=17 price=4.86 support=4.65 resistance=5.5 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=31.51 liquidity=11561998.64 spike=0.94
- ROTO.CA: score=5.36 buy_ready=False sector_rank=7 price=30.53 support=28.7 resistance=34.7 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=34.02 liquidity=5819079.19 spike=1.48
- RREI.CA: score=6.09 buy_ready=False sector_rank=7 price=2.54 support=2.26 resistance=2.93 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=32.39 liquidity=5514446.6 spike=0.61
- RTVC.CA: score=14.56 buy_ready=False sector_rank=7 price=3.11 support=2.96 resistance=3.11 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=96400.67 spike=2.94
- RUBX.CA: score=8.58 buy_ready=False sector_rank=7 price=8.44 support=7.65 resistance=13.94 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=24.26 liquidity=32681628.02 spike=0.9
- SAUD.CA: score=22.08 buy_ready=False sector_rank=4 price=23.15 support=21.7 resistance=24.65 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=53.72 liquidity=31812729.48 spike=0.53
- SCEM.CA: score=11.1 buy_ready=False sector_rank=14 price=84.4 support=80.5 resistance=101.7 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=16.81 liquidity=80743793.46 spike=2.11
- SCFM.CA: score=5.7 buy_ready=False sector_rank=7 price=187.23 support=173.03 resistance=223.6 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=25.52 liquidity=4364892.89 spike=2.38
- SCTS.CA: score=5.34 buy_ready=False sector_rank=13 price=478.45 support=445.25 resistance=563.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=55.3 liquidity=2449185.61 spike=0.36
- SDTI.CA: score=17.58 buy_ready=False sector_rank=7 price=86.61 support=80.8 resistance=97.96 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=54.08 liquidity=23706629.54 spike=0.88
- SEIG.CA: score=6.25 buy_ready=False sector_rank=7 price=205.15 support=192.51 resistance=237.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=36.11 liquidity=2405793.98 spike=1.13
- SIPC.CA: score=5.84 buy_ready=False sector_rank=7 price=4.26 support=4.01 resistance=5.09 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=31.76 liquidity=6263307.94 spike=0.51
- SKPC.CA: score=9.24 buy_ready=False sector_rank=19 price=14.6 support=14.01 resistance=15.55 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=36.11 liquidity=6857328.18 spike=0.21
- SMFR.CA: score=4.66 buy_ready=False sector_rank=7 price=208.04 support=200.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=45.2 liquidity=1079935.61 spike=0.13
- SNFC.CA: score=16.92 buy_ready=False sector_rank=7 price=12.32 support=11.1 resistance=12.44 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=84.47 liquidity=13049811.84 spike=1.17
- SPIN.CA: score=-0.52 buy_ready=False sector_rank=11 price=14.18 support=13.79 resistance=16.1 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=26.93 liquidity=1396389.71 spike=0.43
- SPMD.CA: score=10.36 buy_ready=False sector_rank=7 price=0.31 support=0.3 resistance=0.34 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=40.79 liquidity=4704589.91 spike=1.04
- SUGR.CA: score=19.05 buy_ready=False sector_rank=8 price=52.8 support=49.12 resistance=55.98 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=61.07 liquidity=9631300.66 spike=0.5
- SVCE.CA: score=14.3 buy_ready=False sector_rank=7 price=8.35 support=8.05 resistance=9.21 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=40.2 liquidity=42444655.14 spike=1.36
- SWDY.CA: score=14.78 buy_ready=False sector_rank=5 price=112.94 support=106.5 resistance=121.06 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=41.22 liquidity=26254145.91 spike=0.08
- TALM.CA: score=3.84 buy_ready=False sector_rank=13 price=18.93 support=18.86 resistance=20.8 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=24.51 liquidity=4915609.97 spike=1.02
- TMGH.CA: score=18.76 buy_ready=False sector_rank=6 price=85.5 support=76.6 resistance=91.54 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=48.9 liquidity=136524690.0 spike=0.46
- TRTO.CA: score=-0.42 buy_ready=False sector_rank=7 price=0.06 support=0.05 resistance=0.06 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=590.0 spike=0.33
- UEFM.CA: score=12.79 buy_ready=False sector_rank=7 price=461.28 support=432.44 resistance=488.17 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=56.56 liquidity=910566.72 spike=1.65
- UEGC.CA: score=8.58 buy_ready=False sector_rank=7 price=1.36 support=1.3 resistance=1.51 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=30.77 liquidity=11756263.08 spike=0.84
- UNIP.CA: score=5.33 buy_ready=False sector_rank=7 price=0.3 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=30.67 liquidity=6046971.24 spike=1.35
- UNIT.CA: score=10.0 buy_ready=False sector_rank=6 price=16.5 support=14.5 resistance=18.23 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=41.16 liquidity=1236972.0 spike=0.41
- WCDF.CA: score=12.94 buy_ready=False sector_rank=7 price=495.2 support=466.66 resistance=529.97 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=35.93 liquidity=2361113.66 spike=4.01
- WKOL.CA: score=9.96 buy_ready=False sector_rank=7 price=160.97 support=154.26 resistance=178.0 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=39.72 liquidity=3560012.55 spike=1.41
- ZEOT.CA: score=15.77 buy_ready=False sector_rank=7 price=12.94 support=11.7 resistance=13.98 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=47.55 liquidity=6188800.66 spike=0.41
- ZMID.CA: score=13.76 buy_ready=False sector_rank=6 price=6.2 support=5.9 resistance=7.07 source=Yahoo Finance as_of=2026-12-19T22:00:00+00:00 freshness=FRESH RSI=39.02 liquidity=49284170.48 spike=0.59

## Backtesting Lite
- ETRS.CA: 180d return=66.05%, max drawdown=-16.61%, MA20>MA50 days last20=20, as_of=2026-12-19T22:00:00+00:00
- ETEL.CA: 180d return=81.38%, max drawdown=-22.52%, MA20>MA50 days last20=12, as_of=2026-12-19T22:00:00+00:00
- ELSH.CA: 180d return=54.98%, max drawdown=-42.51%, MA20>MA50 days last20=6, as_of=2026-12-19T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- ETRS.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Egyptian Transport and Commercial Services Company S.A.E. summary=Evidence rejected for ETRS.CA: source text did not clearly match ETRS.CA / Egyptian Transport and Commercial Services Company S.A.E..
- ETEL.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Telecom Egypt summary=Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- ELSH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Al Shams Housing and Urbanization SAE summary=Evidence rejected for ELSH.CA: source text did not clearly match ELSH.CA / Al Shams Housing and Urbanization SAE.
- KWIN.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=El Kahera El Watania Investment summary=Evidence rejected for KWIN.CA: source text did not clearly match KWIN.CA / El Kahera El Watania Investment.
- FWRY.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Fawry For Banking Technology and Electronic Payments summary=Evidence rejected for FWRY.CA: source text did not clearly match FWRY.CA / Fawry For Banking Technology and Electronic Payments.
- SAUD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Al Baraka Bank Egypt summary=Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- ARAB.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Arab Developers Holding summary=Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- CCRS.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Gulf Canadian Company for Arab Real Estate Investment summary=Evidence rejected for CCRS.CA: source text did not clearly match CCRS.CA / Gulf Canadian Company for Arab Real Estate Investment.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for ETRS.CA.
- No Yahoo or Mubasher evidence found for ETRS.CA.
- Evidence rejected for ETRS.CA: source text did not clearly match ETRS.CA / Egyptian Transport and Commercial Services Company S.A.E..
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for ETEL.CA.
- No Yahoo or Mubasher evidence found for ETEL.CA.
- Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- Mubasher stock page returned no evidence titles for ELSH.CA.
- No Yahoo or Mubasher evidence found for ELSH.CA.
- Evidence rejected for ELSH.CA: source text did not clearly match ELSH.CA / Al Shams Housing and Urbanization SAE.
- Mubasher stock page returned no evidence titles for KWIN.CA.
- No Yahoo or Mubasher evidence found for KWIN.CA.
- Evidence rejected for KWIN.CA: source text did not clearly match KWIN.CA / El Kahera El Watania Investment.
- Mubasher stock page returned no evidence titles for FWRY.CA.
- No Yahoo or Mubasher evidence found for FWRY.CA.
- Evidence rejected for FWRY.CA: source text did not clearly match FWRY.CA / Fawry For Banking Technology and Electronic Payments.
- Mubasher stock page returned no evidence titles for SAUD.CA.
- No Yahoo or Mubasher evidence found for SAUD.CA.
- Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- Mubasher stock page returned no evidence titles for ARAB.CA.
- No Yahoo or Mubasher evidence found for ARAB.CA.
- Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- Mubasher stock page returned no evidence titles for CCRS.CA.
- No Yahoo or Mubasher evidence found for CCRS.CA.
- Evidence rejected for CCRS.CA: source text did not clearly match CCRS.CA / Gulf Canadian Company for Arab Real Estate Investment.
