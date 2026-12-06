# Telegram-First EGX Scanner Report

Scan phase: Intraday liquidity update
Generated UTC: 2026-12-06T16:46:21.565064+00:00
Generated Cairo: 2026-12-06 18:46
Run timing: target 11:00 Cairo | generated Cairo 2026-12-06 18:46 | cron 0 8 * * 0-4
Trigger: scheduled cron=0 8 * * 0-4 mapped to intraday; Cairo now 2026-12-06 18:45

## Control Center
- Action tickets: 0 prioritized signal(s)
- BUY-ready candidates: 39
- Data quality issues: 3
- Tradeable price/liquidity tickers: 187/187
- Top sector: Technology & Distribution

## Market Context
- Market trend: Unavailable
- Source: Market context unavailable
- As of: None
- Freshness: MISSING
- EGX30 regime: CONSTRUCTIVE / above MA20 50.0% / above MA50 60.0%
- EGX70 regime: BEARISH / above MA20 37.5% / above MA50 30.0%
- Sector breadth: 47.62%
- Risk mode: SELECTIVE_SWING_TRADES_ONLY

## Top Liquidity
- EAST.CA: liquidity=799801193.9 spike=2.81 score=26.59
- MFPC.CA: liquidity=510187420.6 spike=2.69 score=25.38
- ABUK.CA: liquidity=356014184.3 spike=2.07 score=15.14
- TMGH.CA: liquidity=329160212.5 spike=1.18 score=28.76
- GTWL.CA: liquidity=218748960.0 spike=1.0 score=13.28

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- DEIN.CA: spike=20.0 liquidity=1366.2 outlook=CONSTRUCTIVE score=54.21 buy_ready=False
- COPR.CA: spike=5.32 liquidity=217999142.48 outlook=BULLISH_WATCH score=81.21 buy_ready=True
- PHTV.CA: spike=3.23 liquidity=3606945.0 outlook=BULLISH_WATCH score=77.21 buy_ready=True
- AFDI.CA: spike=3.17 liquidity=27767127.14 outlook=BULLISH_WATCH score=73.21 buy_ready=True
- EAST.CA: spike=2.81 liquidity=799801193.9 outlook=BULLISH_WATCH score=87.92 buy_ready=True

## Sector Leaderboard
- #1 Technology & Distribution: score=15.25 5d=8.91% 20d=21.1% aboveMA50=100.0%
- #2 Tourism & Leisure: score=10.35 5d=5.56% 20d=-0.75% aboveMA50=100.0%
- #3 Real Estate: score=8.12 5d=7.14% 20d=3.89% aboveMA50=38.46%
- #4 Education: score=6.9 5d=3.49% 20d=5.21% aboveMA50=66.67%
- #5 Fintech & Payments: score=6.52 5d=0.8% 20d=2.97% aboveMA50=100.0%
- #6 Transportation & Logistics: score=5.86 5d=2.0% 20d=5.92% aboveMA50=50.0%
- #7 Building Materials: score=5.56 5d=1.75% 20d=6.01% aboveMA50=83.33%
- #8 Energy & Petrochemicals: score=5.05 5d=2.02% 20d=4.9% aboveMA50=33.33%

## Today's Prioritized Action Tickets
- HOLD: Local fallback HOLD: macro source is missing, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- MHOT.CA: BULLISH_WATCH score=100 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=No major short-term scanner risk flags.
- PRDC.CA: BULLISH_WATCH score=94.12 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- EMFD.CA: BULLISH_WATCH score=88.12 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- ARAB.CA: BULLISH_WATCH score=88.12 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- MENA.CA: BULLISH_WATCH score=88.12 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- EAST.CA: BULLISH_WATCH score=87.92 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- MICH.CA: BULLISH_WATCH score=85.21 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- RAYA.CA: BULLISH_WATCH score=85 liquidity=TRADEABLE sector=LEADING risk=far above support
- TMGH.CA: BULLISH_WATCH score=84.12 liquidity=TRADEABLE sector=LEADING risk=close to resistance
- OCDI.CA: BULLISH_WATCH score=82.12 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling

