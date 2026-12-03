# Telegram-First EGX Scanner Report

Scan phase: Post-close tomorrow tickets
Generated UTC: 2026-12-03T15:11:17.204822+00:00
Generated Cairo: 2026-12-03 17:11
Run timing: target 15:30 Cairo | generated Cairo 2026-12-03 17:11 | cron 30 12 * * 0-4
Trigger: scheduled cron=30 12 * * 0-4 mapped to post_close; Cairo now 2026-12-03 17:10

## Control Center
- Action tickets: 0 prioritized signal(s)
- BUY-ready candidates: 42
- Data quality issues: 3
- Tradeable price/liquidity tickers: 187/187
- Top sector: Technology & Distribution

## Market Context
- Market trend: Unavailable
- Source: Market context unavailable
- As of: None
- Freshness: MISSING
- EGX30 regime: BULLISH / above MA20 60.0% / above MA50 60.0%
- EGX70 regime: BEARISH / above MA20 37.5% / above MA50 40.0%
- Sector breadth: 38.1%
- Risk mode: SELECTIVE_SWING_TRADES_ONLY

## Top Liquidity
- MFPC.CA: liquidity=999752040.09 spike=5.95 score=28.4
- EAST.CA: liquidity=796186661.0 spike=3.23 score=25.05
- ABUK.CA: liquidity=649127100.04 spike=4.1 score=18.4
- CCAP.CA: liquidity=308845641.34 spike=0.9 score=19.62
- ETEL.CA: liquidity=262180232.19 spike=0.52 score=17.93

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- SCTS.CA: spike=7.36 liquidity=46910475.63 outlook=BULLISH_WATCH score=100 buy_ready=True
- MFPC.CA: spike=5.95 liquidity=999752040.09 outlook=CONSTRUCTIVE score=67.19 buy_ready=False
- ABUK.CA: spike=4.1 liquidity=649127100.04 outlook=WEAK_OR_RISKY score=30.19 buy_ready=False
- SKPC.CA: spike=3.49 liquidity=131510368.23 outlook=CONSTRUCTIVE score=62.19 buy_ready=False
- EAST.CA: spike=3.23 liquidity=796186661.0 outlook=NEUTRAL score=46.97 buy_ready=False

## Sector Leaderboard
- #1 Technology & Distribution: score=18.1 5d=13.37% 20d=25.58% aboveMA50=100.0%
- #2 Tourism & Leisure: score=11.18 5d=7.59% 20d=6.95% aboveMA50=100.0%
- #3 Education: score=9.72 5d=4.59% 20d=7.44% aboveMA50=100.0%
- #4 Real Estate: score=9.56 5d=8.42% 20d=7.27% aboveMA50=46.15%
- #5 Energy & Petrochemicals: score=8.71 5d=3.32% 20d=9.6% aboveMA50=33.33%
- #6 Transportation & Logistics: score=8.25 5d=2.83% 20d=7.4% aboveMA50=50.0%
- #7 Fintech & Payments: score=7.31 5d=-0.43% 20d=6.27% aboveMA50=100.0%
- #8 Textiles: score=7.3 5d=1.35% 20d=6.47% aboveMA50=75.0%

## Today's Prioritized Action Tickets
- HOLD: Local fallback HOLD: macro source is missing, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- SCTS.CA: BULLISH_WATCH score=100 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=far above support
- ARAB.CA: BULLISH_WATCH score=96.56 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- CIRA.CA: BULLISH_WATCH score=94.72 liquidity=TRADEABLE sector=LEADING risk=No major short-term scanner risk flags.
- OCDI.CA: BULLISH_WATCH score=90.56 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- SMFR.CA: BULLISH_WATCH score=86.98 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- MICH.CA: BULLISH_WATCH score=86.98 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- RAYA.CA: BULLISH_WATCH score=85 liquidity=TRADEABLE sector=LEADING risk=far above support
- KABO.CA: BULLISH_WATCH score=83.3 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- ARCC.CA: BULLISH_WATCH score=83.22 liquidity=TRADEABLE sector=IMPROVING risk=sector is not leading
- ASCM.CA: BULLISH_WATCH score=82.98 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=far above support; sector is not leading

