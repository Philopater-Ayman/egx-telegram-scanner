# Telegram-First EGX Scanner Report

Scan phase: Open liquidity confirmation
Generated UTC: 2026-12-10T22:33:44.923818+00:00
Generated Cairo: 2026-12-11 00:33
Run timing: target 09:15 Cairo | generated Cairo 2026-12-11 00:33 | cron 15 6 * * 0-4
Trigger: scheduled cron=15 6 * * 0-4 mapped to open_confirm; Cairo now 2026-12-11 00:28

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
- EGX30 regime: BEARISH / above MA20 40.0% / above MA50 55.0%
- EGX70 regime: BEARISH / above MA20 22.5% / above MA50 30.0%
- Sector breadth: 14.29%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- COMI.CA: liquidity=392740074.0 spike=1.23 score=19.82
- ETEL.CA: liquidity=352525412.86 spike=0.67 score=23.4
- CCAP.CA: liquidity=181018139.65 spike=0.6 score=8.07
- TMGH.CA: liquidity=178569096.17 spike=0.6 score=20.02
- INFI.CA: liquidity=164212158.18 spike=2.01 score=20.76

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- EBSC.CA: spike=6.67 liquidity=20243349.56 outlook=CONSTRUCTIVE score=67 buy_ready=False
- ETRS.CA: spike=3.32 liquidity=63498052.04 outlook=BULLISH_WATCH score=90 buy_ready=False
- RAKT.CA: spike=3.07 liquidity=839533.06 outlook=NEUTRAL score=42 buy_ready=False
- SAUD.CA: spike=2.79 liquidity=68356001.0 outlook=BULLISH_WATCH score=90.4 buy_ready=False
- CLHO.CA: spike=2.33 liquidity=50805786.23 outlook=WEAK_OR_RISKY score=17 buy_ready=False

