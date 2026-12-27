# Telegram-First EGX Scanner Report

Scan phase: Open liquidity confirmation
Generated UTC: 2026-12-27T13:06:56.069508+00:00
Generated Cairo: 2026-12-27 15:06
Run timing: target 09:15 Cairo | generated Cairo 2026-12-27 15:06 | cron 15 6 * * 0-4
Trigger: scheduled cron=15 6 * * 0-4 mapped to open_confirm; Cairo now 2026-12-27 15:03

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
- EGX30 regime: BEARISH / above MA20 30.0% / above MA50 45.0%
- EGX70 regime: BEARISH / above MA20 32.5% / above MA50 27.5%
- Sector breadth: 38.1%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- ARAB.CA: liquidity=216505364.6 spike=2.13 score=25.28
- AMER.CA: liquidity=207741317.41 spike=2.3 score=22.62
- CCAP.CA: liquidity=181031560.21 spike=0.56 score=18.95
- TMGH.CA: liquidity=161505107.95 spike=0.61 score=18.02
- ZMID.CA: liquidity=140501010.35 spike=1.91 score=16.84

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- MOIN.CA: spike=8.54 liquidity=50051479.18 outlook=WEAK_OR_RISKY score=25.43 buy_ready=False
- COSG.CA: spike=4.87 liquidity=138026415.83 outlook=CONSTRUCTIVE score=58.43 buy_ready=False
- RTVC.CA: spike=3.2 liquidity=302196.81 outlook=WEAK_OR_RISKY score=0 buy_ready=False
- SPMD.CA: spike=2.83 liquidity=14041791.28 outlook=NEUTRAL score=45.43 buy_ready=False
- MEPA.CA: spike=2.79 liquidity=20481677.47 outlook=BULLISH_WATCH score=85.43 buy_ready=False

