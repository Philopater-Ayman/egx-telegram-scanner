# Telegram-First EGX Scanner Report

Scan phase: Open liquidity confirmation
Generated UTC: 2026-12-09T20:49:05.460088+00:00
Generated Cairo: 2026-12-09 22:49
Run timing: target 09:15 Cairo | generated Cairo 2026-12-09 22:49 | cron 15 6 * * 0-4
Trigger: scheduled cron=15 6 * * 0-4 mapped to open_confirm; Cairo now 2026-12-09 22:43

## Control Center
- Action tickets: 0 prioritized signal(s)
- BUY-ready candidates: 0
- Data quality issues: 3
- Tradeable price/liquidity tickers: 187/187
- Top sector: Technology & Distribution

## Market Context
- Market trend: Unavailable
- Source: Market context unavailable
- As of: None
- Freshness: MISSING
- EGX30 regime: MIXED / above MA20 45.0% / above MA50 55.0%
- EGX70 regime: BEARISH / above MA20 25.0% / above MA50 30.0%
- Sector breadth: 14.29%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- TMGH.CA: liquidity=614977815.01 spike=2.03 score=24.22
- CCAP.CA: liquidity=321846525.71 spike=1.0 score=8.22
- ABUK.CA: liquidity=244430208.75 spike=1.41 score=8.63
- ETEL.CA: liquidity=198064039.25 spike=0.38 score=14.85
- HRHO.CA: liquidity=196836927.41 spike=1.17 score=20.23

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- NCCW.CA: spike=4.89 liquidity=99716495.73 outlook=CONSTRUCTIVE score=61.1 buy_ready=False
- SAUD.CA: spike=3.3 liquidity=73478108.0 outlook=BULLISH_WATCH score=100 buy_ready=False
- ATLC.CA: spike=3.1 liquidity=38954806.81 outlook=BULLISH_WATCH score=90.22 buy_ready=False
- CCRS.CA: spike=2.93 liquidity=66963408.74 outlook=CONSTRUCTIVE score=64.1 buy_ready=False
- EBSC.CA: spike=2.72 liquidity=6038674.86 outlook=CONSTRUCTIVE score=63.1 buy_ready=False