## Sector Leaderboard
- #1 Technology & Distribution: score=7.28 5d=-2.76% 20d=2.75% aboveMA50=100.0%
- #2 Telecommunications: score=6.04 5d=2.08% 20d=0.66% aboveMA50=100.0%
- #3 Transportation & Logistics: score=5.99 5d=-1.38% 20d=2.34% aboveMA50=50.0%
- #4 Fintech & Payments: score=5.72 5d=1.97% 20d=-0.88% aboveMA50=100.0%
- #5 Agriculture & Food Production: score=4.65 5d=3.97% 20d=-7.29% aboveMA50=50.0%
- #6 Banking & Financials: score=3.4 5d=-0.53% 20d=0.95% aboveMA50=50.0%
- #7 Education: score=2.71 5d=-1.73% 20d=-1.3% aboveMA50=66.67%
- #8 Tourism & Leisure: score=1.76 5d=-2.62% 20d=-3.65% aboveMA50=100.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- ETEL.CA: BULLISH_WATCH score=92.04 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- SAUD.CA: BULLISH_WATCH score=90.4 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- ETRS.CA: BULLISH_WATCH score=90 liquidity=ACCUMULATION_SPIKE sector=LAGGING risk=sector is not leading
- ATLC.CA: BULLISH_WATCH score=89.74 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- RAYA.CA: BULLISH_WATCH score=87.28 liquidity=TRADEABLE sector=LEADING risk=No major short-term scanner risk flags.
- MPCO.CA: BULLISH_WATCH score=79.65 liquidity=TRADEABLE sector=IMPROVING risk=No major short-term scanner risk flags.
- CSAG.CA: BULLISH_WATCH score=76.99 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=overheated RSI; close to resistance
- SMFR.CA: BULLISH_WATCH score=76 liquidity=TRADEABLE sector=LAGGING risk=sector is not leading
- CIEB.CA: BULLISH_WATCH score=73.4 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- SCTS.CA: BULLISH_WATCH score=72.71 liquidity=TRADEABLE sector=IMPROVING risk=No major short-term scanner risk flags.

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=6.69 buy_ready=False sector_rank=15 price=222.3 support=201.06 resistance=269.99 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=42.99 liquidity=1942902.03 spike=0.27
- ABUK.CA: score=7.18 buy_ready=False sector_rank=19 price=68.12 support=67.53 resistance=84.6 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=24.38 liquidity=79559735.41 spike=0.48
- ACAMD.CA: score=13.44 buy_ready=False sector_rank=15 price=1.87 support=1.82 resistance=2.1 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=44.23 liquidity=111750355.04 spike=1.35
- ACGC.CA: score=15.25 buy_ready=False sector_rank=10 price=13.55 support=12.74 resistance=14.2 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=48.33 liquidity=7714218.36 spike=0.91
- ADCI.CA: score=-0.41 buy_ready=False sector_rank=15 price=223.31 support=217.26 resistance=264.35 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=16.69 liquidity=849471.23 spike=0.55
- ADIB.CA: score=16.36 buy_ready=False sector_rank=6 price=46.7 support=44.5 resistance=50.4 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=53.59 liquidity=22239847.96 spike=0.43
- ADPC.CA: score=6.09 buy_ready=False sector_rank=15 price=2.92 support=2.71 resistance=3.25 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=53.03 liquidity=1349997.8 spike=0.23
- AFDI.CA: score=11.95 buy_ready=False sector_rank=15 price=49.0 support=40.0 resistance=54.9 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=69.59 liquidity=3203473.0 spike=0.35
- AFMC.CA: score=12.44 buy_ready=False sector_rank=15 price=126.31 support=125.01 resistance=166.23 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=39.0 liquidity=8691390.93 spike=0.4
- AJWA.CA: score=20.74 buy_ready=False sector_rank=15 price=305.82 support=232.0 resistance=327.7 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=61.82 liquidity=35896540.82 spike=0.57
- ALCN.CA: score=19.0 buy_ready=False sector_rank=3 price=30.61 support=30.35 resistance=33.89 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=39.19 liquidity=15868224.32 spike=1.8
- ALUM.CA: score=6.23 buy_ready=False sector_rank=15 price=18.96 support=17.93 resistance=22.5 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=46.26 liquidity=1490369.69 spike=0.45
- AMER.CA: score=16.02 buy_ready=False sector_rank=12 price=3.78 support=3.37 resistance=4.67 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=44.72 liquidity=61149928.94 spike=0.68
- AMES.CA: score=12.74 buy_ready=False sector_rank=15 price=34.41 support=33.04 resistance=54.49 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=38.18 liquidity=128388526.83 spike=0.61
- AMIA.CA: score=3.25 buy_ready=False sector_rank=15 price=14.86 support=14.5 resistance=18.32 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=27.86 liquidity=4510634.02 spike=0.45
- AMOC.CA: score=8.82 buy_ready=False sector_rank=14 price=11.37 support=11.22 resistance=13.77 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=20.2 liquidity=32065832.86 spike=0.34
- APSW.CA: score=5.62 buy_ready=False sector_rank=15 price=7.39 support=7.21 resistance=8.07 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=48.39 liquidity=320703.82 spike=1.28
- ARAB.CA: score=17.02 buy_ready=False sector_rank=12 price=0.26 support=0.24 resistance=0.29 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=54.35 liquidity=51291766.44 spike=0.72
- ARCC.CA: score=14.48 buy_ready=False sector_rank=16 price=64.5 support=64.14 resistance=74.2 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=38.95 liquidity=33445378.5 spike=1.38
- AREH.CA: score=14.74 buy_ready=False sector_rank=15 price=1.06 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=52.08 liquidity=18135234.8 spike=0.97
- ASCM.CA: score=18.74 buy_ready=False sector_rank=15 price=53.87 support=42.51 resistance=61.9 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=69.97 liquidity=19013685.47 spike=0.71
- ASPI.CA: score=14.74 buy_ready=False sector_rank=15 price=0.31 support=0.29 resistance=0.35 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=46.43 liquidity=16709150.09 spike=0.64
- ATLC.CA: score=23.44 buy_ready=False sector_rank=9 price=5.32 support=4.9 resistance=6.06 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=48.0 liquidity=24911895.64 spike=1.87
- ATQA.CA: score=14.18 buy_ready=False sector_rank=19 price=9.61 support=9.36 resistance=11.01 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=35.91 liquidity=23077924.07 spike=0.5
- AXPH.CA: score=0.84 buy_ready=False sector_rank=15 price=1288.48 support=1238.91 resistance=1415.42 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=32.95 liquidity=2098933.89 spike=0.59
- BINV.CA: score=6.69 buy_ready=False sector_rank=20 price=52.29 support=49.0 resistance=56.85 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=59.16 liquidity=1618480.11 spike=0.35
- BIOC.CA: score=11.74 buy_ready=False sector_rank=15 price=335.01 support=332.1 resistance=446.13 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=32.02 liquidity=78101553.6 spike=0.55
- BTFH.CA: score=15.7 buy_ready=False sector_rank=9 price=2.19 support=2.08 resistance=2.59 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=43.18 liquidity=35887189.3 spike=0.43
- CAED.CA: score=11.45 buy_ready=False sector_rank=15 price=97.87 support=89.03 resistance=115.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=50.27 liquidity=5707484.95 spike=0.35
- CANA.CA: score=16.36 buy_ready=False sector_rank=6 price=32.76 support=31.2 resistance=34.89 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=47.09 liquidity=13901148.37 spike=0.73
- CCAP.CA: score=8.07 buy_ready=False sector_rank=20 price=5.33 support=5.24 resistance=6.35 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=30.52 liquidity=181018139.65 spike=0.6
- CCRS.CA: score=20.9 buy_ready=False sector_rank=15 price=2.33 support=1.85 resistance=2.49 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=70.89 liquidity=49820328.65 spike=2.08
- CEFM.CA: score=3.91 buy_ready=False sector_rank=15 price=119.05 support=113.3 resistance=138.99 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=41.94 liquidity=168098.6 spike=0.13
- CERA.CA: score=14.73 buy_ready=False sector_rank=15 price=0.99 support=0.96 resistance=1.19 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=41.38 liquidity=9988883.29 spike=0.49
- CFGH.CA: score=2.74 buy_ready=False sector_rank=15 price=0.11 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=141.03 spike=0.08
- CICH.CA: score=1.29 buy_ready=False sector_rank=9 price=9.89 support=9.62 resistance=10.83 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=32.18 liquidity=590047.31 spike=0.23
- CIEB.CA: score=14.67 buy_ready=False sector_rank=6 price=23.47 support=22.3 resistance=24.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=54.78 liquidity=2312616.38 spike=0.22
- CIRA.CA: score=12.46 buy_ready=False sector_rank=7 price=38.35 support=36.02 resistance=40.11 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=49.94 liquidity=4377537.28 spike=0.28
- CLHO.CA: score=10.13 buy_ready=False sector_rank=18 price=13.15 support=13.0 resistance=14.97 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=32.55 liquidity=50805786.23 spike=2.33
- CNFN.CA: score=7.8 buy_ready=False sector_rank=9 price=3.85 support=3.63 resistance=4.29 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=49.14 liquidity=2108071.3 spike=0.55
- COMI.CA: score=19.82 buy_ready=False sector_rank=6 price=125.97 support=123.86 resistance=131.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=44.13 liquidity=392740074.0 spike=1.23
- COPR.CA: score=15.74 buy_ready=False sector_rank=15 price=0.43 support=0.36 resistance=0.54 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=57.53 liquidity=29655488.42 spike=0.67
- COSG.CA: score=7.62 buy_ready=False sector_rank=15 price=1.31 support=1.27 resistance=1.49 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=36.84 liquidity=4877028.92 spike=0.27
- CPCI.CA: score=-0.42 buy_ready=False sector_rank=15 price=535.43 support=530.51 resistance=580.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=11.82 liquidity=840625.09 spike=0.36
- CSAG.CA: score=26.98 buy_ready=False sector_rank=3 price=36.66 support=32.2 resistance=36.81 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=70.12 liquidity=21020513.97 spike=2.29
- DAPH.CA: score=7.33 buy_ready=False sector_rank=15 price=84.41 support=79.01 resistance=98.1 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=47.17 liquidity=2582777.29 spike=0.15
- DEIN.CA: score=12.74 buy_ready=False sector_rank=15 price=10.35 support=7.9 resistance=12.42 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=51.75 spike=0.73
- DOMT.CA: score=4.47 buy_ready=False sector_rank=11 price=23.79 support=22.77 resistance=26.5 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=37.8 liquidity=954026.62 spike=0.54
- DSCW.CA: score=8.37 buy_ready=False sector_rank=15 price=1.39 support=1.38 resistance=1.66 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=37.14 liquidity=5622601.37 spike=0.53
- DTPP.CA: score=14.74 buy_ready=False sector_rank=15 price=53.81 support=51.5 resistance=69.99 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=40.98 liquidity=33972890.56 spike=0.85
- EALR.CA: score=5.97 buy_ready=False sector_rank=15 price=288.09 support=274.0 resistance=337.99 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=41.43 liquidity=1229568.1 spike=0.32
- EASB.CA: score=6.02 buy_ready=False sector_rank=15 price=5.51 support=5.34 resistance=7.03 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=35.58 liquidity=1277835.17 spike=0.47
- EAST.CA: score=18.52 buy_ready=False sector_rank=11 price=34.01 support=31.6 resistance=36.09 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=49.4 liquidity=19550987.64 spike=0.05
- EBSC.CA: score=24.74 buy_ready=False sector_rank=15 price=1.73 support=1.4 resistance=1.78 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=68.33 liquidity=20243349.56 spike=6.67
- ECAP.CA: score=3.53 buy_ready=False sector_rank=15 price=27.39 support=26.86 resistance=30.4 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=42.15 liquidity=783134.86 spike=0.43
- EDFM.CA: score=-0.75 buy_ready=False sector_rank=15 price=351.02 support=312.0 resistance=378.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=28.21 liquidity=504415.72 spike=0.88
- EEII.CA: score=19.78 buy_ready=False sector_rank=15 price=2.03 support=1.84 resistance=2.29 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=51.28 liquidity=11891762.16 spike=1.02
- EFIC.CA: score=4.42 buy_ready=False sector_rank=19 price=153.2 support=146.11 resistance=172.94 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=40.41 liquidity=2234421.96 spike=0.22
- EFID.CA: score=18.08 buy_ready=False sector_rank=11 price=21.3 support=19.35 resistance=22.03 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=52.73 liquidity=7564992.93 spike=0.17
- EFIH.CA: score=19.29 buy_ready=False sector_rank=4 price=24.0 support=23.01 resistance=26.18 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=36.27 liquidity=22166448.0 spike=0.47
- EGAL.CA: score=7.18 buy_ready=False sector_rank=19 price=288.39 support=285.32 resistance=318.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=32.77 liquidity=21107553.56 spike=0.47
- EGAS.CA: score=6.22 buy_ready=False sector_rank=14 price=48.5 support=47.63 resistance=61.68 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=37.16 liquidity=1396266.5 spike=0.31
- EGBE.CA: score=7.41 buy_ready=False sector_rank=6 price=0.5 support=0.48 resistance=0.51 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=53040.0 spike=0.84
- EGCH.CA: score=14.18 buy_ready=False sector_rank=19 price=9.82 support=9.61 resistance=11.3 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=43.12 liquidity=16127198.92 spike=0.66
- EGSA.CA: score=6.4 buy_ready=False sector_rank=2 price=8.92 support=8.85 resistance=9.12 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=16.67 liquidity=749.28 spike=0.1
- EGTS.CA: score=9.85 buy_ready=False sector_rank=12 price=12.49 support=11.71 resistance=14.34 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=47.11 liquidity=4834716.54 spike=0.24
- EHDR.CA: score=16.76 buy_ready=False sector_rank=15 price=2.06 support=1.9 resistance=2.28 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=47.62 liquidity=10664438.42 spike=2.01
- ELEC.CA: score=12.47 buy_ready=False sector_rank=17 price=1.52 support=1.5 resistance=1.78 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=35.14 liquidity=10334628.83 spike=0.64
- ELKA.CA: score=7.62 buy_ready=False sector_rank=15 price=1.4 support=1.38 resistance=1.63 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=39.53 liquidity=4871509.92 spike=0.41
- ELNA.CA: score=6.74 buy_ready=False sector_rank=15 price=41.28 support=39.22 resistance=44.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=41.28 spike=0.0
- ELSH.CA: score=13.74 buy_ready=False sector_rank=15 price=10.67 support=10.01 resistance=11.8 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=49.19 liquidity=13520074.47 spike=0.96
- ELWA.CA: score=0.48 buy_ready=False sector_rank=15 price=1.07 support=1.06 resistance=1.33 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=21.43 liquidity=734081.03 spike=0.97
- EMFD.CA: score=19.02 buy_ready=False sector_rank=12 price=12.4 support=11.5 resistance=13.09 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=43.42 liquidity=16357471.9 spike=0.26
- ENGC.CA: score=3.34 buy_ready=False sector_rank=15 price=36.82 support=36.45 resistance=43.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=33.21 liquidity=2599676.08 spike=0.17
- EOSB.CA: score=8.78 buy_ready=False sector_rank=15 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=38942.68 spike=0.67
- EPCO.CA: score=5.98 buy_ready=False sector_rank=15 price=8.23 support=8.02 resistance=9.98 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=42.02 liquidity=1233635.78 spike=0.38
- EPPK.CA: score=6.74 buy_ready=False sector_rank=15 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=23.4 buy_ready=False sector_rank=2 price=137.99 support=129.03 resistance=147.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=51.77 liquidity=352525412.86 spike=0.67
- ETRS.CA: score=27.38 buy_ready=False sector_rank=15 price=11.31 support=10.61 resistance=11.75 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=53.08 liquidity=63498052.04 spike=3.32
- EXPA.CA: score=5.14 buy_ready=False sector_rank=6 price=13.44 support=13.36 resistance=15.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=14.79 liquidity=5776794.06 spike=0.39
- FAIT.CA: score=9.95 buy_ready=False sector_rank=6 price=48.01 support=43.28 resistance=50.93 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=67.15 liquidity=1585242.13 spike=0.5
- FAITA.CA: score=14.37 buy_ready=False sector_rank=6 price=1.01 support=0.99 resistance=1.03 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=52.0 liquidity=10436.33 spike=0.37
- FERC.CA: score=5.56 buy_ready=False sector_rank=19 price=63.0 support=61.0 resistance=70.87 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=41.53 liquidity=1378314.0 spike=0.25
- FWRY.CA: score=20.29 buy_ready=False sector_rank=4 price=18.49 support=16.65 resistance=18.94 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=65.54 liquidity=35885206.66 spike=0.34
- GBCO.CA: score=9.52 buy_ready=False sector_rank=21 price=20.4 support=20.2 resistance=23.67 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=28.9 liquidity=90907824.7 spike=1.52
- GDWA.CA: score=10.14 buy_ready=False sector_rank=15 price=0.52 support=0.45 resistance=0.59 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=44.3 liquidity=5399138.74 spike=0.8
- GGCC.CA: score=8.2 buy_ready=False sector_rank=15 price=0.5 support=0.5 resistance=0.62 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=31.79 liquidity=8456327.28 spike=0.62
- GIHD.CA: score=15.74 buy_ready=False sector_rank=15 price=49.22 support=45.17 resistance=57.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=46.61 liquidity=12073666.3 spike=0.93
- GMCI.CA: score=-2.14 buy_ready=False sector_rank=15 price=1.49 support=1.46 resistance=1.75 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=14.29 liquidity=114275.55 spike=0.39
- GRCA.CA: score=7.45 buy_ready=False sector_rank=15 price=31.41 support=28.01 resistance=37.32 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=49.88 liquidity=4703490.43 spike=0.41
- GSSC.CA: score=0.53 buy_ready=False sector_rank=15 price=230.4 support=223.0 resistance=296.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=20.39 liquidity=781055.98 spike=0.38
- GTWL.CA: score=7.74 buy_ready=False sector_rank=15 price=50.61 support=37.25 resistance=158.99 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=19.21 liquidity=152393392.36 spike=0.81
- HDBK.CA: score=14.36 buy_ready=False sector_rank=6 price=99.95 support=98.12 resistance=111.2 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=36.38 liquidity=24824980.54 spike=0.46
- HELI.CA: score=15.3 buy_ready=False sector_rank=12 price=6.47 support=6.03 resistance=7.2 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=46.45 liquidity=58370274.18 spike=1.14
- HRHO.CA: score=21.7 buy_ready=False sector_rank=9 price=26.61 support=23.71 resistance=27.75 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=62.53 liquidity=86594157.55 spike=0.53
- ICID.CA: score=11.48 buy_ready=False sector_rank=15 price=17.5 support=16.01 resistance=18.5 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=53.57 liquidity=734510.0 spike=0.31
- IDRE.CA: score=7.0 buy_ready=False sector_rank=15 price=39.23 support=38.01 resistance=47.25 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=43.09 liquidity=4258416.45 spike=0.82
- IFAP.CA: score=10.8 buy_ready=False sector_rank=5 price=15.94 support=15.39 resistance=18.09 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=47.57 liquidity=3944974.56 spike=0.65
- INFI.CA: score=20.76 buy_ready=False sector_rank=15 price=146.9 support=123.4 resistance=178.25 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=37.38 liquidity=164212158.18 spike=2.01
- IRON.CA: score=9.47 buy_ready=False sector_rank=19 price=24.43 support=23.5 resistance=27.22 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=49.33 liquidity=5281301.9 spike=0.66
- ISMA.CA: score=6.51 buy_ready=False sector_rank=15 price=19.69 support=18.1 resistance=22.54 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=45.05 liquidity=1764066.53 spike=0.23
- ISMQ.CA: score=8.09 buy_ready=False sector_rank=19 price=6.72 support=6.32 resistance=7.34 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=46.41 liquidity=3909816.84 spike=0.42
- ISPH.CA: score=16.47 buy_ready=False sector_rank=18 price=10.26 support=9.7 resistance=10.72 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=46.32 liquidity=26377465.37 spike=0.73
- JUFO.CA: score=7.62 buy_ready=False sector_rank=11 price=21.77 support=21.57 resistance=25.51 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=30.85 liquidity=7097586.17 spike=0.34
- KABO.CA: score=16.53 buy_ready=False sector_rank=10 price=7.34 support=6.66 resistance=8.22 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=54.87 liquidity=16600467.31 spike=0.64
- KWIN.CA: score=6.68 buy_ready=False sector_rank=15 price=65.52 support=63.61 resistance=85.83 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=39.41 liquidity=3936572.44 spike=0.52
- KZPC.CA: score=7.88 buy_ready=False sector_rank=15 price=9.92 support=9.81 resistance=14.37 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=34.57 liquidity=14266090.99 spike=1.07
- LCSW.CA: score=16.72 buy_ready=False sector_rank=16 price=38.45 support=37.01 resistance=44.38 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=44.9 liquidity=10861894.52 spike=0.55
- LUTS.CA: score=7.74 buy_ready=False sector_rank=15 price=0.55 support=0.55 resistance=0.84 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=30.26 liquidity=49416827.48 spike=0.83
- MAAL.CA: score=14.74 buy_ready=False sector_rank=15 price=6.01 support=5.66 resistance=7.35 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=44.16 liquidity=20456075.51 spike=0.61
- MASR.CA: score=15.2 buy_ready=False sector_rank=15 price=6.25 support=6.0 resistance=7.11 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=42.7 liquidity=28296218.75 spike=1.23
- MBSC.CA: score=13.72 buy_ready=False sector_rank=16 price=321.23 support=320.03 resistance=397.9 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=35.04 liquidity=23725084.92 spike=0.52
- MCQE.CA: score=13.95 buy_ready=False sector_rank=16 price=174.25 support=167.03 resistance=205.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=44.99 liquidity=9228105.75 spike=0.29
- MCRO.CA: score=12.74 buy_ready=False sector_rank=15 price=1.27 support=1.22 resistance=1.48 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=37.04 liquidity=14877884.68 spike=0.41
- MENA.CA: score=4.47 buy_ready=False sector_rank=12 price=6.32 support=5.9 resistance=7.9 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=28.57 liquidity=2451698.71 spike=0.23
- MEPA.CA: score=10.13 buy_ready=False sector_rank=15 price=1.29 support=1.25 resistance=1.5 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=45.0 liquidity=5388644.6 spike=0.79
- MFPC.CA: score=14.18 buy_ready=False sector_rank=19 price=36.55 support=36.02 resistance=45.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=43.09 liquidity=91135778.35 spike=0.51
- MFSC.CA: score=5.96 buy_ready=False sector_rank=15 price=33.71 support=32.01 resistance=38.5 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=35.7 liquidity=1172939.42 spike=1.02
- MHOT.CA: score=10.69 buy_ready=False sector_rank=8 price=15.59 support=14.22 resistance=17.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=57.35 liquidity=1986275.15 spike=0.36
- MICH.CA: score=13.11 buy_ready=False sector_rank=15 price=43.21 support=39.5 resistance=48.5 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=43.63 liquidity=6362542.74 spike=0.52
- MILS.CA: score=4.82 buy_ready=False sector_rank=15 price=127.9 support=124.0 resistance=163.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=37.75 liquidity=2075433.32 spike=0.31
- MIPH.CA: score=3.77 buy_ready=False sector_rank=18 price=767.53 support=748.0 resistance=820.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=47.56 liquidity=304709.42 spike=0.33
- MOED.CA: score=9.93 buy_ready=False sector_rank=15 price=0.5 support=0.44 resistance=0.54 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=55.49 liquidity=3184798.72 spike=0.29
- MOIL.CA: score=6.82 buy_ready=False sector_rank=14 price=0.68 support=0.65 resistance=0.71 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=45.26 liquidity=517.48 spike=0.0
- MOIN.CA: score=0.31 buy_ready=False sector_rank=15 price=27.7 support=27.6 resistance=35.5 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=30.8 liquidity=2565047.77 spike=0.33
- MOSC.CA: score=8.6 buy_ready=False sector_rank=15 price=273.99 support=250.1 resistance=309.1 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=36.53 liquidity=1860666.02 spike=0.2
- MPCI.CA: score=16.74 buy_ready=False sector_rank=15 price=317.19 support=300.54 resistance=362.04 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=40.18 liquidity=21183851.5 spike=0.24
- MPCO.CA: score=23.6 buy_ready=False sector_rank=5 price=2.1 support=1.83 resistance=2.58 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=60.0 liquidity=133600047.23 spike=1.37
- MPRC.CA: score=11.57 buy_ready=False sector_rank=15 price=38.0 support=35.52 resistance=40.8 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=48.28 liquidity=4827596.0 spike=0.26
- MTIE.CA: score=8.88 buy_ready=False sector_rank=21 price=6.48 support=6.15 resistance=7.59 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=47.59 liquidity=5402298.26 spike=0.16
- NAHO.CA: score=-2.25 buy_ready=False sector_rank=15 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=27.27 liquidity=2976.0 spike=0.27
- NCCW.CA: score=15.28 buy_ready=False sector_rank=15 price=5.45 support=5.07 resistance=6.34 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=45.66 liquidity=25232283.77 spike=1.27
- NEDA.CA: score=7.12 buy_ready=False sector_rank=15 price=2.46 support=2.34 resistance=2.54 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=134047.86 spike=1.12
- NHPS.CA: score=6.82 buy_ready=False sector_rank=15 price=57.29 support=53.38 resistance=69.97 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=43.47 liquidity=2072752.23 spike=0.46
- NINH.CA: score=5.01 buy_ready=False sector_rank=15 price=14.18 support=13.71 resistance=17.9 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=38.4 liquidity=2267906.71 spike=0.33
- NIPH.CA: score=8.47 buy_ready=False sector_rank=18 price=243.2 support=242.01 resistance=364.88 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=18.87 liquidity=61103512.83 spike=0.52
- OBRI.CA: score=7.85 buy_ready=False sector_rank=15 price=22.1 support=20.25 resistance=26.2 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=47.28 liquidity=3107635.75 spike=0.43
- OCDI.CA: score=18.02 buy_ready=False sector_rank=12 price=24.98 support=22.16 resistance=26.64 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=49.74 liquidity=25734020.83 spike=1.0
- OCPH.CA: score=-1.44 buy_ready=False sector_rank=15 price=184.09 support=180.0 resistance=220.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=26.18 liquidity=819752.75 spike=0.31
- ODIN.CA: score=13.89 buy_ready=False sector_rank=15 price=2.09 support=1.94 resistance=2.28 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=59.46 liquidity=6684413.29 spike=1.23
- OFH.CA: score=17.74 buy_ready=False sector_rank=15 price=0.74 support=0.67 resistance=0.81 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=52.99 liquidity=12598953.04 spike=0.93
- OIH.CA: score=14.07 buy_ready=False sector_rank=20 price=1.56 support=1.46 resistance=1.79 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=46.0 liquidity=29504620.56 spike=0.88
- OLFI.CA: score=6.01 buy_ready=False sector_rank=11 price=19.53 support=19.44 resistance=21.24 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=37.36 liquidity=2492418.69 spike=0.45
- ORAS.CA: score=5.0 buy_ready=False sector_rank=13 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=20.02 buy_ready=False sector_rank=12 price=10.72 support=9.52 resistance=11.41 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=56.94 liquidity=90962579.07 spike=0.95
- ORWE.CA: score=8.59 buy_ready=False sector_rank=10 price=23.35 support=23.01 resistance=26.75 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=20.41 liquidity=13943779.63 spike=1.03
- PHAR.CA: score=13.47 buy_ready=False sector_rank=18 price=99.01 support=98.11 resistance=113.97 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=39.3 liquidity=24379628.87 spike=0.59
- PHDC.CA: score=15.02 buy_ready=False sector_rank=12 price=11.3 support=10.81 resistance=12.8 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=44.44 liquidity=66507213.32 spike=0.54
- PHTV.CA: score=8.63 buy_ready=False sector_rank=15 price=343.7 support=312.0 resistance=358.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=77.53 liquidity=884683.83 spike=0.79
- POUL.CA: score=10.52 buy_ready=False sector_rank=11 price=6.53 support=6.51 resistance=10.4 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=23.88 liquidity=39560523.96 spike=0.5
- PRCL.CA: score=13.79 buy_ready=False sector_rank=16 price=18.38 support=16.78 resistance=23.06 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=48.42 liquidity=9071705.91 spike=0.4
- PRDC.CA: score=8.92 buy_ready=False sector_rank=12 price=6.39 support=5.8 resistance=7.08 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=49.9 liquidity=3899120.41 spike=0.31
- PRMH.CA: score=5.49 buy_ready=False sector_rank=15 price=2.02 support=1.98 resistance=2.66 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=28.57 liquidity=7743869.91 spike=0.78
- RACC.CA: score=9.02 buy_ready=False sector_rank=15 price=8.06 support=6.96 resistance=8.55 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=53.63 liquidity=2278207.48 spike=0.4
- RAKT.CA: score=12.72 buy_ready=False sector_rank=15 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=48.58 liquidity=839533.06 spike=3.07
- RAYA.CA: score=25.84 buy_ready=False sector_rank=1 price=6.35 support=5.56 resistance=6.75 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=57.03 liquidity=54982560.02 spike=1.22
- RMDA.CA: score=15.83 buy_ready=False sector_rank=18 price=5.1 support=4.92 resistance=5.72 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=45.83 liquidity=26071485.11 spike=1.68
- ROTO.CA: score=6.55 buy_ready=False sector_rank=15 price=31.38 support=29.52 resistance=36.8 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=47.35 liquidity=1810092.49 spike=0.31
- RREI.CA: score=12.28 buy_ready=False sector_rank=15 price=2.68 support=2.41 resistance=3.03 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=51.58 liquidity=5534931.78 spike=0.75
- RTVC.CA: score=6.74 buy_ready=False sector_rank=15 price=3.11 support=3.02 resistance=3.15 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- RUBX.CA: score=15.74 buy_ready=False sector_rank=15 price=12.15 support=12.03 resistance=15.98 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=39.78 liquidity=15194607.27 spike=0.46
- SAUD.CA: score=25.94 buy_ready=False sector_rank=6 price=23.5 support=21.7 resistance=24.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=50.35 liquidity=68356001.0 spike=2.79
- SCEM.CA: score=16.72 buy_ready=False sector_rank=16 price=93.9 support=92.17 resistance=106.55 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=43.42 liquidity=22274770.56 spike=0.55
- SCFM.CA: score=-0.62 buy_ready=False sector_rank=15 price=190.17 support=189.99 resistance=240.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=19.8 liquidity=1636032.49 spike=0.58
- SCTS.CA: score=18.9 buy_ready=False sector_rank=7 price=502.55 support=445.25 resistance=563.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=57.82 liquidity=7492517.77 spike=1.16
- SDTI.CA: score=20.38 buy_ready=False sector_rank=15 price=88.37 support=80.22 resistance=97.96 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=57.11 liquidity=9638339.46 spike=0.38
- SEIG.CA: score=8.85 buy_ready=False sector_rank=15 price=217.62 support=211.5 resistance=254.5 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=35.74 liquidity=2109825.85 spike=0.56
- SIPC.CA: score=8.74 buy_ready=False sector_rank=15 price=4.5 support=4.41 resistance=5.89 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=31.74 liquidity=11132212.5 spike=0.53
- SKPC.CA: score=14.18 buy_ready=False sector_rank=19 price=14.6 support=13.85 resistance=15.55 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=49.8 liquidity=14992024.99 spike=0.44
- SMFR.CA: score=18.29 buy_ready=False sector_rank=15 price=225.02 support=201.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=55.75 liquidity=7549646.16 spike=0.89
- SNFC.CA: score=19.46 buy_ready=False sector_rank=15 price=11.84 support=11.0 resistance=11.92 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=68.55 liquidity=8716892.27 spike=0.98
- SPIN.CA: score=11.24 buy_ready=False sector_rank=10 price=15.11 support=13.79 resistance=16.48 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=56.67 liquidity=705682.31 spike=0.19
- SPMD.CA: score=11.19 buy_ready=False sector_rank=15 price=0.31 support=0.31 resistance=0.37 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=37.7 liquidity=6204141.66 spike=1.12
- SUGR.CA: score=21.52 buy_ready=False sector_rank=11 price=54.9 support=47.9 resistance=55.99 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=61.3 liquidity=21308831.69 spike=0.77
- SVCE.CA: score=14.74 buy_ready=False sector_rank=15 price=8.66 support=8.4 resistance=10.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=41.13 liquidity=25681541.31 spike=0.56
- SWDY.CA: score=16.47 buy_ready=False sector_rank=17 price=114.59 support=112.02 resistance=123.45 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=42.26 liquidity=23151189.91 spike=0.67
- TALM.CA: score=8.48 buy_ready=False sector_rank=7 price=19.93 support=19.15 resistance=20.96 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=46.52 liquidity=3397327.64 spike=0.44
- TMGH.CA: score=20.02 buy_ready=False sector_rank=12 price=88.3 support=76.6 resistance=91.54 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=62.12 liquidity=178569096.17 spike=0.6
- TRTO.CA: score=5.19 buy_ready=False sector_rank=15 price=0.06 support=0.06 resistance=0.06 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=4455.3 spike=1.72
- UEFM.CA: score=-2.03 buy_ready=False sector_rank=15 price=465.92 support=450.01 resistance=540.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=24.96 liquidity=228300.81 spike=0.23
- UEGC.CA: score=12.74 buy_ready=False sector_rank=15 price=1.38 support=1.36 resistance=1.59 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=37.5 liquidity=11786326.04 spike=0.64
- UNIP.CA: score=14.03 buy_ready=False sector_rank=15 price=0.32 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=54.55 liquidity=4284372.32 spike=0.87
- UNIT.CA: score=8.63 buy_ready=False sector_rank=12 price=16.41 support=14.16 resistance=18.9 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=61.16 liquidity=606940.25 spike=0.15
- WCDF.CA: score=0.11 buy_ready=False sector_rank=15 price=494.87 support=466.66 resistance=565.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=34.34 liquidity=362244.84 spike=0.49
- WKOL.CA: score=6.7 buy_ready=False sector_rank=15 price=162.65 support=160.06 resistance=193.0 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=36.93 liquidity=1957167.38 spike=0.48
- ZEOT.CA: score=9.46 buy_ready=False sector_rank=15 price=12.52 support=10.75 resistance=13.98 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=44.08 liquidity=2713509.78 spike=0.14
- ZMID.CA: score=15.02 buy_ready=False sector_rank=12 price=6.61 support=6.01 resistance=7.2 source=Yahoo Finance as_of=2026-12-08T22:00:00+00:00 freshness=FRESH RSI=48.06 liquidity=71275082.81 spike=0.87

