# Telegram-First EGX Scanner Report

Scan phase: Post-close tomorrow tickets
Generated UTC: 2026-12-22T19:34:40.525242+00:00
Generated Cairo: 2026-12-22 21:34
Run timing: target 15:30 Cairo | generated Cairo 2026-12-22 21:34 | cron 30 12 * * 0-4
Trigger: scheduled cron=30 12 * * 0-4 mapped to post_close; Cairo now 2026-12-22 21:30

## Control Center
- Action tickets: 0 prioritized signal(s)
- BUY-ready candidates: 0
- Data quality issues: 5
- Tradeable price/liquidity tickers: 185/185
- Top sector: Fintech & Payments

## Market Context
- Market trend: Unavailable
- Source: Market context unavailable
- As of: None
- Freshness: MISSING
- EGX30 regime: BEARISH / above MA20 25.0% / above MA50 40.0%
- EGX70 regime: BEARISH / above MA20 12.82% / above MA50 17.95%
- Sector breadth: 9.52%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- COMI.CA: liquidity=549454842.12 spike=1.92 score=23.25
- CCAP.CA: liquidity=473736232.94 spike=1.4 score=19.83
- ETEL.CA: liquidity=349099865.51 spike=0.75 score=24.17
- MPCI.CA: liquidity=151854992.0 spike=2.13 score=16.74
- ARAB.CA: liquidity=144914229.52 spike=1.68 score=25.45

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- UEFM.CA: spike=8.28 liquidity=6612109.79 outlook=WEAK_OR_RISKY score=18.19 buy_ready=False
- RTVC.CA: spike=6.4 liquidity=308864.16 outlook=WEAK_OR_RISKY score=0 buy_ready=False
- FERC.CA: spike=6.24 liquidity=19577748.04 outlook=WEAK_OR_RISKY score=17 buy_ready=False
- MENA.CA: spike=5.98 liquidity=36027795.26 outlook=WEAK_OR_RISKY score=30.72 buy_ready=False
- ETRS.CA: spike=5.22 liquidity=143588844.28 outlook=BULLISH_WATCH score=77.19 buy_ready=False

