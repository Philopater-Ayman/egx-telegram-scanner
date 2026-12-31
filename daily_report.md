# Telegram-First EGX Scanner Report

Scan phase: Post-close tomorrow tickets
Generated UTC: 2026-12-31T20:02:19.263253+00:00
Generated Cairo: 2026-12-31 22:02
Run timing: target 15:30 Cairo | generated Cairo 2026-12-31 22:02 | cron 30 12 * * 0-4
Trigger: scheduled cron=30 12 * * 0-4 mapped to post_close; Cairo now 2026-12-31 22:01

## Control Center
- Action tickets: 0 prioritized signal(s)
- BUY-ready candidates: 0
- Data quality issues: 3
- Tradeable price/liquidity tickers: 187/187
- Top sector: Tourism & Leisure

## Market Context
- Market trend: Unavailable
- Source: Market context unavailable
- As of: None
- Freshness: MISSING
- EGX30 regime: BEARISH / above MA20 55.0% / above MA50 40.0%
- EGX70 regime: BEARISH / above MA20 55.0% / above MA50 40.0%
- Sector breadth: 42.86%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- ARAB.CA: liquidity=264027906.89 spike=2.31 score=25.57
- TMGH.CA: liquidity=193738525.02 spike=1.03 score=22.01
- ELEC.CA: liquidity=176861297.35 spike=5.65 score=14.67
- CCAP.CA: liquidity=164130679.41 spike=0.51 score=20.17
- LUTS.CA: liquidity=140240771.67 spike=2.66 score=21.58

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- GSSC.CA: spike=11.14 liquidity=11028507.4 outlook=BULLISH_WATCH score=72.15 buy_ready=False
- ODIN.CA: spike=6.8 liquidity=31779099.98 outlook=BULLISH_WATCH score=78.15 buy_ready=False
- MOED.CA: spike=6.3 liquidity=51800184.92 outlook=BULLISH_WATCH score=86.15 buy_ready=False
- DOMT.CA: spike=6.02 liquidity=26965449.56 outlook=BULLISH_WATCH score=87.48 buy_ready=False
- CIRA.CA: spike=5.85 liquidity=39690618.81 outlook=BULLISH_WATCH score=98.27 buy_ready=False