## Backtesting Lite
- ETRS.CA: 180d return=55.47%, max drawdown=-16.61%, MA20>MA50 days last20=15, as_of=2026-12-08T22:00:00+00:00
- CSAG.CA: 180d return=40.91%, max drawdown=-31.09%, MA20>MA50 days last20=9, as_of=2026-12-08T22:00:00+00:00
- SAUD.CA: 180d return=34.82%, max drawdown=-22.66%, MA20>MA50 days last20=7, as_of=2026-12-08T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- ETRS.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Egyptian Transport and Commercial Services Company S.A.E. summary=Evidence rejected for ETRS.CA: source text did not clearly match ETRS.CA / Egyptian Transport and Commercial Services Company S.A.E..
- CSAG.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Canal Shipping Agencies summary=Evidence rejected for CSAG.CA: source text did not clearly match CSAG.CA / Canal Shipping Agencies.
- SAUD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Al Baraka Bank Egypt summary=Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- RAYA.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Raya Holding summary=Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- EBSC.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Osool ESB Securities Brokerage summary=Evidence rejected for EBSC.CA: source text did not clearly match EBSC.CA / Osool ESB Securities Brokerage.
- MPCO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Mansoura Poultry summary=Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- ATLC.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Al Tawfeek Leasing summary=Evidence rejected for ATLC.CA: source text did not clearly match ATLC.CA / Al Tawfeek Leasing.
- ETEL.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Telecom Egypt summary=Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for ETRS.CA.
- No Yahoo or Mubasher evidence found for ETRS.CA.
- Evidence rejected for ETRS.CA: source text did not clearly match ETRS.CA / Egyptian Transport and Commercial Services Company S.A.E..
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for CSAG.CA.
- No Yahoo or Mubasher evidence found for CSAG.CA.
- Evidence rejected for CSAG.CA: source text did not clearly match CSAG.CA / Canal Shipping Agencies.
- Mubasher stock page returned no evidence titles for SAUD.CA.
- No Yahoo or Mubasher evidence found for SAUD.CA.
- Evidence rejected for SAUD.CA: source text did not clearly match SAUD.CA / Al Baraka Bank Egypt.
- Mubasher stock page returned no evidence titles for RAYA.CA.
- No Yahoo or Mubasher evidence found for RAYA.CA.
- Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- Mubasher stock page returned no evidence titles for EBSC.CA.
- No Yahoo or Mubasher evidence found for EBSC.CA.
- Evidence rejected for EBSC.CA: source text did not clearly match EBSC.CA / Osool ESB Securities Brokerage.
- Mubasher stock page returned no evidence titles for MPCO.CA.
- No Yahoo or Mubasher evidence found for MPCO.CA.
- Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- Mubasher stock page returned no evidence titles for ATLC.CA.
- No Yahoo or Mubasher evidence found for ATLC.CA.
- Evidence rejected for ATLC.CA: source text did not clearly match ATLC.CA / Al Tawfeek Leasing.
- Mubasher stock page returned no evidence titles for ETEL.CA.
- No Yahoo or Mubasher evidence found for ETEL.CA.
- Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
