# Telegram-First EGX Scanner Report

Scan phase: Post-close tomorrow tickets
Generated UTC: 2026-12-01T02:48:09.440927+00:00
Generated Cairo: 2026-12-01 04:48
Run timing: target 15:30 Cairo | generated Cairo 2026-12-01 04:48 | cron 30 12 * * 0-4
Trigger: scheduled cron=30 12 * * 0-4 mapped to post_close; Cairo now 2026-12-01 04:46

## Control Center
- Action tickets: 0 prioritized signal(s)
- BUY-ready candidates: 0
- Data quality issues: 4
- Tradeable price/liquidity tickers: 186/186
- Top sector: Technology & Distribution

## Market Context
- Market trend: Unavailable
- Source: Market context unavailable
- As of: None
- Freshness: MISSING
- EGX30 regime: BEARISH / above MA20 45.0% / above MA50 40.0%
- EGX70 regime: BEARISH / above MA20 42.5% / above MA50 35.0%
- Sector breadth: 28.57%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- PHDC.CA: liquidity=316790563.54 spike=2.26 score=19.92
- ORHD.CA: liquidity=282222317.85 spike=2.94 score=25.28
- TMGH.CA: liquidity=247756239.0 spike=1.16 score=15.72
- ARAB.CA: liquidity=210963678.37 spike=2.91 score=27.22
- CCAP.CA: liquidity=188887779.35 spike=0.57 score=14.5

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- UNIT.CA: spike=8.02 liquidity=31019444.58 outlook=BULLISH_WATCH score=89.13 buy_ready=False
- AREH.CA: spike=6.63 liquidity=63975143.8 outlook=BULLISH_WATCH score=80.34 buy_ready=False
- OBRI.CA: spike=4.04 liquidity=31071600.67 outlook=CONSTRUCTIVE score=60.34 buy_ready=False
- FAIT.CA: spike=3.58 liquidity=10032621.7 outlook=CONSTRUCTIVE score=58.87 buy_ready=False
- ELKA.CA: spike=3.33 liquidity=43077004.5 outlook=BULLISH_WATCH score=71.34 buy_ready=False