## Sector Leaderboard
- #1 Tourism & Leisure: score=14.07 5d=6.23% 20d=2.25% aboveMA50=100.0%
- #2 Agriculture & Food Production: score=10.16 5d=4.01% 20d=9.63% aboveMA50=100.0%
- #3 Technology & Distribution: score=9.39 5d=7.59% 20d=-4.44% aboveMA50=100.0%
- #4 Fintech & Payments: score=9.34 5d=3.32% 20d=3.42% aboveMA50=100.0%
- #5 Education: score=9.27 5d=0.71% 20d=-2.12% aboveMA50=66.67%
- #6 Telecommunications: score=8.89 5d=1.14% 20d=6.13% aboveMA50=100.0%
- #7 Food, Beverages & Tobacco: score=5.48 5d=3.54% 20d=-2.89% aboveMA50=42.86%
- #8 Investment Holding: score=5.43 5d=1.28% 20d=-1.26% aboveMA50=0.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- MHOT.CA: BULLISH_WATCH score=100 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=momentum is extended
- CIRA.CA: BULLISH_WATCH score=98.27 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=close to resistance
- TALM.CA: BULLISH_WATCH score=96.27 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- IFAP.CA: BULLISH_WATCH score=90 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=momentum is extended; close to resistance
- RAYA.CA: BULLISH_WATCH score=89.39 liquidity=TRADEABLE sector=LEADING risk=No major short-term scanner risk flags.
- FAIT.CA: BULLISH_WATCH score=88.1 liquidity=TRADEABLE sector=IMPROVING risk=close to resistance; sector is not leading
- DOMT.CA: BULLISH_WATCH score=87.48 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- EFIH.CA: BULLISH_WATCH score=87.34 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- MOED.CA: BULLISH_WATCH score=86.15 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- UEGC.CA: BULLISH_WATCH score=86.15 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=1.09 buy_ready=False sector_rank=14 price=203.41 support=200.06 resistance=232.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=29.91 liquidity=1832113.9 spike=0.51
- ABUK.CA: score=17.27 buy_ready=False sector_rank=20 price=70.56 support=66.87 resistance=72.7 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=60.0 liquidity=23306743.35 spike=0.31
- ACAMD.CA: score=16.26 buy_ready=False sector_rank=14 price=1.72 support=1.57 resistance=1.98 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=35.42 liquidity=83005343.78 spike=0.88
- ACGC.CA: score=14.64 buy_ready=False sector_rank=9 price=13.46 support=12.81 resistance=13.98 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=44.28 liquidity=3491254.81 spike=0.59
- ADCI.CA: score=15.81 buy_ready=False sector_rank=14 price=221.43 support=204.67 resistance=240.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=50.39 liquidity=3753238.38 spike=2.9
- ADIB.CA: score=16.64 buy_ready=False sector_rank=12 price=45.7 support=44.26 resistance=48.6 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=41.07 liquidity=13766256.93 spike=0.53
- ADPC.CA: score=12.24 buy_ready=False sector_rank=14 price=2.97 support=2.65 resistance=3.03 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=58.97 liquidity=978558.58 spike=0.41
- AFDI.CA: score=9.38 buy_ready=False sector_rank=14 price=47.74 support=45.4 resistance=54.9 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=36.94 liquidity=1116256.72 spike=0.24
- AFMC.CA: score=18.44 buy_ready=False sector_rank=14 price=124.13 support=116.0 resistance=136.99 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=45.1 liquidity=9024002.54 spike=1.08
- AJWA.CA: score=13.46 buy_ready=False sector_rank=14 price=305.31 support=298.18 resistance=325.69 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=50.29 liquidity=5198513.33 spike=0.31
- ALCN.CA: score=10.06 buy_ready=False sector_rank=15 price=30.01 support=27.98 resistance=32.3 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=44.2 liquidity=1882287.23 spike=0.36
- ALUM.CA: score=12.09 buy_ready=False sector_rank=14 price=19.01 support=18.01 resistance=20.43 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=40.31 liquidity=2307357.79 spike=1.76
- AMER.CA: score=21.05 buy_ready=False sector_rank=10 price=3.9 support=3.38 resistance=4.26 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=53.64 liquidity=124827365.45 spike=1.55
- AMES.CA: score=16.26 buy_ready=False sector_rank=14 price=32.8 support=31.25 resistance=38.38 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=42.92 liquidity=46402618.12 spike=0.78
- AMIA.CA: score=11.37 buy_ready=False sector_rank=14 price=14.04 support=13.86 resistance=16.1 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=16.39 liquidity=8911300.3 spike=1.1
- AMOC.CA: score=19.0 buy_ready=False sector_rank=18 price=11.25 support=10.48 resistance=12.29 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=48.91 liquidity=22239877.5 spike=0.49
- APSW.CA: score=11.45 buy_ready=False sector_rank=14 price=7.47 support=7.21 resistance=7.69 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=59.52 liquidity=189558.71 spike=0.54
- ARAB.CA: score=25.57 buy_ready=False sector_rank=10 price=0.29 support=0.26 resistance=0.32 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=63.27 liquidity=264027906.89 spike=2.31
- ARCC.CA: score=10.62 buy_ready=False sector_rank=19 price=55.85 support=53.69 resistance=63.91 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=32.92 liquidity=24296257.29 spike=0.65
- AREH.CA: score=19.26 buy_ready=False sector_rank=14 price=1.2 support=0.98 resistance=1.24 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=65.91 liquidity=11242168.05 spike=0.74
- ASCM.CA: score=7.52 buy_ready=False sector_rank=14 price=48.0 support=44.7 resistance=59.95 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=32.59 liquidity=5262624.0 spike=0.29
- ASPI.CA: score=19.24 buy_ready=False sector_rank=14 price=0.32 support=0.29 resistance=0.34 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=54.35 liquidity=7976568.65 spike=0.38
- ATLC.CA: score=9.68 buy_ready=False sector_rank=16 price=5.0 support=4.75 resistance=5.72 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=40.71 liquidity=3536645.0 spike=0.42
- ATQA.CA: score=15.27 buy_ready=False sector_rank=20 price=9.27 support=8.82 resistance=10.35 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=40.64 liquidity=11880386.24 spike=0.52
- AXPH.CA: score=1.86 buy_ready=False sector_rank=14 price=1221.77 support=1200.0 resistance=1319.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=17.78 liquidity=1595631.65 spike=0.78
- BINV.CA: score=13.46 buy_ready=False sector_rank=8 price=50.49 support=48.0 resistance=53.83 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=41.54 liquidity=2390247.17 spike=1.45
- BIOC.CA: score=15.26 buy_ready=False sector_rank=14 price=314.07 support=301.5 resistance=408.8 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=40.06 liquidity=16766627.34 spike=0.33
- BTFH.CA: score=12.03 buy_ready=False sector_rank=16 price=2.05 support=2.01 resistance=2.26 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=21.74 liquidity=87830437.81 spike=1.44
- CAED.CA: score=19.26 buy_ready=False sector_rank=14 price=92.0 support=88.2 resistance=105.8 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=36.8 liquidity=24288092.0 spike=4.01
- CANA.CA: score=5.57 buy_ready=False sector_rank=12 price=30.27 support=29.9 resistance=33.98 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=17.16 liquidity=3929984.43 spike=0.21
- CCAP.CA: score=20.17 buy_ready=False sector_rank=8 price=5.7 support=5.24 resistance=5.94 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=63.09 liquidity=164130679.41 spike=0.51
- CCRS.CA: score=14.97 buy_ready=False sector_rank=14 price=2.26 support=2.16 resistance=2.61 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=40.28 liquidity=6707569.23 spike=0.28
- CEFM.CA: score=10.1 buy_ready=False sector_rank=14 price=114.02 support=109.01 resistance=123.5 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=35.65 liquidity=984106.59 spike=1.93
- CERA.CA: score=19.98 buy_ready=False sector_rank=14 price=0.97 support=0.9 resistance=1.03 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=45.0 liquidity=18806459.75 spike=1.86
- CFGH.CA: score=0.56 buy_ready=False sector_rank=14 price=0.1 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=2202.08 spike=1.65
- CICH.CA: score=12.75 buy_ready=False sector_rank=16 price=10.66 support=9.25 resistance=10.78 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=67.18 liquidity=1605065.52 spike=0.79
- CIEB.CA: score=13.75 buy_ready=False sector_rank=12 price=23.36 support=22.58 resistance=24.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=46.44 liquidity=2107212.22 spike=0.29
- CIRA.CA: score=30.4 buy_ready=False sector_rank=5 price=38.48 support=34.6 resistance=38.9 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=56.93 liquidity=39690618.81 spike=5.85
- CLHO.CA: score=22.08 buy_ready=False sector_rank=13 price=13.66 support=11.77 resistance=14.5 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=62.04 liquidity=31627284.51 spike=1.37
- CNFN.CA: score=16.43 buy_ready=False sector_rank=16 price=4.02 support=3.62 resistance=4.1 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=62.5 liquidity=4058961.82 spike=1.61
- COMI.CA: score=21.64 buy_ready=False sector_rank=12 price=127.21 support=122.1 resistance=129.97 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=54.69 liquidity=96893312.1 spike=0.4
- COPR.CA: score=22.26 buy_ready=False sector_rank=14 price=0.46 support=0.42 resistance=0.54 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=54.05 liquidity=38665334.07 spike=0.97
- COSG.CA: score=20.34 buy_ready=False sector_rank=14 price=1.83 support=1.24 resistance=1.86 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=86.57 liquidity=78893208.71 spike=1.54
- CPCI.CA: score=4.66 buy_ready=False sector_rank=14 price=464.62 support=431.2 resistance=542.7 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=31.78 liquidity=2400691.51 spike=0.76
- CSAG.CA: score=4.32 buy_ready=False sector_rank=15 price=34.55 support=33.3 resistance=37.69 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=27.69 liquidity=1144745.12 spike=0.21
- DAPH.CA: score=13.51 buy_ready=False sector_rank=14 price=78.68 support=72.5 resistance=90.96 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=36.05 liquidity=7252329.03 spike=0.89
- DEIN.CA: score=4.26 buy_ready=False sector_rank=14 price=8.66 support=8.66 resistance=12.42 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- DOMT.CA: score=27.19 buy_ready=False sector_rank=7 price=23.95 support=21.6 resistance=25.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=50.78 liquidity=26965449.56 spike=6.02
- DSCW.CA: score=19.3 buy_ready=False sector_rank=14 price=1.43 support=1.32 resistance=1.49 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=61.11 liquidity=13054952.86 spike=1.52
- DTPP.CA: score=11.77 buy_ready=False sector_rank=14 price=53.17 support=49.2 resistance=58.69 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=46.78 liquidity=3507093.08 spike=0.27
- EALR.CA: score=0.66 buy_ready=False sector_rank=14 price=276.88 support=261.09 resistance=311.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=32.64 liquidity=1398797.78 spike=0.55
- EASB.CA: score=10.03 buy_ready=False sector_rank=14 price=4.61 support=4.1 resistance=5.79 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=54.81 liquidity=3767771.55 spike=0.88
- EAST.CA: score=10.19 buy_ready=False sector_rank=7 price=32.36 support=32.02 resistance=34.5 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=32.1 liquidity=11645652.3 spike=0.08
- EBSC.CA: score=10.52 buy_ready=False sector_rank=14 price=1.63 support=1.51 resistance=1.88 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=36.59 liquidity=1263155.46 spike=0.24
- ECAP.CA: score=6.78 buy_ready=False sector_rank=14 price=26.12 support=24.8 resistance=29.49 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=38.24 liquidity=520519.38 spike=0.36
- EDFM.CA: score=7.48 buy_ready=False sector_rank=14 price=357.7 support=344.02 resistance=362.8 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=88.27 liquidity=218554.71 spike=0.58
- EEII.CA: score=3.41 buy_ready=False sector_rank=14 price=1.91 support=1.88 resistance=2.13 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=29.41 liquidity=4147083.61 spike=0.59
- EFIC.CA: score=3.42 buy_ready=False sector_rank=20 price=143.54 support=140.01 resistance=161.67 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=22.91 liquidity=3147114.35 spike=0.62
- EFID.CA: score=22.19 buy_ready=False sector_rank=7 price=22.85 support=20.4 resistance=23.1 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=68.86 liquidity=14550103.34 spike=0.81
- EFIH.CA: score=25.4 buy_ready=False sector_rank=4 price=25.11 support=22.9 resistance=25.11 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=61.27 liquidity=12810218.35 spike=0.62
- EGAL.CA: score=15.27 buy_ready=False sector_rank=20 price=279.05 support=265.01 resistance=299.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=37.92 liquidity=13908409.49 spike=0.5
- EGAS.CA: score=-0.19 buy_ready=False sector_rank=18 price=45.57 support=45.03 resistance=51.29 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=20.52 liquidity=808913.06 spike=0.41
- EGBE.CA: score=10.65 buy_ready=False sector_rank=12 price=0.5 support=0.48 resistance=0.5 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=7684.64 spike=0.13
- EGCH.CA: score=14.83 buy_ready=False sector_rank=20 price=9.59 support=9.1 resistance=10.59 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=43.82 liquidity=9564883.94 spike=0.74
- EGSA.CA: score=15.4 buy_ready=False sector_rank=6 price=8.97 support=8.88 resistance=9.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=1175.07 spike=0.93
- EGTS.CA: score=21.95 buy_ready=False sector_rank=10 price=12.83 support=11.01 resistance=13.59 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=55.13 liquidity=11024369.88 spike=0.49
- EHDR.CA: score=23.62 buy_ready=False sector_rank=14 price=2.09 support=1.85 resistance=2.15 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=54.55 liquidity=12277370.1 spike=2.18
- ELEC.CA: score=14.67 buy_ready=False sector_rank=11 price=1.04 support=0.85 resistance=1.61 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=27.09 liquidity=176861297.35 spike=5.65
- ELKA.CA: score=18.55 buy_ready=False sector_rank=14 price=1.41 support=1.28 resistance=1.49 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=48.48 liquidity=9253920.02 spike=1.52
- ELNA.CA: score=10.26 buy_ready=False sector_rank=14 price=41.28 support=39.22 resistance=41.28 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ELSH.CA: score=21.26 buy_ready=False sector_rank=14 price=10.51 support=9.5 resistance=11.5 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=51.08 liquidity=10656373.0 spike=0.54
- ELWA.CA: score=10.34 buy_ready=False sector_rank=14 price=1.1 support=0.91 resistance=1.11 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=64.01 liquidity=1158580.05 spike=1.46
- EMFD.CA: score=17.31 buy_ready=False sector_rank=10 price=12.0 support=11.7 resistance=12.94 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=36.8 liquidity=31101276.0 spike=1.68
- ENGC.CA: score=2.39 buy_ready=False sector_rank=14 price=33.93 support=32.2 resistance=38.17 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=32.44 liquidity=3128379.96 spike=0.78
- EOSB.CA: score=8.2 buy_ready=False sector_rank=14 price=1.61 support=1.56 resistance=1.69 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=41748.91 spike=1.45
- EPCO.CA: score=17.56 buy_ready=False sector_rank=14 price=8.59 support=8.04 resistance=9.24 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=46.11 liquidity=5161473.39 spike=1.57
- EPPK.CA: score=8.26 buy_ready=False sector_rank=14 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=20.4 buy_ready=False sector_rank=6 price=147.99 support=129.03 resistance=147.99 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=76.9 liquidity=136781538.46 spike=0.68
- ETRS.CA: score=14.43 buy_ready=False sector_rank=14 price=11.41 support=10.8 resistance=11.77 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=44.74 liquidity=4172385.92 spike=0.17
- EXPA.CA: score=10.4 buy_ready=False sector_rank=12 price=13.34 support=12.7 resistance=13.99 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=48.5 liquidity=1759586.04 spike=0.18
- FAIT.CA: score=19.08 buy_ready=False sector_rank=12 price=49.0 support=45.05 resistance=49.03 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=56.7 liquidity=3277169.0 spike=1.58
- FAITA.CA: score=16.76 buy_ready=False sector_rank=12 price=1.03 support=1.0 resistance=1.03 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=60.0 liquidity=76416.73 spike=2.02
- FERC.CA: score=0.35 buy_ready=False sector_rank=20 price=57.0 support=50.6 resistance=68.39 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=28.87 liquidity=2080215.0 spike=0.65
- FWRY.CA: score=22.7 buy_ready=False sector_rank=4 price=18.09 support=17.04 resistance=18.94 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=44.09 liquidity=72954582.74 spike=1.15
- GBCO.CA: score=16.11 buy_ready=False sector_rank=17 price=19.37 support=17.85 resistance=22.48 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=36.08 liquidity=43615760.18 spike=0.74
- GDWA.CA: score=21.26 buy_ready=False sector_rank=14 price=0.51 support=0.49 resistance=0.55 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=53.52 liquidity=16134862.52 spike=3.81
- GGCC.CA: score=13.78 buy_ready=False sector_rank=14 price=0.5 support=0.46 resistance=0.53 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=48.54 liquidity=7397206.49 spike=1.06
- GIHD.CA: score=22.26 buy_ready=False sector_rank=14 price=51.24 support=47.0 resistance=55.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=42.07 liquidity=12182105.44 spike=0.84
- GMCI.CA: score=6.25 buy_ready=False sector_rank=14 price=1.46 support=1.39 resistance=1.61 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=38.46 liquidity=350427.75 spike=1.82
- GRCA.CA: score=17.66 buy_ready=False sector_rank=14 price=31.17 support=28.56 resistance=33.38 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=49.74 liquidity=6056642.71 spike=1.17
- GSSC.CA: score=25.26 buy_ready=False sector_rank=14 price=238.48 support=215.4 resistance=258.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=60.18 liquidity=11028507.4 spike=11.14
- GTWL.CA: score=11.26 buy_ready=False sector_rank=14 price=39.38 support=37.25 resistance=57.99 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=18.05 liquidity=19901943.7 spike=0.29
- HDBK.CA: score=12.84 buy_ready=False sector_rank=12 price=98.24 support=91.5 resistance=103.44 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=46.94 liquidity=4203100.07 spike=0.2
- HELI.CA: score=18.95 buy_ready=False sector_rank=10 price=6.33 support=5.85 resistance=6.67 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=47.59 liquidity=17092955.76 spike=0.42
- HRHO.CA: score=14.15 buy_ready=False sector_rank=16 price=24.9 support=24.25 resistance=27.75 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=37.24 liquidity=40901461.47 spike=0.47
- ICID.CA: score=20.62 buy_ready=False sector_rank=14 price=22.23 support=17.25 resistance=22.89 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=80.89 liquidity=26798131.07 spike=2.68
- IDRE.CA: score=7.61 buy_ready=False sector_rank=14 price=38.5 support=37.41 resistance=42.99 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=38.98 liquidity=1345729.0 spike=0.68
- IFAP.CA: score=26.36 buy_ready=False sector_rank=2 price=17.25 support=15.31 resistance=17.49 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=67.75 liquidity=15926890.5 spike=1.98
- INFI.CA: score=16.52 buy_ready=False sector_rank=14 price=138.48 support=128.5 resistance=149.84 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=46.22 liquidity=6259157.33 spike=0.16
- IRON.CA: score=7.52 buy_ready=False sector_rank=20 price=23.88 support=22.51 resistance=26.52 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=44.2 liquidity=2256445.0 spike=0.49
- ISMA.CA: score=19.71 buy_ready=False sector_rank=14 price=20.05 support=18.02 resistance=21.49 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=48.74 liquidity=6667326.5 spike=1.89
- ISMQ.CA: score=11.89 buy_ready=False sector_rank=20 price=6.57 support=6.18 resistance=7.17 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=42.98 liquidity=6625345.85 spike=0.95
- ISPH.CA: score=16.34 buy_ready=False sector_rank=13 price=9.64 support=9.04 resistance=10.49 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=44.34 liquidity=13936866.62 spike=0.49
- JUFO.CA: score=19.77 buy_ready=False sector_rank=7 price=21.2 support=19.54 resistance=22.39 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=41.81 liquidity=21015136.76 spike=1.29
- KABO.CA: score=22.92 buy_ready=False sector_rank=9 price=9.35 support=6.81 resistance=9.35 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=77.87 liquidity=71520303.42 spike=2.39
- KWIN.CA: score=7.95 buy_ready=False sector_rank=14 price=64.03 support=60.0 resistance=70.99 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=44.77 liquidity=1693849.59 spike=0.49
- KZPC.CA: score=11.93 buy_ready=False sector_rank=14 price=9.53 support=8.85 resistance=10.91 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=41.06 liquidity=5670073.47 spike=0.68
- LCSW.CA: score=9.7 buy_ready=False sector_rank=19 price=28.97 support=28.86 resistance=40.48 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=20.51 liquidity=41322111.74 spike=1.54
- LUTS.CA: score=21.58 buy_ready=False sector_rank=14 price=0.55 support=0.49 resistance=0.63 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=43.78 liquidity=140240771.67 spike=2.66
- MAAL.CA: score=13.26 buy_ready=False sector_rank=14 price=5.76 support=5.7 resistance=6.45 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=40.32 liquidity=6996660.76 spike=0.36
- MASR.CA: score=18.66 buy_ready=False sector_rank=14 price=6.18 support=5.85 resistance=6.72 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=45.97 liquidity=25040073.86 spike=1.2
- MBSC.CA: score=23.02 buy_ready=False sector_rank=19 price=324.93 support=295.55 resistance=340.99 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=53.28 liquidity=29783732.99 spike=1.7
- MCQE.CA: score=15.64 buy_ready=False sector_rank=19 price=170.62 support=160.03 resistance=179.7 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=43.4 liquidity=8020675.35 spike=0.64
- MCRO.CA: score=19.14 buy_ready=False sector_rank=14 price=1.26 support=1.13 resistance=1.31 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=48.39 liquidity=31834466.76 spike=1.44
- MENA.CA: score=15.42 buy_ready=False sector_rank=10 price=6.52 support=5.8 resistance=6.8 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=58.45 liquidity=2467207.11 spike=0.54
- MEPA.CA: score=16.05 buy_ready=False sector_rank=14 price=1.32 support=1.2 resistance=1.37 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=57.14 liquidity=4793037.67 spike=0.79
- MFPC.CA: score=15.27 buy_ready=False sector_rank=20 price=35.94 support=34.65 resistance=40.7 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=38.41 liquidity=22611182.92 spike=0.32
- MFSC.CA: score=8.02 buy_ready=False sector_rank=14 price=32.74 support=31.14 resistance=35.45 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=38.58 liquidity=764282.6 spike=1.5
- MHOT.CA: score=32.24 buy_ready=False sector_rank=1 price=16.37 support=14.85 resistance=17.1 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=62.83 liquidity=21065031.67 spike=3.42
- MICH.CA: score=10.42 buy_ready=False sector_rank=14 price=41.15 support=40.0 resistance=48.5 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=34.79 liquidity=12297554.51 spike=1.08
- MILS.CA: score=15.06 buy_ready=False sector_rank=14 price=127.61 support=120.0 resistance=137.49 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=38.25 liquidity=6176196.42 spike=2.31
- MIPH.CA: score=14.8 buy_ready=False sector_rank=13 price=770.02 support=730.0 resistance=782.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=52.25 liquidity=515143.39 spike=1.97
- MOED.CA: score=23.26 buy_ready=False sector_rank=14 price=0.48 support=0.44 resistance=0.52 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=44.29 liquidity=51800184.92 spike=6.3
- MOIL.CA: score=14.77 buy_ready=False sector_rank=18 price=0.69 support=0.65 resistance=0.69 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=61.9 liquidity=182842.26 spike=1.29
- MOIN.CA: score=15.51 buy_ready=False sector_rank=14 price=26.84 support=24.89 resistance=32.97 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=42.32 liquidity=8472958.61 spike=1.39
- MOSC.CA: score=0.89 buy_ready=False sector_rank=14 price=262.38 support=255.0 resistance=292.99 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=25.11 liquidity=1634627.43 spike=0.55
- MPCI.CA: score=17.26 buy_ready=False sector_rank=14 price=298.02 support=280.01 resistance=328.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=39.64 liquidity=29658353.27 spike=0.4
- MPCO.CA: score=21.4 buy_ready=False sector_rank=2 price=2.16 support=1.94 resistance=2.28 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=43.24 liquidity=82158845.42 spike=0.86
- MPRC.CA: score=20.04 buy_ready=False sector_rank=14 price=31.0 support=28.0 resistance=33.32 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=44.26 liquidity=23630804.0 spike=1.89
- MTIE.CA: score=18.11 buy_ready=False sector_rank=17 price=6.7 support=6.21 resistance=7.17 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=44.07 liquidity=17410874.1 spike=0.84
- NAHO.CA: score=4.27 buy_ready=False sector_rank=14 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=66.67 liquidity=10615.52 spike=0.51
- NCCW.CA: score=21.26 buy_ready=False sector_rank=14 price=5.48 support=5.12 resistance=5.83 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=47.8 liquidity=16848397.06 spike=0.78
- NEDA.CA: score=-0.39 buy_ready=False sector_rank=14 price=2.36 support=2.3 resistance=2.44 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=94197.04 spike=1.13
- NHPS.CA: score=12.89 buy_ready=False sector_rank=14 price=57.48 support=53.0 resistance=60.48 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=47.42 liquidity=4193855.73 spike=1.22
- NINH.CA: score=18.88 buy_ready=False sector_rank=14 price=13.49 support=12.91 resistance=15.18 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=38.19 liquidity=22599310.98 spike=2.31
- NIPH.CA: score=11.34 buy_ready=False sector_rank=13 price=217.43 support=210.0 resistance=269.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=33.85 liquidity=38784509.8 spike=0.58
- OBRI.CA: score=11.72 buy_ready=False sector_rank=14 price=22.2 support=20.01 resistance=23.97 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=53.61 liquidity=3460003.32 spike=0.75
- OCDI.CA: score=12.21 buy_ready=False sector_rank=10 price=23.19 support=22.2 resistance=26.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=24.93 liquidity=20079827.23 spike=1.13
- OCPH.CA: score=8.62 buy_ready=False sector_rank=14 price=178.35 support=170.0 resistance=190.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=38.53 liquidity=1979506.72 spike=1.19
- ODIN.CA: score=28.26 buy_ready=False sector_rank=14 price=2.21 support=1.84 resistance=2.21 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=61.29 liquidity=31779099.98 spike=6.8
- OFH.CA: score=24.26 buy_ready=False sector_rank=14 price=0.73 support=0.62 resistance=0.75 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=50.21 liquidity=43895855.31 spike=2.5
- OIH.CA: score=22.43 buy_ready=False sector_rank=8 price=1.57 support=1.42 resistance=1.6 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=87047123.73 spike=2.63
- OLFI.CA: score=14.32 buy_ready=False sector_rank=7 price=19.59 support=18.5 resistance=20.45 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=52.14 liquidity=4725695.74 spike=1.2
- ORAS.CA: score=5.0 buy_ready=False sector_rank=21 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=20.05 buy_ready=False sector_rank=10 price=10.32 support=9.7 resistance=11.41 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=41.87 liquidity=64125082.82 spike=1.05
- ORWE.CA: score=14.4 buy_ready=False sector_rank=9 price=23.34 support=22.0 resistance=25.3 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=47.52 liquidity=5253764.01 spike=0.42
- PHAR.CA: score=15.03 buy_ready=False sector_rank=13 price=96.05 support=92.5 resistance=104.85 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=38.76 liquidity=8688299.08 spike=0.45
- PHDC.CA: score=16.95 buy_ready=False sector_rank=10 price=11.05 support=10.68 resistance=11.68 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=45.39 liquidity=35850488.02 spike=0.61
- PHTV.CA: score=0.27 buy_ready=False sector_rank=14 price=330.1 support=316.16 resistance=358.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=17.22 liquidity=6271.9 spike=0.01
- POUL.CA: score=17.19 buy_ready=False sector_rank=7 price=6.35 support=5.91 resistance=7.02 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=37.5 liquidity=17639194.84 spike=0.52
- PRCL.CA: score=17.38 buy_ready=False sector_rank=19 price=17.38 support=16.52 resistance=19.7 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=36.7 liquidity=18715165.46 spike=1.88
- PRDC.CA: score=21.82 buy_ready=False sector_rank=10 price=6.56 support=5.98 resistance=6.7 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=56.84 liquidity=9183160.24 spike=1.34
- PRMH.CA: score=14.11 buy_ready=False sector_rank=14 price=2.04 support=1.83 resistance=2.12 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=55.0 liquidity=2849749.39 spike=0.72
- RACC.CA: score=12.19 buy_ready=False sector_rank=14 price=8.23 support=7.4 resistance=8.39 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=54.55 liquidity=928590.85 spike=0.34
- RAKT.CA: score=11.44 buy_ready=False sector_rank=14 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=181616.1 spike=0.92
- RAYA.CA: score=23.4 buy_ready=False sector_rank=3 price=6.24 support=5.43 resistance=6.74 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=44.07 liquidity=27139237.88 spike=0.83
- RMDA.CA: score=14.99 buy_ready=False sector_rank=13 price=5.04 support=4.65 resistance=5.19 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=47.44 liquidity=6645360.91 spike=0.52
- ROTO.CA: score=11.93 buy_ready=False sector_rank=14 price=30.94 support=28.7 resistance=32.9 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=44.58 liquidity=3331371.74 spike=1.17
- RREI.CA: score=15.44 buy_ready=False sector_rank=14 price=2.56 support=2.26 resistance=2.93 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=40.54 liquidity=8822932.28 spike=1.18
- RTVC.CA: score=7.13 buy_ready=False sector_rank=14 price=2.56 support=2.43 resistance=3.11 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=6.35 liquidity=2868462.02 spike=3.83
- RUBX.CA: score=14.26 buy_ready=False sector_rank=14 price=7.16 support=6.73 resistance=13.68 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=40.31 liquidity=10934587.09 spike=0.28
- SAUD.CA: score=13.64 buy_ready=False sector_rank=12 price=22.88 support=21.73 resistance=24.65 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=30.84 liquidity=15211927.6 spike=0.23
- SCEM.CA: score=9.62 buy_ready=False sector_rank=19 price=80.5 support=79.25 resistance=99.89 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=11.61 liquidity=31610579.0 spike=0.84
- SCFM.CA: score=7.19 buy_ready=False sector_rank=14 price=184.34 support=173.03 resistance=216.45 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=38.57 liquidity=934972.46 spike=0.62
- SCTS.CA: score=1.11 buy_ready=False sector_rank=5 price=470.12 support=461.55 resistance=547.67 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=22.57 liquidity=710821.43 spike=0.21
- SDTI.CA: score=18.26 buy_ready=False sector_rank=14 price=86.34 support=83.01 resistance=96.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=41.25 liquidity=10329112.78 spike=0.6
- SEIG.CA: score=-0.56 buy_ready=False sector_rank=14 price=202.88 support=192.51 resistance=231.99 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=30.75 liquidity=181780.48 spike=0.12
- SIPC.CA: score=12.67 buy_ready=False sector_rank=14 price=4.33 support=4.01 resistance=4.77 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=44.26 liquidity=5405965.93 spike=0.5
- SKPC.CA: score=17.27 buy_ready=False sector_rank=20 price=14.18 support=13.78 resistance=14.7 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=55.93 liquidity=10969506.44 spike=0.56
- SMFR.CA: score=0.83 buy_ready=False sector_rank=14 price=207.63 support=200.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=32.33 liquidity=1574873.59 spike=0.27
- SNFC.CA: score=22.66 buy_ready=False sector_rank=14 price=12.87 support=11.28 resistance=13.59 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=63.95 liquidity=23262563.4 spike=1.2
- SPIN.CA: score=14.17 buy_ready=False sector_rank=9 price=15.48 support=13.8 resistance=15.93 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=54.73 liquidity=1021772.85 spike=0.46
- SPMD.CA: score=12.22 buy_ready=False sector_rank=14 price=0.32 support=0.3 resistance=0.34 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=45.16 liquidity=3963924.07 spike=0.83
- SUGR.CA: score=21.73 buy_ready=False sector_rank=7 price=58.0 support=49.73 resistance=59.69 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=58.93 liquidity=8538760.0 spike=0.3
- SVCE.CA: score=23.4 buy_ready=False sector_rank=14 price=8.79 support=8.05 resistance=9.21 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=54.26 liquidity=76670792.25 spike=2.07
- SWDY.CA: score=13.99 buy_ready=False sector_rank=11 price=110.93 support=106.5 resistance=119.5 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=41.58 liquidity=6322566.3 spike=0.02
- TALM.CA: score=28.4 buy_ready=False sector_rank=5 price=19.85 support=18.86 resistance=20.41 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=46.85 liquidity=16711655.77 spike=3.61
- TMGH.CA: score=22.01 buy_ready=False sector_rank=10 price=86.4 support=81.25 resistance=91.54 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=46.01 liquidity=193738525.02 spike=1.03
- TRTO.CA: score=7.72 buy_ready=False sector_rank=14 price=0.06 support=0.05 resistance=0.06 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=3204.3 spike=1.23
- UEFM.CA: score=12.86 buy_ready=False sector_rank=14 price=410.54 support=388.0 resistance=468.09 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=35.73 liquidity=4235541.27 spike=3.18
- UEGC.CA: score=22.5 buy_ready=False sector_rank=14 price=1.43 support=1.3 resistance=1.51 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=56.67 liquidity=23966438.76 spike=1.62
- UNIP.CA: score=12.7 buy_ready=False sector_rank=14 price=0.31 support=0.28 resistance=0.33 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=3444893.7 spike=0.98
- UNIT.CA: score=10.26 buy_ready=False sector_rank=10 price=16.62 support=15.21 resistance=17.45 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=54.29 liquidity=305026.88 spike=0.17
- WCDF.CA: score=6.52 buy_ready=False sector_rank=14 price=491.7 support=479.0 resistance=505.0 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=46.52 liquidity=257159.11 spike=0.53
- WKOL.CA: score=7.93 buy_ready=False sector_rank=14 price=159.82 support=154.26 resistance=173.95 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=35.72 liquidity=1671397.64 spike=0.92
- ZEOT.CA: score=12.85 buy_ready=False sector_rank=14 price=12.91 support=11.7 resistance=13.9 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=45.6 liquidity=4592448.43 spike=0.4
- ZMID.CA: score=16.95 buy_ready=False sector_rank=10 price=6.26 support=5.9 resistance=7.06 source=Yahoo Finance as_of=2026-12-29T22:00:00+00:00 freshness=FRESH RSI=43.45 liquidity=30546891.82 spike=0.45

