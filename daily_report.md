# Telegram-First EGX Scanner Report

Scan phase: Post-close tomorrow tickets
Generated UTC: 2026-12-28T22:56:13.672030+00:00
Generated Cairo: 2026-12-29 00:56
Run timing: target 15:30 Cairo | generated Cairo 2026-12-29 00:56 | cron 30 12 * * 0-4
Trigger: scheduled cron=30 12 * * 0-4 mapped to post_close; Cairo now 2026-12-29 00:49

## Control Center
- Action tickets: 0 prioritized signal(s)
- BUY-ready candidates: 0
- Data quality issues: 4
- Tradeable price/liquidity tickers: 186/186
- Top sector: Textiles

## Market Context
- Market trend: Unavailable
- Source: Market context unavailable
- As of: None
- Freshness: MISSING
- EGX30 regime: BEARISH / above MA20 26.32% / above MA50 26.32%
- EGX70 regime: BEARISH / above MA20 32.5% / above MA50 32.5%
- Sector breadth: 28.57%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- CCAP.CA: liquidity=518095824.12 spike=1.52 score=25.5
- SVCE.CA: liquidity=182726221.98 spike=4.86 score=25.5
- COSG.CA: liquidity=174736063.85 spike=4.8 score=23.5
- ARAB.CA: liquidity=133874051.14 spike=1.37 score=21.16
- ZMID.CA: liquidity=132995809.91 spike=1.76 score=17.94

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- DOMT.CA: spike=14.07 liquidity=31835121.0 outlook=BULLISH_WATCH score=70.91 buy_ready=False
- ICID.CA: spike=6.88 liquidity=42691346.68 outlook=CONSTRUCTIVE score=53.26 buy_ready=False
- EGBE.CA: spike=6.44 liquidity=422436.5 outlook=NEUTRAL score=49.68 buy_ready=False
- NINH.CA: spike=6.35 liquidity=51216377.71 outlook=WEAK_OR_RISKY score=24.26 buy_ready=False
- OLFI.CA: spike=5.05 liquidity=19717541.33 outlook=BULLISH_WATCH score=86.91 buy_ready=False