## BUY-Ready Candidates
- ASCM.CA: rank=30.54 outlook=BULLISH_WATCH outlook_score=81.21 sector_rank=15 price=56.3 support=42.51 resistance=61.9 liquidity=65464794.61
- COPR.CA: rank=30.28 outlook=BULLISH_WATCH outlook_score=81.21 sector_rank=15 price=0.47 support=0.36 resistance=0.54 liquidity=217999142.48
- AFDI.CA: rank=29.62 outlook=BULLISH_WATCH outlook_score=73.21 sector_rank=15 price=50.57 support=40.0 resistance=54.9 liquidity=27767127.14
- RAYA.CA: rank=29.4 outlook=BULLISH_WATCH outlook_score=85 sector_rank=1 price=6.6 support=5.43 resistance=6.75 liquidity=41649022.2
- TMGH.CA: rank=28.76 outlook=BULLISH_WATCH outlook_score=84.12 sector_rank=3 price=87.5 support=76.6 resistance=89.0 liquidity=329160212.5
- CIEB.CA: rank=28.26 outlook=BULLISH_WATCH outlook_score=76.46 sector_rank=12 price=23.92 support=21.9 resistance=24.0 liquidity=13366352.52
- MHOT.CA: rank=28.09 outlook=BULLISH_WATCH outlook_score=100 sector_rank=2 price=15.95 support=14.22 resistance=17.0 liquidity=9650754.73
- EMFD.CA: rank=27.4 outlook=BULLISH_WATCH outlook_score=88.12 sector_rank=3 price=12.8 support=11.5 resistance=13.09 liquidity=25690099.58
- OCDI.CA: rank=27.4 outlook=BULLISH_WATCH outlook_score=82.12 sector_rank=3 price=25.81 support=22.16 resistance=26.64 liquidity=14093601.83
- ARAB.CA: rank=27.4 outlook=BULLISH_WATCH outlook_score=88.12 sector_rank=3 price=0.27 support=0.24 resistance=0.29 liquidity=30434212.75

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=6.63 buy_ready=False sector_rank=15 price=223.22 support=201.06 resistance=269.99 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=34.25 liquidity=2344256.45 spike=0.21
- ABUK.CA: score=15.14 buy_ready=False sector_rank=9 price=69.02 support=68.33 resistance=84.6 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=6.56 liquidity=356014184.3 spike=2.07
- ACAMD.CA: score=13.88 buy_ready=False sector_rank=15 price=1.85 support=1.84 resistance=2.1 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=30.77 liquidity=132609744.41 spike=1.8
- ACGC.CA: score=14.08 buy_ready=False sector_rank=13 price=13.54 support=12.74 resistance=14.2 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=37.04 liquidity=2442169.17 spike=0.28
- ADCI.CA: score=4.13 buy_ready=False sector_rank=15 price=236.3 support=217.26 resistance=266.29 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=18.31 liquidity=841228.01 spike=0.4
- ADIB.CA: score=20.78 buy_ready=False sector_rank=12 price=47.6 support=44.5 resistance=50.49 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=38.78 liquidity=13611790.76 spike=0.21
- ADPC.CA: score=14.92 buy_ready=False sector_rank=15 price=2.99 support=2.71 resistance=3.25 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=44.71 liquidity=3637083.85 spike=0.53
- AFDI.CA: score=29.62 buy_ready=True sector_rank=15 price=50.57 support=40.0 resistance=54.9 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=63.81 liquidity=27767127.14 spike=3.17
- AFMC.CA: score=9.07 buy_ready=False sector_rank=15 price=132.35 support=125.01 resistance=166.23 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=33.97 liquidity=5786209.92 spike=0.23
- AJWA.CA: score=25.28 buy_ready=False sector_rank=15 price=324.96 support=206.4 resistance=327.7 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=72.99 liquidity=43518967.02 spike=0.6
- ALCN.CA: score=14.28 buy_ready=False sector_rank=6 price=31.56 support=30.35 resistance=33.89 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=37.09 liquidity=4938887.44 spike=0.46
- ALUM.CA: score=13.01 buy_ready=False sector_rank=15 price=20.01 support=17.93 resistance=22.5 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=44.22 liquidity=1723661.42 spike=0.46
- AMER.CA: score=26.42 buy_ready=False sector_rank=3 price=4.13 support=3.37 resistance=4.74 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=43.87 liquidity=200499445.96 spike=2.01
- AMES.CA: score=12.28 buy_ready=False sector_rank=15 price=36.4 support=33.9 resistance=54.49 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=22.3 liquidity=100010824.19 spike=0.36
- AMIA.CA: score=9.15 buy_ready=False sector_rank=15 price=15.88 support=15.02 resistance=18.77 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=32.94 liquidity=5867691.8 spike=0.47
- AMOC.CA: score=14.02 buy_ready=False sector_rank=8 price=11.79 support=11.54 resistance=13.77 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=29.1 liquidity=88779183.1 spike=0.84
- APSW.CA: score=4.46 buy_ready=False sector_rank=15 price=7.41 support=7.22 resistance=8.07 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=13.16 liquidity=174083.13 spike=0.49
- ARAB.CA: score=27.4 buy_ready=True sector_rank=3 price=0.27 support=0.24 resistance=0.29 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=58.14 liquidity=30434212.75 spike=0.41
- ARCC.CA: score=24.22 buy_ready=False sector_rank=7 price=67.09 support=64.35 resistance=74.2 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=40.28 liquidity=15717643.07 spike=0.67
- AREH.CA: score=24.28 buy_ready=True sector_rank=15 price=1.16 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=54.0 liquidity=16114772.9 spike=0.92
- ASCM.CA: score=30.54 buy_ready=True sector_rank=15 price=56.3 support=42.51 resistance=61.9 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=64.21 liquidity=65464794.61 spike=2.63
- ASPI.CA: score=21.62 buy_ready=True sector_rank=15 price=0.33 support=0.29 resistance=0.36 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=45.45 liquidity=26945010.26 spike=1.17
- ATLC.CA: score=13.35 buy_ready=False sector_rank=14 price=5.22 support=4.9 resistance=6.06 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=40.1 liquidity=2873714.28 spike=0.25
- ATQA.CA: score=25.9 buy_ready=False sector_rank=9 price=10.14 support=9.33 resistance=11.01 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=45.85 liquidity=127486513.08 spike=2.45
- AXPH.CA: score=8.95 buy_ready=False sector_rank=15 price=1309.43 support=1238.91 resistance=1415.42 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=36.84 liquidity=661262.18 spike=0.17
- BINV.CA: score=12.29 buy_ready=False sector_rank=20 price=52.74 support=49.0 resistance=57.98 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=41.95 liquidity=1226943.4 spike=0.18
- BIOC.CA: score=21.28 buy_ready=False sector_rank=15 price=367.03 support=304.41 resistance=446.13 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=36.07 liquidity=70354145.32 spike=0.36
- BTFH.CA: score=14.48 buy_ready=False sector_rank=14 price=2.16 support=2.08 resistance=2.59 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=22.0 liquidity=34189202.8 spike=0.36
- CAED.CA: score=13.46 buy_ready=False sector_rank=15 price=100.03 support=89.03 resistance=116.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=39.72 liquidity=3178253.15 spike=0.13
- CANA.CA: score=21.78 buy_ready=False sector_rank=12 price=33.78 support=30.67 resistance=34.89 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=44.52 liquidity=16943169.11 spike=0.85
- CCAP.CA: score=19.06 buy_ready=False sector_rank=20 price=5.66 support=5.47 resistance=6.35 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=35.85 liquidity=185264558.31 spike=0.56
- CCRS.CA: score=25.28 buy_ready=True sector_rank=15 price=2.18 support=1.85 resistance=2.49 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=58.06 liquidity=20195897.76 spike=0.95
- CEFM.CA: score=9.15 buy_ready=False sector_rank=15 price=120.12 support=113.3 resistance=138.99 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=42.78 liquidity=867506.66 spike=0.49
- CERA.CA: score=19.28 buy_ready=False sector_rank=15 price=1.02 support=0.96 resistance=1.19 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=35.29 liquidity=11916035.54 spike=0.37
- CFGH.CA: score=4.28 buy_ready=False sector_rank=15 price=0.11 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=824.97 spike=0.42
- CICH.CA: score=5.53 buy_ready=False sector_rank=14 price=10.15 support=9.88 resistance=10.88 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=33.09 liquidity=1045531.16 spike=0.65
- CIEB.CA: score=28.26 buy_ready=True sector_rank=12 price=23.92 support=21.9 resistance=24.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=59.6 liquidity=13366352.52 spike=1.24
- CIRA.CA: score=21.88 buy_ready=True sector_rank=4 price=38.55 support=35.8 resistance=40.11 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=46.98 liquidity=5479072.84 spike=0.3
- CLHO.CA: score=18.39 buy_ready=False sector_rank=17 price=14.29 support=13.12 resistance=15.15 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=47.53 liquidity=7674658.83 spike=0.26
- CNFN.CA: score=16.67 buy_ready=True sector_rank=14 price=4.02 support=3.63 resistance=4.32 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=42.86 liquidity=2189882.93 spike=0.38
- COMI.CA: score=20.78 buy_ready=False sector_rank=12 price=126.0 support=123.86 resistance=131.36 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=38.16 liquidity=186096456.0 spike=0.52
- COPR.CA: score=30.28 buy_ready=True sector_rank=15 price=0.47 support=0.36 resistance=0.54 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=60.74 liquidity=217999142.48 spike=5.32
- COSG.CA: score=18.02 buy_ready=False sector_rank=15 price=1.35 support=1.27 resistance=1.49 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=46.43 liquidity=8738091.15 spike=0.47
- CPCI.CA: score=4.7 buy_ready=False sector_rank=15 price=541.11 support=530.51 resistance=582.61 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=21.71 liquidity=1418790.38 spike=0.52
- CSAG.CA: score=17.41 buy_ready=False sector_rank=6 price=35.68 support=29.39 resistance=36.81 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=75.73 liquidity=6069239.41 spike=0.71
- DAPH.CA: score=19.4 buy_ready=True sector_rank=15 price=89.8 support=79.01 resistance=98.1 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=49.27 liquidity=5117791.97 spike=0.24
- DEIN.CA: score=22.29 buy_ready=False sector_rank=15 price=10.35 support=7.9 resistance=12.42 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=1366.2 spike=20.0
- DOMT.CA: score=11.41 buy_ready=False sector_rank=10 price=24.29 support=22.77 resistance=26.5 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=43.64 liquidity=438045.88 spike=0.18
- DSCW.CA: score=19.28 buy_ready=False sector_rank=15 price=1.45 support=1.38 resistance=1.66 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=35.0 liquidity=10163720.23 spike=0.82
- DTPP.CA: score=21.28 buy_ready=False sector_rank=15 price=57.76 support=47.15 resistance=69.99 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=36.83 liquidity=11564129.26 spike=0.23
- EALR.CA: score=11.33 buy_ready=False sector_rank=15 price=287.81 support=274.0 resistance=337.99 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=39.43 liquidity=2042011.93 spike=0.36
- EASB.CA: score=7.88 buy_ready=False sector_rank=15 price=5.57 support=5.34 resistance=7.2 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=18.89 liquidity=3598125.42 spike=0.72
- EAST.CA: score=26.59 buy_ready=True sector_rank=10 price=33.77 support=31.6 resistance=36.09 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=42.53 liquidity=799801193.9 spike=2.81
- EBSC.CA: score=11.21 buy_ready=False sector_rank=15 price=1.53 support=1.4 resistance=1.7 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=38.18 liquidity=1925812.49 spike=0.7
- ECAP.CA: score=6.11 buy_ready=False sector_rank=15 price=27.92 support=26.86 resistance=30.4 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=31.99 liquidity=1826191.36 spike=0.78
- EDFM.CA: score=5.74 buy_ready=False sector_rank=15 price=354.69 support=312.0 resistance=378.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=24.99 liquidity=1093154.59 spike=1.68
- EEII.CA: score=24.28 buy_ready=True sector_rank=15 price=2.04 support=1.73 resistance=2.29 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=41.79 liquidity=10238388.53 spike=0.71
- EFIC.CA: score=20.61 buy_ready=False sector_rank=9 price=157.44 support=143.89 resistance=174.88 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=37.68 liquidity=7614743.16 spike=0.32
- EFID.CA: score=24.97 buy_ready=True sector_rank=10 price=21.0 support=18.81 resistance=22.03 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=60.86 liquidity=27638835.0 spike=0.56
- EFIH.CA: score=22.4 buy_ready=False sector_rank=5 price=24.0 support=23.1 resistance=26.18 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=40.69 liquidity=31591200.0 spike=0.58
- EGAL.CA: score=19.0 buy_ready=False sector_rank=9 price=296.51 support=285.32 resistance=318.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=35.28 liquidity=23726434.47 spike=0.39
- EGAS.CA: score=14.24 buy_ready=False sector_rank=8 price=49.05 support=46.86 resistance=61.68 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=39.53 liquidity=4218986.63 spike=0.9
- EGBE.CA: score=10.79 buy_ready=False sector_rank=12 price=0.49 support=0.48 resistance=0.51 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=47.22 liquidity=10424.49 spike=0.17
- EGCH.CA: score=22.0 buy_ready=False sector_rank=9 price=10.37 support=9.61 resistance=11.3 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=39.4 liquidity=16829058.01 spike=0.56
- EGSA.CA: score=5.52 buy_ready=False sector_rank=18 price=8.92 support=8.71 resistance=9.12 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=16.67 liquidity=1097.16 spike=0.11
- EGTS.CA: score=23.4 buy_ready=False sector_rank=3 price=13.02 support=11.71 resistance=14.45 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=41.3 liquidity=16950686.52 spike=0.71
- EHDR.CA: score=14.84 buy_ready=False sector_rank=15 price=2.12 support=1.9 resistance=2.28 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=41.54 liquidity=3555918.21 spike=0.5
- ELEC.CA: score=14.27 buy_ready=False sector_rank=16 price=1.59 support=1.5 resistance=1.78 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=31.58 liquidity=10276527.97 spike=0.49
- ELKA.CA: score=20.28 buy_ready=False sector_rank=15 price=1.45 support=1.38 resistance=1.63 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=35.85 liquidity=10048693.18 spike=0.76
- ELNA.CA: score=6.31 buy_ready=False sector_rank=15 price=41.28 support=38.7 resistance=44.2 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=28896.0 spike=0.14
- ELSH.CA: score=25.92 buy_ready=True sector_rank=15 price=10.99 support=10.01 resistance=11.8 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=40.38 liquidity=21013022.43 spike=1.32
- ELWA.CA: score=4.93 buy_ready=False sector_rank=15 price=1.08 support=1.06 resistance=1.43 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=26.09 liquidity=649018.47 spike=0.63
- EMFD.CA: score=27.4 buy_ready=True sector_rank=3 price=12.8 support=11.5 resistance=13.09 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=51.7 liquidity=25690099.58 spike=0.38
- ENGC.CA: score=9.39 buy_ready=False sector_rank=15 price=37.75 support=34.4 resistance=43.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=33.12 liquidity=3101540.0 spike=0.16
- EOSB.CA: score=13.33 buy_ready=False sector_rank=15 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=49241.85 spike=0.83
- EPCO.CA: score=5.94 buy_ready=False sector_rank=15 price=8.39 support=8.02 resistance=9.98 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=31.03 liquidity=1659433.0 spike=0.42
- EPPK.CA: score=11.28 buy_ready=False sector_rank=15 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=17.52 buy_ready=False sector_rank=18 price=130.72 support=126.0 resistance=147.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=46.62 liquidity=132098182.19 spike=0.26
- ETRS.CA: score=20.74 buy_ready=False sector_rank=15 price=11.0 support=10.61 resistance=11.58 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=48.5 liquidity=9459208.0 spike=0.54
- EXPA.CA: score=14.78 buy_ready=False sector_rank=12 price=13.85 support=13.71 resistance=15.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=26.22 liquidity=11951996.33 spike=0.76
- FAIT.CA: score=19.43 buy_ready=True sector_rank=12 price=47.6 support=43.07 resistance=50.93 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=54.62 liquidity=3604605.08 spike=1.02
- FAITA.CA: score=13.79 buy_ready=False sector_rank=12 price=1.0 support=0.98 resistance=1.03 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=58.06 liquidity=1050.22 spike=0.03
- FERC.CA: score=17.91 buy_ready=False sector_rank=9 price=66.03 support=60.13 resistance=72.69 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=43.57 liquidity=5913250.51 spike=0.57
- FWRY.CA: score=25.4 buy_ready=True sector_rank=5 price=17.9 support=16.65 resistance=18.52 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=50.38 liquidity=86062804.37 spike=0.9
- GBCO.CA: score=13.24 buy_ready=False sector_rank=19 price=21.91 support=21.1 resistance=23.67 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=34.52 liquidity=28559772.44 spike=0.36
- GDWA.CA: score=12.3 buy_ready=False sector_rank=15 price=0.54 support=0.45 resistance=0.59 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=41.67 liquidity=3016307.72 spike=0.36
- GGCC.CA: score=14.48 buy_ready=False sector_rank=15 price=0.51 support=0.5 resistance=0.62 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=30.72 liquidity=18316885.35 spike=1.1
- GIHD.CA: score=16.87 buy_ready=False sector_rank=15 price=48.41 support=45.17 resistance=57.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=35.65 liquidity=7588799.99 spike=0.45
- GMCI.CA: score=2.6 buy_ready=False sector_rank=15 price=1.53 support=1.4 resistance=1.75 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=27.03 liquidity=319867.91 spike=0.93
- GRCA.CA: score=15.62 buy_ready=False sector_rank=15 price=31.98 support=28.01 resistance=37.32 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=41.95 liquidity=6332295.75 spike=0.47
- GSSC.CA: score=3.1 buy_ready=False sector_rank=15 price=232.11 support=223.0 resistance=296.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=19.62 liquidity=818884.08 spike=0.31
- GTWL.CA: score=13.28 buy_ready=False sector_rank=15 price=120.0 support=107.9 resistance=158.99 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=30.39 liquidity=218748960.0 spike=1.0
- HDBK.CA: score=21.6 buy_ready=False sector_rank=12 price=103.02 support=96.92 resistance=111.2 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=39.54 liquidity=77627627.87 spike=1.41
- HELI.CA: score=21.62 buy_ready=False sector_rank=3 price=6.48 support=6.03 resistance=7.2 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=35.68 liquidity=62433646.74 spike=1.11
- HRHO.CA: score=25.48 buy_ready=True sector_rank=14 price=26.7 support=22.92 resistance=27.36 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=61.92 liquidity=110230552.65 spike=0.75
- ICID.CA: score=16.68 buy_ready=True sector_rank=15 price=17.81 support=16.01 resistance=18.5 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=53.79 liquidity=1396802.64 spike=0.48
- IDRE.CA: score=10.92 buy_ready=False sector_rank=15 price=40.89 support=38.01 resistance=47.25 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=39.24 liquidity=1631102.08 spike=0.24
- IFAP.CA: score=9.38 buy_ready=False sector_rank=11 price=15.82 support=15.39 resistance=19.4 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=20.71 liquidity=4417102.11 spike=0.63
- INFI.CA: score=16.28 buy_ready=False sector_rank=15 price=131.2 support=115.05 resistance=178.25 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=34.89 liquidity=22556034.68 spike=0.31
- IRON.CA: score=24.6 buy_ready=False sector_rank=9 price=25.56 support=23.5 resistance=27.22 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=41.21 liquidity=18537440.73 spike=2.3
- ISMA.CA: score=14.66 buy_ready=False sector_rank=15 price=20.63 support=18.1 resistance=22.54 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=43.69 liquidity=5371453.51 spike=0.49
- ISMQ.CA: score=18.26 buy_ready=False sector_rank=9 price=6.78 support=6.32 resistance=7.34 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=40.56 liquidity=8263572.74 spike=0.87
- ISPH.CA: score=18.72 buy_ready=False sector_rank=17 price=10.03 support=9.7 resistance=10.72 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=40.74 liquidity=42095868.76 spike=0.91
- JUFO.CA: score=12.97 buy_ready=False sector_rank=10 price=22.09 support=21.57 resistance=25.51 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=26.17 liquidity=10907666.55 spike=0.46
- KABO.CA: score=25.64 buy_ready=True sector_rank=13 price=7.64 support=6.66 resistance=8.22 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=55.12 liquidity=16510895.39 spike=0.61
- KWIN.CA: score=6.09 buy_ready=False sector_rank=15 price=67.01 support=63.61 resistance=85.83 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=34.86 liquidity=1803641.22 spike=0.19
- KZPC.CA: score=12.4 buy_ready=False sector_rank=15 price=10.5 support=9.9 resistance=14.77 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=25.39 liquidity=17414607.0 spike=1.06
- LCSW.CA: score=22.22 buy_ready=False sector_rank=7 price=40.0 support=34.71 resistance=44.38 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=45.14 liquidity=14951200.0 spike=0.63
- LUTS.CA: score=12.96 buy_ready=False sector_rank=15 price=0.59 support=0.58 resistance=0.84 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=21.32 liquidity=80174608.39 spike=1.34
- MAAL.CA: score=19.28 buy_ready=False sector_rank=15 price=6.22 support=5.66 resistance=7.55 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=36.65 liquidity=25322147.85 spike=0.68
- MASR.CA: score=19.9 buy_ready=False sector_rank=15 price=6.54 support=6.0 resistance=7.11 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=39.79 liquidity=33344490.65 spike=1.31
- MBSC.CA: score=22.22 buy_ready=False sector_rank=7 price=336.0 support=315.0 resistance=397.9 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=47.74 liquidity=19046832.0 spike=0.38
- MCQE.CA: score=25.22 buy_ready=True sector_rank=7 price=179.7 support=167.03 resistance=205.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=45.26 liquidity=12316458.09 spike=0.32
- MCRO.CA: score=12.28 buy_ready=False sector_rank=15 price=1.26 support=1.22 resistance=1.48 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=25.0 liquidity=13622348.78 spike=0.3
- MENA.CA: score=18.49 buy_ready=True sector_rank=3 price=6.65 support=5.75 resistance=7.9 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=60.18 liquidity=1092202.67 spike=0.11
- MEPA.CA: score=14.01 buy_ready=False sector_rank=15 price=1.32 support=1.25 resistance=1.5 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=37.78 liquidity=4723551.55 spike=0.47
- MFPC.CA: score=25.38 buy_ready=False sector_rank=9 price=38.55 support=36.02 resistance=45.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=46.42 liquidity=510187420.6 spike=2.69
- MFSC.CA: score=9.57 buy_ready=False sector_rank=15 price=34.67 support=32.01 resistance=39.48 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=37.18 liquidity=282005.77 spike=0.18
- MHOT.CA: score=28.09 buy_ready=True sector_rank=2 price=15.95 support=14.22 resistance=17.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=43.41 liquidity=9650754.73 spike=1.52
- MICH.CA: score=26.76 buy_ready=True sector_rank=15 price=45.95 support=39.5 resistance=48.5 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=48.15 liquidity=18681432.31 spike=1.74
- MILS.CA: score=6.28 buy_ready=False sector_rank=15 price=133.04 support=124.0 resistance=163.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=28.77 liquidity=1996531.18 spike=0.25
- MIPH.CA: score=14.82 buy_ready=False sector_rank=17 price=783.19 support=748.0 resistance=820.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=47.58 liquidity=98681.94 spike=0.1
- MOED.CA: score=19.15 buy_ready=False sector_rank=15 price=0.51 support=0.44 resistance=0.54 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=47.71 liquidity=7868438.39 spike=0.58
- MOIL.CA: score=16.05 buy_ready=False sector_rank=8 price=0.68 support=0.63 resistance=0.71 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=30281.08 spike=0.13
- MOIN.CA: score=20.6 buy_ready=False sector_rank=15 price=30.42 support=28.0 resistance=35.5 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=36.19 liquidity=11901216.63 spike=1.16
- MOSC.CA: score=16.36 buy_ready=True sector_rank=15 price=280.23 support=249.0 resistance=309.1 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=47.64 liquidity=1076643.7 spike=0.09
- MPCI.CA: score=16.28 buy_ready=False sector_rank=15 price=315.65 support=294.0 resistance=362.04 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=31.91 liquidity=103247534.75 spike=1.0
- MPCO.CA: score=18.64 buy_ready=False sector_rank=11 price=2.0 support=1.83 resistance=2.58 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=34.25 liquidity=124932730.0 spike=1.34
- MPRC.CA: score=20.33 buy_ready=True sector_rank=15 price=39.0 support=33.51 resistance=40.8 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=47.45 liquidity=5044338.0 spike=0.21
- MTIE.CA: score=18.24 buy_ready=False sector_rank=19 price=6.63 support=6.15 resistance=7.72 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=35.5 liquidity=11071125.58 spike=0.28
- NAHO.CA: score=2.29 buy_ready=False sector_rank=15 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=23.08 liquidity=2232.0 spike=0.19
- NCCW.CA: score=13.35 buy_ready=False sector_rank=15 price=5.2 support=5.07 resistance=6.34 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=24.0 liquidity=9064540.87 spike=0.52
- NEDA.CA: score=13.38 buy_ready=False sector_rank=15 price=2.46 support=2.34 resistance=2.54 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=91539.06 spike=0.58
- NHPS.CA: score=11.19 buy_ready=False sector_rank=15 price=59.3 support=53.38 resistance=69.97 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=37.71 liquidity=1905190.38 spike=0.31
- NINH.CA: score=6.16 buy_ready=False sector_rank=15 price=14.86 support=13.71 resistance=18.5 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=30.91 liquidity=1879225.28 spike=0.18
- NIPH.CA: score=12.72 buy_ready=False sector_rank=17 price=260.0 support=260.0 resistance=364.88 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=21.68 liquidity=46463300.0 spike=0.35
- OBRI.CA: score=13.35 buy_ready=False sector_rank=15 price=22.96 support=20.25 resistance=26.2 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=40.43 liquidity=4067593.44 spike=0.5
- OCDI.CA: score=27.4 buy_ready=True sector_rank=3 price=25.81 support=22.16 resistance=26.64 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=48.6 liquidity=14093601.83 spike=0.47
- OCPH.CA: score=3.19 buy_ready=False sector_rank=15 price=188.42 support=180.0 resistance=224.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=27.65 liquidity=905923.35 spike=0.2
- ODIN.CA: score=10.83 buy_ready=False sector_rank=15 price=2.08 support=1.94 resistance=2.28 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=38.3 liquidity=1548062.82 spike=0.22
- OFH.CA: score=13.67 buy_ready=False sector_rank=15 price=0.74 support=0.67 resistance=0.81 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=40.07 liquidity=3387130.34 spike=0.19
- OIH.CA: score=10.12 buy_ready=False sector_rank=20 price=1.57 support=1.46 resistance=1.84 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=34.92 liquidity=7055275.66 spike=0.17
- OLFI.CA: score=21.11 buy_ready=False sector_rank=10 price=20.0 support=19.32 resistance=21.24 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=35.74 liquidity=10226500.0 spike=1.57
- ORAS.CA: score=8.0 buy_ready=False sector_rank=21 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=21.4 buy_ready=False sector_rank=3 price=11.06 support=9.52 resistance=11.4 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=65.23 liquidity=72406482.63 spike=0.76
- ORWE.CA: score=13.64 buy_ready=False sector_rank=13 price=23.93 support=23.7 resistance=26.75 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=15.41 liquidity=11349113.73 spike=0.69
- PHAR.CA: score=13.83 buy_ready=False sector_rank=17 price=101.12 support=98.11 resistance=113.97 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=32.8 liquidity=9114855.93 spike=0.18
- PHDC.CA: score=16.4 buy_ready=False sector_rank=3 price=11.14 support=10.81 resistance=12.8 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=31.36 liquidity=59153334.98 spike=0.42
- PHTV.CA: score=23.35 buy_ready=True sector_rank=15 price=335.0 support=312.0 resistance=349.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=62.36 liquidity=3606945.0 spike=3.23
- POUL.CA: score=14.97 buy_ready=False sector_rank=10 price=6.92 support=6.63 resistance=10.4 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=13.71 liquidity=40895747.25 spike=0.4
- PRCL.CA: score=16.45 buy_ready=False sector_rank=7 price=18.88 support=16.78 resistance=23.06 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=38.89 liquidity=6221110.76 spike=0.25
- PRDC.CA: score=24.4 buy_ready=True sector_rank=3 price=6.48 support=5.8 resistance=7.08 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=45.9 liquidity=11380435.23 spike=0.68
- PRMH.CA: score=5.55 buy_ready=False sector_rank=15 price=2.02 support=1.84 resistance=2.66 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=31.18 liquidity=3270943.55 spike=0.29
- RACC.CA: score=22.57 buy_ready=True sector_rank=15 price=8.37 support=6.96 resistance=8.55 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=54.29 liquidity=6288908.22 spike=0.95
- RAKT.CA: score=4.18 buy_ready=False sector_rank=15 price=21.36 support=21.35 resistance=23.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=353358.49 spike=1.77
- RAYA.CA: score=29.4 buy_ready=True sector_rank=1 price=6.6 support=5.43 resistance=6.75 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=56.19 liquidity=41649022.2 spike=0.98
- RMDA.CA: score=10.65 buy_ready=False sector_rank=17 price=5.1 support=4.92 resistance=5.72 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=25.0 liquidity=7932320.55 spike=0.37
- ROTO.CA: score=6.16 buy_ready=False sector_rank=15 price=31.66 support=29.52 resistance=36.8 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=31.93 liquidity=1877279.69 spike=0.24
- RREI.CA: score=12.29 buy_ready=False sector_rank=15 price=2.65 support=2.41 resistance=3.06 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=39.81 liquidity=3008621.96 spike=0.34
- RTVC.CA: score=13.28 buy_ready=False sector_rank=15 price=3.11 support=2.76 resistance=3.15 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- RUBX.CA: score=15.28 buy_ready=False sector_rank=15 price=12.93 support=12.03 resistance=15.98 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=34.25 liquidity=19735460.3 spike=0.54
- SAUD.CA: score=16.67 buy_ready=False sector_rank=12 price=21.9 support=19.51 resistance=24.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=45.55 liquidity=7881634.66 spike=0.35
- SCEM.CA: score=22.22 buy_ready=False sector_rank=7 price=97.0 support=92.15 resistance=106.55 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=43.86 liquidity=22477907.0 spike=0.5
- SCFM.CA: score=5.15 buy_ready=False sector_rank=15 price=211.3 support=205.51 resistance=240.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=31.64 liquidity=861258.81 spike=0.29
- SCTS.CA: score=26.21 buy_ready=True sector_rank=4 price=523.47 support=445.25 resistance=563.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=57.34 liquidity=9085344.81 spike=1.36
- SDTI.CA: score=25.28 buy_ready=True sector_rank=15 price=94.2 support=80.22 resistance=97.96 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=62.87 liquidity=24906761.79 spike=0.99
- SEIG.CA: score=7.77 buy_ready=False sector_rank=15 price=217.82 support=211.5 resistance=260.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=30.1 liquidity=1487492.83 spike=0.3
- SIPC.CA: score=13.28 buy_ready=False sector_rank=15 price=4.65 support=4.57 resistance=5.89 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=27.4 liquidity=10525261.27 spike=0.3
- SKPC.CA: score=20.4 buy_ready=False sector_rank=9 price=14.77 support=13.85 resistance=15.55 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=45.96 liquidity=44608990.49 spike=1.2
- SMFR.CA: score=17.91 buy_ready=False sector_rank=15 price=216.48 support=198.98 resistance=264.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=42.52 liquidity=4622713.83 spike=0.44
- SNFC.CA: score=26.43 buy_ready=True sector_rank=15 price=11.41 support=10.79 resistance=11.56 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=56.25 liquidity=9146301.52 spike=0.98
- SPIN.CA: score=10.9 buy_ready=False sector_rank=13 price=15.03 support=13.79 resistance=16.48 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=47.61 liquidity=1266578.08 spike=0.26
- SPMD.CA: score=7.56 buy_ready=False sector_rank=15 price=0.32 support=0.31 resistance=0.37 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=28.95 liquidity=3273547.77 spike=0.34
- SUGR.CA: score=22.29 buy_ready=True sector_rank=10 price=50.8 support=47.1 resistance=55.99 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=39.34 liquidity=6317437.11 spike=0.33
- SVCE.CA: score=21.28 buy_ready=False sector_rank=15 price=9.0 support=8.4 resistance=10.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=44.58 liquidity=25340517.0 spike=0.45
- SWDY.CA: score=21.27 buy_ready=False sector_rank=16 price=115.96 support=112.02 resistance=123.45 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=38.8 liquidity=21269614.95 spike=0.47
- TALM.CA: score=13.06 buy_ready=False sector_rank=4 price=20.02 support=19.15 resistance=21.5 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=41.4 liquidity=3662879.3 spike=0.31
- TMGH.CA: score=28.76 buy_ready=True sector_rank=3 price=87.5 support=76.6 resistance=89.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=59.12 liquidity=329160212.5 spike=1.18
- TRTO.CA: score=3.28 buy_ready=False sector_rank=15 price=0.06 support=0.06 resistance=0.06 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=0.0 spike=0.0
- UEFM.CA: score=3.05 buy_ready=False sector_rank=15 price=473.03 support=463.5 resistance=540.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=22.43 liquidity=766781.63 spike=0.64
- UEGC.CA: score=20.0 buy_ready=False sector_rank=15 price=1.45 support=1.37 resistance=1.59 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=29137658.16 spike=1.36
- UNIP.CA: score=14.72 buy_ready=True sector_rank=15 price=0.32 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=49.59 liquidity=3436080.6 spike=0.56
- UNIT.CA: score=13.98 buy_ready=False sector_rank=3 price=16.66 support=14.16 resistance=19.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=43.22 liquidity=1576619.09 spike=0.38
- WCDF.CA: score=4.86 buy_ready=False sector_rank=15 price=498.29 support=466.66 resistance=565.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=22.4 liquidity=575026.67 spike=0.59
- WKOL.CA: score=5.82 buy_ready=False sector_rank=15 price=169.98 support=160.06 resistance=193.0 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=32.9 liquidity=1538318.96 spike=0.25
- ZEOT.CA: score=21.53 buy_ready=True sector_rank=15 price=12.88 support=10.75 resistance=13.98 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=55.78 liquidity=6248938.14 spike=0.29
- ZMID.CA: score=24.4 buy_ready=False sector_rank=3 price=6.81 support=6.01 resistance=7.2 source=Yahoo Finance as_of=2026-12-02T22:00:00+00:00 freshness=FRESH RSI=45.55 liquidity=77778078.52 spike=0.83