## BUY-Ready Candidates
- SCTS.CA: rank=34.4 outlook=BULLISH_WATCH outlook_score=100 sector_rank=3 price=534.83 support=445.25 resistance=563.0 liquidity=46910475.63
- KABO.CA: rank=30.3 outlook=BULLISH_WATCH outlook_score=83.3 sector_rank=8 price=7.85 support=6.66 resistance=8.22 liquidity=80741056.27
- RAYA.CA: rank=29.58 outlook=BULLISH_WATCH outlook_score=85 sector_rank=1 price=6.53 support=5.28 resistance=6.75 liquidity=45609008.49
- SMFR.CA: rank=29.35 outlook=BULLISH_WATCH outlook_score=86.98 sector_rank=13 price=221.08 support=185.51 resistance=264.0 liquidity=27665288.19
- COPR.CA: rank=28.83 outlook=BULLISH_WATCH outlook_score=70.98 sector_rank=13 price=0.51 support=0.36 resistance=0.51 liquidity=74568542.23
- OCDI.CA: rank=28.62 outlook=BULLISH_WATCH outlook_score=90.56 sector_rank=4 price=25.98 support=22.16 resistance=26.64 liquidity=66176254.83
- ASCM.CA: rank=28.29 outlook=BULLISH_WATCH outlook_score=82.98 sector_rank=13 price=53.8 support=42.4 resistance=61.9 liquidity=47660504.72
- ARAB.CA: rank=27.92 outlook=BULLISH_WATCH outlook_score=96.56 sector_rank=4 price=0.28 support=0.23 resistance=0.29 liquidity=133680547.15
- CIRA.CA: rank=27.4 outlook=BULLISH_WATCH outlook_score=94.72 sector_rank=3 price=38.7 support=35.8 resistance=40.11 liquidity=18421006.86
- MICH.CA: rank=27.17 outlook=BULLISH_WATCH outlook_score=86.98 sector_rank=13 price=45.49 support=39.5 resistance=48.0 liquidity=15875100.79

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=15.99 buy_ready=False sector_rank=13 price=228.8 support=201.06 resistance=269.99 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=34.72 liquidity=12673689.77 spike=0.7
- ABUK.CA: score=18.4 buy_ready=False sector_rank=10 price=70.58 support=68.33 resistance=84.6 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=7.36 liquidity=649127100.04 spike=4.1
- ACAMD.CA: score=19.99 buy_ready=False sector_rank=13 price=1.97 support=1.86 resistance=2.16 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=61141360.2 spike=0.83
- ACGC.CA: score=22.03 buy_ready=False sector_rank=8 price=13.55 support=12.74 resistance=14.2 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=42.44 liquidity=9490447.23 spike=1.07
- ADCI.CA: score=4.68 buy_ready=False sector_rank=13 price=239.31 support=217.26 resistance=266.29 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=18.6 liquidity=692802.44 spike=0.32
- ADIB.CA: score=26.26 buy_ready=True sector_rank=12 price=47.8 support=44.5 resistance=50.49 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=36.98 liquidity=24551465.81 spike=0.35
- ADPC.CA: score=14.76 buy_ready=False sector_rank=13 price=2.95 support=2.71 resistance=3.25 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=38.2 liquidity=4771185.53 spike=0.69
- AFDI.CA: score=21.85 buy_ready=True sector_rank=13 price=50.17 support=40.0 resistance=53.99 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=62.52 liquidity=5854487.6 spike=0.78
- AFMC.CA: score=20.45 buy_ready=False sector_rank=13 price=134.31 support=125.01 resistance=166.23 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=38.91 liquidity=9456901.24 spike=0.36
- AJWA.CA: score=26.21 buy_ready=False sector_rank=13 price=318.5 support=206.4 resistance=327.7 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=72.41 liquidity=78812506.5 spike=1.11
- ALCN.CA: score=17.73 buy_ready=False sector_rank=6 price=31.8 support=30.35 resistance=33.89 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=43.13 liquidity=8330614.0 spike=0.77
- ALUM.CA: score=16.76 buy_ready=False sector_rank=13 price=19.83 support=17.93 resistance=22.5 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=42.55 liquidity=4452509.2 spike=1.16
- AMER.CA: score=22.24 buy_ready=False sector_rank=4 price=4.07 support=3.37 resistance=4.74 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=40.09 liquidity=135241258.33 spike=1.42
- AMES.CA: score=14.99 buy_ready=False sector_rank=13 price=38.0 support=33.83 resistance=54.49 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=25.9 liquidity=108433722.0 spike=0.39
- AMIA.CA: score=17.39 buy_ready=False sector_rank=13 price=15.84 support=15.02 resistance=18.77 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=30.8 liquidity=35209738.42 spike=2.7
- AMOC.CA: score=15.42 buy_ready=False sector_rank=5 price=12.25 support=11.54 resistance=13.77 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=32.95 liquidity=164850785.75 spike=1.51
- APSW.CA: score=5.26 buy_ready=False sector_rank=13 price=7.41 support=7.18 resistance=8.07 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=18.52 liquidity=263484.77 spike=0.72
- ARAB.CA: score=27.92 buy_ready=True sector_rank=4 price=0.28 support=0.23 resistance=0.29 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=61.73 liquidity=133680547.15 spike=1.76
- ARCC.CA: score=26.6 buy_ready=True sector_rank=9 price=67.88 support=64.35 resistance=74.2 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=41.55 liquidity=27305543.46 spike=1.1
- AREH.CA: score=26.91 buy_ready=True sector_rank=13 price=1.19 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=56.25 liquidity=33470630.62 spike=1.96
- ASCM.CA: score=28.29 buy_ready=True sector_rank=13 price=53.8 support=42.4 resistance=61.9 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=60.37 liquidity=47660504.72 spike=2.15
- ASPI.CA: score=24.99 buy_ready=True sector_rank=13 price=0.34 support=0.29 resistance=0.36 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=46.61 liquidity=21363322.38 spike=0.93
- ATLC.CA: score=20.89 buy_ready=False sector_rank=14 price=5.25 support=4.86 resistance=6.06 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=51.88 liquidity=10815231.0 spike=0.86
- ATQA.CA: score=20.62 buy_ready=False sector_rank=10 price=9.72 support=9.22 resistance=11.01 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=42.49 liquidity=52689069.37 spike=1.11
- AXPH.CA: score=10.11 buy_ready=False sector_rank=13 price=1309.16 support=1238.79 resistance=1415.42 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=40.51 liquidity=1116713.51 spike=0.28
- BINV.CA: score=11.22 buy_ready=False sector_rank=20 price=52.54 support=49.0 resistance=57.98 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=35.29 liquidity=1601261.61 spike=0.22
- BIOC.CA: score=16.99 buy_ready=False sector_rank=13 price=369.0 support=304.41 resistance=446.13 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=33.12 liquidity=69977160.0 spike=0.35
- BTFH.CA: score=14.89 buy_ready=False sector_rank=14 price=2.18 support=2.08 resistance=2.59 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=20.37 liquidity=47243758.09 spike=0.46
- CAED.CA: score=19.05 buy_ready=False sector_rank=13 price=101.72 support=89.03 resistance=116.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=42.55 liquidity=6059562.19 spike=0.22
- CANA.CA: score=17.97 buy_ready=False sector_rank=12 price=33.0 support=30.37 resistance=34.89 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=44.18 liquidity=5712168.0 spike=0.29
- CCAP.CA: score=19.62 buy_ready=False sector_rank=20 price=5.81 support=5.47 resistance=6.35 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=40.41 liquidity=308845641.34 spike=0.9
- CCRS.CA: score=26.15 buy_ready=True sector_rank=13 price=2.18 support=1.69 resistance=2.49 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=49.32 liquidity=23447574.96 spike=1.08
- CEFM.CA: score=11.33 buy_ready=False sector_rank=13 price=122.78 support=113.3 resistance=138.99 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=47.09 liquidity=336539.98 spike=0.18
- CERA.CA: score=14.99 buy_ready=False sector_rank=13 price=1.02 support=0.96 resistance=1.19 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=15341259.73 spike=0.45
- CFGH.CA: score=7.99 buy_ready=False sector_rank=13 price=0.11 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=75.0 liquidity=0.0 spike=0.0
- CICH.CA: score=5.71 buy_ready=False sector_rank=14 price=10.17 support=9.88 resistance=10.89 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=31.47 liquidity=823597.12 spike=0.39
- CIEB.CA: score=26.25 buy_ready=True sector_rank=12 price=23.78 support=21.9 resistance=24.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=56.25 liquidity=7992434.45 spike=0.78
- CIRA.CA: score=27.4 buy_ready=True sector_rank=3 price=38.7 support=35.8 resistance=40.11 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=45.68 liquidity=18421006.86 spike=0.93
- CLHO.CA: score=18.72 buy_ready=False sector_rank=17 price=14.21 support=13.12 resistance=15.15 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=41.18 liquidity=7720108.29 spike=0.25
- CNFN.CA: score=19.21 buy_ready=True sector_rank=14 price=4.11 support=3.59 resistance=4.32 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=45.13 liquidity=4318142.87 spike=0.72
- COMI.CA: score=16.26 buy_ready=False sector_rank=12 price=125.9 support=123.86 resistance=131.36 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=33.05 liquidity=129834880.17 spike=0.35
- COPR.CA: score=28.83 buy_ready=True sector_rank=13 price=0.51 support=0.36 resistance=0.51 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=65.86 liquidity=74568542.23 spike=2.42
- COSG.CA: score=21.99 buy_ready=False sector_rank=13 price=1.39 support=1.27 resistance=1.49 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=48.15 liquidity=10508098.26 spike=0.56
- CPCI.CA: score=6.06 buy_ready=False sector_rank=13 price=541.75 support=530.51 resistance=582.61 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=20.99 liquidity=2071110.25 spike=0.74
- CSAG.CA: score=26.88 buy_ready=False sector_rank=6 price=36.3 support=29.39 resistance=36.81 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=84.79 liquidity=22927297.32 spike=2.74
- DAPH.CA: score=25.99 buy_ready=True sector_rank=13 price=90.44 support=79.01 resistance=98.1 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=49.46 liquidity=12931835.07 spike=0.6
- DEIN.CA: score=17.99 buy_ready=False sector_rank=13 price=10.35 support=7.9 resistance=10.35 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- DOMT.CA: score=11.19 buy_ready=False sector_rank=15 price=24.48 support=22.7 resistance=26.5 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=45.61 liquidity=602159.03 spike=0.23
- DSCW.CA: score=17.33 buy_ready=False sector_rank=13 price=1.49 support=1.38 resistance=1.66 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=40.54 liquidity=7339766.87 spike=0.59
- DTPP.CA: score=21.99 buy_ready=False sector_rank=13 price=58.0 support=46.0 resistance=69.99 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=47.05 liquidity=12150420.0 spike=0.24
- EALR.CA: score=12.45 buy_ready=False sector_rank=13 price=294.08 support=260.0 resistance=337.99 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=39.49 liquidity=2461449.49 spike=0.33
- EASB.CA: score=5.9 buy_ready=False sector_rank=13 price=5.67 support=5.34 resistance=7.2 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=18.68 liquidity=2911913.59 spike=0.53
- EAST.CA: score=25.05 buy_ready=False sector_rank=15 price=33.5 support=31.35 resistance=36.09 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=36.11 liquidity=796186661.0 spike=3.23
- EBSC.CA: score=13.16 buy_ready=False sector_rank=13 price=1.55 support=1.4 resistance=1.7 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=43.86 liquidity=1170307.31 spike=0.4
- ECAP.CA: score=16.5 buy_ready=True sector_rank=13 price=28.7 support=26.66 resistance=30.4 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=47.42 liquidity=1507898.04 spike=0.62
- EDFM.CA: score=4.21 buy_ready=False sector_rank=13 price=358.11 support=312.0 resistance=378.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=27.02 liquidity=222386.3 spike=0.33
- EEII.CA: score=20.86 buy_ready=True sector_rank=13 price=2.03 support=1.7 resistance=2.29 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=49.35 liquidity=5869278.02 spike=0.4
- EFIC.CA: score=25.32 buy_ready=False sector_rank=10 price=158.5 support=137.0 resistance=174.88 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=37.44 liquidity=47406240.5 spike=1.96
- EFID.CA: score=25.83 buy_ready=True sector_rank=15 price=21.89 support=18.3 resistance=22.03 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=67.41 liquidity=82147651.43 spike=1.62
- EFIH.CA: score=23.16 buy_ready=False sector_rank=7 price=23.9 support=23.1 resistance=26.18 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=41.48 liquidity=75516111.79 spike=1.38
- EGAL.CA: score=19.4 buy_ready=False sector_rank=10 price=298.01 support=285.32 resistance=318.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=41.92 liquidity=31267508.23 spike=0.44
- EGAS.CA: score=26.64 buy_ready=False sector_rank=5 price=50.54 support=45.77 resistance=61.68 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=46.34 liquidity=12184082.34 spike=2.62
- EGBE.CA: score=13.29 buy_ready=False sector_rank=12 price=0.5 support=0.48 resistance=0.51 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=52.94 liquidity=28880.62 spike=0.46
- EGCH.CA: score=24.34 buy_ready=False sector_rank=10 price=10.56 support=9.61 resistance=11.3 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=43.06 liquidity=61203660.99 spike=1.97
- EGSA.CA: score=5.94 buy_ready=False sector_rank=18 price=8.92 support=8.71 resistance=9.12 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=16.67 liquidity=7635.52 spike=0.73
- EGTS.CA: score=22.4 buy_ready=False sector_rank=4 price=13.27 support=11.71 resistance=14.45 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=41.53 liquidity=13467550.95 spike=0.55
- EHDR.CA: score=16.75 buy_ready=False sector_rank=13 price=2.12 support=1.9 resistance=2.28 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=41.54 liquidity=4758717.1 spike=0.63
- ELEC.CA: score=15.4 buy_ready=False sector_rank=11 price=1.6 support=1.5 resistance=1.78 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=32.43 liquidity=10836580.96 spike=0.48
- ELKA.CA: score=18.56 buy_ready=False sector_rank=13 price=1.48 support=1.38 resistance=1.63 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=39.22 liquidity=7565515.9 spike=0.57
- ELNA.CA: score=7.09 buy_ready=False sector_rank=13 price=41.28 support=38.6 resistance=44.2 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=99608.64 spike=0.44
- ELSH.CA: score=21.83 buy_ready=True sector_rank=13 price=11.07 support=10.0 resistance=11.8 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=43.68 liquidity=5834808.65 spike=0.36
- ELWA.CA: score=5.36 buy_ready=False sector_rank=13 price=1.11 support=1.06 resistance=1.43 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=26.09 liquidity=370675.62 spike=0.25
- EMFD.CA: score=26.4 buy_ready=True sector_rank=4 price=12.8 support=11.5 resistance=13.09 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=54.12 liquidity=41388237.42 spike=0.57
- ENGC.CA: score=18.93 buy_ready=False sector_rank=13 price=37.5 support=34.2 resistance=43.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=41.03 liquidity=6935175.0 spike=0.34
- EOSB.CA: score=14.02 buy_ready=False sector_rank=13 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=27250.86 spike=0.47
- EPCO.CA: score=6.13 buy_ready=False sector_rank=13 price=8.34 support=8.02 resistance=9.98 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=32.2 liquidity=1137142.34 spike=0.29
- EPPK.CA: score=11.99 buy_ready=False sector_rank=13 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=17.93 buy_ready=False sector_rank=18 price=132.49 support=122.8 resistance=147.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=46.29 liquidity=262180232.19 spike=0.52
- ETRS.CA: score=22.13 buy_ready=False sector_rank=13 price=10.86 support=10.6 resistance=11.58 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=45.57 liquidity=19580079.82 spike=1.07
- EXPA.CA: score=15.24 buy_ready=False sector_rank=12 price=13.9 support=13.7 resistance=15.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=22.16 liquidity=9982924.13 spike=0.63
- FAIT.CA: score=18.26 buy_ready=True sector_rank=12 price=48.42 support=42.8 resistance=50.93 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=68.04 liquidity=3781940.8 spike=1.11
- FAITA.CA: score=12.79 buy_ready=False sector_rank=12 price=1.0 support=0.98 resistance=1.03 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=59.38 liquidity=47510.37 spike=1.24
- FERC.CA: score=16.72 buy_ready=False sector_rank=10 price=65.27 support=57.75 resistance=72.69 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=39.08 liquidity=6316242.85 spike=0.63
- FWRY.CA: score=25.4 buy_ready=True sector_rank=7 price=17.86 support=16.25 resistance=18.52 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=48.39 liquidity=91033941.21 spike=0.92
- GBCO.CA: score=18.89 buy_ready=False sector_rank=19 price=22.34 support=21.1 resistance=23.67 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=40.05 liquidity=92624299.09 spike=1.08
- GDWA.CA: score=19.44 buy_ready=False sector_rank=13 price=0.55 support=0.45 resistance=0.59 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=41.14 liquidity=7444244.86 spike=0.85
- GGCC.CA: score=15.01 buy_ready=False sector_rank=13 price=0.52 support=0.5 resistance=0.62 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=30.18 liquidity=18093223.77 spike=1.01
- GIHD.CA: score=20.09 buy_ready=False sector_rank=13 price=49.09 support=43.0 resistance=57.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=42.41 liquidity=9098242.45 spike=0.53
- GMCI.CA: score=8.09 buy_ready=False sector_rank=13 price=1.58 support=1.36 resistance=1.75 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=45.0 liquidity=95958.14 spike=0.28
- GRCA.CA: score=18.48 buy_ready=False sector_rank=13 price=32.76 support=28.01 resistance=37.32 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=44.84 liquidity=5488184.24 spike=0.35
- GSSC.CA: score=4.58 buy_ready=False sector_rank=13 price=233.76 support=223.0 resistance=296.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=25.09 liquidity=1583490.2 spike=0.6
- GTWL.CA: score=13.99 buy_ready=False sector_rank=13 price=112.36 support=112.36 resistance=158.99 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=25.2 liquidity=128884898.26 spike=0.6
- HDBK.CA: score=18.26 buy_ready=False sector_rank=12 price=100.28 support=95.0 resistance=111.2 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=45.69 liquidity=36191151.84 spike=0.69
- HELI.CA: score=21.4 buy_ready=False sector_rank=4 price=6.6 support=6.03 resistance=7.2 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=36.46 liquidity=37388907.06 spike=0.63
- HRHO.CA: score=25.89 buy_ready=True sector_rank=14 price=26.55 support=22.65 resistance=27.36 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=61.65 liquidity=43994171.79 spike=0.31
- ICID.CA: score=22.2 buy_ready=True sector_rank=13 price=18.0 support=16.01 resistance=18.5 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=58.16 liquidity=3672144.0 spike=1.27
- IDRE.CA: score=14.45 buy_ready=False sector_rank=13 price=40.49 support=37.7 resistance=47.25 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=41.86 liquidity=4456734.48 spike=0.63
- IFAP.CA: score=11.67 buy_ready=False sector_rank=16 price=15.9 support=15.39 resistance=19.4 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=20.96 liquidity=7313427.42 spike=1.05
- INFI.CA: score=21.99 buy_ready=False sector_rank=13 price=132.48 support=115.05 resistance=178.25 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=54.38 liquidity=22772383.91 spike=0.32
- IRON.CA: score=24.64 buy_ready=False sector_rank=10 price=25.26 support=23.5 resistance=27.22 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=45.96 liquidity=15769009.82 spike=2.12
- ISMA.CA: score=22.55 buy_ready=False sector_rank=13 price=21.1 support=18.1 resistance=22.54 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=47.43 liquidity=14371104.76 spike=1.28
- ISMQ.CA: score=20.01 buy_ready=False sector_rank=10 price=7.02 support=6.32 resistance=7.34 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=45.09 liquidity=7607939.02 spike=0.76
- ISPH.CA: score=19.0 buy_ready=False sector_rank=17 price=10.26 support=9.7 resistance=10.72 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=46.15 liquidity=28021794.57 spike=0.52
- JUFO.CA: score=12.73 buy_ready=False sector_rank=15 price=21.83 support=21.57 resistance=25.51 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=18.74 liquidity=25868440.76 spike=1.07
- KABO.CA: score=30.3 buy_ready=True sector_rank=8 price=7.85 support=6.66 resistance=8.22 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=56.8 liquidity=80741056.27 spike=2.95
- KWIN.CA: score=7.98 buy_ready=False sector_rank=13 price=67.23 support=63.61 resistance=85.83 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=33.53 liquidity=2989718.25 spike=0.27
- KZPC.CA: score=13.75 buy_ready=False sector_rank=13 price=10.9 support=9.9 resistance=14.77 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=25.47 liquidity=21824676.84 spike=1.38
- LCSW.CA: score=22.86 buy_ready=False sector_rank=9 price=39.49 support=34.51 resistance=44.38 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=45.69 liquidity=28944591.63 spike=1.23
- LUTS.CA: score=12.99 buy_ready=False sector_rank=13 price=0.62 support=0.6 resistance=0.84 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=29.97 liquidity=51966391.6 spike=0.89
- MAAL.CA: score=14.99 buy_ready=False sector_rank=13 price=6.19 support=5.66 resistance=7.55 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=33.62 liquidity=18413925.51 spike=0.51
- MASR.CA: score=21.99 buy_ready=False sector_rank=13 price=6.7 support=6.0 resistance=7.11 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=43.18 liquidity=16829622.32 spike=0.66
- MBSC.CA: score=24.4 buy_ready=False sector_rank=9 price=340.1 support=313.1 resistance=397.9 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=48.94 liquidity=21828978.79 spike=0.42
- MCQE.CA: score=22.4 buy_ready=False sector_rank=9 price=178.6 support=164.0 resistance=205.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=41.11 liquidity=36097561.63 spike=0.9
- MCRO.CA: score=12.99 buy_ready=False sector_rank=13 price=1.27 support=1.22 resistance=1.48 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=25.0 liquidity=22717203.4 spike=0.49
- MENA.CA: score=22.39 buy_ready=True sector_rank=4 price=6.7 support=5.75 resistance=7.9 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=58.29 liquidity=5986664.23 spike=0.61
- MEPA.CA: score=19.02 buy_ready=False sector_rank=13 price=1.33 support=1.25 resistance=1.5 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=36.96 liquidity=9026972.3 spike=0.88
- MFPC.CA: score=28.4 buy_ready=False sector_rank=10 price=40.55 support=36.02 resistance=45.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=58.66 liquidity=999752040.09 spike=5.95
- MFSC.CA: score=10.43 buy_ready=False sector_rank=13 price=34.67 support=32.01 resistance=39.48 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=39.18 liquidity=433929.7 spike=0.24
- MHOT.CA: score=20.5 buy_ready=True sector_rank=2 price=16.01 support=14.22 resistance=17.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=38.82 liquidity=3104563.18 spike=0.5
- MICH.CA: score=27.17 buy_ready=True sector_rank=13 price=45.49 support=39.5 resistance=48.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=49.87 liquidity=15875100.79 spike=1.59
- MILS.CA: score=14.83 buy_ready=False sector_rank=13 price=136.39 support=124.0 resistance=163.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=37.64 liquidity=4836525.77 spike=0.57
- MIPH.CA: score=13.28 buy_ready=False sector_rank=17 price=783.19 support=748.0 resistance=820.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=43.37 liquidity=282731.59 spike=0.25
- MOED.CA: score=22.17 buy_ready=False sector_rank=13 price=0.51 support=0.44 resistance=0.54 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=46.36 liquidity=15545753.41 spike=1.09
- MOIL.CA: score=18.05 buy_ready=False sector_rank=5 price=0.69 support=0.63 resistance=0.71 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=47.57 liquidity=373150.33 spike=1.64
- MOIN.CA: score=21.43 buy_ready=True sector_rank=13 price=32.35 support=28.0 resistance=35.5 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=44.09 liquidity=5436805.44 spike=0.54
- MOSC.CA: score=19.99 buy_ready=True sector_rank=13 price=283.63 support=234.32 resistance=309.1 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=47.86 liquidity=3998615.81 spike=0.34
- MPCI.CA: score=21.99 buy_ready=False sector_rank=13 price=321.1 support=293.81 resistance=362.04 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=39.98 liquidity=16034128.8 spike=0.16
- MPCO.CA: score=20.26 buy_ready=False sector_rank=16 price=1.95 support=1.78 resistance=2.58 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=36.84 liquidity=40851130.15 spike=0.45
- MPRC.CA: score=23.04 buy_ready=True sector_rank=13 price=38.68 support=33.3 resistance=40.8 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=44.08 liquidity=7045600.74 spike=0.29
- MTIE.CA: score=13.73 buy_ready=False sector_rank=19 price=6.7 support=6.15 resistance=7.72 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=34.8 liquidity=13463622.82 spike=0.34
- NAHO.CA: score=7.99 buy_ready=False sector_rank=13 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=37.5 liquidity=2039.18 spike=0.17
- NCCW.CA: score=19.99 buy_ready=False sector_rank=13 price=5.35 support=5.07 resistance=6.34 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=35.52 liquidity=10979264.45 spike=0.62
- NEDA.CA: score=14.03 buy_ready=False sector_rank=13 price=2.46 support=2.26 resistance=2.54 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=40582.62 spike=0.25
- NHPS.CA: score=13.33 buy_ready=False sector_rank=13 price=59.47 support=53.38 resistance=69.97 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=37.3 liquidity=3338229.58 spike=0.49
- NINH.CA: score=7.79 buy_ready=False sector_rank=13 price=14.98 support=13.71 resistance=18.5 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=30.7 liquidity=2801005.25 spike=0.27
- NIPH.CA: score=13.0 buy_ready=False sector_rank=17 price=267.51 support=266.1 resistance=364.88 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=28.73 liquidity=49700684.71 spike=0.36
- OBRI.CA: score=20.53 buy_ready=False sector_rank=13 price=23.08 support=20.25 resistance=26.2 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=39.97 liquidity=10593789.2 spike=1.27
- OCDI.CA: score=28.62 buy_ready=True sector_rank=4 price=25.98 support=22.16 resistance=26.64 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=48.6 liquidity=66176254.83 spike=2.11
- OCPH.CA: score=5.95 buy_ready=False sector_rank=13 price=189.38 support=180.0 resistance=224.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=27.37 liquidity=955611.5 spike=0.2
- ODIN.CA: score=15.09 buy_ready=False sector_rank=13 price=2.11 support=1.94 resistance=2.28 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=3102649.35 spike=0.42
- OFH.CA: score=20.99 buy_ready=False sector_rank=13 price=0.74 support=0.67 resistance=0.81 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=40.94 liquidity=10954779.02 spike=0.58
- OIH.CA: score=19.62 buy_ready=False sector_rank=20 price=1.59 support=1.46 resistance=1.84 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=37.1 liquidity=16581569.75 spike=0.38
- OLFI.CA: score=11.96 buy_ready=False sector_rank=15 price=20.28 support=18.91 resistance=21.24 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=44.3 liquidity=2371685.24 spike=0.38
- ORAS.CA: score=8.0 buy_ready=False sector_rank=21 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=22.4 buy_ready=False sector_rank=4 price=11.14 support=9.52 resistance=11.4 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=63.02 liquidity=88982947.32 spike=0.86
- ORWE.CA: score=14.82 buy_ready=False sector_rank=8 price=24.34 support=23.7 resistance=26.75 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=28.8 liquidity=19889552.82 spike=1.21
- PHAR.CA: score=15.0 buy_ready=False sector_rank=17 price=101.05 support=98.11 resistance=113.97 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=32.38 liquidity=14228143.58 spike=0.27
- PHDC.CA: score=15.7 buy_ready=False sector_rank=4 price=11.36 support=10.81 resistance=12.8 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=33.54 liquidity=164038360.96 spike=1.15
- PHTV.CA: score=17.27 buy_ready=True sector_rank=13 price=335.0 support=312.0 resistance=349.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=59.25 liquidity=1199970.0 spike=1.04
- POUL.CA: score=14.59 buy_ready=False sector_rank=15 price=7.01 support=6.63 resistance=10.4 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=13.83 liquidity=45749294.39 spike=0.43
- PRCL.CA: score=20.4 buy_ready=False sector_rank=9 price=19.19 support=16.78 resistance=23.06 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=35.1 liquidity=16459935.11 spike=0.65
- PRDC.CA: score=24.54 buy_ready=True sector_rank=4 price=6.67 support=5.8 resistance=7.08 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=48.69 liquidity=8141208.66 spike=0.48
- PRMH.CA: score=11.0 buy_ready=False sector_rank=13 price=2.05 support=1.84 resistance=2.66 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=32.22 liquidity=8010567.51 spike=0.71
- RACC.CA: score=18.71 buy_ready=False sector_rank=13 price=8.22 support=6.96 resistance=8.55 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=47.77 liquidity=6678733.78 spike=1.02
- RAKT.CA: score=17.27 buy_ready=False sector_rank=13 price=22.47 support=21.35 resistance=23.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=199825.7 spike=1.04
- RAYA.CA: score=29.58 buy_ready=True sector_rank=1 price=6.53 support=5.28 resistance=6.75 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=54.58 liquidity=45609008.49 spike=1.09
- RMDA.CA: score=13.0 buy_ready=False sector_rank=17 price=5.18 support=4.92 resistance=5.72 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=30.09 liquidity=21959593.99 spike=0.91
- ROTO.CA: score=13.68 buy_ready=False sector_rank=13 price=32.33 support=29.52 resistance=36.8 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=42.21 liquidity=3683357.11 spike=0.39
- RREI.CA: score=13.53 buy_ready=False sector_rank=13 price=2.7 support=2.41 resistance=3.06 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=39.09 liquidity=3542850.96 spike=0.39
- RTVC.CA: score=13.99 buy_ready=False sector_rank=13 price=3.11 support=2.75 resistance=3.15 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- RUBX.CA: score=22.99 buy_ready=False sector_rank=13 price=13.42 support=12.03 resistance=15.98 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=43.56 liquidity=30203414.51 spike=0.78
- SAUD.CA: score=24.26 buy_ready=True sector_rank=12 price=22.47 support=19.51 resistance=24.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=52.09 liquidity=14920573.88 spike=0.67
- SCEM.CA: score=22.5 buy_ready=False sector_rank=9 price=96.23 support=87.5 resistance=106.55 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=46.46 liquidity=48967984.43 spike=1.05
- SCFM.CA: score=10.7 buy_ready=False sector_rank=13 price=213.92 support=205.51 resistance=240.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=40.57 liquidity=711711.83 spike=0.23
- SCTS.CA: score=34.4 buy_ready=True sector_rank=3 price=534.83 support=445.25 resistance=563.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=60.26 liquidity=46910475.63 spike=7.36
- SDTI.CA: score=26.69 buy_ready=True sector_rank=13 price=91.53 support=80.22 resistance=97.96 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=57.57 liquidity=33400944.09 spike=1.35
- SEIG.CA: score=14.04 buy_ready=False sector_rank=13 price=221.93 support=211.5 resistance=268.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=37.99 liquidity=2045750.67 spike=0.35
- SIPC.CA: score=13.99 buy_ready=False sector_rank=13 price=4.69 support=4.57 resistance=5.89 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=32.31 liquidity=14844708.45 spike=0.41
- SKPC.CA: score=27.38 buy_ready=False sector_rank=10 price=15.19 support=13.85 resistance=15.55 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=52.52 liquidity=131510368.23 spike=3.49
- SMFR.CA: score=29.35 buy_ready=True sector_rank=13 price=221.08 support=185.51 resistance=264.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=43.4 liquidity=27665288.19 spike=2.68
- SNFC.CA: score=24.16 buy_ready=True sector_rank=13 price=11.28 support=10.52 resistance=11.48 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=52.94 liquidity=8170318.13 spike=0.87
- SPIN.CA: score=17.32 buy_ready=False sector_rank=8 price=15.5 support=13.79 resistance=16.48 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=49.9 liquidity=919537.5 spike=0.19
- SPMD.CA: score=9.33 buy_ready=False sector_rank=13 price=0.32 support=0.31 resistance=0.37 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=28.95 liquidity=4342286.24 spike=0.42
- SUGR.CA: score=18.59 buy_ready=False sector_rank=15 price=49.85 support=47.1 resistance=55.99 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=46.57 liquidity=14240748.76 spike=0.7
- SVCE.CA: score=19.99 buy_ready=False sector_rank=13 price=8.9 support=8.4 resistance=10.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=41.81 liquidity=33518991.66 spike=0.56
- SWDY.CA: score=26.4 buy_ready=True sector_rank=11 price=119.32 support=110.51 resistance=123.45 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=44.23 liquidity=39349707.46 spike=0.84
- TALM.CA: score=18.31 buy_ready=False sector_rank=3 price=20.28 support=19.15 resistance=21.5 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=44.1 liquidity=2909308.06 spike=0.22
- TMGH.CA: score=25.4 buy_ready=True sector_rank=4 price=85.6 support=76.6 resistance=89.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=49.74 liquidity=232335173.46 spike=0.85
- TRTO.CA: score=3.99 buy_ready=False sector_rank=13 price=0.06 support=0.06 resistance=0.06 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=12.6 spike=0.0
- UEFM.CA: score=3.4 buy_ready=False sector_rank=13 price=473.17 support=444.0 resistance=540.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=34.96 liquidity=403140.85 spike=0.3
- UEGC.CA: score=19.99 buy_ready=False sector_rank=13 price=1.45 support=1.37 resistance=1.59 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=39.02 liquidity=11403815.38 spike=0.52
- UNIP.CA: score=18.18 buy_ready=True sector_rank=13 price=0.32 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=6187811.39 spike=0.99
- UNIT.CA: score=11.94 buy_ready=False sector_rank=4 price=16.62 support=14.16 resistance=19.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=40.23 liquidity=538720.71 spike=0.13
- WCDF.CA: score=5.61 buy_ready=False sector_rank=13 price=503.18 support=466.66 resistance=565.0 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=23.67 liquidity=613376.41 spike=0.61
- WKOL.CA: score=14.12 buy_ready=False sector_rank=13 price=170.24 support=160.06 resistance=194.85 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=34.71 liquidity=9131333.41 spike=1.0
- ZEOT.CA: score=25.99 buy_ready=True sector_rank=13 price=13.1 support=10.27 resistance=13.98 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=57.71 liquidity=13520405.59 spike=0.63
- ZMID.CA: score=24.08 buy_ready=False sector_rank=4 price=6.9 support=6.01 resistance=7.2 source=Yahoo Finance as_of=2026-12-01T22:00:00+00:00 freshness=FRESH RSI=45.79 liquidity=128451498.88 spike=1.34