## Sector Leaderboard
- #1 Fintech & Payments: score=5.72 5d=2.09% 20d=0.34% aboveMA50=100.0%
- #2 Tourism & Leisure: score=5.62 5d=2.19% 20d=2.88% aboveMA50=0.0%
- #3 Telecommunications: score=5.42 5d=3.62% 20d=1.54% aboveMA50=50.0%
- #4 Banking & Financials: score=3.52 5d=-0.57% 20d=-0.71% aboveMA50=50.0%
- #5 Agriculture & Food Production: score=3.17 5d=-3.78% 20d=3.44% aboveMA50=50.0%
- #6 Real Estate: score=2.72 5d=1.17% 20d=-1.11% aboveMA50=30.77%
- #7 Investment Holding: score=2.58 5d=1.36% 20d=-5.33% aboveMA50=0.0%
- #8 Textiles: score=1.76 5d=0.36% 20d=-1.42% aboveMA50=25.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- UNIT.CA: BULLISH_WATCH score=89.72 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- FWRY.CA: BULLISH_WATCH score=86.72 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- ARAB.CA: BULLISH_WATCH score=85.72 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=close to resistance
- COMI.CA: BULLISH_WATCH score=79.52 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=close to resistance
- SAUD.CA: BULLISH_WATCH score=79.52 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- ELSH.CA: BULLISH_WATCH score=78.19 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- ETRS.CA: BULLISH_WATCH score=77.19 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=momentum is extended; close to resistance; sector is not leading
- EFIH.CA: BULLISH_WATCH score=73.72 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling; below MA20
- TMGH.CA: BULLISH_WATCH score=73.72 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- COSG.CA: BULLISH_WATCH score=72.19 liquidity=TRADEABLE sector=IMPROVING risk=sector is not leading

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- CIRA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- GTWL.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=1.56 buy_ready=False sector_rank=9 price=209.72 support=200.06 resistance=238.9 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=27.51 liquidity=3085820.1 spike=0.63
- ABUK.CA: score=14.8 buy_ready=False sector_rank=19 price=69.0 support=66.87 resistance=84.6 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=44.88 liquidity=31370643.0 spike=0.22
- ACAMD.CA: score=8.56 buy_ready=False sector_rank=9 price=1.61 support=1.59 resistance=2.02 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=17.24 liquidity=87821020.15 spike=1.04
- ACGC.CA: score=5.98 buy_ready=False sector_rank=8 price=13.21 support=12.81 resistance=14.1 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=39.01 liquidity=1279520.6 spike=0.17
- ADCI.CA: score=1.99 buy_ready=False sector_rank=9 price=205.59 support=205.0 resistance=254.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=8.8 liquidity=2291506.1 spike=1.61
- ADIB.CA: score=9.41 buy_ready=False sector_rank=4 price=45.77 support=44.26 resistance=48.85 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=34.18 liquidity=13320900.93 spike=0.27
- ADPC.CA: score=-0.1 buy_ready=False sector_rank=9 price=2.78 support=2.65 resistance=3.13 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=21.95 liquidity=1424199.55 spike=0.41
- AFDI.CA: score=10.33 buy_ready=False sector_rank=9 price=48.0 support=42.26 resistance=54.9 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=34.17 liquidity=7850736.0 spike=0.82
- AFMC.CA: score=5.79 buy_ready=False sector_rank=9 price=120.91 support=116.0 resistance=142.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=31.61 liquidity=6314404.03 spike=0.54
- AJWA.CA: score=17.48 buy_ready=False sector_rank=9 price=303.5 support=259.0 resistance=327.7 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=37.89 liquidity=10022480.5 spike=0.24
- ALCN.CA: score=-0.34 buy_ready=False sector_rank=15 price=29.34 support=27.98 resistance=32.3 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=34.75 liquidity=1540291.33 spike=0.21
- ALUM.CA: score=3.58 buy_ready=False sector_rank=9 price=18.83 support=18.01 resistance=22.5 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=29.35 liquidity=4167022.49 spike=1.47
- AMER.CA: score=9.09 buy_ready=False sector_rank=6 price=3.47 support=3.37 resistance=4.26 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=33.12 liquidity=42685459.3 spike=0.51
- AMES.CA: score=8.48 buy_ready=False sector_rank=9 price=32.9 support=31.25 resistance=41.6 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=26.06 liquidity=62408637.99 spike=0.69
- AMIA.CA: score=6.52 buy_ready=False sector_rank=9 price=14.33 support=14.25 resistance=16.56 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=22.04 liquidity=7042478.46 spike=0.85
- AMOC.CA: score=8.94 buy_ready=False sector_rank=18 price=10.87 support=10.48 resistance=12.7 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=28.15 liquidity=26793908.39 spike=0.38
- APSW.CA: score=0.62 buy_ready=False sector_rank=9 price=7.33 support=7.21 resistance=7.6 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=30.0 liquidity=148527.79 spike=0.56
- ARAB.CA: score=25.45 buy_ready=False sector_rank=6 price=0.29 support=0.25 resistance=0.3 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=58.62 liquidity=144914229.52 spike=1.68
- ARCC.CA: score=10.71 buy_ready=False sector_rank=14 price=56.1 support=53.69 resistance=64.56 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=15.89 liquidity=57083936.35 spike=1.76
- AREH.CA: score=2.66 buy_ready=False sector_rank=9 price=1.01 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=18.52 liquidity=4188261.9 spike=0.22
- ASCM.CA: score=11.68 buy_ready=False sector_rank=9 price=48.6 support=43.7 resistance=61.9 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=32.38 liquidity=36080395.87 spike=1.1
- ASPI.CA: score=8.48 buy_ready=False sector_rank=9 price=0.31 support=0.29 resistance=0.34 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=33.85 liquidity=11744126.79 spike=0.47
- ATLC.CA: score=13.49 buy_ready=False sector_rank=13 price=4.92 support=4.75 resistance=5.73 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=37.79 liquidity=11689959.54 spike=1.1
- ATQA.CA: score=7.8 buy_ready=False sector_rank=19 price=9.05 support=8.82 resistance=10.35 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=34.7 liquidity=20975502.19 spike=0.68
- AXPH.CA: score=0.13 buy_ready=False sector_rank=9 price=1215.82 support=1200.0 resistance=1415.42 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=1.11 liquidity=657758.59 spike=0.29
- BINV.CA: score=1.12 buy_ready=False sector_rank=7 price=48.09 support=48.0 resistance=54.98 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=19.81 liquidity=1084381.41 spike=0.52
- BIOC.CA: score=9.48 buy_ready=False sector_rank=9 price=324.36 support=301.5 resistance=408.8 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=30.76 liquidity=37172627.4 spike=0.53
- BTFH.CA: score=11.05 buy_ready=False sector_rank=13 price=2.07 support=2.01 resistance=2.26 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=30.56 liquidity=84441774.31 spike=1.38
- CAED.CA: score=8.74 buy_ready=False sector_rank=9 price=91.95 support=88.2 resistance=108.79 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=27.88 liquidity=11413109.47 spike=1.13
- CANA.CA: score=11.85 buy_ready=False sector_rank=4 price=30.5 support=30.2 resistance=33.98 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=19.82 liquidity=23977209.0 spike=1.22
- CCAP.CA: score=19.83 buy_ready=False sector_rank=7 price=5.78 support=5.24 resistance=5.94 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=48.21 liquidity=473736232.94 spike=1.4
- CCRS.CA: score=19.48 buy_ready=False sector_rank=9 price=2.27 support=1.95 resistance=2.61 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=58.51 liquidity=15418550.38 spike=0.6
- CEFM.CA: score=-0.17 buy_ready=False sector_rank=9 price=113.8 support=109.01 resistance=129.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=25.57 liquidity=358583.81 spike=0.58
- CERA.CA: score=4.37 buy_ready=False sector_rank=9 price=0.9 support=0.9 resistance=1.07 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=15.0 liquidity=5890035.44 spike=0.5
- CFGH.CA: score=-1.52 buy_ready=False sector_rank=9 price=0.1 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=1129.65 spike=0.94
- CICH.CA: score=5.65 buy_ready=False sector_rank=13 price=9.81 support=9.25 resistance=10.4 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=38.26 liquidity=358418.18 spike=0.17
- CIEB.CA: score=10.27 buy_ready=False sector_rank=4 price=22.91 support=22.4 resistance=24.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=40.84 liquidity=2863979.08 spike=0.42
- CLHO.CA: score=7.36 buy_ready=False sector_rank=16 price=12.28 support=11.77 resistance=14.97 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=13.25 liquidity=9300773.56 spike=0.46
- CNFN.CA: score=0.04 buy_ready=False sector_rank=13 price=3.82 support=3.62 resistance=4.16 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=28.57 liquidity=1746183.09 spike=0.59
- COMI.CA: score=23.25 buy_ready=False sector_rank=4 price=126.49 support=122.1 resistance=128.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=52.38 liquidity=549454842.12 spike=1.92
- COPR.CA: score=17.48 buy_ready=False sector_rank=9 price=0.44 support=0.4 resistance=0.54 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=45.97 liquidity=22316110.28 spike=0.45
- COSG.CA: score=20.76 buy_ready=False sector_rank=9 price=1.35 support=1.24 resistance=1.45 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=44.83 liquidity=13604401.14 spike=1.14
- CPCI.CA: score=1.5 buy_ready=False sector_rank=9 price=462.75 support=431.2 resistance=558.17 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=28.79 liquidity=2028696.0 spike=0.61
- CSAG.CA: score=8.63 buy_ready=False sector_rank=15 price=33.68 support=33.3 resistance=37.69 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=41.06 liquidity=1512737.21 spike=0.17
- DAPH.CA: score=12.74 buy_ready=False sector_rank=9 price=78.11 support=72.5 resistance=94.5 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=19.95 liquidity=39156074.65 spike=3.13
- DEIN.CA: score=-1.52 buy_ready=False sector_rank=9 price=8.66 support=8.3 resistance=12.42 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=0.21 liquidity=0.0 spike=0.0
- DOMT.CA: score=-1.09 buy_ready=False sector_rank=11 price=22.14 support=21.6 resistance=25.49 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=21.96 liquidity=556422.46 spike=0.73
- DSCW.CA: score=6.03 buy_ready=False sector_rank=9 price=1.34 support=1.32 resistance=1.51 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=10.53 liquidity=7549682.13 spike=0.98
- DTPP.CA: score=10.88 buy_ready=False sector_rank=9 price=52.33 support=49.2 resistance=62.5 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=26.37 liquidity=20234127.83 spike=1.2
- EALR.CA: score=4.46 buy_ready=False sector_rank=9 price=280.14 support=271.25 resistance=311.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=41.95 liquidity=987773.69 spike=0.34
- EASB.CA: score=7.26 buy_ready=False sector_rank=9 price=4.66 support=4.1 resistance=5.98 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=29.76 liquidity=6508929.35 spike=2.14
- EAST.CA: score=16.35 buy_ready=False sector_rank=11 price=33.5 support=32.66 resistance=36.09 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=46.15 liquidity=13803306.5 spike=0.04
- EBSC.CA: score=11.5 buy_ready=False sector_rank=9 price=1.61 support=1.42 resistance=1.88 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=52.0 liquidity=3021936.22 spike=0.59
- ECAP.CA: score=-1.17 buy_ready=False sector_rank=9 price=26.32 support=24.8 resistance=30.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=25.11 liquidity=357109.76 spike=0.37
- EDFM.CA: score=8.52 buy_ready=False sector_rank=9 price=356.54 support=344.02 resistance=366.71 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=45.92 liquidity=46706.74 spike=0.11
- EEII.CA: score=8.15 buy_ready=False sector_rank=9 price=1.92 support=1.88 resistance=2.14 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=31.43 liquidity=6674420.97 spike=0.95
- EFIC.CA: score=5.49 buy_ready=False sector_rank=19 price=141.34 support=140.01 resistance=170.9 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=13.82 liquidity=7646493.8 spike=1.02
- EFID.CA: score=17.46 buy_ready=False sector_rank=11 price=21.29 support=20.4 resistance=22.03 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=44.24 liquidity=9108628.83 spike=0.27
- EFIH.CA: score=19.92 buy_ready=False sector_rank=1 price=24.01 support=23.01 resistance=25.4 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=44.64 liquidity=7631602.58 spike=0.25
- EGAL.CA: score=7.8 buy_ready=False sector_rank=19 price=279.0 support=265.01 resistance=306.2 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=27.13 liquidity=32811795.0 spike=0.97
- EGAS.CA: score=-0.66 buy_ready=False sector_rank=18 price=46.04 support=45.08 resistance=52.88 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=14.98 liquidity=1400122.47 spike=0.48
- EGBE.CA: score=11.66 buy_ready=False sector_rank=4 price=0.5 support=0.48 resistance=0.5 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=51.67 liquidity=187600.0 spike=3.03
- EGCH.CA: score=13.04 buy_ready=False sector_rank=19 price=9.42 support=9.1 resistance=10.62 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=35.48 liquidity=20225540.86 spike=1.12
- EGSA.CA: score=2.17 buy_ready=False sector_rank=3 price=8.92 support=8.9 resistance=9.12 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=892.0 spike=0.14
- EGTS.CA: score=9.09 buy_ready=False sector_rank=6 price=12.02 support=11.01 resistance=14.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=25.37 liquidity=18273718.22 spike=0.9
- EHDR.CA: score=2.79 buy_ready=False sector_rank=9 price=1.92 support=1.85 resistance=2.2 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=23.26 liquidity=4316824.22 spike=0.77
- ELEC.CA: score=15.66 buy_ready=False sector_rank=10 price=1.51 support=1.46 resistance=1.64 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=35.29 liquidity=16718828.61 spike=1.13
- ELKA.CA: score=3.64 buy_ready=False sector_rank=9 price=1.33 support=1.28 resistance=1.54 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=25.81 liquidity=5161915.04 spike=0.56
- ELNA.CA: score=9.48 buy_ready=False sector_rank=9 price=41.28 support=39.22 resistance=41.28 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ELSH.CA: score=25.48 buy_ready=False sector_rank=9 price=10.67 support=9.5 resistance=11.5 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=42.7 liquidity=89184587.45 spike=4.85
- ELWA.CA: score=0.55 buy_ready=False sector_rank=9 price=0.97 support=0.91 resistance=1.16 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=16.0 liquidity=69971.92 spike=0.09
- EMFD.CA: score=3.99 buy_ready=False sector_rank=6 price=12.05 support=11.7 resistance=13.09 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=20.5 liquidity=3904272.36 spike=0.12
- ENGC.CA: score=7.86 buy_ready=False sector_rank=9 price=34.24 support=32.2 resistance=39.7 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=24.28 liquidity=8585235.3 spike=1.4
- EOSB.CA: score=9.48 buy_ready=False sector_rank=9 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=8729.42 spike=0.22
- EPCO.CA: score=4.69 buy_ready=False sector_rank=9 price=8.11 support=8.03 resistance=9.24 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=40.58 liquidity=1217716.45 spike=0.37
- EPPK.CA: score=7.48 buy_ready=False sector_rank=9 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=24.17 buy_ready=False sector_rank=3 price=145.85 support=129.03 resistance=146.85 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=72.82 liquidity=349099865.51 spike=0.75
- ETRS.CA: score=28.48 buy_ready=False sector_rank=9 price=11.64 support=10.75 resistance=11.77 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=64.05 liquidity=143588844.28 spike=5.22
- EXPA.CA: score=9.87 buy_ready=False sector_rank=4 price=12.9 support=12.7 resistance=14.45 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=20.24 liquidity=16402955.81 spike=1.23
- FAIT.CA: score=5.64 buy_ready=False sector_rank=4 price=46.62 support=44.8 resistance=50.93 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=22.57 liquidity=2234636.41 spike=0.68
- FAITA.CA: score=11.31 buy_ready=False sector_rank=4 price=1.01 support=1.0 resistance=1.03 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=57.45 liquidity=78748.69 spike=2.41
- FERC.CA: score=12.8 buy_ready=False sector_rank=19 price=57.3 support=50.6 resistance=68.39 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=27.95 liquidity=19577748.04 spike=6.24
- FWRY.CA: score=23.29 buy_ready=False sector_rank=1 price=17.92 support=16.93 resistance=18.94 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=43.68 liquidity=14026217.02 spike=0.17
- GBCO.CA: score=7.26 buy_ready=False sector_rank=21 price=18.51 support=17.85 resistance=22.85 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=11.87 liquidity=36383034.33 spike=0.59
- GDWA.CA: score=0.83 buy_ready=False sector_rank=9 price=0.49 support=0.49 resistance=0.56 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=23.66 liquidity=2350104.22 spike=0.47
- GGCC.CA: score=2.91 buy_ready=False sector_rank=9 price=0.49 support=0.46 resistance=0.55 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=27.52 liquidity=2434130.91 spike=0.29
- GIHD.CA: score=15.8 buy_ready=False sector_rank=9 price=49.4 support=45.17 resistance=55.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=47.14 liquidity=7324637.03 spike=0.46
- GMCI.CA: score=-0.4 buy_ready=False sector_rank=9 price=1.49 support=1.42 resistance=1.68 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=245893.21 spike=1.44
- GRCA.CA: score=11.49 buy_ready=False sector_rank=9 price=31.0 support=28.56 resistance=35.99 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=37.08 liquidity=5018373.0 spike=0.55
- GSSC.CA: score=5.8 buy_ready=False sector_rank=9 price=226.13 support=215.4 resistance=239.85 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=39.24 liquidity=327210.12 spike=0.39
- HDBK.CA: score=6.01 buy_ready=False sector_rank=4 price=94.05 support=91.5 resistance=107.88 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=28.58 liquidity=6601087.56 spike=0.15
- HELI.CA: score=9.09 buy_ready=False sector_rank=6 price=6.01 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=27.34 liquidity=22667899.83 spike=0.52
- HRHO.CA: score=8.29 buy_ready=False sector_rank=13 price=24.9 support=24.25 resistance=27.75 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=34.92 liquidity=20981959.78 spike=0.15
- ICID.CA: score=15.86 buy_ready=False sector_rank=9 price=19.15 support=16.09 resistance=19.65 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=71.66 liquidity=5700705.94 spike=1.34
- IDRE.CA: score=0.69 buy_ready=False sector_rank=9 price=38.1 support=37.41 resistance=43.99 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=30.4 liquidity=2210295.21 spike=0.73
- IFAP.CA: score=10.47 buy_ready=False sector_rank=5 price=15.71 support=15.31 resistance=17.1 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=44.11 liquidity=4197067.9 spike=0.66
- INFI.CA: score=21.48 buy_ready=False sector_rank=9 price=142.72 support=123.13 resistance=153.86 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=56.07 liquidity=36067199.67 spike=0.79
- IRON.CA: score=5.73 buy_ready=False sector_rank=19 price=23.35 support=22.51 resistance=26.52 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=43.93 liquidity=2922859.65 spike=0.52
- ISMA.CA: score=-0.21 buy_ready=False sector_rank=9 price=19.03 support=18.02 resistance=22.2 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=27.74 liquidity=1316799.93 spike=0.24
- ISMQ.CA: score=2.82 buy_ready=False sector_rank=19 price=6.32 support=6.18 resistance=7.2 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=21.77 liquidity=5020424.86 spike=0.67
- ISPH.CA: score=13.06 buy_ready=False sector_rank=16 price=9.4 support=9.04 resistance=10.49 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=37.11 liquidity=28824252.83 spike=0.82
- JUFO.CA: score=9.07 buy_ready=False sector_rank=11 price=19.71 support=19.54 resistance=22.82 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=16.8 liquidity=24109487.69 spike=1.36
- KABO.CA: score=15.28 buy_ready=False sector_rank=8 price=7.54 support=6.81 resistance=8.22 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=34.7 liquidity=34307406.99 spike=1.29
- KWIN.CA: score=11.08 buy_ready=False sector_rank=9 price=65.28 support=60.0 resistance=72.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=40.63 liquidity=4383356.08 spike=1.11
- KZPC.CA: score=6.3 buy_ready=False sector_rank=9 price=9.15 support=8.85 resistance=11.96 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=19.13 liquidity=7828730.52 spike=0.71
- LCSW.CA: score=12.97 buy_ready=False sector_rank=14 price=32.27 support=29.72 resistance=44.38 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=22.27 liquidity=78854682.69 spike=2.89
- LUTS.CA: score=8.48 buy_ready=False sector_rank=9 price=0.51 support=0.5 resistance=0.69 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=19.05 liquidity=21830314.99 spike=0.44
- MAAL.CA: score=10.48 buy_ready=False sector_rank=9 price=5.77 support=5.7 resistance=6.54 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=30.92 liquidity=14659971.66 spike=0.49
- MASR.CA: score=8.48 buy_ready=False sector_rank=9 price=6.09 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=26.72 liquidity=11681411.99 spike=0.55
- MBSC.CA: score=9.19 buy_ready=False sector_rank=14 price=315.01 support=295.55 resistance=354.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=29.68 liquidity=19254671.84 spike=0.95
- MCQE.CA: score=8.71 buy_ready=False sector_rank=14 price=165.0 support=160.03 resistance=183.4 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=23.03 liquidity=21464355.0 spike=1.26
- MCRO.CA: score=13.48 buy_ready=False sector_rank=9 price=1.2 support=1.13 resistance=1.35 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=35.48 liquidity=19898980.39 spike=0.73
- MENA.CA: score=14.09 buy_ready=False sector_rank=6 price=6.15 support=5.8 resistance=7.13 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=26.52 liquidity=36027795.26 spike=5.98
- MEPA.CA: score=5.79 buy_ready=False sector_rank=9 price=1.22 support=1.2 resistance=1.42 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=26.09 liquidity=6695332.1 spike=1.31
- MFPC.CA: score=12.8 buy_ready=False sector_rank=19 price=35.3 support=34.65 resistance=45.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=36.39 liquidity=30892582.53 spike=0.19
- MFSC.CA: score=-0.81 buy_ready=False sector_rank=9 price=32.46 support=31.14 resistance=35.97 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=21.7 liquidity=630178.42 spike=1.04
- MHOT.CA: score=15.81 buy_ready=False sector_rank=2 price=15.38 support=14.67 resistance=16.99 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=23.39 liquidity=12966632.02 spike=2.78
- MICH.CA: score=3.17 buy_ready=False sector_rank=9 price=41.49 support=40.0 resistance=48.5 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=29.68 liquidity=3689290.95 spike=0.3
- MILS.CA: score=0.32 buy_ready=False sector_rank=9 price=124.94 support=120.0 resistance=141.72 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=34.99 liquidity=1839741.54 spike=0.54
- MIPH.CA: score=-0.83 buy_ready=False sector_rank=16 price=741.15 support=730.0 resistance=797.79 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=114137.1 spike=0.37
- MOED.CA: score=3.36 buy_ready=False sector_rank=9 price=0.44 support=0.44 resistance=0.53 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=17.27 liquidity=4885250.43 spike=0.53
- MOIL.CA: score=5.49 buy_ready=False sector_rank=18 price=0.67 support=0.65 resistance=0.69 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=47.62 liquidity=270211.51 spike=1.64
- MOIN.CA: score=0.72 buy_ready=False sector_rank=9 price=25.36 support=24.89 resistance=33.2 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=10.73 liquidity=2244715.09 spike=0.62
- MOSC.CA: score=7.75 buy_ready=False sector_rank=9 price=278.23 support=261.12 resistance=309.1 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=45.92 liquidity=269048.42 spike=0.07
- MPCI.CA: score=16.74 buy_ready=False sector_rank=9 price=304.0 support=280.01 resistance=332.31 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=38.26 liquidity=151854992.0 spike=2.13
- MPCO.CA: score=20.27 buy_ready=False sector_rank=5 price=2.11 support=1.85 resistance=2.28 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=69.77 liquidity=59091886.91 spike=0.66
- MPRC.CA: score=11.86 buy_ready=False sector_rank=9 price=29.85 support=28.0 resistance=40.8 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=18.67 liquidity=41663346.98 spike=2.69
- MTIE.CA: score=12.26 buy_ready=False sector_rank=21 price=6.45 support=6.21 resistance=7.17 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=38.26 liquidity=12379491.08 spike=0.33
- NAHO.CA: score=-1.52 buy_ready=False sector_rank=9 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=1210.0 spike=0.19
- NCCW.CA: score=13.15 buy_ready=False sector_rank=9 price=5.27 support=5.1 resistance=5.83 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=46.06 liquidity=7676640.33 spike=0.46
- NEDA.CA: score=7.52 buy_ready=False sector_rank=9 price=2.46 support=2.34 resistance=2.46 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=44926.98 spike=0.62
- NHPS.CA: score=4.24 buy_ready=False sector_rank=9 price=55.67 support=53.0 resistance=63.88 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=29.75 liquidity=4986974.11 spike=1.39
- NINH.CA: score=2.63 buy_ready=False sector_rank=9 price=13.1 support=12.91 resistance=15.77 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=12.73 liquidity=4154507.92 spike=0.78
- NIPH.CA: score=9.82 buy_ready=False sector_rank=16 price=224.9 support=210.0 resistance=294.01 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=23.27 liquidity=93512292.96 spike=1.38
- OBRI.CA: score=15.72 buy_ready=False sector_rank=9 price=21.93 support=20.01 resistance=24.8 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=35.1 liquidity=14884329.81 spike=2.12
- OCDI.CA: score=9.45 buy_ready=False sector_rank=6 price=23.06 support=22.2 resistance=26.1 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=26.72 liquidity=28835468.57 spike=1.18
- OCPH.CA: score=4.4 buy_ready=False sector_rank=9 price=178.7 support=170.0 resistance=196.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=35.93 liquidity=923700.28 spike=0.57
- ODIN.CA: score=1.48 buy_ready=False sector_rank=9 price=1.94 support=1.84 resistance=2.25 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=30.43 liquidity=3004233.65 spike=0.76
- OFH.CA: score=7.52 buy_ready=False sector_rank=9 price=0.64 support=0.62 resistance=0.78 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=18.42 liquidity=9042989.39 spike=0.75
- OIH.CA: score=11.85 buy_ready=False sector_rank=7 price=1.49 support=1.42 resistance=1.63 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=32.26 liquidity=63200980.25 spike=2.41
- OLFI.CA: score=0.1 buy_ready=False sector_rank=11 price=18.8 support=18.5 resistance=20.7 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=8.49 liquidity=1752780.33 spike=0.59
- ORAS.CA: score=5.0 buy_ready=False sector_rank=17 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=11.09 buy_ready=False sector_rank=6 price=10.03 support=9.7 resistance=11.41 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=26.53 liquidity=32420439.55 spike=0.36
- ORWE.CA: score=3.88 buy_ready=False sector_rank=8 price=22.72 support=22.0 resistance=25.48 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=24.3 liquidity=5171503.52 spike=0.36
- PHAR.CA: score=8.06 buy_ready=False sector_rank=16 price=94.64 support=92.5 resistance=105.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=24.31 liquidity=13840153.51 spike=0.67
- PHDC.CA: score=16.09 buy_ready=False sector_rank=6 price=11.08 support=10.68 resistance=11.83 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=40.93 liquidity=45915397.8 spike=0.47
- PHTV.CA: score=7.93 buy_ready=False sector_rank=9 price=335.0 support=314.0 resistance=358.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=47.86 liquidity=452920.0 spike=0.55
- POUL.CA: score=10.35 buy_ready=False sector_rank=11 price=6.11 support=5.91 resistance=7.22 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=13.64 liquidity=17861173.98 spike=0.41
- PRCL.CA: score=10.19 buy_ready=False sector_rank=14 price=17.09 support=16.52 resistance=19.88 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=27.8 liquidity=12354019.31 spike=1.0
- PRDC.CA: score=6.59 buy_ready=False sector_rank=6 price=6.31 support=5.97 resistance=7.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=28.57 liquidity=4503888.66 spike=0.57
- PRMH.CA: score=19.25 buy_ready=False sector_rank=9 price=2.04 support=1.83 resistance=2.15 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=43.18 liquidity=7856160.21 spike=1.46
- RACC.CA: score=5.76 buy_ready=False sector_rank=9 price=7.89 support=7.4 resistance=8.4 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=41.01 liquidity=2284912.4 spike=0.47
- RAKT.CA: score=10.48 buy_ready=False sector_rank=9 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=48.58 liquidity=3486.6 spike=0.02
- RAYA.CA: score=7.67 buy_ready=False sector_rank=20 price=5.75 support=5.43 resistance=6.75 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=26.11 liquidity=12297042.0 spike=0.27
- RMDA.CA: score=7.28 buy_ready=False sector_rank=16 price=4.93 support=4.65 resistance=5.5 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=34.21 liquidity=9226751.04 spike=0.76
- ROTO.CA: score=1.82 buy_ready=False sector_rank=9 price=29.99 support=28.7 resistance=34.7 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=29.99 liquidity=3345834.32 spike=0.85
- RREI.CA: score=4.45 buy_ready=False sector_rank=9 price=2.46 support=2.26 resistance=2.93 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=30.67 liquidity=5969118.75 spike=0.66
- RTVC.CA: score=3.78 buy_ready=False sector_rank=9 price=2.96 support=2.96 resistance=3.11 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=308864.16 spike=6.4
- RUBX.CA: score=8.98 buy_ready=False sector_rank=9 price=7.84 support=7.65 resistance=13.94 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=15.18 liquidity=46987880.59 spike=1.25
- SAUD.CA: score=20.41 buy_ready=False sector_rank=4 price=23.0 support=21.7 resistance=24.65 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=58.29 liquidity=47413511.0 spike=0.77
- SCEM.CA: score=4.73 buy_ready=False sector_rank=14 price=83.27 support=80.5 resistance=101.7 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=15.28 liquidity=5543783.3 spike=0.15
- SCFM.CA: score=-0.12 buy_ready=False sector_rank=9 price=181.79 support=173.03 resistance=220.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=22.99 liquidity=1400328.32 spike=0.77
- SCTS.CA: score=6.47 buy_ready=False sector_rank=12 price=483.25 support=445.25 resistance=563.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=36.57 liquidity=3160938.25 spike=0.45
- SDTI.CA: score=9.48 buy_ready=False sector_rank=9 price=85.2 support=82.25 resistance=97.96 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=28.14 liquidity=17695954.17 spike=0.71
- SEIG.CA: score=8.22 buy_ready=False sector_rank=9 price=208.93 support=192.51 resistance=237.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=32.65 liquidity=5780257.18 spike=2.48
- SIPC.CA: score=7.81 buy_ready=False sector_rank=9 price=4.2 support=4.01 resistance=4.96 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=29.61 liquidity=9332546.58 spike=0.78
- SKPC.CA: score=8.21 buy_ready=False sector_rank=19 price=14.46 support=14.18 resistance=15.55 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=35.33 liquidity=5407736.35 spike=0.17
- SMFR.CA: score=7.21 buy_ready=False sector_rank=9 price=207.66 support=200.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=43.49 liquidity=3735595.81 spike=0.44
- SNFC.CA: score=19.74 buy_ready=False sector_rank=9 price=12.41 support=11.16 resistance=12.5 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=85.29 liquidity=19452203.18 spike=1.63
- SPIN.CA: score=-1.13 buy_ready=False sector_rank=8 price=14.18 support=13.8 resistance=16.1 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=27.88 liquidity=168047.18 spike=0.05
- SPMD.CA: score=8.25 buy_ready=False sector_rank=9 price=0.31 support=0.3 resistance=0.34 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=37.8 liquidity=2774438.61 spike=0.63
- SUGR.CA: score=14.04 buy_ready=False sector_rank=11 price=53.0 support=49.12 resistance=55.98 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=61.23 liquidity=4688433.0 spike=0.24
- SVCE.CA: score=8.5 buy_ready=False sector_rank=9 price=8.33 support=8.05 resistance=9.21 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=27.49 liquidity=31064369.0 spike=1.01
- SWDY.CA: score=9.4 buy_ready=False sector_rank=10 price=110.0 support=106.5 resistance=121.06 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=28.39 liquidity=66181500.0 spike=0.2
- TALM.CA: score=5.69 buy_ready=False sector_rank=12 price=19.23 support=18.86 resistance=20.8 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=21.77 liquidity=5962357.51 spike=1.21
- TMGH.CA: score=19.09 buy_ready=False sector_rank=6 price=84.99 support=76.6 resistance=91.54 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=45.5 liquidity=88988777.26 spike=0.31
- TRTO.CA: score=11.02 buy_ready=False sector_rank=9 price=0.06 support=0.05 resistance=0.06 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=6850.74 spike=3.27
- UEFM.CA: score=10.09 buy_ready=False sector_rank=9 price=436.76 support=431.04 resistance=476.9 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=34.59 liquidity=6612109.79 spike=8.28
- UEGC.CA: score=8.48 buy_ready=False sector_rank=9 price=1.34 support=1.3 resistance=1.51 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=25.93 liquidity=11408362.3 spike=0.81
- UNIP.CA: score=2.05 buy_ready=False sector_rank=9 price=0.3 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=26.76 liquidity=3572683.69 spike=0.81
- UNIT.CA: score=27.09 buy_ready=False sector_rank=6 price=16.75 support=14.73 resistance=18.23 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=47.9 liquidity=17871027.25 spike=4.6
- WCDF.CA: score=5.64 buy_ready=False sector_rank=9 price=495.2 support=466.66 resistance=529.97 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=40.76 liquidity=164406.4 spike=0.28
- WKOL.CA: score=7.3 buy_ready=False sector_rank=9 price=159.8 support=154.26 resistance=178.0 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=38.1 liquidity=1827792.43 spike=0.73
- ZEOT.CA: score=11.89 buy_ready=False sector_rank=9 price=12.84 support=11.7 resistance=13.98 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=43.66 liquidity=4412581.61 spike=0.32
- ZMID.CA: score=9.09 buy_ready=False sector_rank=6 price=6.11 support=5.9 resistance=7.07 source=Yahoo Finance as_of=2026-12-20T22:00:00+00:00 freshness=FRESH RSI=33.99 liquidity=55816097.66 spike=0.69