## Sector Leaderboard
- #1 Technology & Distribution: score=13.46 5d=9.35% 20d=10.71% aboveMA50=100.0%
- #2 Building Materials: score=9.9 5d=6.53% 20d=9.55% aboveMA50=66.67%
- #3 Textiles: score=8.19 5d=4.42% 20d=6.55% aboveMA50=50.0%
- #4 Telecommunications: score=8.06 5d=0.0% 20d=8.12% aboveMA50=100.0%
- #5 Fintech & Payments: score=6.61 5d=1.83% 20d=4.53% aboveMA50=50.0%
- #6 Transportation & Logistics: score=6.48 5d=3.3% 20d=5.5% aboveMA50=50.0%
- #7 Real Estate: score=6.13 5d=4.25% 20d=0.75% aboveMA50=38.46%
- #8 Non-bank Financial Services: score=5.43 5d=5.18% 20d=4.29% aboveMA50=20.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- SCEM.CA: BULLISH_WATCH score=100 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=far above support
- SPIN.CA: BULLISH_WATCH score=100 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=No major short-term scanner risk flags.
- ARCC.CA: BULLISH_WATCH score=95.9 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- LCSW.CA: BULLISH_WATCH score=90.9 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=momentum is extended; far above support; close to resistance
- MBSC.CA: BULLISH_WATCH score=89.9 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- UNIT.CA: BULLISH_WATCH score=89.13 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=far above support
- ARAB.CA: BULLISH_WATCH score=83.13 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=momentum is extended; far above support
- PRDC.CA: BULLISH_WATCH score=81.13 liquidity=TRADEABLE sector=IMPROVING risk=No major short-term scanner risk flags.
- AREH.CA: BULLISH_WATCH score=80.34 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=far above support; sector is not leading
- RAYA.CA: BULLISH_WATCH score=80 liquidity=TRADEABLE sector=LEADING risk=far above support

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- GTWL.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=11.25 buy_ready=False sector_rank=10 price=224.98 support=201.06 resistance=269.99 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=39.85 liquidity=5109970.64 spike=0.29
- ABUK.CA: score=13.81 buy_ready=False sector_rank=18 price=73.41 support=73.01 resistance=88.68 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=37.45 liquidity=29605520.38 spike=0.29
- ACAMD.CA: score=15.14 buy_ready=False sector_rank=10 price=1.93 support=1.86 resistance=2.16 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=43.64 liquidity=51560323.02 spike=0.73
- ACGC.CA: score=24.86 buy_ready=False sector_rank=3 price=13.85 support=12.2 resistance=14.2 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=62.95 liquidity=10293292.58 spike=1.23
- ADCI.CA: score=7.32 buy_ready=False sector_rank=10 price=238.62 support=217.26 resistance=269.17 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=40.76 liquidity=1185464.14 spike=0.5
- ADIB.CA: score=14.15 buy_ready=False sector_rank=14 price=46.41 support=44.5 resistance=50.49 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=37.95 liquidity=11953591.61 spike=0.21
- ADPC.CA: score=12.29 buy_ready=False sector_rank=10 price=2.98 support=2.71 resistance=3.25 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=46.81 liquidity=3149782.54 spike=0.53
- AFDI.CA: score=10.85 buy_ready=False sector_rank=10 price=44.34 support=40.0 resistance=48.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=46.27 liquidity=710770.2 spike=0.23
- AFMC.CA: score=16.14 buy_ready=False sector_rank=10 price=135.01 support=116.49 resistance=166.23 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=47.67 liquidity=22585686.97 spike=0.77
- AJWA.CA: score=26.98 buy_ready=False sector_rank=10 price=300.0 support=200.0 resistance=302.98 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=69.91 liquidity=163117200.0 spike=2.92
- ALCN.CA: score=10.61 buy_ready=False sector_rank=6 price=31.15 support=30.0 resistance=33.89 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=42.37 liquidity=4212289.85 spike=0.47
- ALUM.CA: score=7.56 buy_ready=False sector_rank=10 price=18.66 support=17.13 resistance=21.8 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=37.27 liquidity=2428972.18 spike=0.91
- AMER.CA: score=13.76 buy_ready=False sector_rank=7 price=3.7 support=3.37 resistance=4.74 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=27.92 liquidity=175934062.47 spike=2.18
- AMES.CA: score=15.14 buy_ready=False sector_rank=10 price=38.97 support=31.21 resistance=54.49 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=38.88 liquidity=114435213.73 spike=0.44
- AMIA.CA: score=3.32 buy_ready=False sector_rank=10 price=15.52 support=15.02 resistance=18.77 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=20.24 liquidity=2187031.9 spike=0.18
- AMOC.CA: score=10.67 buy_ready=False sector_rank=12 price=11.95 support=11.54 resistance=15.15 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=27.21 liquidity=41723711.13 spike=0.3
- APSW.CA: score=7.28 buy_ready=False sector_rank=10 price=7.5 support=7.18 resistance=8.07 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=56.2 liquidity=140010.0 spike=0.38
- ARAB.CA: score=27.22 buy_ready=False sector_rank=7 price=0.27 support=0.22 resistance=0.27 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=67.21 liquidity=210963678.37 spike=2.91
- ARCC.CA: score=23.4 buy_ready=False sector_rank=2 price=67.3 support=61.05 resistance=74.2 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=48.47 liquidity=11946423.54 spike=0.49
- AREH.CA: score=29.14 buy_ready=False sector_rank=10 price=1.21 support=0.97 resistance=1.21 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=59.62 liquidity=63975143.8 spike=6.63
- ASCM.CA: score=12.94 buy_ready=False sector_rank=10 price=46.19 support=41.0 resistance=50.4 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=3799081.2 spike=0.73
- ASPI.CA: score=14.02 buy_ready=False sector_rank=10 price=0.32 support=0.28 resistance=0.36 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=48.46 liquidity=6887428.32 spike=0.33
- ATLC.CA: score=21.75 buy_ready=False sector_rank=8 price=5.4 support=4.55 resistance=6.06 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=58.0 liquidity=21392370.38 spike=1.79
- ATQA.CA: score=15.81 buy_ready=False sector_rank=18 price=9.57 support=8.67 resistance=11.01 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=43.21 liquidity=43032250.09 spike=0.98
- AXPH.CA: score=7.75 buy_ready=False sector_rank=10 price=1310.82 support=1217.09 resistance=1415.42 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=55.89 liquidity=1617551.81 spike=0.36
- BINV.CA: score=6.87 buy_ready=False sector_rank=20 price=52.19 support=49.0 resistance=57.98 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=46.33 liquidity=371488.41 spike=0.05
- BIOC.CA: score=21.14 buy_ready=False sector_rank=10 price=383.0 support=259.51 resistance=446.13 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=50.97 liquidity=77866964.0 spike=0.39
- BTFH.CA: score=10.17 buy_ready=False sector_rank=8 price=2.2 support=2.08 resistance=2.59 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=32.14 liquidity=47922818.84 spike=0.47
- CAED.CA: score=15.21 buy_ready=False sector_rank=10 price=100.14 support=75.1 resistance=116.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=52.48 liquidity=5069787.75 spike=0.18
- CANA.CA: score=16.15 buy_ready=False sector_rank=14 price=32.55 support=29.33 resistance=48.49 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=55.41 liquidity=14616577.16 spike=0.71
- CCAP.CA: score=14.5 buy_ready=False sector_rank=20 price=5.57 support=5.47 resistance=6.35 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=42.18 liquidity=188887779.35 spike=0.57
- CCRS.CA: score=19.14 buy_ready=False sector_rank=10 price=1.99 support=1.54 resistance=2.49 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=42.31 liquidity=14599063.94 spike=0.74
- CEFM.CA: score=13.86 buy_ready=False sector_rank=10 price=123.86 support=106.0 resistance=138.99 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=55.16 liquidity=727429.78 spike=0.35
- CERA.CA: score=17.14 buy_ready=False sector_rank=10 price=1.05 support=0.96 resistance=1.19 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=43.9 liquidity=17057669.23 spike=0.44
- CFGH.CA: score=4.14 buy_ready=False sector_rank=10 price=0.11 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=88.89 liquidity=0.0 spike=0.0
- CICH.CA: score=7.76 buy_ready=False sector_rank=8 price=10.19 support=9.88 resistance=10.94 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=36.11 liquidity=583367.29 spike=0.26
- CIEB.CA: score=8.49 buy_ready=False sector_rank=14 price=22.86 support=21.9 resistance=23.95 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=54.78 liquidity=2346350.46 spike=0.28
- CIRA.CA: score=20.17 buy_ready=False sector_rank=13 price=37.96 support=33.84 resistance=40.11 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=54.65 liquidity=11181459.37 spike=0.61
- CLHO.CA: score=20.97 buy_ready=False sector_rank=15 price=14.7 support=12.88 resistance=15.15 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=64.29 liquidity=14041630.92 spike=0.43
- CNFN.CA: score=7.01 buy_ready=False sector_rank=8 price=3.89 support=3.47 resistance=4.32 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=47.58 liquidity=1834998.63 spike=0.31
- COMI.CA: score=14.15 buy_ready=False sector_rank=14 price=125.12 support=117.41 resistance=131.36 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=42.41 liquidity=109491388.32 spike=0.29
- COPR.CA: score=21.84 buy_ready=False sector_rank=10 price=0.43 support=0.36 resistance=0.46 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=54.04 liquidity=42562016.72 spike=1.85
- COSG.CA: score=19.14 buy_ready=False sector_rank=10 price=1.37 support=1.21 resistance=1.49 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=52.63 liquidity=12785594.91 spike=0.71
- CPCI.CA: score=2.47 buy_ready=False sector_rank=10 price=537.69 support=530.51 resistance=590.81 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=19.2 liquidity=1331858.14 spike=0.44
- CSAG.CA: score=15.17 buy_ready=False sector_rank=6 price=37.97 support=32.0 resistance=39.7 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=78.9 liquidity=6774949.35 spike=0.94
- DAPH.CA: score=19.14 buy_ready=False sector_rank=10 price=85.45 support=75.26 resistance=98.1 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=48.92 liquidity=18965883.17 spike=0.94
- DEIN.CA: score=15.14 buy_ready=False sector_rank=10 price=10.35 support=7.9 resistance=10.35 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- DOMT.CA: score=10.46 buy_ready=False sector_rank=9 price=24.23 support=22.6 resistance=26.5 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=51.41 liquidity=306945.63 spike=0.11
- DSCW.CA: score=11.26 buy_ready=False sector_rank=10 price=1.45 support=1.38 resistance=1.66 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=39.02 liquidity=6122597.65 spike=0.47
- DTPP.CA: score=19.6 buy_ready=False sector_rank=10 price=59.56 support=43.15 resistance=69.99 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=64.23 liquidity=67323766.67 spike=1.23
- EALR.CA: score=10.81 buy_ready=False sector_rank=10 price=294.86 support=247.0 resistance=337.99 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=47.63 liquidity=1674509.86 spike=0.21
- EASB.CA: score=2.81 buy_ready=False sector_rank=10 price=5.61 support=5.34 resistance=7.2 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=27.18 liquidity=2675538.09 spike=0.44
- EAST.CA: score=15.63 buy_ready=False sector_rank=9 price=33.9 support=29.31 resistance=35.2 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=58.99 liquidity=5471663.65 spike=0.13
- EBSC.CA: score=8.13 buy_ready=False sector_rank=10 price=1.5 support=1.33 resistance=1.7 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=47.37 liquidity=995140.5 spike=0.32
- ECAP.CA: score=9.86 buy_ready=False sector_rank=10 price=28.15 support=25.51 resistance=30.4 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=49.58 liquidity=728099.74 spike=0.3
- EDFM.CA: score=1.35 buy_ready=False sector_rank=10 price=352.28 support=312.0 resistance=378.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=26.09 liquidity=211368.0 spike=0.24
- EEII.CA: score=16.51 buy_ready=False sector_rank=10 price=2.03 support=1.57 resistance=2.29 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=60.71 liquidity=4374371.83 spike=0.3
- EFIC.CA: score=7.58 buy_ready=False sector_rank=18 price=156.08 support=130.04 resistance=174.88 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=41.8 liquidity=3770268.52 spike=0.17
- EFID.CA: score=22.16 buy_ready=False sector_rank=9 price=21.0 support=17.61 resistance=21.48 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=62.67 liquidity=16768332.0 spike=0.45
- EFIH.CA: score=21.4 buy_ready=False sector_rank=5 price=24.6 support=21.4 resistance=26.18 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=60.04 liquidity=13014039.8 spike=0.22
- EGAL.CA: score=14.81 buy_ready=False sector_rank=18 price=299.5 support=276.75 resistance=318.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=47.92 liquidity=25823788.5 spike=0.37
- EGAS.CA: score=13.81 buy_ready=False sector_rank=12 price=49.93 support=43.81 resistance=61.68 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=55.23 liquidity=4146037.44 spike=0.99
- EGBE.CA: score=7.15 buy_ready=False sector_rank=14 price=0.49 support=0.48 resistance=0.51 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=52.46 liquidity=5228.27 spike=0.09
- EGCH.CA: score=15.81 buy_ready=False sector_rank=18 price=10.3 support=9.61 resistance=11.3 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=49.34 liquidity=15415072.99 spike=0.48
- EGSA.CA: score=13.4 buy_ready=False sector_rank=4 price=9.0 support=8.7 resistance=9.12 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=990.0 spike=0.09
- EGTS.CA: score=17.4 buy_ready=False sector_rank=7 price=12.45 support=11.31 resistance=14.45 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=45.33 liquidity=22111996.46 spike=1.0
- EHDR.CA: score=14.35 buy_ready=False sector_rank=10 price=2.11 support=1.86 resistance=2.28 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=50.77 liquidity=5214333.02 spike=0.69
- ELEC.CA: score=14.82 buy_ready=False sector_rank=11 price=1.61 support=1.46 resistance=1.78 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=43.75 liquidity=14550109.48 spike=0.57
- ELKA.CA: score=22.8 buy_ready=False sector_rank=10 price=1.5 support=1.36 resistance=1.63 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=43077004.5 spike=3.33
- ELNA.CA: score=9.21 buy_ready=False sector_rank=10 price=41.28 support=37.26 resistance=44.2 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=49.88 liquidity=74180.16 spike=0.21
- ELSH.CA: score=11.14 buy_ready=False sector_rank=10 price=10.65 support=9.51 resistance=11.8 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=34.02 liquidity=13061692.03 spike=0.88
- ELWA.CA: score=0.49 buy_ready=False sector_rank=10 price=1.09 support=1.06 resistance=1.5 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=26.0 liquidity=355382.52 spike=0.23
- EMFD.CA: score=23.4 buy_ready=False sector_rank=7 price=12.5 support=11.5 resistance=12.96 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=53.11 liquidity=30277637.5 spike=0.4
- ENGC.CA: score=12.03 buy_ready=False sector_rank=10 price=37.2 support=32.5 resistance=43.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=53.57 liquidity=2889138.06 spike=0.15
- EOSB.CA: score=11.15 buy_ready=False sector_rank=10 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=9141.58 spike=0.13
- EPCO.CA: score=12.75 buy_ready=False sector_rank=10 price=8.49 support=7.77 resistance=9.98 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=43.12 liquidity=5414132.28 spike=1.1
- EPPK.CA: score=9.14 buy_ready=False sector_rank=10 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=23.4 buy_ready=False sector_rank=4 price=137.0 support=116.83 resistance=147.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=60.89 liquidity=131336009.0 spike=0.49
- ETRS.CA: score=23.14 buy_ready=False sector_rank=10 price=11.1 support=10.25 resistance=11.58 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=55.91 liquidity=11665778.5 spike=0.7
- EXPA.CA: score=18.15 buy_ready=False sector_rank=14 price=14.29 support=13.13 resistance=15.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=44.61 liquidity=29860755.46 spike=2.0
- FAIT.CA: score=27.15 buy_ready=False sector_rank=14 price=49.18 support=42.03 resistance=50.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=71.75 liquidity=10032621.7 spike=3.58
- FAITA.CA: score=6.65 buy_ready=False sector_rank=14 price=1.0 support=0.98 resistance=1.03 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=71.43 liquidity=41932.0 spike=1.23
- FERC.CA: score=4.27 buy_ready=False sector_rank=18 price=63.16 support=56.0 resistance=72.69 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=37.63 liquidity=457783.68 spike=0.05
- FWRY.CA: score=19.4 buy_ready=False sector_rank=5 price=17.25 support=15.27 resistance=18.5 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=50.57 liquidity=37046151.75 spike=0.41
- GBCO.CA: score=15.7 buy_ready=False sector_rank=19 price=21.89 support=20.9 resistance=23.67 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=38.64 liquidity=29407134.63 spike=0.33
- GDWA.CA: score=14.59 buy_ready=False sector_rank=10 price=0.52 support=0.45 resistance=0.59 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=36.73 liquidity=7452583.56 spike=0.88
- GGCC.CA: score=17.14 buy_ready=False sector_rank=10 price=0.54 support=0.5 resistance=0.62 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=43.33 liquidity=13122471.93 spike=0.7
- GIHD.CA: score=13.13 buy_ready=False sector_rank=10 price=47.39 support=39.21 resistance=57.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=49.47 liquidity=5996304.01 spike=0.35
- GMCI.CA: score=5.24 buy_ready=False sector_rank=10 price=1.54 support=1.34 resistance=1.75 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=56.0 liquidity=104661.48 spike=0.26
- GRCA.CA: score=22.14 buy_ready=False sector_rank=10 price=34.74 support=24.18 resistance=37.32 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=56.4 liquidity=13594700.64 spike=0.87
- GSSC.CA: score=1.63 buy_ready=False sector_rank=10 price=225.67 support=223.0 resistance=296.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=23.6 liquidity=1495289.41 spike=0.6
- HDBK.CA: score=16.43 buy_ready=False sector_rank=14 price=99.26 support=92.9 resistance=111.2 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=49.56 liquidity=71225106.39 spike=2.14
- HELI.CA: score=16.4 buy_ready=False sector_rank=7 price=6.57 support=5.93 resistance=7.2 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=40.35 liquidity=44071745.11 spike=0.74
- HRHO.CA: score=21.17 buy_ready=False sector_rank=8 price=26.82 support=21.87 resistance=27.36 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=74.06 liquidity=88096511.24 spike=0.67
- ICID.CA: score=17.04 buy_ready=False sector_rank=10 price=17.5 support=16.01 resistance=17.98 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=57.53 liquidity=3228365.0 spike=1.34
- IDRE.CA: score=12.48 buy_ready=False sector_rank=10 price=40.34 support=34.5 resistance=47.25 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=49.62 liquidity=5347914.16 spike=0.75
- IFAP.CA: score=1.79 buy_ready=False sector_rank=17 price=15.93 support=15.12 resistance=19.4 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=23.1 liquidity=2955986.79 spike=0.45
- INFI.CA: score=21.14 buy_ready=False sector_rank=10 price=144.44 support=109.02 resistance=178.25 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=65.81 liquidity=33526980.05 spike=0.49
- IRON.CA: score=9.43 buy_ready=False sector_rank=18 price=24.08 support=23.13 resistance=27.22 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=48.97 liquidity=3623702.87 spike=0.51
- ISMA.CA: score=15.56 buy_ready=False sector_rank=10 price=20.38 support=18.1 resistance=22.54 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=49.36 liquidity=6421370.9 spike=0.61
- ISMQ.CA: score=3.42 buy_ready=False sector_rank=18 price=6.56 support=6.24 resistance=7.34 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=34.4 liquidity=4613077.24 spike=0.44
- ISPH.CA: score=15.97 buy_ready=False sector_rank=15 price=10.14 support=9.02 resistance=10.72 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=43.68 liquidity=31992187.8 spike=0.52
- JUFO.CA: score=13.14 buy_ready=False sector_rank=9 price=22.17 support=21.54 resistance=25.51 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=35.93 liquidity=7988516.13 spike=0.3
- KABO.CA: score=21.4 buy_ready=False sector_rank=3 price=7.48 support=6.37 resistance=7.87 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=59.82 liquidity=11898810.03 spike=0.58
- KWIN.CA: score=8.54 buy_ready=False sector_rank=10 price=67.64 support=50.52 resistance=85.83 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=44.64 liquidity=1404612.23 spike=0.11
- KZPC.CA: score=5.84 buy_ready=False sector_rank=10 price=10.4 support=9.9 resistance=14.77 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=19.08 liquidity=5699303.79 spike=0.5
- LCSW.CA: score=26.7 buy_ready=False sector_rank=2 price=43.96 support=34.0 resistance=44.38 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=68.33 liquidity=33034884.27 spike=1.65
- LUTS.CA: score=15.14 buy_ready=False sector_rank=10 price=0.66 support=0.6 resistance=0.84 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=35.93 liquidity=31942190.22 spike=0.52
- MAAL.CA: score=19.12 buy_ready=False sector_rank=10 price=6.35 support=5.66 resistance=7.55 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=41.31 liquidity=69070396.76 spike=1.99
- MASR.CA: score=15.14 buy_ready=False sector_rank=10 price=6.55 support=6.0 resistance=7.11 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=45.41 liquidity=20277208.94 spike=0.81
- MBSC.CA: score=25.4 buy_ready=False sector_rank=2 price=342.11 support=294.88 resistance=397.9 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=59.79 liquidity=36466529.67 spike=0.63
- MCQE.CA: score=21.4 buy_ready=False sector_rank=2 price=177.61 support=157.11 resistance=205.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=54.98 liquidity=23581457.39 spike=0.55
- MCRO.CA: score=17.14 buy_ready=False sector_rank=10 price=1.32 support=1.21 resistance=1.48 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=30598958.18 spike=0.68
- MENA.CA: score=17.32 buy_ready=False sector_rank=7 price=6.71 support=5.5 resistance=7.9 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=61.69 liquidity=3918888.29 spike=0.37
- MEPA.CA: score=15.41 buy_ready=False sector_rank=10 price=1.35 support=1.19 resistance=1.5 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=6277285.46 spike=0.59
- MFPC.CA: score=13.81 buy_ready=False sector_rank=18 price=36.79 support=36.02 resistance=45.25 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=36.75 liquidity=44234567.97 spike=0.57
- MFSC.CA: score=7.81 buy_ready=False sector_rank=10 price=34.48 support=31.12 resistance=39.48 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=42.82 liquidity=673153.03 spike=0.37
- MHOT.CA: score=8.57 buy_ready=False sector_rank=16 price=15.23 support=14.22 resistance=17.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=40.59 liquidity=4692271.48 spike=0.77
- MICH.CA: score=22.55 buy_ready=False sector_rank=10 price=46.55 support=39.0 resistance=48.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=66.59 liquidity=9252929.55 spike=1.08
- MILS.CA: score=11.96 buy_ready=False sector_rank=10 price=134.87 support=109.05 resistance=163.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=45.18 liquidity=4822681.29 spike=0.52
- MIPH.CA: score=7.31 buy_ready=False sector_rank=15 price=775.79 support=730.0 resistance=820.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=49.74 liquidity=338244.43 spike=0.3
- MOED.CA: score=16.54 buy_ready=False sector_rank=10 price=0.49 support=0.44 resistance=0.54 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=46.39 liquidity=7401229.15 spike=0.64
- MOIL.CA: score=12.72 buy_ready=False sector_rank=12 price=0.68 support=0.61 resistance=0.71 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=63.27 liquidity=51549.68 spike=0.26
- MOIN.CA: score=12.04 buy_ready=False sector_rank=10 price=30.8 support=27.01 resistance=35.5 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=56.47 liquidity=1904610.35 spike=0.19
- MOSC.CA: score=14.73 buy_ready=False sector_rank=10 price=282.11 support=227.0 resistance=309.1 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=53.31 liquidity=1596460.41 spike=0.14
- MPCI.CA: score=19.14 buy_ready=False sector_rank=10 price=317.0 support=276.75 resistance=362.04 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=52.96 liquidity=79901118.0 spike=0.73
- MPCO.CA: score=16.84 buy_ready=False sector_rank=17 price=1.94 support=1.67 resistance=2.58 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=52.25 liquidity=41817954.47 spike=0.43
- MPRC.CA: score=26.88 buy_ready=False sector_rank=10 price=39.48 support=30.58 resistance=40.8 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=51.8 liquidity=70391220.5 spike=2.87
- MTIE.CA: score=15.7 buy_ready=False sector_rank=19 price=6.78 support=6.15 resistance=7.72 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=44.4 liquidity=10807469.49 spike=0.27
- NAHO.CA: score=5.14 buy_ready=False sector_rank=10 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=46.15 liquidity=3720.0 spike=0.33
- NCCW.CA: score=10.44 buy_ready=False sector_rank=10 price=5.34 support=4.87 resistance=6.34 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=48.59 liquidity=5302241.01 spike=0.29
- NEDA.CA: score=9.15 buy_ready=False sector_rank=10 price=2.46 support=2.26 resistance=2.54 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=10304.94 spike=0.06
- NHPS.CA: score=7.42 buy_ready=False sector_rank=10 price=57.44 support=53.09 resistance=69.97 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=41.71 liquidity=2284216.43 spike=0.33
- NINH.CA: score=10.63 buy_ready=False sector_rank=10 price=14.99 support=13.71 resistance=18.5 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=41.24 liquidity=3494123.98 spike=0.33
- NIPH.CA: score=14.97 buy_ready=False sector_rank=15 price=279.0 support=254.57 resistance=364.88 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=47.29 liquidity=63632088.0 spike=0.43
- OBRI.CA: score=24.14 buy_ready=False sector_rank=10 price=23.54 support=20.25 resistance=26.2 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=47.9 liquidity=31071600.67 spike=4.04
- OCDI.CA: score=15.4 buy_ready=False sector_rank=7 price=23.83 support=21.6 resistance=26.64 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=43.73 liquidity=21991062.66 spike=0.85
- OCPH.CA: score=8.14 buy_ready=False sector_rank=10 price=190.03 support=163.01 resistance=224.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=50.08 liquidity=1007919.11 spike=0.21
- ODIN.CA: score=11.97 buy_ready=False sector_rank=10 price=2.07 support=1.84 resistance=2.28 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=43.18 liquidity=4831564.07 spike=0.65
- OFH.CA: score=16.23 buy_ready=False sector_rank=10 price=0.72 support=0.67 resistance=0.81 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=42.51 liquidity=8096431.45 spike=0.46
- OIH.CA: score=14.5 buy_ready=False sector_rank=20 price=1.6 support=1.46 resistance=1.84 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=35.48 liquidity=27256427.61 spike=0.69
- OLFI.CA: score=10.7 buy_ready=False sector_rank=9 price=20.4 support=18.17 resistance=21.24 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=53.25 liquidity=1542831.57 spike=0.23
- ORAS.CA: score=5.0 buy_ready=False sector_rank=21 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=25.28 buy_ready=False sector_rank=7 price=10.88 support=9.16 resistance=11.01 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=58.19 liquidity=282222317.85 spike=2.94
- ORWE.CA: score=12.14 buy_ready=False sector_rank=3 price=24.31 support=22.2 resistance=26.75 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=43.24 liquidity=4737289.6 spike=0.26
- PHAR.CA: score=14.97 buy_ready=False sector_rank=15 price=100.0 support=92.11 resistance=113.97 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=43.95 liquidity=13042800.0 spike=0.23
- PHDC.CA: score=19.92 buy_ready=False sector_rank=7 price=11.11 support=10.33 resistance=12.8 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=36.53 liquidity=316790563.54 spike=2.26
- PHTV.CA: score=8.19 buy_ready=False sector_rank=10 price=330.0 support=307.0 resistance=349.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=67.53 liquidity=57750.0 spike=0.04
- POUL.CA: score=12.16 buy_ready=False sector_rank=9 price=7.0 support=6.63 resistance=10.4 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=16.96 liquidity=50479744.0 spike=0.45
- PRCL.CA: score=14.4 buy_ready=False sector_rank=2 price=18.38 support=16.78 resistance=23.06 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=28.81 liquidity=11290539.4 spike=0.42
- PRDC.CA: score=23.78 buy_ready=False sector_rank=7 price=6.6 support=5.62 resistance=7.08 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=55.27 liquidity=19591644.32 spike=1.19
- PRMH.CA: score=9.06 buy_ready=False sector_rank=10 price=2.06 support=1.78 resistance=2.66 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=52.59 liquidity=3922627.17 spike=0.35
- RACC.CA: score=23.7 buy_ready=False sector_rank=10 price=8.3 support=6.9 resistance=8.55 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=56.54 liquidity=20989961.78 spike=3.28
- RAKT.CA: score=9.99 buy_ready=False sector_rank=10 price=22.47 support=20.55 resistance=23.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=87.5 liquidity=234002.57 spike=1.31
- RAYA.CA: score=25.5 buy_ready=False sector_rank=1 price=6.2 support=5.02 resistance=6.33 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=60.88 liquidity=36094824.09 spike=1.05
- RMDA.CA: score=7.94 buy_ready=False sector_rank=15 price=5.08 support=4.86 resistance=5.72 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=30.17 liquidity=7974782.0 spike=0.31
- ROTO.CA: score=16.95 buy_ready=False sector_rank=10 price=31.97 support=28.7 resistance=36.8 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=39.74 liquidity=9629395.76 spike=1.09
- RREI.CA: score=23.06 buy_ready=False sector_rank=10 price=2.75 support=2.41 resistance=3.06 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=43.24 liquidity=29038622.25 spike=2.96
- RTVC.CA: score=11.14 buy_ready=False sector_rank=10 price=3.11 support=2.66 resistance=3.15 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- RUBX.CA: score=16.14 buy_ready=False sector_rank=10 price=12.44 support=11.75 resistance=15.98 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=44.32 liquidity=16135102.42 spike=0.39
- SAUD.CA: score=15.46 buy_ready=False sector_rank=14 price=22.17 support=19.3 resistance=24.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=53.43 liquidity=5313417.41 spike=0.24
- SCEM.CA: score=28.06 buy_ready=False sector_rank=2 price=100.5 support=82.8 resistance=106.55 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=61.45 liquidity=113884389.0 spike=2.33
- SCFM.CA: score=10.03 buy_ready=False sector_rank=10 price=213.11 support=193.4 resistance=240.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=43.31 liquidity=2898296.01 spike=0.85
- SCTS.CA: score=-0.12 buy_ready=False sector_rank=13 price=453.66 support=445.25 resistance=547.9 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=12.81 liquidity=711338.89 spike=0.23
- SDTI.CA: score=21.14 buy_ready=False sector_rank=10 price=86.0 support=80.22 resistance=90.99 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=47.59 liquidity=14102538.0 spike=0.75
- SEIG.CA: score=9.48 buy_ready=False sector_rank=10 price=218.73 support=192.0 resistance=280.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=38.35 liquidity=340343.87 spike=0.03
- SIPC.CA: score=9.88 buy_ready=False sector_rank=10 price=4.81 support=4.2 resistance=5.89 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=34.36 liquidity=8747937.28 spike=0.24
- SKPC.CA: score=18.05 buy_ready=False sector_rank=18 price=15.0 support=13.85 resistance=15.46 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=52.63 liquidity=32876295.0 spike=1.12
- SMFR.CA: score=15.74 buy_ready=False sector_rank=10 price=214.29 support=178.0 resistance=264.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=37.08 liquidity=2601266.23 spike=0.29
- SNFC.CA: score=17.01 buy_ready=False sector_rank=10 price=11.27 support=10.45 resistance=11.48 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=54.95 liquidity=3877477.47 spike=0.41
- SPIN.CA: score=27.82 buy_ready=False sector_rank=3 price=15.6 support=13.3 resistance=16.48 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=59.35 liquidity=15103795.57 spike=2.71
- SPMD.CA: score=3.53 buy_ready=False sector_rank=10 price=0.32 support=0.31 resistance=0.37 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=34.48 liquidity=3393602.23 spike=0.33
- SUGR.CA: score=14.43 buy_ready=False sector_rank=9 price=49.83 support=46.5 resistance=55.99 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=58.14 liquidity=4269883.03 spike=0.21
- SVCE.CA: score=15.14 buy_ready=False sector_rank=10 price=8.7 support=7.97 resistance=10.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=39.74 liquidity=42713614.76 spike=0.76
- SWDY.CA: score=18.82 buy_ready=False sector_rank=11 price=116.4 support=106.0 resistance=123.45 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=46.01 liquidity=16806530.62 spike=0.38
- TALM.CA: score=7.28 buy_ready=False sector_rank=13 price=20.02 support=17.9 resistance=21.5 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=47.37 liquidity=2110608.55 spike=0.14
- TMGH.CA: score=15.72 buy_ready=False sector_rank=7 price=81.0 support=76.5 resistance=86.48 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=43.61 liquidity=247756239.0 spike=1.16
- TRTO.CA: score=8.14 buy_ready=False sector_rank=10 price=0.06 support=0.05 resistance=0.06 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=58.33 liquidity=1406.4 spike=0.39
- UEFM.CA: score=5.69 buy_ready=False sector_rank=10 price=475.65 support=422.11 resistance=540.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=45.54 liquidity=555559.19 spike=0.33
- UEGC.CA: score=15.14 buy_ready=False sector_rank=10 price=1.46 support=1.3 resistance=1.59 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=48.0 liquidity=23787577.68 spike=0.99
- UNIP.CA: score=15.72 buy_ready=False sector_rank=10 price=0.31 support=0.27 resistance=0.33 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=53.57 liquidity=6345786.23 spike=1.12
- UNIT.CA: score=26.4 buy_ready=False sector_rank=7 price=17.2 support=14.16 resistance=19.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=45.12 liquidity=31019444.58 spike=8.02
- WCDF.CA: score=8.86 buy_ready=False sector_rank=10 price=508.9 support=488.56 resistance=565.0 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=46.04 liquidity=1223395.59 spike=1.25
- WKOL.CA: score=8.01 buy_ready=False sector_rank=10 price=164.51 support=157.33 resistance=194.85 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=36.99 liquidity=873712.58 spike=0.09
- ZEOT.CA: score=23.14 buy_ready=False sector_rank=10 price=12.9 support=9.87 resistance=13.98 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=61.05 liquidity=17720432.78 spike=0.88
- ZMID.CA: score=15.5 buy_ready=False sector_rank=7 price=6.51 support=6.01 resistance=7.2 source=Yahoo Finance as_of=2026-11-28T22:00:00+00:00 freshness=FRESH RSI=38.16 liquidity=92795222.84 spike=1.05