## Backtesting Lite
- MHOT.CA: 180d return=-30.45%, max drawdown=-59.1%, MA20>MA50 days last20=13, as_of=2026-12-29T22:00:00+00:00
- CIRA.CA: 180d return=114.65%, max drawdown=-19.1%, MA20>MA50 days last20=20, as_of=2026-12-29T22:00:00+00:00
- TALM.CA: 180d return=32.16%, max drawdown=-21.27%, MA20>MA50 days last20=6, as_of=2026-12-29T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- MHOT.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Misr Hotels summary=Evidence rejected for MHOT.CA: source text did not clearly match MHOT.CA / Misr Hotels.
- CIRA.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Cairo Investment and Real Estate Development summary=Evidence rejected for CIRA.CA: source text did not clearly match CIRA.CA / Cairo Investment and Real Estate Development.
- TALM.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Talim Management Services summary=Evidence rejected for TALM.CA: source text did not clearly match TALM.CA / Talim Management Services.
- ODIN.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=ODIN Investments (S.A.E) summary=Evidence rejected for ODIN.CA: source text did not clearly match ODIN.CA / ODIN Investments (S.A.E).
- DOMT.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Arabian Food Industries Domty summary=Evidence rejected for DOMT.CA: source text did not clearly match DOMT.CA / Arabian Food Industries Domty.
- IFAP.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=International Agricultural Products summary=Evidence rejected for IFAP.CA: source text did not clearly match IFAP.CA / International Agricultural Products.
- ARAB.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Arab Developers Holding summary=Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- EFIH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=E-Finance For Digital and Financial Investments summary=Evidence rejected for EFIH.CA: source text did not clearly match EFIH.CA / E-Finance For Digital and Financial Investments.