## Sector Leaderboard
- #1 Technology & Distribution: score=5.53 5d=-7.29% 20d=5.95% aboveMA50=100.0%
- #2 Agriculture & Food Production: score=5.49 5d=3.97% 20d=-4.02% aboveMA50=50.0%
- #3 Banking & Financials: score=4.97 5d=0.12% 20d=1.77% aboveMA50=60.0%
- #4 Transportation & Logistics: score=4.51 5d=-0.23% 20d=1.92% aboveMA50=50.0%
- #5 Food, Beverages & Tobacco: score=3.14 5d=-0.72% 20d=-1.93% aboveMA50=57.14%
- #6 Real Estate: score=2.89 5d=-1.66% 20d=-0.58% aboveMA50=46.15%
- #7 Fintech & Payments: score=2.84 5d=-2.44% 20d=0.0% aboveMA50=50.0%
- #8 Education: score=2.78 5d=-1.17% 20d=-1.09% aboveMA50=66.67%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- SAUD.CA: BULLISH_WATCH score=100 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=No major short-term scanner risk flags.
- CIEB.CA: BULLISH_WATCH score=95.97 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=close to resistance
- ADIB.CA: BULLISH_WATCH score=90.97 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- MPCO.CA: BULLISH_WATCH score=90.49 liquidity=TRADEABLE sector=LEADING risk=No major short-term scanner risk flags.
- ATLC.CA: BULLISH_WATCH score=90.22 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- SDTI.CA: BULLISH_WATCH score=88.1 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- RAYA.CA: BULLISH_WATCH score=85.53 liquidity=TRADEABLE sector=LEADING risk=No major short-term scanner risk flags.
- SCTS.CA: BULLISH_WATCH score=84.78 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- FAIT.CA: BULLISH_WATCH score=82.97 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling; momentum is extended
- SUGR.CA: BULLISH_WATCH score=78.14 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=momentum is extended; close to resistance

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=7.63 buy_ready=False sector_rank=13 price=222.91 support=201.06 resistance=269.99 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=44.71 liquidity=2587539.32 spike=0.32
- ABUK.CA: score=8.63 buy_ready=False sector_rank=18 price=68.25 support=68.05 resistance=84.6 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=25.28 liquidity=244430208.75 spike=1.41
- ACAMD.CA: score=14.24 buy_ready=False sector_rank=13 price=1.88 support=1.82 resistance=2.1 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=43.4 liquidity=130881828.39 spike=1.6
- ACGC.CA: score=8.52 buy_ready=False sector_rank=12 price=13.37 support=12.74 resistance=14.2 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=44.64 liquidity=4249373.69 spike=0.44
- ADCI.CA: score=0.63 buy_ready=False sector_rank=13 price=228.78 support=217.26 resistance=264.37 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=18.23 liquidity=1592080.01 spike=0.97
- ADIB.CA: score=23.99 buy_ready=False sector_rank=3 price=47.58 support=44.5 resistance=50.44 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=57.56 liquidity=38244282.09 spike=0.67
- ADPC.CA: score=8.66 buy_ready=False sector_rank=13 price=2.93 support=2.71 resistance=3.25 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=49.3 liquidity=3615083.89 spike=0.56
- AFDI.CA: score=12.87 buy_ready=False sector_rank=13 price=50.63 support=40.0 resistance=54.9 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=73.98 liquidity=3830058.32 spike=0.41
- AFMC.CA: score=12.67 buy_ready=False sector_rank=13 price=129.0 support=125.01 resistance=166.23 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=39.94 liquidity=8625972.0 spike=0.37
- AJWA.CA: score=19.04 buy_ready=False sector_rank=13 price=309.05 support=232.0 resistance=327.7 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=68.62 liquidity=27632468.46 spike=0.43
- ALCN.CA: score=10.09 buy_ready=False sector_rank=4 price=31.5 support=30.35 resistance=33.89 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=44.9 liquidity=4285071.0 spike=0.48
- ALUM.CA: score=5.89 buy_ready=False sector_rank=13 price=19.61 support=17.93 resistance=22.5 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=49.86 liquidity=848289.41 spike=0.25
- AMER.CA: score=17.16 buy_ready=False sector_rank=6 price=3.77 support=3.37 resistance=4.74 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=40.37 liquidity=65125411.32 spike=0.7
- AMES.CA: score=8.04 buy_ready=False sector_rank=13 price=33.9 support=33.75 resistance=54.49 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=34.51 liquidity=92613278.67 spike=0.43
- AMIA.CA: score=5.02 buy_ready=False sector_rank=13 price=15.12 support=14.5 resistance=18.4 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=28.92 liquidity=5977964.11 spike=0.54
- AMOC.CA: score=8.96 buy_ready=False sector_rank=17 price=11.5 support=11.43 resistance=13.77 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=20.27 liquidity=106359900.5 spike=1.06
- APSW.CA: score=5.36 buy_ready=False sector_rank=13 price=7.34 support=7.21 resistance=8.07 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=38.46 liquidity=282670.75 spike=1.02
- ARAB.CA: score=18.16 buy_ready=False sector_rank=6 price=0.26 support=0.24 resistance=0.29 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=53.85 liquidity=43839662.29 spike=0.6
- ARCC.CA: score=14.97 buy_ready=False sector_rank=16 price=65.89 support=64.35 resistance=74.2 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=40.26 liquidity=37525672.45 spike=1.56
- AREH.CA: score=17.7 buy_ready=False sector_rank=13 price=1.1 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=58.7 liquidity=24339898.53 spike=1.33
- ASCM.CA: score=19.04 buy_ready=False sector_rank=13 price=53.3 support=42.51 resistance=61.9 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=66.68 liquidity=16037276.87 spike=0.61
- ASPI.CA: score=15.04 buy_ready=False sector_rank=13 price=0.32 support=0.29 resistance=0.36 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=50.94 liquidity=18482284.94 spike=0.64
- ATLC.CA: score=26.09 buy_ready=False sector_rank=9 price=5.44 support=4.9 resistance=6.06 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=49.23 liquidity=38954806.81 spike=3.1
- ATQA.CA: score=9.81 buy_ready=False sector_rank=18 price=9.73 support=9.36 resistance=11.01 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=33.68 liquidity=23560279.27 spike=0.5
- AXPH.CA: score=0.4 buy_ready=False sector_rank=13 price=1293.65 support=1238.91 resistance=1415.42 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=34.15 liquidity=1357038.88 spike=0.35
- BINV.CA: score=8.45 buy_ready=False sector_rank=20 price=51.53 support=49.0 resistance=57.98 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=53.36 liquidity=3230003.38 spike=0.48
- BIOC.CA: score=12.04 buy_ready=False sector_rank=13 price=355.36 support=354.31 resistance=446.13 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=33.18 liquidity=66711374.69 spike=0.44
- BTFH.CA: score=15.89 buy_ready=False sector_rank=9 price=2.19 support=2.08 resistance=2.59 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=40.43 liquidity=45728992.61 spike=0.52
- CAED.CA: score=19.04 buy_ready=False sector_rank=13 price=100.65 support=89.03 resistance=116.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=49.44 liquidity=16873872.11 spike=0.78
- CANA.CA: score=19.99 buy_ready=False sector_rank=3 price=33.2 support=31.2 resistance=34.89 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=57.37 liquidity=11975837.88 spike=0.62
- CCAP.CA: score=8.22 buy_ready=False sector_rank=20 price=5.55 support=5.47 resistance=6.35 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=32.41 liquidity=321846525.71 spike=1.0
- CCRS.CA: score=24.9 buy_ready=False sector_rank=13 price=2.36 support=1.85 resistance=2.49 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=72.73 liquidity=66963408.74 spike=2.93
- CEFM.CA: score=4.77 buy_ready=False sector_rank=13 price=119.05 support=113.3 resistance=138.99 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=40.91 liquidity=732038.47 spike=0.47
- CERA.CA: score=15.04 buy_ready=False sector_rank=13 price=0.99 support=0.96 resistance=1.19 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=41.38 liquidity=12076305.24 spike=0.49
- CFGH.CA: score=5.04 buy_ready=False sector_rank=13 price=0.11 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=70.19 spike=0.03
- CICH.CA: score=3.18 buy_ready=False sector_rank=9 price=9.94 support=9.62 resistance=10.87 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=30.11 liquidity=2294400.4 spike=0.84
- CIEB.CA: score=25.25 buy_ready=False sector_rank=3 price=23.91 support=22.3 resistance=24.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=58.06 liquidity=17563162.12 spike=1.63
- CIRA.CA: score=15.28 buy_ready=False sector_rank=8 price=37.98 support=36.02 resistance=40.11 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=46.5 liquidity=5171812.5 spike=0.31
- CLHO.CA: score=13.41 buy_ready=False sector_rank=19 price=13.2 support=13.02 resistance=15.15 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=38.83 liquidity=36668609.47 spike=1.57
- CNFN.CA: score=7.49 buy_ready=False sector_rank=9 price=3.93 support=3.63 resistance=4.32 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=49.14 liquidity=1603164.93 spike=0.36
- COMI.CA: score=20.99 buy_ready=False sector_rank=3 price=126.11 support=123.86 resistance=131.36 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=42.94 liquidity=166119911.62 spike=0.5
- COPR.CA: score=22.12 buy_ready=False sector_rank=13 price=0.44 support=0.36 resistance=0.54 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=58.9 liquidity=69140546.76 spike=1.54
- COSG.CA: score=12.2 buy_ready=False sector_rank=13 price=1.32 support=1.27 resistance=1.49 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=53.06 liquidity=7157530.0 spike=0.38
- CPCI.CA: score=3.14 buy_ready=False sector_rank=13 price=539.67 support=530.51 resistance=580.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=12.47 liquidity=3382651.45 spike=1.36
- CSAG.CA: score=22.7 buy_ready=False sector_rank=4 price=35.0 support=32.2 resistance=36.81 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=64.28 liquidity=9613590.0 spike=1.14
- DAPH.CA: score=11.67 buy_ready=False sector_rank=13 price=85.14 support=79.01 resistance=98.1 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=48.82 liquidity=6625935.31 spike=0.37
- DEIN.CA: score=13.04 buy_ready=False sector_rank=13 price=10.35 support=7.9 resistance=12.42 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- DOMT.CA: score=7.92 buy_ready=False sector_rank=5 price=24.61 support=22.77 resistance=26.5 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=44.96 liquidity=666118.89 spike=0.35
- DSCW.CA: score=9.42 buy_ready=False sector_rank=13 price=1.39 support=1.38 resistance=1.66 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=18520119.34 spike=1.69
- DTPP.CA: score=15.04 buy_ready=False sector_rank=13 price=54.05 support=50.1 resistance=69.99 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=37.6 liquidity=20772441.66 spike=0.44
- EALR.CA: score=8.69 buy_ready=False sector_rank=13 price=290.71 support=274.0 resistance=337.99 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=47.31 liquidity=3651026.78 spike=0.8
- EASB.CA: score=1.76 buy_ready=False sector_rank=13 price=5.51 support=5.34 resistance=7.03 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=29.13 liquidity=1719020.89 spike=0.52
- EAST.CA: score=19.26 buy_ready=False sector_rank=5 price=34.37 support=31.6 resistance=36.09 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=52.67 liquidity=34473727.59 spike=0.09
- EBSC.CA: score=19.52 buy_ready=False sector_rank=13 price=1.65 support=1.4 resistance=1.7 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=62.26 liquidity=6038674.86 spike=2.72
- ECAP.CA: score=4.42 buy_ready=False sector_rank=13 price=27.33 support=26.86 resistance=30.4 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=41.21 liquidity=1382269.41 spike=0.68
- EDFM.CA: score=4.09 buy_ready=False sector_rank=13 price=356.4 support=312.0 resistance=378.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=35.25 liquidity=49896.0 spike=0.09
- EEII.CA: score=20.04 buy_ready=False sector_rank=13 price=2.05 support=1.84 resistance=2.29 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=56.41 liquidity=12169390.12 spike=0.95
- EFIC.CA: score=9.98 buy_ready=False sector_rank=18 price=155.08 support=146.11 resistance=174.7 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=40.57 liquidity=5175174.74 spike=0.44
- EFID.CA: score=21.26 buy_ready=False sector_rank=5 price=21.41 support=19.35 resistance=22.03 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=58.43 liquidity=21570639.08 spike=0.47
- EFIH.CA: score=15.14 buy_ready=False sector_rank=7 price=23.57 support=23.01 resistance=26.18 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=37.39 liquidity=29393510.23 spike=0.57
- EGAL.CA: score=7.81 buy_ready=False sector_rank=18 price=289.29 support=285.32 resistance=318.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=31.87 liquidity=43470741.71 spike=0.87
- EGAS.CA: score=6.36 buy_ready=False sector_rank=17 price=48.52 support=47.63 resistance=61.68 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=49.67 liquidity=1524498.41 spike=0.33
- EGBE.CA: score=8.99 buy_ready=False sector_rank=3 price=0.5 support=0.48 resistance=0.51 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=51.32 liquidity=2477.0 spike=0.04
- EGCH.CA: score=14.81 buy_ready=False sector_rank=18 price=9.9 support=9.61 resistance=11.3 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=42.81 liquidity=22823389.82 spike=0.86
- EGSA.CA: score=2.85 buy_ready=False sector_rank=10 price=8.92 support=8.85 resistance=9.12 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=16.67 liquidity=1070.4 spike=0.14
- EGTS.CA: score=16.16 buy_ready=False sector_rank=6 price=12.76 support=11.71 resistance=14.45 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=49.03 liquidity=12186412.7 spike=0.58
- EHDR.CA: score=12.13 buy_ready=False sector_rank=13 price=2.11 support=1.9 resistance=2.28 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=53.33 liquidity=6672454.78 spike=1.21
- ELEC.CA: score=14.86 buy_ready=False sector_rank=15 price=1.55 support=1.5 resistance=1.78 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=37.14 liquidity=10172184.69 spike=0.6
- ELKA.CA: score=6.99 buy_ready=False sector_rank=13 price=1.41 support=1.38 resistance=1.63 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=43.18 liquidity=3950138.88 spike=0.32
- ELNA.CA: score=7.04 buy_ready=False sector_rank=13 price=41.28 support=39.22 resistance=44.2 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ELSH.CA: score=15.18 buy_ready=False sector_rank=13 price=10.5 support=10.01 resistance=11.8 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=42.0 liquidity=15370162.5 spike=1.07
- ELWA.CA: score=0.77 buy_ready=False sector_rank=13 price=1.08 support=1.06 resistance=1.36 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=27.59 liquidity=733216.35 spike=0.78
- EMFD.CA: score=22.16 buy_ready=False sector_rank=6 price=12.75 support=11.5 resistance=13.09 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=54.03 liquidity=16078935.75 spike=0.24
- ENGC.CA: score=9.92 buy_ready=False sector_rank=13 price=36.82 support=36.07 resistance=43.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=37.27 liquidity=3875930.91 spike=0.21
- EOSB.CA: score=10.42 buy_ready=False sector_rank=13 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=100282.07 spike=1.64
- EPCO.CA: score=7.6 buy_ready=False sector_rank=13 price=8.35 support=8.02 resistance=9.98 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=46.7 liquidity=2560945.12 spike=0.73
- EPPK.CA: score=7.04 buy_ready=False sector_rank=13 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=14.85 buy_ready=False sector_rank=10 price=134.75 support=129.03 resistance=147.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=37.65 liquidity=198064039.25 spike=0.38
- ETRS.CA: score=16.05 buy_ready=False sector_rank=13 price=11.15 support=10.61 resistance=11.58 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=62.8 liquidity=7008443.76 spike=0.42
- EXPA.CA: score=10.99 buy_ready=False sector_rank=3 price=13.6 support=13.4 resistance=15.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=15.82 liquidity=14909190.82 spike=0.98
- FAIT.CA: score=13.49 buy_ready=False sector_rank=3 price=48.0 support=43.28 resistance=50.93 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=65.71 liquidity=1499808.0 spike=0.46
- FAITA.CA: score=16.01 buy_ready=False sector_rank=3 price=1.01 support=0.99 resistance=1.03 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=63.64 liquidity=23927.91 spike=0.77
- FERC.CA: score=6.61 buy_ready=False sector_rank=18 price=63.68 support=61.0 resistance=71.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=46.22 liquidity=1802080.33 spike=0.31
- FWRY.CA: score=19.14 buy_ready=False sector_rank=7 price=18.3 support=16.65 resistance=18.94 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=67.25 liquidity=58307786.97 spike=0.52
- GBCO.CA: score=14.06 buy_ready=False sector_rank=21 price=21.3 support=21.1 resistance=23.67 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=36.99 liquidity=64202095.6 spike=1.0
- GDWA.CA: score=9.78 buy_ready=False sector_rank=13 price=0.53 support=0.45 resistance=0.59 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=45.52 liquidity=4736480.57 spike=0.66
- GGCC.CA: score=7.26 buy_ready=False sector_rank=13 price=0.51 support=0.5 resistance=0.62 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=33.1 liquidity=7223872.25 spike=0.5
- GIHD.CA: score=9.08 buy_ready=False sector_rank=13 price=47.32 support=45.17 resistance=57.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=39.36 liquidity=4035165.65 spike=0.28
- GMCI.CA: score=-1.94 buy_ready=False sector_rank=13 price=1.49 support=1.46 resistance=1.75 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=14.29 liquidity=17579.02 spike=0.06
- GRCA.CA: score=7.92 buy_ready=False sector_rank=13 price=31.76 support=28.01 resistance=37.32 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=49.5 liquidity=2881902.42 spike=0.25
- GSSC.CA: score=0.98 buy_ready=False sector_rank=13 price=232.12 support=223.0 resistance=296.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=23.74 liquidity=936604.18 spike=0.43
- GTWL.CA: score=8.04 buy_ready=False sector_rank=13 price=48.87 support=37.25 resistance=158.99 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=17.63 liquidity=108383443.8 spike=0.54
- HDBK.CA: score=10.99 buy_ready=False sector_rank=3 price=98.96 support=98.12 resistance=111.2 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=34.12 liquidity=20098577.89 spike=0.37
- HELI.CA: score=18.3 buy_ready=False sector_rank=6 price=6.53 support=6.03 resistance=7.2 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=48.02 liquidity=111999220.24 spike=2.07
- HRHO.CA: score=20.23 buy_ready=False sector_rank=9 price=26.9 support=23.71 resistance=27.75 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=68.43 liquidity=196836927.41 spike=1.17
- ICID.CA: score=11.65 buy_ready=False sector_rank=13 price=17.37 support=16.01 resistance=18.5 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=58.55 liquidity=3149372.22 spike=1.23
- IDRE.CA: score=5.59 buy_ready=False sector_rank=13 price=39.31 support=38.01 resistance=47.25 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=43.95 liquidity=549671.75 spike=0.1
- IFAP.CA: score=15.33 buy_ready=False sector_rank=2 price=15.97 support=15.39 resistance=18.1 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=48.78 liquidity=6130547.73 spike=1.0
- INFI.CA: score=12.04 buy_ready=False sector_rank=13 price=135.5 support=123.4 resistance=178.25 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=24.75 liquidity=40554337.0 spike=0.54
- IRON.CA: score=11.87 buy_ready=False sector_rank=18 price=24.92 support=23.5 resistance=27.22 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=56.33 liquidity=5059333.18 spike=0.62
- ISMA.CA: score=6.59 buy_ready=False sector_rank=13 price=20.37 support=18.1 resistance=22.54 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=49.27 liquidity=1551297.78 spike=0.17
- ISMQ.CA: score=12.96 buy_ready=False sector_rank=18 price=6.8 support=6.32 resistance=7.34 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=47.21 liquidity=8148991.03 spike=0.84
- ISPH.CA: score=14.27 buy_ready=False sector_rank=19 price=10.21 support=9.7 resistance=10.72 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=43.92 liquidity=25417386.69 spike=0.67
- JUFO.CA: score=11.26 buy_ready=False sector_rank=5 price=22.0 support=21.57 resistance=25.51 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=31.46 liquidity=20452454.0 spike=0.93
- KABO.CA: score=16.27 buy_ready=False sector_rank=12 price=7.31 support=6.66 resistance=8.22 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=57.34 liquidity=20283678.19 spike=0.75
- KWIN.CA: score=4.35 buy_ready=False sector_rank=13 price=65.88 support=63.61 resistance=85.83 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=38.41 liquidity=1306729.75 spike=0.17
- KZPC.CA: score=4.47 buy_ready=False sector_rank=13 price=10.25 support=9.9 resistance=14.7 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=33.52 liquidity=6434324.75 spike=0.48
- LCSW.CA: score=14.06 buy_ready=False sector_rank=16 price=39.39 support=37.01 resistance=44.38 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=50.2 liquidity=7204942.96 spike=0.35
- LUTS.CA: score=8.04 buy_ready=False sector_rank=13 price=0.58 support=0.57 resistance=0.84 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=30.98 liquidity=47015110.87 spike=0.78
- MAAL.CA: score=15.04 buy_ready=False sector_rank=13 price=6.15 support=5.66 resistance=7.55 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=43.72 liquidity=25658888.95 spike=0.67
- MASR.CA: score=15.04 buy_ready=False sector_rank=13 price=6.36 support=6.0 resistance=7.11 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=44.19 liquidity=19929696.42 spike=0.82
- MBSC.CA: score=8.85 buy_ready=False sector_rank=16 price=324.1 support=321.09 resistance=397.9 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=34.99 liquidity=16463308.01 spike=0.35
- MCQE.CA: score=14.22 buy_ready=False sector_rank=16 price=175.61 support=167.03 resistance=205.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=48.66 liquidity=9367915.48 spike=0.28
- MCRO.CA: score=13.04 buy_ready=False sector_rank=13 price=1.27 support=1.22 resistance=1.48 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=39.29 liquidity=25179064.07 spike=0.6
- MENA.CA: score=4.29 buy_ready=False sector_rank=6 price=6.51 support=5.9 resistance=7.9 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=27.86 liquidity=1131112.54 spike=0.11
- MEPA.CA: score=8.4 buy_ready=False sector_rank=13 price=1.3 support=1.25 resistance=1.5 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=46.15 liquidity=3355944.68 spike=0.42
- MFPC.CA: score=14.81 buy_ready=False sector_rank=18 price=37.6 support=36.02 resistance=45.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=47.43 liquidity=87816751.64 spike=0.48
- MFSC.CA: score=5.52 buy_ready=False sector_rank=13 price=33.76 support=32.01 resistance=39.48 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=48.62 liquidity=484050.86 spike=0.39
- MHOT.CA: score=12.08 buy_ready=False sector_rank=11 price=15.6 support=14.22 resistance=17.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=45.07 liquidity=3378523.28 spike=0.59
- MICH.CA: score=19.1 buy_ready=False sector_rank=13 price=44.72 support=39.5 resistance=48.5 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=46.52 liquidity=25725896.22 spike=2.03
- MILS.CA: score=8.24 buy_ready=False sector_rank=13 price=131.15 support=124.0 resistance=163.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=40.27 liquidity=3195731.9 spike=0.44
- MIPH.CA: score=3.4 buy_ready=False sector_rank=19 price=767.96 support=748.0 resistance=820.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=45.03 liquidity=128249.32 spike=0.13
- MOED.CA: score=14.41 buy_ready=False sector_rank=13 price=0.51 support=0.44 resistance=0.54 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=56.74 liquidity=7371912.22 spike=0.63
- MOIL.CA: score=6.89 buy_ready=False sector_rank=17 price=0.68 support=0.64 resistance=0.71 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=44.33 liquidity=57336.24 spike=0.24
- MOIN.CA: score=6.37 buy_ready=False sector_rank=13 price=28.46 support=28.3 resistance=35.5 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=35.7 liquidity=2328340.99 spike=0.27
- MOSC.CA: score=10.32 buy_ready=False sector_rank=13 price=280.2 support=250.1 resistance=309.1 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=59.1 liquidity=1279673.46 spike=0.13
- MPCI.CA: score=17.5 buy_ready=False sector_rank=13 price=321.91 support=300.54 resistance=362.04 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=38.16 liquidity=114895474.69 spike=1.23
- MPCO.CA: score=25.74 buy_ready=False sector_rank=2 price=2.1 support=1.83 resistance=2.58 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=58.93 liquidity=127797993.2 spike=1.27
- MPRC.CA: score=18.39 buy_ready=False sector_rank=13 price=38.87 support=35.52 resistance=40.8 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=51.24 liquidity=7352260.3 spike=0.38
- MTIE.CA: score=14.06 buy_ready=False sector_rank=21 price=6.52 support=6.15 resistance=7.72 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=46.94 liquidity=11836205.85 spike=0.32
- NAHO.CA: score=-1.96 buy_ready=False sector_rank=13 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=27.27 liquidity=3126.16 spike=0.27
- NCCW.CA: score=22.04 buy_ready=False sector_rank=13 price=5.61 support=5.07 resistance=6.34 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=48.17 liquidity=99716495.73 spike=4.89
- NEDA.CA: score=7.06 buy_ready=False sector_rank=13 price=2.46 support=2.34 resistance=2.54 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=22427.82 spike=0.17
- NHPS.CA: score=8.11 buy_ready=False sector_rank=13 price=58.03 support=53.38 resistance=69.97 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=43.79 liquidity=3066653.32 spike=0.63
- NINH.CA: score=10.22 buy_ready=False sector_rank=13 price=14.24 support=13.71 resistance=17.9 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=32.6 liquidity=15101833.04 spike=2.09
- NIPH.CA: score=8.27 buy_ready=False sector_rank=19 price=251.0 support=250.01 resistance=364.88 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=17.64 liquidity=79386280.0 spike=0.67
- OBRI.CA: score=16.02 buy_ready=False sector_rank=13 price=22.86 support=20.25 resistance=26.2 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=50.2 liquidity=11413038.18 spike=1.49
- OCDI.CA: score=22.16 buy_ready=False sector_rank=6 price=25.34 support=22.16 resistance=26.64 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=48.36 liquidity=11526127.13 spike=0.42
- OCPH.CA: score=-0.61 buy_ready=False sector_rank=13 price=185.23 support=180.0 resistance=220.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=24.3 liquidity=1351808.51 spike=0.48
- ODIN.CA: score=6.88 buy_ready=False sector_rank=13 price=2.06 support=1.94 resistance=2.28 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=48.72 liquidity=1840061.99 spike=0.32
- OFH.CA: score=17.35 buy_ready=False sector_rank=13 price=0.75 support=0.67 resistance=0.81 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=54.35 liquidity=9308470.35 spike=0.64
- OIH.CA: score=14.22 buy_ready=False sector_rank=20 price=1.57 support=1.46 resistance=1.8 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=46.0 liquidity=10689937.25 spike=0.31
- OLFI.CA: score=7.59 buy_ready=False sector_rank=5 price=19.79 support=19.5 resistance=21.24 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=40.16 liquidity=3335881.71 spike=0.54
- ORAS.CA: score=5.0 buy_ready=False sector_rank=14 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=21.16 buy_ready=False sector_rank=6 price=11.04 support=9.52 resistance=11.41 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=64.54 liquidity=78392191.41 spike=0.8
- ORWE.CA: score=8.27 buy_ready=False sector_rank=12 price=23.31 support=23.27 resistance=26.75 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=19.59 liquidity=12730290.01 spike=0.88
- PHAR.CA: score=13.27 buy_ready=False sector_rank=19 price=99.32 support=98.11 resistance=113.97 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=36.83 liquidity=35218176.65 spike=0.79
- PHDC.CA: score=16.52 buy_ready=False sector_rank=6 price=11.5 support=10.81 resistance=12.8 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=147338598.0 spike=1.18
- PHTV.CA: score=11.5 buy_ready=False sector_rank=13 price=335.0 support=312.0 resistance=349.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=66.9 liquidity=1580530.0 spike=1.44
- POUL.CA: score=11.26 buy_ready=False sector_rank=5 price=6.68 support=6.63 resistance=10.4 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=24.24 liquidity=58318556.14 spike=0.66
- PRCL.CA: score=14.85 buy_ready=False sector_rank=16 price=18.89 support=16.78 resistance=23.06 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=49.75 liquidity=16750688.07 spike=0.71
- PRDC.CA: score=11.03 buy_ready=False sector_rank=6 price=6.34 support=5.8 resistance=7.08 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=46.07 liquidity=4872290.12 spike=0.32
- PRMH.CA: score=0.68 buy_ready=False sector_rank=13 price=2.04 support=1.98 resistance=2.66 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=27.12 liquidity=2638030.03 spike=0.26
- RACC.CA: score=9.17 buy_ready=False sector_rank=13 price=8.07 support=6.96 resistance=8.55 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=53.63 liquidity=2130487.99 spike=0.34
- RAKT.CA: score=1.8 buy_ready=False sector_rank=13 price=21.31 support=20.3 resistance=23.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=31.76 liquidity=640599.89 spike=2.56
- RAYA.CA: score=25.21 buy_ready=False sector_rank=1 price=6.23 support=5.56 resistance=6.75 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=59.06 liquidity=38998772.17 spike=0.84
- RMDA.CA: score=14.27 buy_ready=False sector_rank=19 price=5.11 support=4.92 resistance=5.72 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=43.42 liquidity=13131111.13 spike=0.84
- ROTO.CA: score=7.51 buy_ready=False sector_rank=13 price=31.28 support=29.52 resistance=36.8 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=47.35 liquidity=2465083.01 spike=0.41
- RREI.CA: score=15.86 buy_ready=False sector_rank=13 price=2.65 support=2.41 resistance=3.06 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=48.42 liquidity=11105101.0 spike=1.41
- RTVC.CA: score=9.04 buy_ready=False sector_rank=13 price=3.11 support=2.86 resistance=3.15 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- RUBX.CA: score=16.04 buy_ready=False sector_rank=13 price=12.4 support=12.03 resistance=15.98 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=41.94 liquidity=18655105.03 spike=0.51
- SAUD.CA: score=28.59 buy_ready=False sector_rank=3 price=23.5 support=21.7 resistance=24.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=54.01 liquidity=73478108.0 spike=3.3
- SCEM.CA: score=16.85 buy_ready=False sector_rank=16 price=95.89 support=92.17 resistance=106.55 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=45.94 liquidity=17766690.87 spike=0.42
- SCFM.CA: score=3.71 buy_ready=False sector_rank=13 price=191.28 support=190.0 resistance=240.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=20.24 liquidity=4625724.21 spike=1.52
- SCTS.CA: score=24.99 buy_ready=False sector_rank=8 price=510.93 support=445.25 resistance=563.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=59.1 liquidity=15347826.05 spike=2.44
- SDTI.CA: score=22.14 buy_ready=False sector_rank=13 price=88.75 support=80.22 resistance=97.96 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=58.19 liquidity=42636298.75 spike=1.55
- SEIG.CA: score=3.15 buy_ready=False sector_rank=13 price=217.21 support=211.5 resistance=254.5 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=34.76 liquidity=1114287.33 spike=0.26
- SIPC.CA: score=9.04 buy_ready=False sector_rank=13 price=4.64 support=4.57 resistance=5.89 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=31.55 liquidity=12650351.8 spike=0.56
- SKPC.CA: score=14.81 buy_ready=False sector_rank=18 price=14.67 support=13.85 resistance=15.55 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=49.0 liquidity=15353064.62 spike=0.44
- SMFR.CA: score=22.94 buy_ready=False sector_rank=13 price=231.71 support=201.0 resistance=255.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=62.37 liquidity=18394762.3 spike=1.95
- SNFC.CA: score=23.48 buy_ready=False sector_rank=13 price=11.79 support=11.0 resistance=11.92 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=71.11 liquidity=20754891.92 spike=2.22
- SPIN.CA: score=11.65 buy_ready=False sector_rank=12 price=15.22 support=13.79 resistance=16.48 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=52.43 liquidity=379267.19 spike=0.1
- SPMD.CA: score=11.42 buy_ready=False sector_rank=13 price=0.32 support=0.31 resistance=0.37 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=41.07 liquidity=6317006.18 spike=1.03
- SUGR.CA: score=26.38 buy_ready=False sector_rank=5 price=55.14 support=47.35 resistance=55.99 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=63.92 liquidity=56874593.49 spike=2.06
- SVCE.CA: score=15.04 buy_ready=False sector_rank=13 price=8.82 support=8.4 resistance=10.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=40.32 liquidity=20448119.71 spike=0.42
- SWDY.CA: score=16.86 buy_ready=False sector_rank=15 price=115.87 support=112.02 resistance=123.45 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=44.16 liquidity=26475832.15 spike=0.74
- TALM.CA: score=7.53 buy_ready=False sector_rank=8 price=20.01 support=19.15 resistance=21.5 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=47.74 liquidity=2416447.65 spike=0.28
- TMGH.CA: score=24.22 buy_ready=False sector_rank=6 price=90.7 support=76.6 resistance=91.54 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=69.18 liquidity=614977815.01 spike=2.03
- TRTO.CA: score=4.04 buy_ready=False sector_rank=13 price=0.06 support=0.06 resistance=0.06 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=6.0 spike=0.0
- UEFM.CA: score=-1.66 buy_ready=False sector_rank=13 price=465.92 support=463.5 resistance=540.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=24.93 liquidity=303313.93 spike=0.28
- UEGC.CA: score=12.23 buy_ready=False sector_rank=13 price=1.41 support=1.37 resistance=1.59 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=37.5 liquidity=9191462.66 spike=0.48
- UNIP.CA: score=13.18 buy_ready=False sector_rank=13 price=0.33 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=58.93 liquidity=2139124.55 spike=0.4
- UNIT.CA: score=10.06 buy_ready=False sector_rank=6 price=16.67 support=14.16 resistance=19.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=61.98 liquidity=901213.54 spike=0.22
- WCDF.CA: score=5.12 buy_ready=False sector_rank=13 price=498.12 support=466.66 resistance=565.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=36.33 liquidity=76710.48 spike=0.1
- WKOL.CA: score=7.46 buy_ready=False sector_rank=13 price=165.92 support=160.06 resistance=193.0 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=42.5 liquidity=2423261.57 spike=0.54
- ZEOT.CA: score=11.44 buy_ready=False sector_rank=13 price=12.85 support=10.75 resistance=13.98 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=68.8 liquidity=2395587.02 spike=0.12
- ZMID.CA: score=19.16 buy_ready=False sector_rank=6 price=6.8 support=6.01 resistance=7.2 source=Yahoo Finance as_of=2026-12-07T22:00:00+00:00 freshness=FRESH RSI=52.38 liquidity=73514353.26 spike=0.85