## Backtesting Lite
- ASCM.CA: 180d return=37.32%, max drawdown=-40.24%, MA20>MA50 days last20=0, as_of=2026-12-02T22:00:00+00:00
- COPR.CA: 180d return=51.44%, max drawdown=-33.46%, MA20>MA50 days last20=0, as_of=2026-12-02T22:00:00+00:00
- AFDI.CA: 180d return=58.03%, max drawdown=-44.07%, MA20>MA50 days last20=0, as_of=2026-12-02T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- ASCM.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=ASEC Company for Mining ASCOM, S.A.E summary=Evidence rejected for ASCM.CA: source text did not clearly match ASCM.CA / ASEC Company for Mining ASCOM, S.A.E.
- COPR.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Copper for Commercial Investment & Real Estate Development summary=Evidence rejected for COPR.CA: source text did not clearly match COPR.CA / Copper for Commercial Investment & Real Estate Development.
- AFDI.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Al Ahly for Development & Investment summary=Evidence rejected for AFDI.CA: source text did not clearly match AFDI.CA / Al Ahly for Development & Investment.
- RAYA.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Raya Holding summary=Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- TMGH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Talaat Moustafa Group Holding summary=Evidence rejected for TMGH.CA: source text did not clearly match TMGH.CA / Talaat Moustafa Group Holding.
- CIEB.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Credit Agricole Egypt summary=Evidence rejected for CIEB.CA: source text did not clearly match CIEB.CA / Credit Agricole Egypt.
- MHOT.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Misr Hotels summary=Evidence rejected for MHOT.CA: source text did not clearly match MHOT.CA / Misr Hotels.
- EMFD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Emaar Misr for Development summary=Evidence rejected for EMFD.CA: source text did not clearly match EMFD.CA / Emaar Misr for Development.