## Warnings
- OpenRouter API error: 404
- Mubasher stock-page evidence failed for MHOT.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/MHOT
- No Yahoo or Mubasher evidence found for MHOT.CA.
- Evidence rejected for MHOT.CA: source text did not clearly match MHOT.CA / Misr Hotels.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock-page evidence failed for CIRA.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/CIRA
- No Yahoo or Mubasher evidence found for CIRA.CA.
- Evidence rejected for CIRA.CA: source text did not clearly match CIRA.CA / Cairo Investment and Real Estate Development.
- Mubasher stock-page evidence failed for TALM.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/TALM
- No Yahoo or Mubasher evidence found for TALM.CA.
- Evidence rejected for TALM.CA: source text did not clearly match TALM.CA / Talim Management Services.
- Mubasher stock-page evidence failed for ODIN.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/ODIN
- No Yahoo or Mubasher evidence found for ODIN.CA.
- Evidence rejected for ODIN.CA: source text did not clearly match ODIN.CA / ODIN Investments (S.A.E).
- Mubasher stock-page evidence failed for DOMT.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/DOMT
- No Yahoo or Mubasher evidence found for DOMT.CA.
- Evidence rejected for DOMT.CA: source text did not clearly match DOMT.CA / Arabian Food Industries Domty.
- Mubasher stock-page evidence failed for IFAP.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/IFAP
- No Yahoo or Mubasher evidence found for IFAP.CA.
- Evidence rejected for IFAP.CA: source text did not clearly match IFAP.CA / International Agricultural Products.
- Mubasher stock-page evidence failed for ARAB.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/ARAB
- No Yahoo or Mubasher evidence found for ARAB.CA.
- Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- Mubasher stock-page evidence failed for EFIH.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/EFIH
- No Yahoo or Mubasher evidence found for EFIH.CA.
- Evidence rejected for EFIH.CA: source text did not clearly match EFIH.CA / E-Finance For Digital and Financial Investments.
