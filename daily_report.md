# Telegram-First EGX Scanner Report

Scan phase: Open liquidity confirmation
Generated UTC: 2026-12-29T14:55:55.566476+00:00
Generated Cairo: 2026-12-29 16:55
Run timing: target 09:15 Cairo | generated Cairo 2026-12-29 16:55 | cron 15 6 * * 0-4
Trigger: scheduled cron=15 6 * * 0-4 mapped to open_confirm; Cairo now 2026-12-29 16:55

## Control Center
- Action tickets: 0 prioritized signal(s)
- BUY-ready candidates: 0
- Data quality issues: 4
- Tradeable price/liquidity tickers: 186/186
- Top sector: Tourism & Leisure

## Market Context
- Market trend: Unavailable
- Source: Market context unavailable
- As of: None
- Freshness: MISSING
- EGX30 regime: BEARISH / above MA20 31.58% / above MA50 36.84%
- EGX70 regime: BEARISH / above MA20 35.0% / above MA50 30.0%
- Sector breadth: 33.33%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- CCAP.CA: liquidity=403688132.31 spike=1.2 score=20.27
- COSG.CA: liquidity=149078557.45 spike=3.45 score=23.03
- COMI.CA: liquidity=132724306.0 spike=0.53 score=21.1
- ARAB.CA: liquidity=126047822.67 spike=1.21 score=20.45
- ACAMD.CA: liquidity=123843387.83 spike=1.39 score=8.91

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- RTVC.CA: spike=15.98 liquidity=9064440.12 outlook=WEAK_OR_RISKY score=23.33 buy_ready=False
- DOMT.CA: spike=4.41 liquidity=12407610.8 outlook=WEAK_OR_RISKY score=25.01 buy_ready=False
- MHOT.CA: spike=4.24 liquidity=23033908.74 outlook=BULLISH_WATCH score=100 buy_ready=False
- ICID.CA: spike=4.22 liquidity=32511807.64 outlook=CONSTRUCTIVE score=56.33 buy_ready=False
- OFH.CA: spike=4.18 liquidity=69855686.63 outlook=BULLISH_WATCH score=82.33 buy_ready=False