## Backtesting Lite
- SCTS.CA: 180d return=105.32%, max drawdown=-35.72%, MA20>MA50 days last20=0, as_of=2026-12-01T22:00:00+00:00
- KABO.CA: 180d return=35.81%, max drawdown=-38.3%, MA20>MA50 days last20=0, as_of=2026-12-01T22:00:00+00:00
- RAYA.CA: 180d return=21.6%, max drawdown=-37.27%, MA20>MA50 days last20=0, as_of=2026-12-01T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- SCTS.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Suez Canal Company for Technology Settling summary=Evidence rejected for SCTS.CA: source text did not clearly match SCTS.CA / Suez Canal Company for Technology Settling.
- KABO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=El Nasr Clothing and Textiles summary=Evidence rejected for KABO.CA: source text did not clearly match KABO.CA / El Nasr Clothing and Textiles.
- RAYA.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Raya Holding summary=Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- SMFR.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Samad Misr EGYFERT.S.A.E summary=Evidence rejected for SMFR.CA: source text did not clearly match SMFR.CA / Samad Misr EGYFERT.S.A.E.
- COPR.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Copper for Commercial Investment & Real Estate Development summary=Evidence rejected for COPR.CA: source text did not clearly match COPR.CA / Copper for Commercial Investment & Real Estate Development.
- OCDI.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Sixth of October Development and Investment summary=Evidence rejected for OCDI.CA: source text did not clearly match OCDI.CA / Sixth of October Development and Investment.
- MFPC.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Misr Fertilizers Production summary=Evidence rejected for MFPC.CA: source text did not clearly match MFPC.CA / Misr Fertilizers Production.
- ASCM.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=ASEC Company for Mining ASCOM, S.A.E summary=Evidence rejected for ASCM.CA: source text did not clearly match ASCM.CA / ASEC Company for Mining ASCOM, S.A.E.