## Sector Leaderboard
- #1 Agriculture & Food Production: score=8.55 5d=2.39% 20d=9.28% aboveMA50=50.0%
- #2 Textiles: score=8.18 5d=4.87% 20d=-0.17% aboveMA50=75.0%
- #3 Fintech & Payments: score=7.22 5d=0.62% 20d=1.11% aboveMA50=100.0%
- #4 Technology & Distribution: score=5.47 5d=4.95% 20d=-1.98% aboveMA50=100.0%
- #5 Education: score=5.42 5d=3.92% 20d=-0.33% aboveMA50=50.0%
- #6 Telecommunications: score=5.31 5d=0.65% 20d=2.85% aboveMA50=50.0%
- #7 Real Estate: score=5.05 5d=3.11% 20d=0.63% aboveMA50=38.46%
- #8 Banking & Financials: score=3.7 5d=0.99% 20d=0.45% aboveMA50=50.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- SPIN.CA: BULLISH_WATCH score=100 liquidity=TRADEABLE sector=LEADING risk=No major short-term scanner risk flags.
- ACGC.CA: BULLISH_WATCH score=93.18 liquidity=TRADEABLE sector=LEADING risk=No major short-term scanner risk flags.
- ZEOT.CA: BULLISH_WATCH score=90.43 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- MPCO.CA: BULLISH_WATCH score=88.55 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- FWRY.CA: BULLISH_WATCH score=88.22 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- EFIH.CA: BULLISH_WATCH score=87.22 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- MEPA.CA: BULLISH_WATCH score=85.43 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- ARAB.CA: BULLISH_WATCH score=84.05 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=momentum is extended
- KABO.CA: BULLISH_WATCH score=77.18 liquidity=TRADEABLE sector=LEADING risk=momentum is extended; far above support; close to resistance
- AMER.CA: BULLISH_WATCH score=76.05 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=below MA50

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- SCTS.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- GTWL.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=0.13 buy_ready=False sector_rank=13 price=207.66 support=200.06 resistance=238.9 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=31.93 liquidity=1156873.88 spike=0.25
- ABUK.CA: score=17.8 buy_ready=False sector_rank=16 price=71.01 support=66.87 resistance=84.6 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=43.95 liquidity=73224307.03 spike=0.5
- ACAMD.CA: score=8.97 buy_ready=False sector_rank=13 price=1.61 support=1.57 resistance=2.02 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=25.53 liquidity=47400635.1 spike=0.55
- ACGC.CA: score=21.95 buy_ready=False sector_rank=2 price=13.67 support=12.81 resistance=14.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=53.92 liquidity=8146868.94 spike=1.2
- ADCI.CA: score=-0.5 buy_ready=False sector_rank=13 price=210.02 support=204.67 resistance=244.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=21.93 liquidity=529670.45 spike=0.43
- ADIB.CA: score=14.48 buy_ready=False sector_rank=8 price=45.76 support=44.26 resistance=48.85 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=41.25 liquidity=13901704.45 spike=0.28
- ADPC.CA: score=10.69 buy_ready=False sector_rank=13 price=2.9 support=2.65 resistance=3.13 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=43.59 liquidity=2717795.99 spike=0.76
- AFDI.CA: score=5.21 buy_ready=False sector_rank=13 price=47.77 support=44.25 resistance=54.9 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=34.8 liquidity=2241607.27 spike=0.25
- AFMC.CA: score=8.13 buy_ready=False sector_rank=13 price=120.48 support=116.0 resistance=142.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=37.94 liquidity=3159106.17 spike=0.3
- AJWA.CA: score=14.48 buy_ready=False sector_rank=13 price=305.0 support=261.0 resistance=327.7 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=36.29 liquidity=6512055.0 spike=0.16
- ALCN.CA: score=3.28 buy_ready=False sector_rank=12 price=29.3 support=27.98 resistance=32.3 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=31.29 liquidity=4203319.29 spike=0.58
- ALUM.CA: score=6.46 buy_ready=False sector_rank=13 price=18.96 support=18.01 resistance=22.5 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=37.43 liquidity=492599.74 spike=0.18
- AMER.CA: score=22.62 buy_ready=False sector_rank=7 price=3.77 support=3.38 resistance=4.26 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=41.87 liquidity=207741317.41 spike=2.3
- AMES.CA: score=15.97 buy_ready=False sector_rank=13 price=32.7 support=31.25 resistance=41.6 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=37.72 liquidity=45938334.47 spike=0.54
- AMIA.CA: score=7.84 buy_ready=False sector_rank=13 price=14.2 support=14.07 resistance=16.56 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=23.77 liquidity=7872849.09 spike=0.87
- AMOC.CA: score=11.88 buy_ready=False sector_rank=15 price=11.0 support=10.48 resistance=12.53 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=32.91 liquidity=40320148.0 spike=0.71
- APSW.CA: score=8.55 buy_ready=False sector_rank=13 price=7.57 support=7.21 resistance=7.69 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=81.08 liquidity=373435.68 spike=1.1
- ARAB.CA: score=25.28 buy_ready=False sector_rank=7 price=0.29 support=0.25 resistance=0.32 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=64.04 liquidity=216505364.6 spike=2.13
- ARCC.CA: score=7.9 buy_ready=False sector_rank=21 price=55.0 support=53.69 resistance=64.56 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=17.62 liquidity=35831455.0 spike=1.01
- AREH.CA: score=20.97 buy_ready=False sector_rank=13 price=1.11 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=48.57 liquidity=14928329.14 spike=0.65
- ASCM.CA: score=4.33 buy_ready=False sector_rank=13 price=47.39 support=44.3 resistance=61.9 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=27.48 liquidity=5358197.67 spike=0.16
- ASPI.CA: score=4.81 buy_ready=False sector_rank=13 price=0.31 support=0.29 resistance=0.34 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=3837824.94 spike=0.16
- ATLC.CA: score=6.58 buy_ready=False sector_rank=11 price=5.0 support=4.75 resistance=5.73 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=47.13 liquidity=2479750.0 spike=0.25
- ATQA.CA: score=17.8 buy_ready=False sector_rank=16 price=9.52 support=8.82 resistance=10.35 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=38.36 liquidity=14853456.95 spike=0.48
- AXPH.CA: score=0.69 buy_ready=False sector_rank=13 price=1217.51 support=1200.0 resistance=1323.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=4.19 liquidity=719548.42 spike=0.34
- BINV.CA: score=0.27 buy_ready=False sector_rank=14 price=49.82 support=48.0 resistance=54.98 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=33.04 liquidity=320043.68 spike=0.18
- BIOC.CA: score=9.97 buy_ready=False sector_rank=13 price=317.75 support=301.5 resistance=408.8 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=33.05 liquidity=25679284.0 spike=0.4
- BTFH.CA: score=16.1 buy_ready=False sector_rank=11 price=2.05 support=2.01 resistance=2.26 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=37.5 liquidity=53480462.31 spike=0.92
- CAED.CA: score=0.86 buy_ready=False sector_rank=13 price=90.77 support=88.2 resistance=108.79 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=23.83 liquidity=1884294.36 spike=0.24
- CANA.CA: score=4.59 buy_ready=False sector_rank=8 price=30.21 support=29.9 resistance=33.98 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=7.78 liquidity=3113563.35 spike=0.16
- CCAP.CA: score=18.95 buy_ready=False sector_rank=14 price=5.78 support=5.24 resistance=5.94 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=55.53 liquidity=181031560.21 spike=0.56
- CCRS.CA: score=17.97 buy_ready=False sector_rank=13 price=2.2 support=1.97 resistance=2.61 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=48.39 liquidity=15778745.74 spike=0.61
- CEFM.CA: score=0.18 buy_ready=False sector_rank=13 price=113.8 support=109.01 resistance=127.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=29.59 liquidity=207571.21 spike=0.38
- CERA.CA: score=6.13 buy_ready=False sector_rank=13 price=0.92 support=0.9 resistance=1.07 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=25.4 liquidity=5161726.03 spike=0.45
- CFGH.CA: score=-1.03 buy_ready=False sector_rank=13 price=0.1 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=339.86 spike=0.27
- CICH.CA: score=9.28 buy_ready=False sector_rank=11 price=10.18 support=9.25 resistance=10.3 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=55.36 liquidity=1182661.54 spike=0.57
- CIEB.CA: score=10.91 buy_ready=False sector_rank=8 price=22.99 support=22.58 resistance=24.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=40.36 liquidity=3425303.06 spike=0.34
- CIRA.CA: score=13.42 buy_ready=False sector_rank=5 price=36.76 support=34.6 resistance=38.62 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=36.64 liquidity=4254638.97 spike=0.56
- CLHO.CA: score=10.24 buy_ready=False sector_rank=18 price=12.89 support=11.77 resistance=14.97 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=32.29 liquidity=11582980.09 spike=0.58
- CNFN.CA: score=10.59 buy_ready=False sector_rank=11 price=3.9 support=3.62 resistance=4.16 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=48.05 liquidity=2487244.56 spike=0.89
- COMI.CA: score=21.48 buy_ready=False sector_rank=8 price=127.75 support=122.1 resistance=129.97 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=56.44 liquidity=96396828.5 spike=0.34
- COPR.CA: score=16.49 buy_ready=False sector_rank=13 price=0.44 support=0.4 resistance=0.54 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=37.63 liquidity=8513988.18 spike=0.18
- COSG.CA: score=21.97 buy_ready=False sector_rank=13 price=1.62 support=1.24 resistance=1.73 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=80.0 liquidity=138026415.83 spike=4.87
- CPCI.CA: score=0.57 buy_ready=False sector_rank=13 price=464.62 support=431.2 resistance=544.9 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=29.79 liquidity=595642.83 spike=0.19
- CSAG.CA: score=11.62 buy_ready=False sector_rank=12 price=34.98 support=33.3 resistance=37.69 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=53.47 liquidity=3550679.83 spike=0.43
- DAPH.CA: score=5.5 buy_ready=False sector_rank=13 price=77.95 support=72.5 resistance=94.5 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=26.13 liquidity=6532209.74 spike=0.54
- DEIN.CA: score=3.97 buy_ready=False sector_rank=13 price=8.66 support=8.66 resistance=12.42 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- DOMT.CA: score=0.25 buy_ready=False sector_rank=9 price=21.97 support=21.6 resistance=25.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=20.14 liquidity=798521.6 spike=1.16
- DSCW.CA: score=8.63 buy_ready=False sector_rank=13 price=1.36 support=1.32 resistance=1.51 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=26.67 liquidity=7653496.64 spike=0.92
- DTPP.CA: score=14.97 buy_ready=False sector_rank=13 price=52.88 support=49.2 resistance=62.5 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=36.41 liquidity=8994200.74 spike=0.55
- EALR.CA: score=4.83 buy_ready=False sector_rank=13 price=279.69 support=271.25 resistance=311.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=39.13 liquidity=857249.86 spike=0.32
- EASB.CA: score=4.06 buy_ready=False sector_rank=13 price=4.63 support=4.1 resistance=5.95 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=32.23 liquidity=3084737.58 spike=0.72
- EAST.CA: score=17.13 buy_ready=False sector_rank=9 price=33.0 support=32.76 resistance=36.09 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=45.0 liquidity=24985422.0 spike=0.07
- EBSC.CA: score=9.37 buy_ready=False sector_rank=13 price=1.57 support=1.49 resistance=1.88 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=53.7 liquidity=2401734.27 spike=0.45
- ECAP.CA: score=8.59 buy_ready=False sector_rank=13 price=26.61 support=24.8 resistance=30.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=35.09 liquidity=2859430.84 spike=1.88
- EDFM.CA: score=14.11 buy_ready=False sector_rank=13 price=358.96 support=344.02 resistance=362.8 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=57.59 liquidity=134968.96 spike=0.34
- EEII.CA: score=11.62 buy_ready=False sector_rank=13 price=1.94 support=1.88 resistance=2.14 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=32.35 liquidity=9105184.63 spike=1.27
- EFIC.CA: score=4.82 buy_ready=False sector_rank=16 price=142.38 support=140.01 resistance=170.9 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=11.77 liquidity=6015270.45 spike=0.82
- EFID.CA: score=23.13 buy_ready=False sector_rank=9 price=22.14 support=20.4 resistance=22.2 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=61.46 liquidity=16670046.86 spike=0.52
- EFIH.CA: score=24.4 buy_ready=False sector_rank=3 price=24.04 support=23.01 resistance=25.2 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=56.68 liquidity=10343570.99 spike=0.4
- EGAL.CA: score=8.8 buy_ready=False sector_rank=16 price=276.39 support=265.01 resistance=306.2 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=32.3 liquidity=30943244.09 spike=0.97
- EGAS.CA: score=0.56 buy_ready=False sector_rank=15 price=45.63 support=45.08 resistance=52.88 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=15.7 liquidity=1682788.81 spike=0.57
- EGBE.CA: score=5.48 buy_ready=False sector_rank=8 price=0.49 support=0.48 resistance=0.5 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=36.73 liquidity=1879.93 spike=0.04
- EGCH.CA: score=10.8 buy_ready=False sector_rank=16 price=9.65 support=9.1 resistance=10.62 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=34.16 liquidity=15942281.87 spike=0.93
- EGSA.CA: score=7.81 buy_ready=False sector_rank=6 price=8.92 support=8.9 resistance=9.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=2729.52 spike=1.84
- EGTS.CA: score=22.02 buy_ready=False sector_rank=7 price=12.78 support=11.01 resistance=14.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=46.94 liquidity=16424306.12 spike=0.68
- EHDR.CA: score=9.76 buy_ready=False sector_rank=13 price=1.97 support=1.85 resistance=2.2 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=38.46 liquidity=3783584.02 spike=0.67
- ELEC.CA: score=19.44 buy_ready=False sector_rank=10 price=1.55 support=1.46 resistance=1.64 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=47.06 liquidity=26964135.52 spike=1.66
- ELKA.CA: score=9.76 buy_ready=False sector_rank=13 price=1.37 support=1.28 resistance=1.54 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=41.94 liquidity=3790699.59 spike=0.41
- ELNA.CA: score=9.97 buy_ready=False sector_rank=13 price=41.28 support=39.22 resistance=41.28 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=2105.28 spike=0.14
- ELSH.CA: score=21.13 buy_ready=False sector_rank=13 price=10.75 support=9.5 resistance=11.5 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=48.59 liquidity=20465979.0 spike=1.08
- ELWA.CA: score=2.41 buy_ready=False sector_rank=13 price=0.96 support=0.91 resistance=1.16 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=19.61 liquidity=893156.36 spike=1.27
- EMFD.CA: score=11.02 buy_ready=False sector_rank=7 price=11.95 support=11.7 resistance=13.09 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=23.93 liquidity=10917436.18 spike=0.38
- ENGC.CA: score=5.6 buy_ready=False sector_rank=13 price=34.93 support=32.2 resistance=39.4 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=37.16 liquidity=1631789.89 spike=0.32
- EOSB.CA: score=6.97 buy_ready=False sector_rank=13 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=507.15 spike=0.02
- EPCO.CA: score=12.85 buy_ready=False sector_rank=13 price=8.42 support=8.04 resistance=9.24 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=48.86 liquidity=1879175.62 spike=0.52
- EPPK.CA: score=7.97 buy_ready=False sector_rank=13 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=18.12 buy_ready=False sector_rank=6 price=144.85 support=129.03 resistance=147.45 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=76.68 liquidity=61377872.49 spike=0.14
- ETRS.CA: score=18.16 buy_ready=False sector_rank=13 price=11.44 support=10.75 resistance=11.77 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=61.04 liquidity=6183777.37 spike=0.24
- EXPA.CA: score=11.32 buy_ready=False sector_rank=8 price=13.21 support=12.7 resistance=14.4 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=37.57 liquidity=4843882.44 spike=0.37
- FAIT.CA: score=12.33 buy_ready=False sector_rank=8 price=48.0 support=45.05 resistance=50.93 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=48.85 liquidity=1848528.0 spike=0.63
- FAITA.CA: score=10.51 buy_ready=False sector_rank=8 price=1.02 support=1.0 resistance=1.03 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=60.0 liquidity=33237.72 spike=0.98
- FERC.CA: score=0.9 buy_ready=False sector_rank=16 price=56.63 support=50.6 resistance=68.39 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=25.96 liquidity=2098084.91 spike=0.61
- FWRY.CA: score=21.4 buy_ready=False sector_rank=3 price=17.98 support=17.04 resistance=18.94 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=40.59 liquidity=48930662.87 spike=0.6
- GBCO.CA: score=10.18 buy_ready=False sector_rank=19 price=18.75 support=17.85 resistance=22.85 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=17.4 liquidity=35702606.25 spike=0.56
- GDWA.CA: score=8.69 buy_ready=False sector_rank=13 price=0.5 support=0.49 resistance=0.56 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=29.63 liquidity=6961624.53 spike=1.38
- GGCC.CA: score=6.63 buy_ready=False sector_rank=13 price=0.49 support=0.46 resistance=0.55 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=34.58 liquidity=5655952.8 spike=0.66
- GIHD.CA: score=11.09 buy_ready=False sector_rank=13 price=50.38 support=46.32 resistance=55.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=53.17 liquidity=3114340.53 spike=0.2
- GMCI.CA: score=5.99 buy_ready=False sector_rank=13 price=1.51 support=1.42 resistance=1.61 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=41.67 liquidity=15059.23 spike=0.08
- GRCA.CA: score=11.67 buy_ready=False sector_rank=13 price=30.43 support=28.56 resistance=35.99 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=38.04 liquidity=5697013.37 spike=0.95
- GSSC.CA: score=6.32 buy_ready=False sector_rank=13 price=226.15 support=215.4 resistance=239.85 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=43.77 liquidity=348044.84 spike=0.49
- HDBK.CA: score=16.48 buy_ready=False sector_rank=8 price=97.0 support=91.5 resistance=104.94 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=38.08 liquidity=13372129.0 spike=0.29
- HELI.CA: score=20.72 buy_ready=False sector_rank=7 price=6.34 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=80981855.37 spike=1.85
- HRHO.CA: score=17.1 buy_ready=False sector_rank=11 price=25.51 support=24.25 resistance=27.75 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=41.31 liquidity=31769414.5 spike=0.34
- ICID.CA: score=12.04 buy_ready=False sector_rank=13 price=18.75 support=16.6 resistance=19.65 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=64.29 liquidity=65156.25 spike=0.02
- IDRE.CA: score=4.78 buy_ready=False sector_rank=13 price=38.77 support=37.41 resistance=43.99 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=43.36 liquidity=803547.03 spike=0.28
- IFAP.CA: score=21.16 buy_ready=False sector_rank=1 price=16.29 support=15.31 resistance=17.1 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=57.67 liquidity=8244793.0 spike=1.26
- INFI.CA: score=21.97 buy_ready=False sector_rank=13 price=141.12 support=123.13 resistance=149.84 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=56.55 liquidity=11477712.56 spike=0.25
- IRON.CA: score=1.66 buy_ready=False sector_rank=16 price=23.29 support=22.51 resistance=26.52 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=30.71 liquidity=2859266.83 spike=0.52
- ISMA.CA: score=8.2 buy_ready=False sector_rank=13 price=19.64 support=18.02 resistance=22.2 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=41.02 liquidity=2224112.09 spike=0.4
- ISMQ.CA: score=12.56 buy_ready=False sector_rank=16 price=6.64 support=6.18 resistance=7.2 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=6760615.46 spike=0.79
- ISPH.CA: score=11.63 buy_ready=False sector_rank=18 price=9.49 support=9.04 resistance=10.49 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=36.7 liquidity=8381121.77 spike=0.26
- JUFO.CA: score=6.22 buy_ready=False sector_rank=9 price=20.21 support=19.54 resistance=22.7 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=23.89 liquidity=7090213.35 spike=0.46
- KABO.CA: score=25.72 buy_ready=False sector_rank=2 price=8.58 support=6.81 resistance=8.68 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=68.44 liquidity=33664393.32 spike=1.16
- KWIN.CA: score=7.98 buy_ready=False sector_rank=13 price=64.09 support=60.0 resistance=72.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=45.7 liquidity=2004991.45 spike=0.51
- KZPC.CA: score=16.05 buy_ready=False sector_rank=13 price=9.7 support=8.85 resistance=11.96 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=35.28 liquidity=12401711.66 spike=1.04
- LCSW.CA: score=7.88 buy_ready=False sector_rank=21 price=30.88 support=29.72 resistance=44.38 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=19.48 liquidity=17832705.44 spike=0.68
- LUTS.CA: score=8.97 buy_ready=False sector_rank=13 price=0.5 support=0.49 resistance=0.69 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=24.84 liquidity=22018529.03 spike=0.45
- MAAL.CA: score=15.39 buy_ready=False sector_rank=13 price=5.81 support=5.7 resistance=6.54 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=36.88 liquidity=9418649.01 spike=0.38
- MASR.CA: score=17.37 buy_ready=False sector_rank=13 price=6.11 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=36.29 liquidity=36587798.93 spike=1.7
- MBSC.CA: score=13.88 buy_ready=False sector_rank=21 price=315.0 support=295.55 resistance=354.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=40.45 liquidity=16446465.0 spike=0.81
- MCQE.CA: score=1.65 buy_ready=False sector_rank=21 price=164.87 support=160.03 resistance=183.4 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=26.39 liquidity=3770247.05 spike=0.23
- MCRO.CA: score=15.97 buy_ready=False sector_rank=13 price=1.21 support=1.13 resistance=1.34 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=43.33 liquidity=12737688.55 spike=0.48
- MENA.CA: score=17.29 buy_ready=False sector_rank=7 price=6.36 support=5.8 resistance=7.07 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=39.72 liquidity=4267343.85 spike=0.81
- MEPA.CA: score=21.55 buy_ready=False sector_rank=13 price=1.33 support=1.2 resistance=1.42 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=53.13 liquidity=20481677.47 spike=2.79
- MFPC.CA: score=10.8 buy_ready=False sector_rank=16 price=36.29 support=34.65 resistance=45.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=29.99 liquidity=65165119.97 spike=0.39
- MFSC.CA: score=-0.69 buy_ready=False sector_rank=13 price=32.19 support=31.14 resistance=35.97 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=28.7 liquidity=340666.76 spike=0.57
- MHOT.CA: score=6.62 buy_ready=False sector_rank=17 price=15.27 support=14.74 resistance=16.99 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=35.56 liquidity=2980994.22 spike=0.69
- MICH.CA: score=4.4 buy_ready=False sector_rank=13 price=41.49 support=40.0 resistance=48.5 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=30.67 liquidity=4423415.04 spike=0.38
- MILS.CA: score=6.76 buy_ready=False sector_rank=13 price=125.55 support=120.0 resistance=141.72 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=42.98 liquidity=791843.87 spike=0.24
- MIPH.CA: score=-0.69 buy_ready=False sector_rank=18 price=750.0 support=730.0 resistance=796.99 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=17.39 liquidity=70500.0 spike=0.23
- MOED.CA: score=3.45 buy_ready=False sector_rank=13 price=0.45 support=0.44 resistance=0.53 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=22.95 liquidity=4480202.26 spike=0.46
- MOIL.CA: score=11.92 buy_ready=False sector_rank=15 price=0.68 support=0.65 resistance=0.69 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=58.54 liquidity=44848.34 spike=0.3
- MOIN.CA: score=13.97 buy_ready=False sector_rank=13 price=26.93 support=24.89 resistance=33.2 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=32.73 liquidity=50051479.18 spike=8.54
- MOSC.CA: score=9.46 buy_ready=False sector_rank=13 price=271.37 support=261.12 resistance=293.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=35.25 liquidity=1483851.13 spike=0.52
- MPCI.CA: score=14.97 buy_ready=False sector_rank=13 price=302.49 support=280.01 resistance=332.31 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=43.68 liquidity=53298736.28 spike=0.74
- MPCO.CA: score=26.4 buy_ready=False sector_rank=1 price=2.17 support=1.88 resistance=2.28 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=60.98 liquidity=37948555.54 spike=0.4
- MPRC.CA: score=10.92 buy_ready=False sector_rank=13 price=30.4 support=28.0 resistance=40.8 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=37.17 liquidity=6945761.51 spike=0.45
- MTIE.CA: score=11.39 buy_ready=False sector_rank=19 price=6.49 support=6.21 resistance=7.17 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=45.07 liquidity=6218218.05 spike=0.3
- NAHO.CA: score=7.98 buy_ready=False sector_rank=13 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=57.14 liquidity=4859.88 spike=0.22
- NCCW.CA: score=15.1 buy_ready=False sector_rank=13 price=5.45 support=5.12 resistance=5.83 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=55.56 liquidity=4125252.01 spike=0.23
- NEDA.CA: score=-1.0 buy_ready=False sector_rank=13 price=2.36 support=2.34 resistance=2.44 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=27940.04 spike=0.33
- NHPS.CA: score=2.27 buy_ready=False sector_rank=13 price=55.75 support=53.0 resistance=63.88 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=33.88 liquidity=1301595.25 spike=0.35
- NINH.CA: score=1.96 buy_ready=False sector_rank=13 price=13.2 support=12.91 resistance=15.77 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=18.32 liquidity=2984902.76 spike=0.53
- NIPH.CA: score=8.24 buy_ready=False sector_rank=18 price=218.02 support=210.0 resistance=284.8 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=27.72 liquidity=29360753.98 spike=0.42
- OBRI.CA: score=12.28 buy_ready=False sector_rank=13 price=22.46 support=20.01 resistance=24.8 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=47.96 liquidity=4310702.7 spike=0.59
- OCDI.CA: score=4.62 buy_ready=False sector_rank=7 price=23.21 support=22.2 resistance=26.1 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=25.72 liquidity=4602798.13 spike=0.2
- OCPH.CA: score=5.38 buy_ready=False sector_rank=13 price=176.28 support=170.0 resistance=193.95 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=38.48 liquidity=1403541.35 spike=0.84
- ODIN.CA: score=8.64 buy_ready=False sector_rank=13 price=1.98 support=1.84 resistance=2.25 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=37.78 liquidity=2671631.85 spike=0.65
- OFH.CA: score=13.75 buy_ready=False sector_rank=13 price=0.69 support=0.62 resistance=0.78 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=39.91 liquidity=9775287.93 spike=0.7
- OIH.CA: score=15.95 buy_ready=False sector_rank=14 price=1.5 support=1.42 resistance=1.63 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=38.71 liquidity=18494403.0 spike=0.67
- OLFI.CA: score=1.85 buy_ready=False sector_rank=9 price=18.86 support=18.5 resistance=20.7 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=15.29 liquidity=2720121.31 spike=0.91
- ORAS.CA: score=5.0 buy_ready=False sector_rank=20 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=12.02 buy_ready=False sector_rank=7 price=10.23 support=9.7 resistance=11.41 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=34.78 liquidity=40467484.37 spike=0.47
- ORWE.CA: score=13.64 buy_ready=False sector_rank=2 price=23.26 support=22.0 resistance=25.3 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=44.08 liquidity=4236902.08 spike=0.3
- PHAR.CA: score=6.01 buy_ready=False sector_rank=18 price=94.78 support=92.5 resistance=105.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=23.78 liquidity=7770632.98 spike=0.38
- PHDC.CA: score=19.02 buy_ready=False sector_rank=7 price=11.18 support=10.68 resistance=11.7 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=52.06 liquidity=25546334.24 spike=0.27
- PHTV.CA: score=8.04 buy_ready=False sector_rank=13 price=335.0 support=325.01 resistance=358.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=67670.0 spike=0.09
- POUL.CA: score=11.13 buy_ready=False sector_rank=9 price=6.3 support=5.91 resistance=7.22 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=29.92 liquidity=36661509.21 spike=0.87
- PRCL.CA: score=13.1 buy_ready=False sector_rank=21 price=17.27 support=16.52 resistance=19.88 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=35.83 liquidity=8219673.99 spike=0.66
- PRDC.CA: score=15.05 buy_ready=False sector_rank=7 price=6.39 support=5.98 resistance=7.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=49.45 liquidity=5028425.08 spike=0.61
- PRMH.CA: score=8.26 buy_ready=False sector_rank=13 price=2.02 support=1.83 resistance=2.15 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=47.37 liquidity=286848.08 spike=0.06
- RACC.CA: score=13.32 buy_ready=False sector_rank=13 price=8.19 support=7.4 resistance=8.4 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=46.04 liquidity=2351537.25 spike=0.52
- RAKT.CA: score=9.04 buy_ready=False sector_rank=13 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=65.92 liquidity=72056.4 spike=0.35
- RAYA.CA: score=13.19 buy_ready=False sector_rank=4 price=5.94 support=5.43 resistance=6.75 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=33.17 liquidity=23405607.95 spike=0.59
- RMDA.CA: score=15.78 buy_ready=False sector_rank=18 price=4.95 support=4.65 resistance=5.3 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=42.11 liquidity=17075727.24 spike=1.27
- ROTO.CA: score=7.75 buy_ready=False sector_rank=13 price=30.13 support=28.7 resistance=34.7 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=46.6 liquidity=1781406.07 spike=0.45
- RREI.CA: score=14.7 buy_ready=False sector_rank=13 price=2.58 support=2.26 resistance=2.93 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=48.0 liquidity=8731906.54 spike=0.98
- RTVC.CA: score=3.67 buy_ready=False sector_rank=13 price=2.68 support=2.68 resistance=3.11 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=302196.81 spike=3.2
- RUBX.CA: score=8.97 buy_ready=False sector_rank=13 price=7.17 support=7.06 resistance=13.94 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=13.41 liquidity=21162348.44 spike=0.54
- SAUD.CA: score=18.48 buy_ready=False sector_rank=8 price=23.1 support=21.7 resistance=24.65 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=65.36 liquidity=29559453.49 spike=0.46
- SCEM.CA: score=8.88 buy_ready=False sector_rank=21 price=81.6 support=80.5 resistance=101.7 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=4.18 liquidity=30830437.82 spike=0.78
- SCFM.CA: score=1.22 buy_ready=False sector_rank=13 price=183.7 support=173.03 resistance=220.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=28.5 liquidity=249648.3 spike=0.14
- SDTI.CA: score=11.47 buy_ready=False sector_rank=13 price=85.69 support=82.25 resistance=97.96 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=35.44 liquidity=3498294.35 spike=0.14
- SEIG.CA: score=-0.74 buy_ready=False sector_rank=13 price=205.55 support=192.51 resistance=237.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=27.67 liquidity=288181.1 spike=0.14
- SIPC.CA: score=13.0 buy_ready=False sector_rank=13 price=4.26 support=4.01 resistance=4.96 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=36.88 liquidity=7028242.1 spike=0.55
- SKPC.CA: score=15.8 buy_ready=False sector_rank=16 price=14.5 support=14.27 resistance=15.55 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=40.6 liquidity=13740693.0 spike=0.45
- SMFR.CA: score=4.86 buy_ready=False sector_rank=13 price=208.08 support=200.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=36.66 liquidity=884964.25 spike=0.12
- SNFC.CA: score=20.51 buy_ready=False sector_rank=13 price=12.33 support=11.17 resistance=12.5 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=76.47 liquidity=40228918.13 spike=2.77
- SPIN.CA: score=20.8 buy_ready=False sector_rank=2 price=15.09 support=13.8 resistance=16.1 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=44.56 liquidity=4858044.47 spike=1.77
- SPMD.CA: score=19.63 buy_ready=False sector_rank=13 price=0.31 support=0.3 resistance=0.34 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=49.35 liquidity=14041791.28 spike=2.83
- SUGR.CA: score=24.27 buy_ready=False sector_rank=9 price=58.5 support=49.12 resistance=59.4 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=65.9 liquidity=54017847.0 spike=2.07
- SVCE.CA: score=15.97 buy_ready=False sector_rank=13 price=8.48 support=8.05 resistance=9.21 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=35.93 liquidity=18474959.48 spike=0.6
- SWDY.CA: score=12.6 buy_ready=False sector_rank=10 price=110.99 support=106.5 resistance=121.06 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=35.19 liquidity=7480614.87 spike=0.02
- TALM.CA: score=12.88 buy_ready=False sector_rank=5 price=19.79 support=18.86 resistance=20.8 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=48.67 liquidity=2713684.09 spike=0.66
- TMGH.CA: score=18.02 buy_ready=False sector_rank=7 price=85.05 support=79.4 resistance=91.54 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=44.43 liquidity=161505107.95 spike=0.61
- TRTO.CA: score=6.97 buy_ready=False sector_rank=13 price=0.06 support=0.05 resistance=0.06 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=653.94 spike=0.29
- UEFM.CA: score=-0.14 buy_ready=False sector_rank=13 price=413.05 support=410.0 resistance=468.09 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=26.98 liquidity=887231.37 spike=0.89
- UEGC.CA: score=17.62 buy_ready=False sector_rank=13 price=1.41 support=1.3 resistance=1.51 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=9645560.2 spike=0.61
- UNIP.CA: score=13.32 buy_ready=False sector_rank=13 price=0.31 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=39.71 liquidity=4352941.6 spike=0.96
- UNIT.CA: score=10.82 buy_ready=False sector_rank=7 price=16.63 support=15.21 resistance=18.23 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=55.23 liquidity=804193.5 spike=0.21
- WCDF.CA: score=6.42 buy_ready=False sector_rank=13 price=488.05 support=466.66 resistance=529.97 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=38.8 liquidity=452910.39 spike=0.75
- WKOL.CA: score=1.35 buy_ready=False sector_rank=13 price=159.18 support=154.26 resistance=178.0 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=33.34 liquidity=382827.88 spike=0.16
- ZEOT.CA: score=20.97 buy_ready=False sector_rank=13 price=13.08 support=11.7 resistance=13.9 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=53.62 liquidity=19177699.69 spike=1.5
- ZMID.CA: score=16.84 buy_ready=False sector_rank=7 price=6.3 support=5.9 resistance=7.07 source=Yahoo Finance as_of=2026-12-23T22:00:00+00:00 freshness=FRESH RSI=39.5 liquidity=140501010.35 spike=1.91