## Backtesting Lite
- SAUD.CA: 180d return=35.26%, max drawdown=-22.66%, MA20>MA50 days last20=6, as_of=2026-12-07T22:00:00+00:00
- SUGR.CA: 180d return=24.97%, max drawdown=-22.61%, MA20>MA50 days last20=3, as_of=2026-12-07T22:00:00+00:00
- ATLC.CA: 180d return=24.29%, max drawdown=-45.93%, MA20>MA50 days last20=0, as_of=2026-12-07T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- SAUD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Al Baraka Bank Egypt summary=Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- SUGR.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Delta Sugar summary=Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- ATLC.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Al Tawfeek Leasing summary=Evidence rejected for ATLC.CA: source text did not clearly match ATLC.CA / Al Tawfeek Leasing.
- MPCO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Mansoura Poultry summary=Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- CIEB.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Credit Agricole Egypt summary=Evidence rejected for CIEB.CA: source text did not clearly match CIEB.CA / Credit Agricole Egypt.
- RAYA.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Raya Holding summary=Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- SCTS.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Suez Canal Company for Technology Settling summary=Evidence rejected for SCTS.CA: source text did not clearly match SCTS.CA / Suez Canal Company for Technology Settling.
- CCRS.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Gulf Canadian Company for Arab Real Estate Investment summary=Evidence rejected for CCRS.CA: source text did not clearly match CCRS.CA / Gulf Canadian Company for Arab Real Estate Investment.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for SAUD.CA.
- No Yahoo or Mubasher evidence found for SAUD.CA.
- Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for SUGR.CA.
- No Yahoo or Mubasher evidence found for SUGR.CA.
- Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- Mubasher stock page returned no evidence titles for ATLC.CA.
- No Yahoo or Mubasher evidence found for ATLC.CA.
- Evidence rejected for ATLC.CA: source text did not clearly match ATLC.CA / Al Tawfeek Leasing.
- Mubasher stock page returned no evidence titles for MPCO.CA.
- No Yahoo or Mubasher evidence found for MPCO.CA.
- Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- Mubasher stock page returned no evidence titles for CIEB.CA.
- No Yahoo or Mubasher evidence found for CIEB.CA.
- Evidence rejected for CIEB.CA: source text did not clearly match CIEB.CA / Credit Agricole Egypt.
- Mubasher stock page returned no evidence titles for RAYA.CA.
- No Yahoo or Mubasher evidence found for RAYA.CA.
- Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- Mubasher stock page returned no evidence titles for SCTS.CA.
- No Yahoo or Mubasher evidence found for SCTS.CA.
- Evidence rejected for SCTS.CA: source text did not clearly match SCTS.CA / Suez Canal Company for Technology Settling.
- Mubasher stock page returned no evidence titles for CCRS.CA.
- No Yahoo or Mubasher evidence found for CCRS.CA.
- Evidence rejected for CCRS.CA: source text did not clearly match CCRS.CA / Gulf Canadian Company for Arab Real Estate Investment.