## Sector Leaderboard
- #1 Tourism & Leisure: score=14.82 5d=4.23% 20d=3.82% aboveMA50=100.0%
- #2 Technology & Distribution: score=10.83 5d=6.78% 20d=-5.25% aboveMA50=100.0%
- #3 Agriculture & Food Production: score=9.83 5d=3.44% 20d=7.16% aboveMA50=100.0%
- #4 Textiles: score=6.78 5d=5.67% 20d=-1.29% aboveMA50=75.0%
- #5 Fintech & Payments: score=6.53 5d=1.85% 20d=-0.04% aboveMA50=100.0%
- #6 Investment Holding: score=4.67 5d=1.81% 20d=-1.27% aboveMA50=0.0%
- #7 Education: score=4.65 5d=1.66% 20d=0.78% aboveMA50=33.33%
- #8 Food, Beverages & Tobacco: score=4.01 5d=3.83% 20d=-5.01% aboveMA50=28.57%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- MHOT.CA: BULLISH_WATCH score=100 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=No major short-term scanner risk flags.
- RAYA.CA: BULLISH_WATCH score=100 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=No major short-term scanner risk flags.
- IFAP.CA: BULLISH_WATCH score=97.83 liquidity=TRADEABLE sector=LEADING risk=No major short-term scanner risk flags.
- MPCO.CA: BULLISH_WATCH score=95.83 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- SPIN.CA: BULLISH_WATCH score=87.78 liquidity=TRADEABLE sector=IMPROVING risk=No major short-term scanner risk flags.
- OFH.CA: BULLISH_WATCH score=82.33 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- ELEC.CA: BULLISH_WATCH score=80.32 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- CIRA.CA: BULLISH_WATCH score=79.65 liquidity=TRADEABLE sector=IMPROVING risk=No major short-term scanner risk flags.
- GIHD.CA: BULLISH_WATCH score=76.33 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- SUGR.CA: BULLISH_WATCH score=76.01 liquidity=TRADEABLE sector=IMPROVING risk=sector is not leading

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- SKPC.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=1.56 buy_ready=False sector_rank=18 price=201.73 support=200.06 resistance=238.9 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=26.84 liquidity=3423761.49 spike=0.79
- ABUK.CA: score=17.27 buy_ready=False sector_rank=17 price=69.81 support=66.87 resistance=84.6 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=58.76 liquidity=16386919.59 spike=0.13
- ACAMD.CA: score=8.91 buy_ready=False sector_rank=18 price=1.66 support=1.57 resistance=2.02 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=25.0 liquidity=123843387.83 spike=1.39
- ACGC.CA: score=13.79 buy_ready=False sector_rank=4 price=13.4 support=12.81 resistance=13.98 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=50.72 liquidity=4385833.28 spike=0.66
- ADCI.CA: score=0.82 buy_ready=False sector_rank=18 price=209.96 support=204.67 resistance=241.48 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=22.13 liquidity=688668.82 spike=0.59
- ADIB.CA: score=14.1 buy_ready=False sector_rank=11 price=45.56 support=44.26 resistance=48.85 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=35.57 liquidity=27543799.99 spike=0.95
- ADPC.CA: score=11.74 buy_ready=False sector_rank=18 price=2.95 support=2.65 resistance=3.13 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=52.5 liquidity=1607062.68 spike=0.47
- AFDI.CA: score=3.75 buy_ready=False sector_rank=18 price=46.88 support=45.4 resistance=54.9 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=33.18 liquidity=1613000.2 spike=0.23
- AFMC.CA: score=6.47 buy_ready=False sector_rank=18 price=118.94 support=116.0 resistance=142.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=36.29 liquidity=2334554.37 spike=0.26
- AJWA.CA: score=17.97 buy_ready=False sector_rank=18 price=307.4 support=298.18 resistance=327.7 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=48.21 liquidity=33467559.54 spike=1.42
- ALCN.CA: score=3.32 buy_ready=False sector_rank=14 price=29.07 support=27.98 resistance=32.3 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=22.45 liquidity=4599920.47 spike=0.93
- ALUM.CA: score=5.6 buy_ready=False sector_rank=18 price=18.78 support=18.01 resistance=22.5 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=38.31 liquidity=465105.5 spike=0.18
- AMER.CA: score=19.03 buy_ready=False sector_rank=12 price=3.79 support=3.38 resistance=4.26 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=50.71 liquidity=55796735.7 spike=0.65
- AMES.CA: score=15.13 buy_ready=False sector_rank=18 price=32.21 support=31.25 resistance=41.08 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=41.46 liquidity=15926234.05 spike=0.24
- AMIA.CA: score=7.0 buy_ready=False sector_rank=18 price=14.14 support=14.07 resistance=16.56 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=28.13 liquidity=5870956.42 spike=0.62
- AMOC.CA: score=16.95 buy_ready=False sector_rank=13 price=11.21 support=10.48 resistance=12.53 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=42.79 liquidity=40772956.09 spike=0.74
- APSW.CA: score=7.66 buy_ready=False sector_rank=18 price=7.47 support=7.21 resistance=7.69 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=63.83 liquidity=383928.11 spike=1.07
- ARAB.CA: score=20.45 buy_ready=False sector_rank=12 price=0.28 support=0.26 resistance=0.32 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=62.92 liquidity=126047822.67 spike=1.21
- ARCC.CA: score=7.38 buy_ready=False sector_rank=21 price=55.48 support=53.69 resistance=64.56 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=23.31 liquidity=24515335.76 spike=0.66
- AREH.CA: score=18.8 buy_ready=False sector_rank=18 price=1.14 support=0.98 resistance=1.24 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=55.56 liquidity=8664761.41 spike=0.55
- ASCM.CA: score=9.26 buy_ready=False sector_rank=18 price=47.82 support=44.7 resistance=61.9 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=8125717.81 spike=0.29
- ASPI.CA: score=10.3 buy_ready=False sector_rank=18 price=0.31 support=0.29 resistance=0.34 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=5168738.75 spike=0.22
- ATLC.CA: score=4.53 buy_ready=False sector_rank=15 price=4.95 support=4.75 resistance=5.72 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=31.3 liquidity=3915489.45 spike=0.44
- ATQA.CA: score=15.27 buy_ready=False sector_rank=17 price=9.21 support=8.82 resistance=10.35 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=38.7 liquidity=12499554.17 spike=0.47
- AXPH.CA: score=0.43 buy_ready=False sector_rank=18 price=1210.91 support=1200.0 resistance=1320.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=4.31 liquidity=1293251.92 spike=0.62
- BINV.CA: score=6.2 buy_ready=False sector_rank=6 price=48.96 support=48.0 resistance=54.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=34.86 liquidity=2389443.8 spike=1.47
- BIOC.CA: score=9.13 buy_ready=False sector_rank=18 price=310.01 support=301.5 resistance=408.8 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=33.25 liquidity=18576729.82 spike=0.34
- BTFH.CA: score=10.62 buy_ready=False sector_rank=15 price=2.04 support=2.01 resistance=2.26 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=17.39 liquidity=45208492.19 spike=0.76
- CAED.CA: score=-0.01 buy_ready=False sector_rank=18 price=89.97 support=88.2 resistance=106.78 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=24.13 liquidity=1859499.99 spike=0.34
- CANA.CA: score=11.2 buy_ready=False sector_rank=11 price=30.59 support=29.9 resistance=33.98 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=16.45 liquidity=19958659.73 spike=1.05
- CCAP.CA: score=20.27 buy_ready=False sector_rank=6 price=5.82 support=5.24 resistance=5.94 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=61.64 liquidity=403688132.31 spike=1.2
- CCRS.CA: score=11.26 buy_ready=False sector_rank=18 price=2.22 support=2.06 resistance=2.61 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=40.79 liquidity=4131349.01 spike=0.16
- CEFM.CA: score=-0.5 buy_ready=False sector_rank=18 price=112.8 support=109.01 resistance=127.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=30.84 liquidity=369420.01 spike=0.75
- CERA.CA: score=10.73 buy_ready=False sector_rank=18 price=0.93 support=0.9 resistance=1.07 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=34.59 liquidity=13652857.18 spike=1.3
- CFGH.CA: score=-1.87 buy_ready=False sector_rank=18 price=0.1 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=331.5 spike=0.26
- CICH.CA: score=7.9 buy_ready=False sector_rank=15 price=10.18 support=9.25 resistance=10.3 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=57.41 liquidity=281456.65 spike=0.14
- CIEB.CA: score=3.73 buy_ready=False sector_rank=11 price=23.0 support=22.58 resistance=24.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=32.02 liquidity=1631620.0 spike=0.19
- CIRA.CA: score=23.12 buy_ready=False sector_rank=7 price=38.04 support=34.6 resistance=38.9 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=54.72 liquidity=9444647.51 spike=1.41
- CLHO.CA: score=20.0 buy_ready=False sector_rank=16 price=13.38 support=11.77 resistance=14.85 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=53.38 liquidity=49957481.77 spike=2.34
- CNFN.CA: score=12.64 buy_ready=False sector_rank=15 price=3.98 support=3.62 resistance=4.16 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=53.42 liquidity=2019507.73 spike=0.73
- COMI.CA: score=21.1 buy_ready=False sector_rank=11 price=126.5 support=122.1 resistance=129.97 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=51.18 liquidity=132724306.0 spike=0.53
- COPR.CA: score=17.13 buy_ready=False sector_rank=18 price=0.44 support=0.42 resistance=0.54 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=51.01 liquidity=11795103.46 spike=0.28
- COSG.CA: score=23.03 buy_ready=False sector_rank=18 price=1.8 support=1.24 resistance=1.83 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=85.29 liquidity=149078557.45 spike=3.45
- CPCI.CA: score=-0.33 buy_ready=False sector_rank=18 price=464.67 support=431.2 resistance=543.99 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=30.06 liquidity=542734.58 spike=0.17
- CSAG.CA: score=8.23 buy_ready=False sector_rank=14 price=34.63 support=33.3 resistance=37.69 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=47.92 liquidity=502585.21 spike=0.07
- DAPH.CA: score=0.32 buy_ready=False sector_rank=18 price=77.49 support=72.5 resistance=94.5 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=29.58 liquidity=2188627.5 spike=0.24
- DEIN.CA: score=3.13 buy_ready=False sector_rank=18 price=8.66 support=8.66 resistance=12.42 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- DOMT.CA: score=19.6 buy_ready=False sector_rank=8 price=23.1 support=21.6 resistance=25.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=36.96 liquidity=12407610.8 spike=4.41
- DSCW.CA: score=11.41 buy_ready=False sector_rank=18 price=1.38 support=1.32 resistance=1.51 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=46.15 liquidity=6281846.92 spike=0.74
- DTPP.CA: score=13.75 buy_ready=False sector_rank=18 price=53.37 support=49.2 resistance=60.49 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=47.06 liquidity=8619201.46 spike=0.62
- EALR.CA: score=4.65 buy_ready=False sector_rank=18 price=278.57 support=261.09 resistance=311.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=37.31 liquidity=1518763.68 spike=0.57
- EASB.CA: score=6.28 buy_ready=False sector_rank=18 price=4.49 support=4.1 resistance=5.88 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=52.44 liquidity=1150490.6 spike=0.27
- EAST.CA: score=9.6 buy_ready=False sector_rank=8 price=32.41 support=32.02 resistance=35.36 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=28.51 liquidity=79852762.33 spike=0.34
- EBSC.CA: score=7.25 buy_ready=False sector_rank=18 price=1.56 support=1.51 resistance=1.88 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=39.53 liquidity=1119524.6 spike=0.21
- ECAP.CA: score=-0.03 buy_ready=False sector_rank=18 price=26.0 support=24.8 resistance=30.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=33.9 liquidity=1714050.0 spike=1.06
- EDFM.CA: score=13.28 buy_ready=False sector_rank=18 price=358.96 support=344.02 resistance=362.8 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=57.8 liquidity=147173.6 spike=0.39
- EEII.CA: score=4.42 buy_ready=False sector_rank=18 price=1.91 support=1.88 resistance=2.14 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=31.58 liquidity=6288300.53 spike=0.81
- EFIC.CA: score=3.01 buy_ready=False sector_rank=17 price=142.84 support=140.01 resistance=170.9 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=16.0 liquidity=4740145.28 spike=0.65
- EFID.CA: score=21.6 buy_ready=False sector_rank=8 price=22.75 support=20.4 resistance=22.75 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=67.82 liquidity=22458299.5 spike=1.0
- EFIH.CA: score=24.06 buy_ready=False sector_rank=5 price=24.94 support=22.9 resistance=24.97 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=65.33 liquidity=34727978.08 spike=1.33
- EGAL.CA: score=15.27 buy_ready=False sector_rank=17 price=279.52 support=265.01 resistance=306.2 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=37.29 liquidity=13074827.01 spike=0.42
- EGAS.CA: score=0.22 buy_ready=False sector_rank=13 price=45.36 support=45.08 resistance=52.88 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=16.95 liquidity=1271259.38 spike=0.48
- EGBE.CA: score=10.12 buy_ready=False sector_rank=11 price=0.5 support=0.48 resistance=0.5 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=50.94 liquidity=18236.4 spike=0.3
- EGCH.CA: score=15.27 buy_ready=False sector_rank=17 price=9.51 support=9.1 resistance=10.62 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=38.98 liquidity=10517385.04 spike=0.67
- EGSA.CA: score=5.49 buy_ready=False sector_rank=9 price=8.92 support=8.9 resistance=9.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=249.76 spike=0.17
- EGTS.CA: score=18.03 buy_ready=False sector_rank=12 price=12.5 support=11.01 resistance=14.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=46.43 liquidity=12645325.0 spike=0.53
- EHDR.CA: score=4.08 buy_ready=False sector_rank=18 price=1.99 support=1.85 resistance=2.2 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=34.21 liquidity=3952828.56 spike=0.73
- ELEC.CA: score=20.45 buy_ready=False sector_rank=10 price=1.58 support=1.46 resistance=1.64 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=53.85 liquidity=41777596.41 spike=2.06
- ELKA.CA: score=7.62 buy_ready=False sector_rank=18 price=1.35 support=1.28 resistance=1.52 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=2486164.09 spike=0.39
- ELNA.CA: score=9.13 buy_ready=False sector_rank=18 price=41.28 support=39.22 resistance=41.28 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ELSH.CA: score=19.25 buy_ready=False sector_rank=18 price=10.5 support=9.5 resistance=11.5 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=30249775.5 spike=1.56
- ELWA.CA: score=3.87 buy_ready=False sector_rank=18 price=1.0 support=0.91 resistance=1.16 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=33.87 liquidity=1482700.0 spike=2.13
- EMFD.CA: score=10.03 buy_ready=False sector_rank=12 price=11.88 support=11.7 resistance=13.09 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=21.94 liquidity=17827365.77 spike=0.72
- ENGC.CA: score=1.2 buy_ready=False sector_rank=18 price=33.97 support=32.2 resistance=39.4 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=33.37 liquidity=3065215.12 spike=0.64
- EOSB.CA: score=6.14 buy_ready=False sector_rank=18 price=1.61 support=1.56 resistance=1.69 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=5213.18 spike=0.18
- EPCO.CA: score=5.94 buy_ready=False sector_rank=18 price=8.29 support=8.04 resistance=9.24 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=48.58 liquidity=812743.31 spike=0.26
- EPPK.CA: score=7.13 buy_ready=False sector_rank=18 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=20.49 buy_ready=False sector_rank=9 price=143.51 support=129.03 resistance=147.45 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=66.95 liquidity=88346761.76 spike=0.39
- ETRS.CA: score=14.94 buy_ready=False sector_rank=18 price=11.56 support=10.76 resistance=11.77 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=59.28 liquidity=3803806.58 spike=0.15
- EXPA.CA: score=7.44 buy_ready=False sector_rank=11 price=13.22 support=12.7 resistance=14.15 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=39.2 liquidity=1344381.49 spike=0.12
- FAIT.CA: score=11.58 buy_ready=False sector_rank=11 price=46.7 support=45.05 resistance=50.68 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=36.73 liquidity=2863317.15 spike=1.31
- FAITA.CA: score=12.13 buy_ready=False sector_rank=11 price=1.03 support=1.0 resistance=1.03 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=66.67 liquidity=26326.8 spike=0.7
- FERC.CA: score=-1.27 buy_ready=False sector_rank=17 price=56.04 support=50.6 resistance=68.39 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=26.04 liquidity=462161.89 spike=0.14
- FWRY.CA: score=18.4 buy_ready=False sector_rank=5 price=17.8 support=17.04 resistance=18.94 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=42.6 liquidity=27943328.8 spike=0.4
- GBCO.CA: score=9.86 buy_ready=False sector_rank=20 price=19.15 support=17.85 resistance=22.85 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=26.68 liquidity=52540590.05 spike=0.78
- GDWA.CA: score=2.94 buy_ready=False sector_rank=18 price=0.5 support=0.49 resistance=0.56 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=32.43 liquidity=2812291.78 spike=0.67
- GGCC.CA: score=10.55 buy_ready=False sector_rank=18 price=0.48 support=0.46 resistance=0.55 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=35.85 liquidity=5417785.52 spike=0.68
- GIHD.CA: score=22.89 buy_ready=False sector_rank=18 price=52.85 support=47.0 resistance=55.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=60.74 liquidity=27099735.17 spike=1.88
- GMCI.CA: score=6.75 buy_ready=False sector_rank=18 price=1.46 support=1.42 resistance=1.61 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=38.46 liquidity=320147.35 spike=1.65
- GRCA.CA: score=8.44 buy_ready=False sector_rank=18 price=30.37 support=28.56 resistance=34.2 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=42.5 liquidity=3305197.56 spike=0.65
- GSSC.CA: score=5.33 buy_ready=False sector_rank=18 price=226.15 support=215.4 resistance=239.85 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=38.16 liquidity=202630.39 spike=0.35
- GTWL.CA: score=10.13 buy_ready=False sector_rank=18 price=38.38 support=37.25 resistance=57.99 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=17.92 liquidity=25128154.3 spike=0.34
- HDBK.CA: score=9.84 buy_ready=False sector_rank=11 price=97.54 support=91.5 resistance=103.95 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=45.64 liquidity=3739195.94 spike=0.16
- HELI.CA: score=18.71 buy_ready=False sector_rank=12 price=6.44 support=5.85 resistance=6.75 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=46.94 liquidity=55903457.34 spike=1.34
- HRHO.CA: score=8.62 buy_ready=False sector_rank=15 price=24.77 support=24.25 resistance=27.75 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=31.98 liquidity=33477398.72 spike=0.39
- ICID.CA: score=21.13 buy_ready=False sector_rank=18 price=21.3 support=17.25 resistance=22.89 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=79.46 liquidity=32511807.64 spike=4.22
- IDRE.CA: score=4.11 buy_ready=False sector_rank=18 price=38.0 support=37.41 resistance=43.99 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=41.94 liquidity=974586.0 spike=0.42
- IFAP.CA: score=24.04 buy_ready=False sector_rank=3 price=16.57 support=15.31 resistance=17.1 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=60.56 liquidity=8236582.31 spike=1.2
- INFI.CA: score=19.21 buy_ready=False sector_rank=18 price=140.48 support=128.5 resistance=149.84 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=56.55 liquidity=8074228.23 spike=0.19
- IRON.CA: score=17.06 buy_ready=False sector_rank=17 price=24.13 support=22.51 resistance=26.52 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=39.06 liquidity=8611272.8 spike=1.59
- ISMA.CA: score=6.2 buy_ready=False sector_rank=18 price=19.34 support=18.02 resistance=22.2 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=41.43 liquidity=1072615.75 spike=0.26
- ISMQ.CA: score=10.03 buy_ready=False sector_rank=17 price=6.59 support=6.18 resistance=7.2 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=41.03 liquidity=4765196.16 spike=0.63
- ISPH.CA: score=12.41 buy_ready=False sector_rank=16 price=9.55 support=9.04 resistance=10.49 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=36.59 liquidity=7088917.39 spike=0.24
- JUFO.CA: score=11.6 buy_ready=False sector_rank=8 price=20.45 support=19.54 resistance=22.7 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=32.58 liquidity=14972938.41 spike=0.89
- KABO.CA: score=21.4 buy_ready=False sector_rank=4 price=8.79 support=6.81 resistance=9.13 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=73.42 liquidity=22481901.62 spike=0.7
- KWIN.CA: score=6.45 buy_ready=False sector_rank=18 price=63.75 support=60.0 resistance=72.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=44.54 liquidity=1320135.0 spike=0.35
- KZPC.CA: score=15.33 buy_ready=False sector_rank=18 price=9.65 support=8.85 resistance=11.96 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=39.73 liquidity=12920683.64 spike=1.1
- LCSW.CA: score=7.48 buy_ready=False sector_rank=21 price=30.15 support=29.72 resistance=41.93 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=19.69 liquidity=25645288.18 spike=1.05
- LUTS.CA: score=10.13 buy_ready=False sector_rank=18 price=0.5 support=0.49 resistance=0.66 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=21.32 liquidity=12143094.5 spike=0.26
- MAAL.CA: score=6.12 buy_ready=False sector_rank=18 price=5.72 support=5.7 resistance=6.54 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=34.07 liquidity=5987775.86 spike=0.29
- MASR.CA: score=15.13 buy_ready=False sector_rank=18 price=6.12 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=39.83 liquidity=17619106.35 spike=0.87
- MBSC.CA: score=13.1 buy_ready=False sector_rank=21 price=315.54 support=295.55 resistance=354.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=43.41 liquidity=7717161.99 spike=0.43
- MCQE.CA: score=14.38 buy_ready=False sector_rank=21 price=168.79 support=160.03 resistance=183.4 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=36.91 liquidity=11013884.64 spike=0.75
- MCRO.CA: score=15.13 buy_ready=False sector_rank=18 price=1.22 support=1.13 resistance=1.33 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=40.74 liquidity=13087751.61 spike=0.61
- MENA.CA: score=13.0 buy_ready=False sector_rank=12 price=6.66 support=5.8 resistance=7.07 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=54.97 liquidity=967931.08 spike=0.19
- MEPA.CA: score=9.66 buy_ready=False sector_rank=18 price=1.32 support=1.2 resistance=1.42 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=53.33 liquidity=2530854.58 spike=0.36
- MFPC.CA: score=15.27 buy_ready=False sector_rank=17 price=35.78 support=34.65 resistance=45.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=35.28 liquidity=14489289.41 spike=0.1
- MFSC.CA: score=0.35 buy_ready=False sector_rank=18 price=32.16 support=31.14 resistance=35.85 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=30.95 liquidity=220714.08 spike=0.43
- MHOT.CA: score=30.4 buy_ready=False sector_rank=1 price=16.03 support=14.85 resistance=16.99 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=59.07 liquidity=23033908.74 spike=4.24
- MICH.CA: score=1.13 buy_ready=False sector_rank=18 price=41.14 support=40.0 resistance=48.5 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=31.28 liquidity=1999650.81 spike=0.18
- MILS.CA: score=5.99 buy_ready=False sector_rank=18 price=125.47 support=120.0 resistance=141.72 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=41.45 liquidity=857336.52 spike=0.3
- MIPH.CA: score=-0.51 buy_ready=False sector_rank=16 price=750.0 support=730.0 resistance=792.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=24.82 liquidity=171750.0 spike=0.67
- MOED.CA: score=1.99 buy_ready=False sector_rank=18 price=0.44 support=0.44 resistance=0.53 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=23.93 liquidity=3857806.4 spike=0.59
- MOIL.CA: score=15.75 buy_ready=False sector_rank=13 price=0.68 support=0.65 resistance=0.69 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=52.11 liquidity=464480.32 spike=2.67
- MOIN.CA: score=7.97 buy_ready=False sector_rank=18 price=26.13 support=24.89 resistance=33.2 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=35.67 liquidity=2837874.69 spike=0.47
- MOSC.CA: score=0.2 buy_ready=False sector_rank=18 price=255.87 support=255.0 resistance=293.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=20.42 liquidity=2066917.82 spike=0.72
- MPCI.CA: score=14.75 buy_ready=False sector_rank=18 price=294.8 support=280.01 resistance=332.31 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=35.23 liquidity=96524296.4 spike=1.31
- MPCO.CA: score=22.4 buy_ready=False sector_rank=3 price=2.14 support=1.92 resistance=2.28 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=55.26 liquidity=14609825.66 spike=0.16
- MPRC.CA: score=2.74 buy_ready=False sector_rank=18 price=29.61 support=28.0 resistance=39.38 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=31.89 liquidity=2612608.79 spike=0.23
- MTIE.CA: score=8.25 buy_ready=False sector_rank=20 price=6.46 support=6.21 resistance=7.17 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=47.76 liquidity=3392158.94 spike=0.17
- NAHO.CA: score=7.13 buy_ready=False sector_rank=18 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=57.14 liquidity=2171.88 spike=0.11
- NCCW.CA: score=14.22 buy_ready=False sector_rank=18 price=5.33 support=5.12 resistance=5.83 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=40.54 liquidity=9088257.49 spike=0.5
- NEDA.CA: score=-1.86 buy_ready=False sector_rank=18 price=2.36 support=2.3 resistance=2.44 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=10216.44 spike=0.13
- NHPS.CA: score=10.19 buy_ready=False sector_rank=18 price=56.39 support=53.0 resistance=63.88 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=42.44 liquidity=4573172.56 spike=1.24
- NINH.CA: score=15.77 buy_ready=False sector_rank=18 price=13.71 support=12.91 resistance=15.77 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=39.44 liquidity=11042404.2 spike=1.32
- NIPH.CA: score=8.32 buy_ready=False sector_rank=16 price=211.35 support=210.0 resistance=284.8 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=24.19 liquidity=57462896.41 spike=0.85
- OBRI.CA: score=9.73 buy_ready=False sector_rank=18 price=22.16 support=20.01 resistance=24.68 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=44.28 liquidity=2601583.98 spike=0.51
- OCDI.CA: score=9.03 buy_ready=False sector_rank=12 price=23.12 support=22.2 resistance=26.1 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=21.68 liquidity=21992646.48 spike=0.96
- OCPH.CA: score=3.39 buy_ready=False sector_rank=18 price=174.48 support=170.0 resistance=193.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=37.96 liquidity=256485.59 spike=0.16
- ODIN.CA: score=7.89 buy_ready=False sector_rank=18 price=1.99 support=1.84 resistance=2.21 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=42.22 liquidity=2761666.29 spike=0.82
- OFH.CA: score=26.13 buy_ready=False sector_rank=18 price=0.73 support=0.62 resistance=0.78 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=47.11 liquidity=69855686.63 spike=4.18
- OIH.CA: score=23.87 buy_ready=False sector_rank=6 price=1.56 support=1.42 resistance=1.62 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=48.57 liquidity=102168112.17 spike=3.62
- OLFI.CA: score=10.62 buy_ready=False sector_rank=8 price=19.52 support=18.5 resistance=20.7 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=44.75 liquidity=2014425.01 spike=0.52
- ORAS.CA: score=5.0 buy_ready=False sector_rank=19 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=11.03 buy_ready=False sector_rank=12 price=10.15 support=9.7 resistance=11.41 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=30.22 liquidity=40724315.67 spike=0.59
- ORWE.CA: score=11.32 buy_ready=False sector_rank=4 price=23.12 support=22.0 resistance=25.3 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=46.82 liquidity=3916181.34 spike=0.29
- PHAR.CA: score=17.36 buy_ready=False sector_rank=16 price=96.0 support=92.5 resistance=105.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=37.81 liquidity=41111424.0 spike=2.02
- PHDC.CA: score=16.03 buy_ready=False sector_rank=12 price=11.02 support=10.68 resistance=11.7 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=35.88 liquidity=35994649.54 spike=0.5
- PHTV.CA: score=4.17 buy_ready=False sector_rank=18 price=330.1 support=316.16 resistance=358.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=41.63 liquidity=33340.1 spike=0.05
- POUL.CA: score=11.6 buy_ready=False sector_rank=8 price=6.28 support=5.91 resistance=7.2 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=19777296.94 spike=0.54
- PRCL.CA: score=5.95 buy_ready=False sector_rank=21 price=17.21 support=16.52 resistance=19.88 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=29.51 liquidity=6569745.05 spike=0.63
- PRDC.CA: score=14.33 buy_ready=False sector_rank=12 price=6.37 support=5.98 resistance=7.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=51.76 liquidity=5299782.57 spike=0.72
- PRMH.CA: score=11.78 buy_ready=False sector_rank=18 price=2.05 support=1.83 resistance=2.15 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=51.22 liquidity=1646430.81 spike=0.36
- RACC.CA: score=11.49 buy_ready=False sector_rank=18 price=8.23 support=7.4 resistance=8.39 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=56.35 liquidity=1358995.13 spike=0.4
- RAKT.CA: score=10.19 buy_ready=False sector_rank=18 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=56322.0 spike=0.29
- RAYA.CA: score=24.62 buy_ready=False sector_rank=2 price=6.14 support=5.43 resistance=6.75 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=47.62 liquidity=82656911.52 spike=2.11
- RMDA.CA: score=14.13 buy_ready=False sector_rank=16 price=4.96 support=4.65 resistance=5.3 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=39.73 liquidity=8810547.27 spike=0.65
- ROTO.CA: score=6.55 buy_ready=False sector_rank=18 price=29.9 support=28.7 resistance=34.7 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=37.85 liquidity=1422223.38 spike=0.43
- RREI.CA: score=6.97 buy_ready=False sector_rank=18 price=2.53 support=2.26 resistance=2.93 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=42.11 liquidity=1836564.93 spike=0.25
- RTVC.CA: score=12.2 buy_ready=False sector_rank=18 price=2.56 support=2.43 resistance=3.11 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=1.75 liquidity=9064440.12 spike=15.98
- RUBX.CA: score=9.13 buy_ready=False sector_rank=18 price=7.26 support=6.73 resistance=13.94 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=17.62 liquidity=61945872.09 spike=1.5
- SAUD.CA: score=18.55 buy_ready=False sector_rank=11 price=23.02 support=21.7 resistance=24.65 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=39.09 liquidity=8451931.29 spike=0.13
- SCEM.CA: score=8.38 buy_ready=False sector_rank=21 price=79.91 support=79.6 resistance=100.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=4.5 liquidity=21030475.03 spike=0.56
- SCFM.CA: score=5.64 buy_ready=False sector_rank=18 price=181.93 support=173.03 resistance=220.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=39.43 liquidity=507766.61 spike=0.32
- SCTS.CA: score=0.83 buy_ready=False sector_rank=7 price=465.59 support=461.55 resistance=555.61 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=18.53 liquidity=969358.37 spike=0.14
- SDTI.CA: score=16.18 buy_ready=False sector_rank=18 price=86.18 support=83.0 resistance=97.96 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=36.77 liquidity=9050106.55 spike=0.37
- SEIG.CA: score=-1.14 buy_ready=False sector_rank=18 price=200.81 support=192.51 resistance=237.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=28.17 liquidity=723920.04 spike=0.36
- SIPC.CA: score=13.27 buy_ready=False sector_rank=18 price=4.29 support=4.01 resistance=4.96 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=37.04 liquidity=7142695.5 spike=0.58
- SMFR.CA: score=-0.85 buy_ready=False sector_rank=18 price=203.36 support=200.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=19.32 liquidity=1013139.52 spike=0.14
- SNFC.CA: score=20.17 buy_ready=False sector_rank=18 price=13.09 support=11.18 resistance=13.59 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=71.81 liquidity=27019710.72 spike=1.52
- SPIN.CA: score=19.63 buy_ready=False sector_rank=4 price=15.54 support=13.8 resistance=15.93 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=54.08 liquidity=4367485.91 spike=1.93
- SPMD.CA: score=8.42 buy_ready=False sector_rank=18 price=0.31 support=0.3 resistance=0.34 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=45.95 liquidity=3289862.23 spike=0.67
- SUGR.CA: score=25.16 buy_ready=False sector_rank=8 price=58.5 support=49.12 resistance=59.69 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=61.11 liquidity=36017572.5 spike=1.28
- SVCE.CA: score=17.19 buy_ready=False sector_rank=18 price=8.6 support=8.05 resistance=9.21 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=44.15 liquidity=38367207.5 spike=1.03
- SWDY.CA: score=15.33 buy_ready=False sector_rank=10 price=110.37 support=106.5 resistance=121.06 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=35.93 liquidity=38541646.44 spike=0.12
- TALM.CA: score=13.57 buy_ready=False sector_rank=7 price=19.55 support=18.86 resistance=20.8 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=40.42 liquidity=5266554.74 spike=1.22
- TMGH.CA: score=17.03 buy_ready=False sector_rank=12 price=85.62 support=81.25 resistance=91.54 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=35.67 liquidity=86199564.55 spike=0.41
- TRTO.CA: score=6.13 buy_ready=False sector_rank=18 price=0.06 support=0.05 resistance=0.06 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=2170.62 spike=0.93
- UEFM.CA: score=1.86 buy_ready=False sector_rank=18 price=394.38 support=393.0 resistance=468.09 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=22.5 liquidity=2009366.12 spike=1.86
- UEGC.CA: score=13.85 buy_ready=False sector_rank=18 price=1.39 support=1.3 resistance=1.51 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=46.67 liquidity=8716655.16 spike=0.6
- UNIP.CA: score=11.81 buy_ready=False sector_rank=18 price=0.31 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=35.38 liquidity=3680344.94 spike=0.92
- UNIT.CA: score=9.37 buy_ready=False sector_rank=12 price=16.63 support=15.21 resistance=17.45 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=49.26 liquidity=338353.96 spike=0.18
- WCDF.CA: score=5.72 buy_ready=False sector_rank=18 price=491.7 support=466.66 resistance=511.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=43.42 liquidity=585614.71 spike=1.0
- WKOL.CA: score=5.33 buy_ready=False sector_rank=18 price=159.11 support=154.26 resistance=178.0 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=37.19 liquidity=195227.97 spike=0.09
- ZEOT.CA: score=13.6 buy_ready=False sector_rank=18 price=12.92 support=11.7 resistance=13.9 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=51.03 liquidity=6469535.0 spike=0.54
- ZMID.CA: score=16.13 buy_ready=False sector_rank=12 price=6.3 support=5.9 resistance=7.07 source=Yahoo Finance as_of=2026-12-27T22:00:00+00:00 freshness=FRESH RSI=36.84 liquidity=77080414.13 spike=1.05