## Sector Leaderboard
- #1 Textiles: score=8.58 5d=4.54% 20d=-2.54% aboveMA50=75.0%
- #2 Agriculture & Food Production: score=7.77 5d=2.89% 20d=7.47% aboveMA50=50.0%
- #3 Industrial Goods & Cables: score=5.92 5d=1.4% 20d=-2.01% aboveMA50=50.0%
- #4 Food, Beverages & Tobacco: score=4.91 5d=4.0% 20d=-3.01% aboveMA50=42.86%
- #5 Banking & Financials: score=3.68 5d=0.84% 20d=-0.68% aboveMA50=50.0%
- #6 Investment Holding: score=3.65 5d=3.4% 20d=-4.54% aboveMA50=33.33%
- #7 Real Estate: score=3.56 5d=1.13% 20d=-3.06% aboveMA50=38.46%
- #8 Telecommunications: score=3.44 5d=-0.85% 20d=1.75% aboveMA50=50.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- SPIN.CA: BULLISH_WATCH score=100 liquidity=TRADEABLE sector=LEADING risk=No major short-term scanner risk flags.
- ELEC.CA: BULLISH_WATCH score=99.92 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=close to resistance
- ACGC.CA: BULLISH_WATCH score=93.58 liquidity=TRADEABLE sector=LEADING risk=No major short-term scanner risk flags.
- PRDC.CA: BULLISH_WATCH score=91.56 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- MPCO.CA: BULLISH_WATCH score=87.77 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- OLFI.CA: BULLISH_WATCH score=86.91 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- CCAP.CA: BULLISH_WATCH score=86.65 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=close to resistance
- SVCE.CA: BULLISH_WATCH score=84.26 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- KABO.CA: BULLISH_WATCH score=81.58 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=overheated RSI; far above support
- SAUD.CA: BULLISH_WATCH score=79.68 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EFIH.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=0.53 buy_ready=False sector_rank=16 price=206.38 support=200.06 resistance=238.9 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=29.67 liquidity=2021285.77 spike=0.46
- ABUK.CA: score=17.38 buy_ready=False sector_rank=17 price=70.15 support=66.87 resistance=84.6 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=46.95 liquidity=29494989.04 spike=0.2
- ACAMD.CA: score=8.5 buy_ready=False sector_rank=16 price=1.62 support=1.57 resistance=2.02 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=16.67 liquidity=32310953.56 spike=0.38
- ACGC.CA: score=23.38 buy_ready=False sector_rank=1 price=13.52 support=12.81 resistance=13.98 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=47.96 liquidity=6900946.23 spike=1.04
- ADCI.CA: score=-1.12 buy_ready=False sector_rank=16 price=209.8 support=204.67 resistance=244.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=20.18 liquidity=374073.41 spike=0.31
- ADIB.CA: score=14.47 buy_ready=False sector_rank=5 price=45.68 support=44.26 resistance=48.85 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=35.57 liquidity=20711631.9 spike=0.41
- ADPC.CA: score=16.69 buy_ready=False sector_rank=16 price=2.94 support=2.65 resistance=3.13 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=47.62 liquidity=5303048.62 spike=1.44
- AFDI.CA: score=5.97 buy_ready=False sector_rank=16 price=47.26 support=44.97 resistance=54.9 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=33.09 liquidity=3462314.74 spike=0.38
- AFMC.CA: score=3.29 buy_ready=False sector_rank=16 price=120.02 support=116.0 resistance=142.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=34.39 liquidity=3788431.19 spike=0.39
- AJWA.CA: score=19.5 buy_ready=False sector_rank=16 price=310.0 support=293.0 resistance=327.7 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=45.01 liquidity=18326580.0 spike=0.55
- ALCN.CA: score=3.0 buy_ready=False sector_rank=14 price=29.1 support=27.98 resistance=32.3 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=31.1 liquidity=4358016.06 spike=0.6
- ALUM.CA: score=7.79 buy_ready=False sector_rank=16 price=18.94 support=18.01 resistance=22.5 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=37.06 liquidity=2284334.52 spike=0.85
- AMER.CA: score=19.8 buy_ready=False sector_rank=7 price=3.81 support=3.38 resistance=4.26 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=47.02 liquidity=103115686.3 spike=1.19
- AMES.CA: score=15.5 buy_ready=False sector_rank=16 price=32.4 support=31.25 resistance=41.6 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=38.5 liquidity=27638173.3 spike=0.34
- AMIA.CA: score=9.72 buy_ready=False sector_rank=16 price=14.2 support=14.07 resistance=16.56 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=28.51 liquidity=10428877.46 spike=1.11
- AMOC.CA: score=16.74 buy_ready=False sector_rank=12 price=11.27 support=10.48 resistance=12.53 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=35.39 liquidity=46104501.22 spike=0.81
- APSW.CA: score=9.5 buy_ready=False sector_rank=16 price=7.47 support=7.21 resistance=7.69 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=63.83 liquidity=615124.6 spike=1.69
- ARAB.CA: score=21.16 buy_ready=False sector_rank=7 price=0.28 support=0.26 resistance=0.32 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=63.33 liquidity=133874051.14 spike=1.37
- ARCC.CA: score=7.56 buy_ready=False sector_rank=21 price=54.84 support=53.69 resistance=64.56 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=16.3 liquidity=38976981.71 spike=1.05
- AREH.CA: score=20.5 buy_ready=False sector_rank=16 price=1.14 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=52.63 liquidity=15155237.33 spike=0.74
- ASCM.CA: score=11.5 buy_ready=False sector_rank=16 price=48.47 support=44.7 resistance=61.9 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=31.33 liquidity=16273415.15 spike=0.47
- ASPI.CA: score=4.62 buy_ready=False sector_rank=16 price=0.31 support=0.29 resistance=0.34 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=34.48 liquidity=4119426.88 spike=0.17
- ATLC.CA: score=9.97 buy_ready=False sector_rank=15 price=5.02 support=4.75 resistance=5.72 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=47.47 liquidity=4442469.06 spike=0.48
- ATQA.CA: score=15.38 buy_ready=False sector_rank=17 price=9.34 support=8.82 resistance=10.35 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=37.39 liquidity=14007441.07 spike=0.47
- AXPH.CA: score=1.19 buy_ready=False sector_rank=16 price=1210.99 support=1200.0 resistance=1320.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=4.01 liquidity=1684487.08 spike=0.8
- BINV.CA: score=2.58 buy_ready=False sector_rank=6 price=49.82 support=48.0 resistance=54.98 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=32.39 liquidity=120962.96 spike=0.07
- BIOC.CA: score=9.5 buy_ready=False sector_rank=16 price=314.7 support=301.5 resistance=408.8 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=30.89 liquidity=17354761.57 spike=0.28
- BTFH.CA: score=12.03 buy_ready=False sector_rank=15 price=2.05 support=2.01 resistance=2.26 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=16.67 liquidity=107167665.06 spike=1.75
- CAED.CA: score=0.4 buy_ready=False sector_rank=16 price=90.76 support=88.2 resistance=108.79 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=25.03 liquidity=1891438.44 spike=0.25
- CANA.CA: score=11.47 buy_ready=False sector_rank=5 price=30.2 support=29.9 resistance=33.98 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=7.93 liquidity=15983924.2 spike=0.83
- CCAP.CA: score=25.5 buy_ready=False sector_rank=6 price=5.88 support=5.24 resistance=5.94 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=58.29 liquidity=518095824.12 spike=1.52
- CCRS.CA: score=17.5 buy_ready=False sector_rank=16 price=2.22 support=2.0 resistance=2.61 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=51.09 liquidity=11314145.79 spike=0.44
- CEFM.CA: score=0.04 buy_ready=False sector_rank=16 price=113.57 support=109.01 resistance=127.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=29.78 liquidity=532756.87 spike=0.99
- CERA.CA: score=5.91 buy_ready=False sector_rank=16 price=0.92 support=0.9 resistance=1.07 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=26.56 liquidity=5408994.74 spike=0.5
- CFGH.CA: score=-1.5 buy_ready=False sector_rank=16 price=0.1 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=0.0 spike=0.0
- CICH.CA: score=7.69 buy_ready=False sector_rank=15 price=10.18 support=9.25 resistance=10.3 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=55.36 liquidity=161688.94 spike=0.08
- CIEB.CA: score=6.39 buy_ready=False sector_rank=5 price=22.91 support=22.58 resistance=24.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=35.09 liquidity=1921622.06 spike=0.19
- CIRA.CA: score=13.65 buy_ready=False sector_rank=10 price=37.17 support=34.6 resistance=38.9 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=41.72 liquidity=3409157.89 spike=0.47
- CLHO.CA: score=15.7 buy_ready=False sector_rank=18 price=13.02 support=11.77 resistance=14.97 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=40.61 liquidity=25509644.22 spike=1.25
- CNFN.CA: score=17.19 buy_ready=False sector_rank=15 price=3.98 support=3.62 resistance=4.16 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=49.37 liquidity=5159906.84 spike=1.75
- COMI.CA: score=21.47 buy_ready=False sector_rank=5 price=127.61 support=122.1 resistance=129.97 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=52.22 liquidity=45059984.49 spike=0.16
- COPR.CA: score=17.32 buy_ready=False sector_rank=16 price=0.44 support=0.42 resistance=0.54 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=40.94 liquidity=9814638.16 spike=0.21
- COSG.CA: score=23.5 buy_ready=False sector_rank=16 price=1.76 support=1.24 resistance=1.77 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=84.37 liquidity=174736063.85 spike=4.8
- CPCI.CA: score=0.23 buy_ready=False sector_rank=16 price=465.48 support=431.2 resistance=544.9 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=30.17 liquidity=730338.14 spike=0.23
- CSAG.CA: score=8.27 buy_ready=False sector_rank=14 price=34.64 support=33.3 resistance=37.69 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=51.11 liquidity=631833.59 spike=0.08
- DAPH.CA: score=1.4 buy_ready=False sector_rank=16 price=77.78 support=72.5 resistance=94.5 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=27.97 liquidity=2900027.25 spike=0.26
- DEIN.CA: score=3.5 buy_ready=False sector_rank=16 price=8.66 support=8.66 resistance=12.42 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- DOMT.CA: score=21.96 buy_ready=False sector_rank=4 price=23.5 support=21.6 resistance=25.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=42.48 liquidity=31835121.0 spike=14.07
- DSCW.CA: score=12.08 buy_ready=False sector_rank=16 price=1.37 support=1.32 resistance=1.51 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=31.25 liquidity=15665552.75 spike=1.79
- DTPP.CA: score=20.46 buy_ready=False sector_rank=16 price=53.82 support=49.2 resistance=61.77 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=39.75 liquidity=28635307.58 spike=1.98
- EALR.CA: score=4.45 buy_ready=False sector_rank=16 price=279.25 support=271.25 resistance=311.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=40.74 liquidity=944423.5 spike=0.36
- EASB.CA: score=3.27 buy_ready=False sector_rank=16 price=4.58 support=4.1 resistance=5.88 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=31.77 liquidity=2766874.13 spike=0.64
- EAST.CA: score=14.96 buy_ready=False sector_rank=4 price=32.38 support=32.3 resistance=36.09 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=39.63 liquidity=11357447.27 spike=0.03
- EBSC.CA: score=8.01 buy_ready=False sector_rank=16 price=1.56 support=1.51 resistance=1.88 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=50.94 liquidity=1509928.62 spike=0.28
- ECAP.CA: score=6.84 buy_ready=False sector_rank=16 price=26.33 support=24.8 resistance=30.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=35.9 liquidity=1331850.39 spike=0.86
- EDFM.CA: score=13.63 buy_ready=False sector_rank=16 price=358.96 support=344.02 resistance=362.8 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=57.8 liquidity=121687.44 spike=0.31
- EEII.CA: score=11.04 buy_ready=False sector_rank=16 price=1.9 support=1.88 resistance=2.14 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=29.73 liquidity=17834798.18 spike=2.27
- EFIC.CA: score=2.21 buy_ready=False sector_rank=17 price=142.72 support=140.01 resistance=170.9 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=13.27 liquidity=3826180.51 spike=0.52
- EFID.CA: score=19.96 buy_ready=False sector_rank=4 price=22.11 support=20.4 resistance=22.45 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=67.56 liquidity=13867878.8 spike=0.43
- EGAL.CA: score=10.38 buy_ready=False sector_rank=17 price=279.07 support=265.01 resistance=306.2 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=32.45 liquidity=30586351.87 spike=0.96
- EGAS.CA: score=-0.09 buy_ready=False sector_rank=12 price=45.55 support=45.08 resistance=52.88 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=15.73 liquidity=1162253.78 spike=0.42
- EGBE.CA: score=17.89 buy_ready=False sector_rank=5 price=0.5 support=0.48 resistance=0.5 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=422436.5 spike=6.44
- EGCH.CA: score=13.04 buy_ready=False sector_rank=17 price=9.59 support=9.1 resistance=10.62 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=35.57 liquidity=7658152.16 spike=0.46
- EGSA.CA: score=5.38 buy_ready=False sector_rank=8 price=8.92 support=8.9 resistance=9.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=669.0 spike=0.46
- EGTS.CA: score=22.12 buy_ready=False sector_rank=7 price=12.71 support=11.01 resistance=14.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=46.05 liquidity=33500776.61 spike=1.35
- EHDR.CA: score=5.67 buy_ready=False sector_rank=16 price=1.96 support=1.85 resistance=2.2 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=34.21 liquidity=5168853.3 spike=0.92
- ELEC.CA: score=30.37 buy_ready=False sector_rank=3 price=1.62 support=1.46 resistance=1.64 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=53.85 liquidity=68524482.26 spike=3.62
- ELKA.CA: score=11.74 buy_ready=False sector_rank=16 price=1.36 support=1.28 resistance=1.52 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=38.71 liquidity=6235255.99 spike=0.85
- ELNA.CA: score=9.51 buy_ready=False sector_rank=16 price=41.28 support=39.22 resistance=41.28 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=7265.28 spike=0.64
- ELSH.CA: score=11.58 buy_ready=False sector_rank=16 price=10.44 support=9.5 resistance=11.5 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=46.45 liquidity=6072446.64 spike=0.33
- ELWA.CA: score=0.57 buy_ready=False sector_rank=16 price=0.96 support=0.91 resistance=1.16 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=19.61 liquidity=67023.25 spike=0.1
- EMFD.CA: score=10.42 buy_ready=False sector_rank=7 price=11.92 support=11.7 resistance=13.09 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=21.12 liquidity=26455689.21 spike=0.94
- ENGC.CA: score=1.62 buy_ready=False sector_rank=16 price=34.32 support=32.2 resistance=39.4 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=34.95 liquidity=3120031.17 spike=0.6
- EOSB.CA: score=6.51 buy_ready=False sector_rank=16 price=1.61 support=1.56 resistance=1.69 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=4160.24 spike=0.13
- EPCO.CA: score=12.21 buy_ready=False sector_rank=16 price=8.43 support=8.04 resistance=9.24 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=53.2 liquidity=1709932.83 spike=0.5
- EPPK.CA: score=7.5 buy_ready=False sector_rank=16 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=20.38 buy_ready=False sector_rank=8 price=143.02 support=129.03 resistance=147.45 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=68.83 liquidity=50233345.16 spike=0.11
- ETRS.CA: score=21.5 buy_ready=False sector_rank=16 price=11.52 support=10.75 resistance=11.77 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=61.04 liquidity=11728051.67 spike=0.45
- EXPA.CA: score=18.07 buy_ready=False sector_rank=5 price=13.21 support=12.7 resistance=14.35 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=38.64 liquidity=22848372.74 spike=1.8
- FAIT.CA: score=11.05 buy_ready=False sector_rank=5 price=47.94 support=45.05 resistance=50.93 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=46.51 liquidity=574225.3 spike=0.23
- FAITA.CA: score=13.97 buy_ready=False sector_rank=5 price=1.02 support=1.0 resistance=1.03 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=60.0 liquidity=98917.56 spike=2.7
- FERC.CA: score=-0.29 buy_ready=False sector_rank=17 price=56.41 support=50.6 resistance=68.39 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=23.28 liquidity=1334829.83 spike=0.38
- FWRY.CA: score=17.34 buy_ready=False sector_rank=9 price=17.74 support=17.04 resistance=18.94 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=39.2 liquidity=28487175.47 spike=0.35
- GBCO.CA: score=10.36 buy_ready=False sector_rank=19 price=18.96 support=17.85 resistance=22.85 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=22.03 liquidity=77687856.81 spike=1.17
- GDWA.CA: score=4.56 buy_ready=False sector_rank=16 price=0.5 support=0.49 resistance=0.56 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=27.85 liquidity=4051214.44 spike=0.83
- GGCC.CA: score=10.05 buy_ready=False sector_rank=16 price=0.49 support=0.46 resistance=0.55 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=35.19 liquidity=4543217.05 spike=0.56
- GIHD.CA: score=10.92 buy_ready=False sector_rank=16 price=50.58 support=47.0 resistance=55.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=54.17 liquidity=3420371.46 spike=0.23
- GMCI.CA: score=5.6 buy_ready=False sector_rank=16 price=1.51 support=1.42 resistance=1.61 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=62.5 liquidity=92863.49 spike=0.49
- GRCA.CA: score=12.9 buy_ready=False sector_rank=16 price=30.73 support=28.56 resistance=34.94 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=4400566.66 spike=0.8
- GSSC.CA: score=5.65 buy_ready=False sector_rank=16 price=226.15 support=215.4 resistance=239.85 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=37.46 liquidity=149032.85 spike=0.23
- GTWL.CA: score=10.5 buy_ready=False sector_rank=16 price=38.98 support=37.25 resistance=57.99 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=13.83 liquidity=18778108.04 spike=0.24
- HDBK.CA: score=10.52 buy_ready=False sector_rank=5 price=97.13 support=91.5 resistance=104.94 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=40.59 liquidity=4051389.32 spike=0.1
- HELI.CA: score=16.42 buy_ready=False sector_rank=7 price=6.27 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=46.21 liquidity=25902260.26 spike=0.61
- HRHO.CA: score=8.53 buy_ready=False sector_rank=15 price=25.0 support=24.25 resistance=27.75 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=31.09 liquidity=27128100.0 spike=0.3
- ICID.CA: score=23.5 buy_ready=False sector_rank=16 price=22.07 support=17.25 resistance=22.15 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=89.08 liquidity=42691346.68 spike=6.88
- IDRE.CA: score=5.45 buy_ready=False sector_rank=16 price=38.05 support=37.41 resistance=43.99 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=38.66 liquidity=1949910.26 spike=0.72
- IFAP.CA: score=15.4 buy_ready=False sector_rank=2 price=16.42 support=15.31 resistance=17.1 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=55.28 liquidity=4001274.88 spike=0.6
- INFI.CA: score=16.68 buy_ready=False sector_rank=16 price=141.0 support=123.13 resistance=149.84 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=58.81 liquidity=5175264.0 spike=0.12
- IRON.CA: score=1.22 buy_ready=False sector_rank=17 price=23.5 support=22.51 resistance=26.52 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=22.22 liquidity=2844440.0 spike=0.52
- ISMA.CA: score=7.45 buy_ready=False sector_rank=16 price=19.36 support=18.02 resistance=22.2 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=39.97 liquidity=1941498.3 spike=0.36
- ISMQ.CA: score=10.5 buy_ready=False sector_rank=17 price=6.58 support=6.18 resistance=7.2 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=35.88 liquidity=5119634.74 spike=0.6
- ISPH.CA: score=10.2 buy_ready=False sector_rank=18 price=9.61 support=9.04 resistance=10.49 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=34.75 liquidity=12987914.54 spike=0.41
- JUFO.CA: score=19.38 buy_ready=False sector_rank=4 price=20.8 support=19.54 resistance=22.7 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=35.28 liquidity=37371545.83 spike=2.21
- KABO.CA: score=28.48 buy_ready=False sector_rank=1 price=9.11 support=6.81 resistance=9.11 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=73.65 liquidity=64213399.5 spike=2.04
- KWIN.CA: score=6.49 buy_ready=False sector_rank=16 price=64.89 support=60.0 resistance=72.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=46.1 liquidity=982239.92 spike=0.25
- KZPC.CA: score=14.05 buy_ready=False sector_rank=16 price=9.64 support=8.85 resistance=11.96 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=36.51 liquidity=8548453.46 spike=0.71
- LCSW.CA: score=7.46 buy_ready=False sector_rank=21 price=31.1 support=29.72 resistance=44.19 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=20.24 liquidity=23557317.29 spike=0.91
- LUTS.CA: score=10.5 buy_ready=False sector_rank=16 price=0.5 support=0.49 resistance=0.68 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=19.08 liquidity=14994624.28 spike=0.31
- MAAL.CA: score=7.73 buy_ready=False sector_rank=16 price=5.8 support=5.7 resistance=6.54 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=33.82 liquidity=7224549.84 spike=0.34
- MASR.CA: score=15.58 buy_ready=False sector_rank=16 price=6.1 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=36.89 liquidity=22450994.75 spike=1.04
- MBSC.CA: score=15.46 buy_ready=False sector_rank=21 price=314.95 support=295.55 resistance=354.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=40.42 liquidity=14526439.41 spike=0.76
- MCQE.CA: score=6.63 buy_ready=False sector_rank=21 price=166.47 support=160.03 resistance=183.4 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=28.71 liquidity=9171664.72 spike=0.58
- MCRO.CA: score=15.5 buy_ready=False sector_rank=16 price=1.21 support=1.13 resistance=1.34 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=37.04 liquidity=11922373.59 spike=0.47
- MENA.CA: score=15.58 buy_ready=False sector_rank=7 price=6.49 support=5.8 resistance=7.07 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=43.71 liquidity=3156502.25 spike=0.6
- MEPA.CA: score=16.33 buy_ready=False sector_rank=16 price=1.32 support=1.2 resistance=1.42 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=8530595.38 spike=1.15
- MFPC.CA: score=10.38 buy_ready=False sector_rank=17 price=35.93 support=34.65 resistance=45.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=32.88 liquidity=32408213.54 spike=0.19
- MFSC.CA: score=0.98 buy_ready=False sector_rank=16 price=32.16 support=31.14 resistance=35.97 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=28.51 liquidity=480824.16 spike=0.82
- MHOT.CA: score=5.55 buy_ready=False sector_rank=13 price=15.09 support=14.85 resistance=16.99 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=30.46 liquidity=6089433.75 spike=1.38
- MICH.CA: score=8.43 buy_ready=False sector_rank=16 price=41.27 support=40.0 resistance=48.5 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=31.18 liquidity=8926701.1 spike=0.76
- MILS.CA: score=7.25 buy_ready=False sector_rank=16 price=126.75 support=120.0 resistance=141.72 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=37.45 liquidity=1744713.75 spike=0.56
- MIPH.CA: score=-0.7 buy_ready=False sector_rank=18 price=750.0 support=730.0 resistance=796.99 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=24.82 liquidity=105000.0 spike=0.35
- MOED.CA: score=3.36 buy_ready=False sector_rank=16 price=0.45 support=0.44 resistance=0.53 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=22.58 liquidity=4859558.29 spike=0.51
- MOIL.CA: score=11.83 buy_ready=False sector_rank=12 price=0.68 support=0.65 resistance=0.69 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=59.04 liquidity=83511.57 spike=0.55
- MOIN.CA: score=7.04 buy_ready=False sector_rank=16 price=26.52 support=24.89 resistance=33.2 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=34.61 liquidity=7954302.86 spike=1.29
- MOSC.CA: score=4.92 buy_ready=False sector_rank=16 price=267.62 support=261.12 resistance=293.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=28.95 liquidity=2420355.24 spike=0.83
- MPCI.CA: score=14.78 buy_ready=False sector_rank=16 price=297.0 support=280.01 resistance=332.31 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=37.71 liquidity=81563625.0 spike=1.14
- MPCO.CA: score=23.4 buy_ready=False sector_rank=2 price=2.17 support=1.92 resistance=2.28 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=56.76 liquidity=21960487.57 spike=0.23
- MPRC.CA: score=8.9 buy_ready=False sector_rank=16 price=29.73 support=28.0 resistance=40.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=31.56 liquidity=15193902.76 spike=1.2
- MTIE.CA: score=15.02 buy_ready=False sector_rank=19 price=6.48 support=6.21 resistance=7.17 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=45.39 liquidity=10294717.71 spike=0.49
- NAHO.CA: score=7.51 buy_ready=False sector_rank=16 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=57.14 liquidity=2774.62 spike=0.13
- NCCW.CA: score=15.79 buy_ready=False sector_rank=16 price=5.38 support=5.12 resistance=5.83 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=52.3 liquidity=7282421.95 spike=0.4
- NEDA.CA: score=-1.44 buy_ready=False sector_rank=16 price=2.36 support=2.31 resistance=2.44 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=58690.84 spike=0.68
- NHPS.CA: score=10.35 buy_ready=False sector_rank=16 price=56.17 support=53.0 resistance=63.88 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=40.37 liquidity=4488319.87 spike=1.18
- NINH.CA: score=15.5 buy_ready=False sector_rank=16 price=13.67 support=12.91 resistance=15.77 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=31.05 liquidity=51216377.71 spike=6.35
- NIPH.CA: score=8.2 buy_ready=False sector_rank=18 price=215.64 support=210.0 resistance=284.8 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=22.95 liquidity=47305162.31 spike=0.69
- OBRI.CA: score=15.16 buy_ready=False sector_rank=16 price=22.31 support=20.01 resistance=24.8 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=47.42 liquidity=7260231.58 spike=1.2
- OCDI.CA: score=9.52 buy_ready=False sector_rank=7 price=23.1 support=22.2 resistance=26.1 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=20.6 liquidity=24579855.71 spike=1.05
- OCPH.CA: score=4.47 buy_ready=False sector_rank=16 price=174.48 support=170.0 resistance=193.95 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=36.93 liquidity=961908.22 spike=0.58
- ODIN.CA: score=13.16 buy_ready=False sector_rank=16 price=2.0 support=1.84 resistance=2.25 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=42.22 liquidity=6531926.0 spike=1.56
- OFH.CA: score=18.52 buy_ready=False sector_rank=16 price=0.71 support=0.62 resistance=0.78 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=43.86 liquidity=22136307.62 spike=1.51
- OIH.CA: score=16.46 buy_ready=False sector_rank=6 price=1.52 support=1.42 resistance=1.63 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=40.62 liquidity=21851060.69 spike=0.8
- OLFI.CA: score=26.96 buy_ready=False sector_rank=4 price=19.85 support=18.5 resistance=20.7 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=53.42 liquidity=19717541.33 spike=5.05
- ORAS.CA: score=5.0 buy_ready=False sector_rank=20 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=11.42 buy_ready=False sector_rank=7 price=10.2 support=9.7 resistance=11.41 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=28.81 liquidity=40522018.64 spike=0.54
- ORWE.CA: score=18.11 buy_ready=False sector_rank=1 price=23.32 support=22.0 resistance=25.3 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=46.98 liquidity=5708665.97 spike=0.41
- PHAR.CA: score=8.2 buy_ready=False sector_rank=18 price=94.4 support=92.5 resistance=105.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=25.0 liquidity=12185813.0 spike=0.6
- PHDC.CA: score=16.42 buy_ready=False sector_rank=7 price=11.15 support=10.68 resistance=11.7 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=41.46 liquidity=24148691.47 spike=0.31
- PHTV.CA: score=6.64 buy_ready=False sector_rank=16 price=330.1 support=316.16 resistance=358.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=41.63 liquidity=1179777.42 spike=1.48
- POUL.CA: score=11.96 buy_ready=False sector_rank=4 price=6.32 support=5.91 resistance=7.22 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=31.01 liquidity=20149418.23 spike=0.5
- PRCL.CA: score=3.67 buy_ready=False sector_rank=21 price=17.25 support=16.52 resistance=19.88 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=26.02 liquidity=4212795.0 spike=0.35
- PRDC.CA: score=23.2 buy_ready=False sector_rank=7 price=6.43 support=5.98 resistance=7.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=48.89 liquidity=15067270.71 spike=1.89
- PRMH.CA: score=11.21 buy_ready=False sector_rank=16 price=2.05 support=1.83 resistance=2.15 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=51.22 liquidity=707823.98 spike=0.15
- RACC.CA: score=14.05 buy_ready=False sector_rank=16 price=8.26 support=7.4 resistance=8.4 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=51.82 liquidity=3548396.98 spike=0.96
- RAKT.CA: score=10.62 buy_ready=False sector_rank=16 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=113225.1 spike=0.56
- RAYA.CA: score=13.94 buy_ready=False sector_rank=11 price=5.9 support=5.43 resistance=6.75 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=36.07 liquidity=6831539.31 spike=0.18
- RMDA.CA: score=15.58 buy_ready=False sector_rank=18 price=4.95 support=4.65 resistance=5.3 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=39.73 liquidity=16535999.06 spike=1.19
- ROTO.CA: score=7.51 buy_ready=False sector_rank=16 price=30.09 support=28.7 resistance=34.7 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=42.11 liquidity=2003211.67 spike=0.55
- RREI.CA: score=10.28 buy_ready=False sector_rank=16 price=2.57 support=2.26 resistance=2.93 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=47.37 liquidity=4777061.91 spike=0.62
- RTVC.CA: score=3.73 buy_ready=False sector_rank=16 price=2.55 support=2.55 resistance=3.11 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=390076.04 spike=3.42
- RUBX.CA: score=8.5 buy_ready=False sector_rank=16 price=6.95 support=6.93 resistance=13.94 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=13.66 liquidity=15023050.09 spike=0.38
- SAUD.CA: score=16.33 buy_ready=False sector_rank=5 price=23.0 support=21.7 resistance=24.65 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=56.91 liquidity=5853615.0 spike=0.09
- SCEM.CA: score=11.6 buy_ready=False sector_rank=21 price=80.87 support=80.5 resistance=101.7 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=4.31 liquidity=99495981.78 spike=2.57
- SCFM.CA: score=1.35 buy_ready=False sector_rank=16 price=182.05 support=173.03 resistance=220.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=32.3 liquidity=844894.06 spike=0.51
- SCTS.CA: score=5.98 buy_ready=False sector_rank=10 price=471.38 support=444.95 resistance=555.61 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=38.07 liquidity=1740806.36 spike=0.25
- SDTI.CA: score=11.94 buy_ready=False sector_rank=16 price=85.61 support=83.0 resistance=97.96 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=28.2 liquidity=9439358.67 spike=0.38
- SEIG.CA: score=-1.07 buy_ready=False sector_rank=16 price=205.63 support=192.51 resistance=237.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=30.25 liquidity=424214.7 spike=0.21
- SIPC.CA: score=16.8 buy_ready=False sector_rank=16 price=4.28 support=4.01 resistance=4.96 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=35.51 liquidity=14969994.09 spike=1.15
- SKPC.CA: score=17.38 buy_ready=False sector_rank=17 price=14.7 support=14.27 resistance=15.55 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=13019319.43 spike=0.44
- SMFR.CA: score=-0.9 buy_ready=False sector_rank=16 price=208.18 support=200.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=19.19 liquidity=598725.66 spike=0.08
- SNFC.CA: score=22.24 buy_ready=False sector_rank=16 price=13.57 support=11.17 resistance=13.59 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=85.83 liquidity=47986531.46 spike=2.87
- SPIN.CA: score=20.28 buy_ready=False sector_rank=1 price=15.18 support=13.8 resistance=15.89 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=45.71 liquidity=3577956.43 spike=1.65
- SPMD.CA: score=8.43 buy_ready=False sector_rank=16 price=0.31 support=0.3 resistance=0.34 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=46.58 liquidity=2927740.81 spike=0.59
- SUGR.CA: score=22.96 buy_ready=False sector_rank=4 price=57.07 support=49.12 resistance=59.4 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=59.2 liquidity=16309122.09 spike=0.61
- SVCE.CA: score=25.5 buy_ready=False sector_rank=16 price=8.77 support=8.05 resistance=9.21 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=43.68 liquidity=182726221.98 spike=4.86
- SWDY.CA: score=17.37 buy_ready=False sector_rank=3 price=111.0 support=106.5 resistance=121.06 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=35.28 liquidity=18127410.0 spike=0.06
- TALM.CA: score=13.68 buy_ready=False sector_rank=10 price=19.52 support=18.86 resistance=20.8 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=40.42 liquidity=5761035.34 spike=1.34
- TMGH.CA: score=17.42 buy_ready=False sector_rank=7 price=85.8 support=81.04 resistance=91.54 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=38.86 liquidity=88458601.95 spike=0.34
- TRTO.CA: score=6.51 buy_ready=False sector_rank=16 price=0.06 support=0.05 resistance=0.06 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=1765.26 spike=0.78
- UEFM.CA: score=-0.61 buy_ready=False sector_rank=16 price=407.26 support=405.05 resistance=468.09 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=25.95 liquidity=883346.96 spike=0.87
- UEGC.CA: score=15.44 buy_ready=False sector_rank=16 price=1.4 support=1.3 resistance=1.51 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=46.67 liquidity=7933287.46 spike=0.53
- UNIP.CA: score=6.38 buy_ready=False sector_rank=16 price=0.31 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=33.85 liquidity=2873089.28 spike=0.66
- UNIT.CA: score=9.63 buy_ready=False sector_rank=7 price=16.63 support=15.21 resistance=17.5 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=50.72 liquidity=203900.42 spike=0.09
- WCDF.CA: score=6.33 buy_ready=False sector_rank=16 price=491.8 support=466.66 resistance=513.39 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=43.51 liquidity=626553.18 spike=1.1
- WKOL.CA: score=6.38 buy_ready=False sector_rank=16 price=159.11 support=154.26 resistance=178.0 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=36.62 liquidity=876377.88 spike=0.38
- ZEOT.CA: score=20.0 buy_ready=False sector_rank=16 price=13.06 support=11.7 resistance=13.9 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=51.79 liquidity=15832873.59 spike=1.25
- ZMID.CA: score=17.94 buy_ready=False sector_rank=7 price=6.27 support=5.9 resistance=7.07 source=Yahoo Finance as_of=2026-12-26T22:00:00+00:00 freshness=FRESH RSI=35.08 liquidity=132995809.91 spike=1.76