## Warnings
- OpenRouter API error: 404
- Mubasher stock-page evidence failed for ASCM.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/ASCM
- No Yahoo or Mubasher evidence found for ASCM.CA.
- Evidence rejected for ASCM.CA: source text did not clearly match ASCM.CA / ASEC Company for Mining ASCOM, S.A.E.
- Gemini batch evidence failed: Gemini evidence quota/rate limit reached; local fallback evidence used.
- Mubasher stock-page evidence failed for COPR.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/COPR
- No Yahoo or Mubasher evidence found for COPR.CA.
- Evidence rejected for COPR.CA: source text did not clearly match COPR.CA / Copper for Commercial Investment & Real Estate Development.
- Mubasher stock-page evidence failed for AFDI.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/AFDI
- No Yahoo or Mubasher evidence found for AFDI.CA.
- Evidence rejected for AFDI.CA: source text did not clearly match AFDI.CA / Al Ahly for Development & Investment.
- Mubasher stock-page evidence failed for RAYA.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/RAYA
- No Yahoo or Mubasher evidence found for RAYA.CA.
- Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- Mubasher stock-page evidence failed for TMGH.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/TMGH
- No Yahoo or Mubasher evidence found for TMGH.CA.
- Evidence rejected for TMGH.CA: source text did not clearly match TMGH.CA / Talaat Moustafa Group Holding.
- Mubasher stock-page evidence failed for CIEB.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/CIEB
- No Yahoo or Mubasher evidence found for CIEB.CA.
- Evidence rejected for CIEB.CA: source text did not clearly match CIEB.CA / Credit Agricole Egypt.
- Mubasher stock-page evidence failed for MHOT.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/MHOT
- No Yahoo or Mubasher evidence found for MHOT.CA.
- Evidence rejected for MHOT.CA: source text did not clearly match MHOT.CA / Misr Hotels.
- Mubasher stock-page evidence failed for EMFD.CA: 403 Client Error: Forbidden for url: https://english.mubasher.info/markets/EGX/stocks/EMFD
- No Yahoo or Mubasher evidence found for EMFD.CA.
- Evidence rejected for EMFD.CA: source text did not clearly match EMFD.CA / Emaar Misr for Development.