## Backtesting Lite
- MPCO.CA: 180d return=40.91%, max drawdown=-42.18%, MA20>MA50 days last20=8, as_of=2026-12-23T22:00:00+00:00
- KABO.CA: 180d return=45.67%, max drawdown=-38.3%, MA20>MA50 days last20=8, as_of=2026-12-23T22:00:00+00:00
- ARAB.CA: 180d return=48.97%, max drawdown=-25.96%, MA20>MA50 days last20=20, as_of=2026-12-23T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- MPCO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Mansoura Poultry summary=Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- KABO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=El Nasr Clothing and Textiles summary=Evidence rejected for KABO.CA: source text did not clearly match KABO.CA / El Nasr Clothing and Textiles.
- ARAB.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Arab Developers Holding summary=Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- EFIH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=E-Finance For Digital and Financial Investments summary=Evidence rejected for EFIH.CA: source text did not clearly match EFIH.CA / E-Finance For Digital and Financial Investments.
- SUGR.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Delta Sugar summary=Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- EFID.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Edita Food Industries summary=Evidence rejected for EFID.CA: source text did not clearly match EFID.CA / Edita Food Industries.
- AMER.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Amer Group Holding summary=Evidence rejected for AMER.CA: source text did not clearly match AMER.CA / Amer Group Holding.
- EGTS.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Egyptian Resorts Company summary=Evidence rejected for EGTS.CA: source text did not clearly match EGTS.CA / Egyptian Resorts Company.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for MPCO.CA.
- No Yahoo or Mubasher evidence found for MPCO.CA.
- Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for KABO.CA.
- No Yahoo or Mubasher evidence found for KABO.CA.
- Evidence rejected for KABO.CA: source text did not clearly match KABO.CA / El Nasr Clothing and Textiles.
- Mubasher stock page returned no evidence titles for ARAB.CA.
- No Yahoo or Mubasher evidence found for ARAB.CA.
- Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- Mubasher stock page returned no evidence titles for EFIH.CA.
- No Yahoo or Mubasher evidence found for EFIH.CA.
- Evidence rejected for EFIH.CA: source text did not clearly match EFIH.CA / E-Finance For Digital and Financial Investments.
- Mubasher stock page returned no evidence titles for SUGR.CA.
- No Yahoo or Mubasher evidence found for SUGR.CA.
- Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- Mubasher stock page returned no evidence titles for EFID.CA.
- No Yahoo or Mubasher evidence found for EFID.CA.
- Evidence rejected for EFID.CA: source text did not clearly match EFID.CA / Edita Food Industries.
- Mubasher stock page returned no evidence titles for AMER.CA.
- No Yahoo or Mubasher evidence found for AMER.CA.
- Evidence rejected for AMER.CA: source text did not clearly match AMER.CA / Amer Group Holding.
- Mubasher stock page returned no evidence titles for EGTS.CA.
- No Yahoo or Mubasher evidence found for EGTS.CA.
- Evidence rejected for EGTS.CA: source text did not clearly match EGTS.CA / Egyptian Resorts Company.