## Backtesting Lite
- ELEC.CA: 180d return=-21.36%, max drawdown=-38.05%, MA20>MA50 days last20=0, as_of=2026-12-26T22:00:00+00:00
- KABO.CA: 180d return=45.99%, max drawdown=-38.3%, MA20>MA50 days last20=9, as_of=2026-12-26T22:00:00+00:00
- OLFI.CA: 180d return=-4.7%, max drawdown=-27.83%, MA20>MA50 days last20=5, as_of=2026-12-26T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- ELEC.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Electro Cable Egypt summary=Evidence rejected for ELEC.CA: source text did not clearly match ELEC.CA / Electro Cable Egypt.
- KABO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=El Nasr Clothing and Textiles summary=Evidence rejected for KABO.CA: source text did not clearly match KABO.CA / El Nasr Clothing and Textiles.
- OLFI.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Obour Land For Food Industries summary=Evidence rejected for OLFI.CA: source text did not clearly match OLFI.CA / Obour Land For Food Industries.
- CCAP.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Qalaa Holdings summary=Evidence rejected for CCAP.CA: source text did not clearly match CCAP.CA / Qalaa Holdings.
- SVCE.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=South Valley Cement Company summary=Evidence rejected for SVCE.CA: source text did not clearly match SVCE.CA / South Valley Cement Company.
- COSG.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Cairo Oil & Soap Company summary=Evidence rejected for COSG.CA: source text did not clearly match COSG.CA / Cairo Oil & Soap Company.
- ICID.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=International Co. For Investment & Development summary=Evidence rejected for ICID.CA: source text did not clearly match ICID.CA / International Co. For Investment & Development.
- MPCO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Mansoura Poultry summary=Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for ELEC.CA.
- No Yahoo or Mubasher evidence found for ELEC.CA.
- Evidence rejected for ELEC.CA: source text did not clearly match ELEC.CA / Electro Cable Egypt.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for KABO.CA.
- No Yahoo or Mubasher evidence found for KABO.CA.
- Evidence rejected for KABO.CA: source text did not clearly match KABO.CA / El Nasr Clothing and Textiles.
- Mubasher stock page returned no evidence titles for OLFI.CA.
- No Yahoo or Mubasher evidence found for OLFI.CA.
- Evidence rejected for OLFI.CA: source text did not clearly match OLFI.CA / Obour Land For Food Industries.
- Mubasher stock page returned no evidence titles for CCAP.CA.
- No Yahoo or Mubasher evidence found for CCAP.CA.
- Evidence rejected for CCAP.CA: source text did not clearly match CCAP.CA / Qalaa Holdings.
- Mubasher stock page returned no evidence titles for SVCE.CA.
- No Yahoo or Mubasher evidence found for SVCE.CA.
- Evidence rejected for SVCE.CA: source text did not clearly match SVCE.CA / South Valley Cement Company.
- Mubasher stock page returned no evidence titles for COSG.CA.
- No Yahoo or Mubasher evidence found for COSG.CA.
- Evidence rejected for COSG.CA: source text did not clearly match COSG.CA / Cairo Oil & Soap Company.
- Mubasher stock page returned no evidence titles for ICID.CA.
- No Yahoo or Mubasher evidence found for ICID.CA.
- Evidence rejected for ICID.CA: source text did not clearly match ICID.CA / International Co. For Investment & Development.
- Mubasher stock page returned no evidence titles for MPCO.CA.
- No Yahoo or Mubasher evidence found for MPCO.CA.
- Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