## Warnings
- OpenRouter API error: 404
- Mubasher stock-page evidence failed for SCTS.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/SCTS
- No Yahoo or Mubasher evidence found for SCTS.CA.
- Evidence rejected for SCTS.CA: source text did not clearly match SCTS.CA / Suez Canal Company for Technology Settling.
- Gemini batch evidence failed: Gemini evidence quota/rate limit reached; local fallback evidence used.
- Mubasher stock-page evidence failed for KABO.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/KABO
- No Yahoo or Mubasher evidence found for KABO.CA.
- Evidence rejected for KABO.CA: source text did not clearly match KABO.CA / El Nasr Clothing and Textiles.
- Mubasher stock-page evidence failed for RAYA.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/RAYA
- No Yahoo or Mubasher evidence found for RAYA.CA.
- Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- Mubasher stock-page evidence failed for SMFR.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/SMFR
- No Yahoo or Mubasher evidence found for SMFR.CA.
- Evidence rejected for SMFR.CA: source text did not clearly match SMFR.CA / Samad Misr EGYFERT.S.A.E.
- Mubasher stock-page evidence failed for COPR.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/COPR
- No Yahoo or Mubasher evidence found for COPR.CA.
- Evidence rejected for COPR.CA: source text did not clearly match COPR.CA / Copper for Commercial Investment & Real Estate Development.
- Mubasher stock-page evidence failed for OCDI.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/OCDI
- No Yahoo or Mubasher evidence found for OCDI.CA.
- Evidence rejected for OCDI.CA: source text did not clearly match OCDI.CA / Sixth of October Development and Investment.
- Mubasher stock-page evidence failed for MFPC.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/MFPC
- No Yahoo or Mubasher evidence found for MFPC.CA.
- Evidence rejected for MFPC.CA: source text did not clearly match MFPC.CA / Misr Fertilizers Production.
- Mubasher stock-page evidence failed for ASCM.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/ASCM
- No Yahoo or Mubasher evidence found for ASCM.CA.
- Evidence rejected for ASCM.CA: source text did not clearly match ASCM.CA / ASEC Company for Mining ASCOM, S.A.E.