## Backtesting Lite
- MHOT.CA: 180d return=-32.14%, max drawdown=-59.1%, MA20>MA50 days last20=12, as_of=2026-12-27T22:00:00+00:00
- OFH.CA: 180d return=28.25%, max drawdown=-41.82%, MA20>MA50 days last20=0, as_of=2026-12-27T22:00:00+00:00
- SUGR.CA: 180d return=32.89%, max drawdown=-22.61%, MA20>MA50 days last20=17, as_of=2026-12-27T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- MHOT.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Misr Hotels summary=Evidence rejected for MHOT.CA: source text did not clearly match MHOT.CA / Misr Hotels.
- OFH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=O B Financial Holding S.A.E summary=Evidence rejected for OFH.CA: source text did not clearly match OFH.CA / O B Financial Holding S.A.E.
- SUGR.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Delta Sugar summary=Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- RAYA.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Raya Holding summary=Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- EFIH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=E-Finance For Digital and Financial Investments summary=Evidence rejected for EFIH.CA: source text did not clearly match EFIH.CA / E-Finance For Digital and Financial Investments.
- IFAP.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=International Agricultural Products summary=Evidence rejected for IFAP.CA: source text did not clearly match IFAP.CA / International Agricultural Products.
- OIH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Orascom Investment Holding summary=Evidence rejected for OIH.CA: source text did not clearly match OIH.CA / Orascom Investment Holding.
- CIRA.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Cairo Investment and Real Estate Development summary=Evidence rejected for CIRA.CA: source text did not clearly match CIRA.CA / Cairo Investment and Real Estate Development.