## Backtesting Lite
- ETRS.CA: 180d return=64.82%, max drawdown=-16.61%, MA20>MA50 days last20=20, as_of=2026-12-20T22:00:00+00:00
- UNIT.CA: 180d return=80.34%, max drawdown=-34.2%, MA20>MA50 days last20=0, as_of=2026-12-20T22:00:00+00:00
- ELSH.CA: 180d return=53.73%, max drawdown=-42.51%, MA20>MA50 days last20=7, as_of=2026-12-20T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- ETRS.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Egyptian Transport and Commercial Services Company S.A.E. summary=Evidence rejected for ETRS.CA: source text did not clearly match ETRS.CA / Egyptian Transport and Commercial Services Company S.A.E..
- UNIT.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=United Housing and Development summary=Evidence rejected for UNIT.CA: source text did not clearly match UNIT.CA / United Housing and Development.
- ELSH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Al Shams Housing and Urbanization SAE summary=Evidence rejected for ELSH.CA: source text did not clearly match ELSH.CA / Al Shams Housing and Urbanization SAE.
- ARAB.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Arab Developers Holding summary=Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- ETEL.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Telecom Egypt summary=Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- FWRY.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Fawry For Banking Technology and Electronic Payments summary=Evidence rejected for FWRY.CA: source text did not clearly match FWRY.CA / Fawry For Banking Technology and Electronic Payments.
- COMI.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Commercial International Bank Egypt summary=Evidence rejected for COMI.CA: source text did not clearly match COMI.CA / Commercial International Bank Egypt.
- INFI.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Ismailia National Co. for Food Industries summary=Evidence rejected for INFI.CA: source text did not clearly match INFI.CA / Ismailia National Co. for Food Industries.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for ETRS.CA.
- No Yahoo or Mubasher evidence found for ETRS.CA.
- Evidence rejected for ETRS.CA: source text did not clearly match ETRS.CA / Egyptian Transport and Commercial Services Company S.A.E..
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for UNIT.CA.
- No Yahoo or Mubasher evidence found for UNIT.CA.
- Evidence rejected for UNIT.CA: source text did not clearly match UNIT.CA / United Housing and Development.
- Mubasher stock page returned no evidence titles for ELSH.CA.
- No Yahoo or Mubasher evidence found for ELSH.CA.
- Evidence rejected for ELSH.CA: source text did not clearly match ELSH.CA / Al Shams Housing and Urbanization SAE.
- Mubasher stock page returned no evidence titles for ARAB.CA.
- No Yahoo or Mubasher evidence found for ARAB.CA.
- Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- Mubasher stock page returned no evidence titles for ETEL.CA.
- No Yahoo or Mubasher evidence found for ETEL.CA.
- Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
- Mubasher stock page returned no evidence titles for FWRY.CA.
- No Yahoo or Mubasher evidence found for FWRY.CA.
- Evidence rejected for FWRY.CA: source text did not clearly match FWRY.CA / Fawry For Banking Technology and Electronic Payments.
- Mubasher stock page returned no evidence titles for COMI.CA.
- No Yahoo or Mubasher evidence found for COMI.CA.
- Evidence rejected for COMI.CA: source text did not clearly match COMI.CA / Commercial International Bank Egypt.
- Mubasher stock page returned no evidence titles for INFI.CA.
- No Yahoo or Mubasher evidence found for INFI.CA.
- Evidence rejected for INFI.CA: source text did not clearly match INFI.CA / Ismailia National Co. for Food Industries.