## Backtesting Lite
- AREH.CA: 180d return=15.24%, max drawdown=-44.44%, MA20>MA50 days last20=0, as_of=2026-11-28T22:00:00+00:00
- SCEM.CA: 180d return=77.15%, max drawdown=-29.64%, MA20>MA50 days last20=9, as_of=2026-11-28T22:00:00+00:00
- SPIN.CA: 180d return=11.99%, max drawdown=-35.22%, MA20>MA50 days last20=0, as_of=2026-11-28T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- AREH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Real Estate Egyptian Consortium S.A.E summary=Evidence rejected for AREH.CA: source text did not clearly match AREH.CA / Real Estate Egyptian Consortium S.A.E.
- SCEM.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Sinai Cement summary=Evidence rejected for SCEM.CA: source text did not clearly match SCEM.CA / Sinai Cement.
- SPIN.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Alexandria Spinning and Weaving summary=Evidence rejected for SPIN.CA: source text did not clearly match SPIN.CA / Alexandria Spinning and Weaving.
- ARAB.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Arab Developers Holding summary=Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- FAIT.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Faisal Islamic Bank of Egypt summary=Evidence rejected for FAIT.CA: source text did not clearly match FAIT.CA / Faisal Islamic Bank of Egypt.
- AJWA.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=AJWA For Food Industries Co. Egypt summary=Evidence rejected for AJWA.CA: source text did not clearly match AJWA.CA / AJWA For Food Industries Co. Egypt.
- MPRC.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Egyptian Media Production City summary=Evidence rejected for MPRC.CA: source text did not clearly match MPRC.CA / Egyptian Media Production City.
- LCSW.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Lecico Egypt summary=Evidence rejected for LCSW.CA: source text did not clearly match LCSW.CA / Lecico Egypt.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for AREH.CA.
- No Yahoo or Mubasher evidence found for AREH.CA.
- Evidence rejected for AREH.CA: source text did not clearly match AREH.CA / Real Estate Egyptian Consortium S.A.E.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for SCEM.CA.
- No Yahoo or Mubasher evidence found for SCEM.CA.
- Evidence rejected for SCEM.CA: source text did not clearly match SCEM.CA / Sinai Cement.
- Mubasher stock page returned no evidence titles for SPIN.CA.
- No Yahoo or Mubasher evidence found for SPIN.CA.
- Evidence rejected for SPIN.CA: source text did not clearly match SPIN.CA / Alexandria Spinning and Weaving.
- Mubasher stock page returned no evidence titles for ARAB.CA.
- No Yahoo or Mubasher evidence found for ARAB.CA.
- Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- Mubasher stock page returned no evidence titles for FAIT.CA.
- No Yahoo or Mubasher evidence found for FAIT.CA.
- Evidence rejected for FAIT.CA: source text did not clearly match FAIT.CA / Faisal Islamic Bank of Egypt.
- Mubasher stock page returned no evidence titles for AJWA.CA.
- No Yahoo or Mubasher evidence found for AJWA.CA.
- Evidence rejected for AJWA.CA: source text did not clearly match AJWA.CA / AJWA For Food Industries Co. Egypt.
- Mubasher stock page returned no evidence titles for MPRC.CA.
- No Yahoo or Mubasher evidence found for MPRC.CA.
- Evidence rejected for MPRC.CA: source text did not clearly match MPRC.CA / Egyptian Media Production City.
- Mubasher stock page returned no evidence titles for LCSW.CA.
- No Yahoo or Mubasher evidence found for LCSW.CA.
- Evidence rejected for LCSW.CA: source text did not clearly match LCSW.CA / Lecico Egypt.