## Warnings
- OpenRouter API error: 404
- Mubasher stock-page evidence failed for MHOT.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/MHOT
- No Yahoo or Mubasher evidence found for MHOT.CA.
- Evidence rejected for MHOT.CA: source text did not clearly match MHOT.CA / Misr Hotels.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock-page evidence failed for OFH.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/OFH
- No Yahoo or Mubasher evidence found for OFH.CA.
- Evidence rejected for OFH.CA: source text did not clearly match OFH.CA / O B Financial Holding S.A.E.
- Mubasher stock-page evidence failed for SUGR.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/SUGR
- No Yahoo or Mubasher evidence found for SUGR.CA.
- Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- Mubasher stock-page evidence failed for RAYA.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/RAYA
- No Yahoo or Mubasher evidence found for RAYA.CA.
- Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- Mubasher stock-page evidence failed for EFIH.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/EFIH
- No Yahoo or Mubasher evidence found for EFIH.CA.
- Evidence rejected for EFIH.CA: source text did not clearly match EFIH.CA / E-Finance For Digital and Financial Investments.
- Mubasher stock-page evidence failed for IFAP.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/IFAP
- No Yahoo or Mubasher evidence found for IFAP.CA.
- Evidence rejected for IFAP.CA: source text did not clearly match IFAP.CA / International Agricultural Products.
- Mubasher stock-page evidence failed for OIH.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/OIH
- No Yahoo or Mubasher evidence found for OIH.CA.
- Evidence rejected for OIH.CA: source text did not clearly match OIH.CA / Orascom Investment Holding.
- Mubasher stock-page evidence failed for CIRA.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/CIRA
- No Yahoo or Mubasher evidence found for CIRA.CA.
- Evidence rejected for CIRA.CA: source text did not clearly match CIRA.CA / Cairo Investment and Real Estate Development.
