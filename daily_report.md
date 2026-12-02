# Telegram-First EGX Scanner Report

Scan phase: Open liquidity confirmation
Generated UTC: 2026-12-02T02:09:22.313859+00:00
Generated Cairo: 2026-12-02 04:09
Run timing: target 09:15 Cairo | generated Cairo 2026-12-02 04:09 | cron 15 6 * * 0-4
Trigger: scheduled cron=15 6 * * 0-4 mapped to open_confirm; Cairo now 2026-12-02 04:07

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
- EGX30 regime: BULLISH / above MA20 70.0% / above MA50 60.0%
- EGX70 regime: BEARISH / above MA20 57.5% / above MA50 37.5%
- Sector breadth: 33.33%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- ETEL.CA: liquidity=4563987472.0 spike=9.34 score=22.4
- EAST.CA: liquidity=2437322169.18 spike=14.81 score=25.32
- TMGH.CA: liquidity=1016810078.0 spike=4.02 score=29.4
- COMI.CA: liquidity=796147332.0 spike=1.98 score=17.36
- CCAP.CA: liquidity=507692139.89 spike=1.51 score=16.2

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- EAST.CA: spike=14.81 liquidity=2437322169.18 outlook=BULLISH_WATCH score=82.81 buy_ready=False
- ASCM.CA: spike=11.28 liquidity=130678075.0 outlook=BULLISH_WATCH score=72.24 buy_ready=False
- ETEL.CA: spike=9.34 liquidity=4563987472.0 outlook=CONSTRUCTIVE score=67 buy_ready=False
- AFDI.CA: spike=8.33 liquidity=42294650.0 outlook=BULLISH_WATCH score=84.24 buy_ready=False
- HDBK.CA: spike=7.43 liquidity=379001627.64 outlook=BULLISH_WATCH score=89.07 buy_ready=False

## Sector Leaderboard
- #1 Technology & Distribution: score=17.64 5d=11.53% 20d=21.58% aboveMA50=100.0%
- #2 Fintech & Payments: score=11.0 5d=2.17% 20d=9.13% aboveMA50=100.0%
- #3 Telecommunications: score=10.7 5d=-2.24% 20d=7.95% aboveMA50=50.0%
- #4 Real Estate: score=9.19 5d=6.34% 20d=6.6% aboveMA50=46.15%
- #5 Transportation & Logistics: score=8.9 5d=-0.09% 20d=7.17% aboveMA50=50.0%
- #6 Building Materials: score=8.41 5d=2.43% 20d=11.17% aboveMA50=66.67%
- #7 Banking & Financials: score=7.07 5d=0.4% 20d=2.01% aboveMA50=60.0%
- #8 Non-bank Financial Services: score=6.91 5d=4.05% 20d=8.13% aboveMA50=20.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- RAYA.CA: BULLISH_WATCH score=99 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=far above support; close to resistance
- FWRY.CA: BULLISH_WATCH score=96 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=No major short-term scanner risk flags.
- ELKA.CA: BULLISH_WATCH score=94.24 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- ETRS.CA: BULLISH_WATCH score=94.24 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- ADIB.CA: BULLISH_WATCH score=94.07 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- CIEB.CA: BULLISH_WATCH score=94.07 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- DAPH.CA: BULLISH_WATCH score=92.24 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=far above support; sector is not leading
- LCSW.CA: BULLISH_WATCH score=91.41 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=far above support
- EFIH.CA: BULLISH_WATCH score=90 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- HDBK.CA: BULLISH_WATCH score=89.07 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=10.78 buy_ready=False sector_rank=11 price=228.0 support=201.06 resistance=269.99 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=40.13 liquidity=4380792.0 spike=0.25
- ABUK.CA: score=18.58 buy_ready=False sector_rank=16 price=72.0 support=72.0 resistance=85.5 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=39.65 liquidity=337705056.0 spike=2.97
- ACAMD.CA: score=15.4 buy_ready=False sector_rank=11 price=1.95 support=1.86 resistance=2.16 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=45.61 liquidity=47229336.55 spike=0.66
- ACGC.CA: score=17.28 buy_ready=False sector_rank=9 price=13.64 support=12.2 resistance=14.2 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=48.88 liquidity=3876242.58 spike=0.47
- ADCI.CA: score=2.91 buy_ready=False sector_rank=11 price=239.66 support=217.26 resistance=266.29 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=29.02 liquidity=1509858.02 spike=0.68
- ADIB.CA: score=28.4 buy_ready=False sector_rank=7 price=48.47 support=44.5 resistance=50.49 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=52.18 liquidity=445426369.73 spike=5.99
- ADPC.CA: score=15.12 buy_ready=False sector_rank=11 price=2.95 support=2.71 resistance=3.25 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=43.01 liquidity=7362795.97 spike=1.18
- AFDI.CA: score=28.4 buy_ready=False sector_rank=11 price=50.0 support=40.0 resistance=53.2 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=65.02 liquidity=42294650.0 spike=8.33
- AFMC.CA: score=23.4 buy_ready=False sector_rank=11 price=140.37 support=116.49 resistance=166.23 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=47.75 liquidity=18159245.16 spike=0.63
- AJWA.CA: score=28.26 buy_ready=False sector_rank=11 price=312.0 support=206.4 resistance=320.45 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=72.0 liquidity=223779816.0 spike=3.43
- ALCN.CA: score=21.4 buy_ready=False sector_rank=5 price=31.82 support=30.0 resistance=33.89 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=39.75 liquidity=51072054.11 spike=4.57
- ALUM.CA: score=9.65 buy_ready=False sector_rank=11 price=19.43 support=17.13 resistance=21.8 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=39.5 liquidity=2250013.47 spike=0.86
- AMER.CA: score=11.4 buy_ready=False sector_rank=4 price=3.73 support=3.37 resistance=4.74 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=28.64 liquidity=61152656.53 spike=0.74
- AMES.CA: score=17.5 buy_ready=False sector_rank=11 price=40.5 support=31.21 resistance=54.49 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=36.03 liquidity=288023242.5 spike=1.05
- AMIA.CA: score=6.03 buy_ready=False sector_rank=11 price=15.93 support=15.02 resistance=18.77 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=27.25 liquidity=4628812.05 spike=0.38
- AMOC.CA: score=11.02 buy_ready=False sector_rank=15 price=12.01 support=11.54 resistance=14.49 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=28.0 liquidity=69137295.76 spike=0.6
- APSW.CA: score=8.34 buy_ready=False sector_rank=11 price=7.41 support=7.18 resistance=8.07 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=42.02 liquidity=462613.7 spike=1.24
- ARAB.CA: score=13.89 buy_ready=False sector_rank=4 price=0.29 support=0.22 resistance=0.29 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=72.97 liquidity=485613.93 spike=0.01
- ARCC.CA: score=19.4 buy_ready=False sector_rank=6 price=67.15 support=61.05 resistance=74.2 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=42.51 liquidity=17507885.6 spike=0.72
- AREH.CA: score=27.4 buy_ready=False sector_rank=11 price=1.18 support=0.97 resistance=1.33 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=54.72 liquidity=106431131.31 spike=7.21
- ASCM.CA: score=28.4 buy_ready=False sector_rank=11 price=55.0 support=41.0 resistance=55.42 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=65.9 liquidity=130678075.0 spike=11.28
- ASPI.CA: score=19.66 buy_ready=False sector_rank=11 price=0.33 support=0.28 resistance=0.36 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=52.14 liquidity=24222283.49 spike=1.13
- ATLC.CA: score=20.4 buy_ready=False sector_rank=8 price=5.4 support=4.55 resistance=6.06 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=56.97 liquidity=10381532.58 spike=0.84
- ATQA.CA: score=17.76 buy_ready=False sector_rank=16 price=9.58 support=8.67 resistance=11.01 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=36.99 liquidity=71738909.75 spike=1.56
- AXPH.CA: score=8.05 buy_ready=False sector_rank=11 price=1314.97 support=1227.68 resistance=1415.42 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=53.86 liquidity=1648972.34 spike=0.38
- BINV.CA: score=14.06 buy_ready=False sector_rank=18 price=53.11 support=49.0 resistance=57.98 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=47.6 liquidity=4875922.94 spike=0.66
- BIOC.CA: score=21.4 buy_ready=False sector_rank=11 price=388.11 support=259.52 resistance=446.13 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=50.79 liquidity=142602087.59 spike=0.7
- BTFH.CA: score=12.4 buy_ready=False sector_rank=8 price=2.23 support=2.08 resistance=2.59 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=34.48 liquidity=82179530.31 spike=0.8
- CAED.CA: score=24.4 buy_ready=False sector_rank=11 price=104.25 support=75.1 resistance=116.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=53.47 liquidity=45278172.75 spike=1.5
- CANA.CA: score=17.72 buy_ready=False sector_rank=7 price=32.8 support=29.33 resistance=48.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=51.59 liquidity=22852185.87 spike=1.16
- CCAP.CA: score=16.2 buy_ready=False sector_rank=18 price=5.81 support=5.47 resistance=6.35 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=45.16 liquidity=507692139.89 spike=1.51
- CCRS.CA: score=19.4 buy_ready=False sector_rank=11 price=2.05 support=1.54 resistance=2.49 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=46.99 liquidity=12100344.07 spike=0.6
- CEFM.CA: score=14.67 buy_ready=False sector_rank=11 price=126.07 support=106.0 resistance=138.99 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=52.54 liquidity=1273180.93 spike=0.65
- CERA.CA: score=17.4 buy_ready=False sector_rank=11 price=1.06 support=0.96 resistance=1.19 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=42.5 liquidity=21119310.6 spike=0.56
- CFGH.CA: score=4.4 buy_ready=False sector_rank=11 price=0.11 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=88.89 liquidity=40.02 spike=0.01
- CICH.CA: score=8.78 buy_ready=False sector_rank=8 price=10.19 support=9.88 resistance=10.89 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=40.12 liquidity=1383170.16 spike=0.62
- CIEB.CA: score=27.52 buy_ready=False sector_rank=7 price=23.28 support=21.9 resistance=23.95 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=56.68 liquidity=28472697.96 spike=3.06
- CIRA.CA: score=21.6 buy_ready=False sector_rank=12 price=38.3 support=33.84 resistance=40.11 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=49.42 liquidity=20505206.79 spike=1.1
- CLHO.CA: score=22.18 buy_ready=False sector_rank=14 price=14.75 support=12.88 resistance=15.15 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=56.86 liquidity=30776111.0 spike=0.94
- CNFN.CA: score=15.16 buy_ready=False sector_rank=8 price=3.99 support=3.47 resistance=4.32 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=40.91 liquidity=5763291.67 spike=0.95
- COMI.CA: score=17.36 buy_ready=False sector_rank=7 price=124.0 support=117.75 resistance=131.36 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=36.33 liquidity=796147332.0 spike=1.98
- COPR.CA: score=30.18 buy_ready=False sector_rank=11 price=0.46 support=0.36 resistance=0.47 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=57.08 liquidity=91986049.41 spike=3.39
- COSG.CA: score=19.4 buy_ready=False sector_rank=11 price=1.4 support=1.21 resistance=1.49 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=53.45 liquidity=12750296.78 spike=0.7
- CPCI.CA: score=3.09 buy_ready=False sector_rank=11 price=540.33 support=530.51 resistance=582.61 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=24.01 liquidity=1689071.63 spike=0.59
- CSAG.CA: score=22.28 buy_ready=False sector_rank=5 price=37.55 support=32.0 resistance=39.7 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=73.81 liquidity=10720975.38 spike=1.44
- DAPH.CA: score=27.96 buy_ready=False sector_rank=11 price=92.46 support=75.26 resistance=98.1 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=53.83 liquidity=49856743.01 spike=2.28
- DEIN.CA: score=15.4 buy_ready=False sector_rank=11 price=10.35 support=7.9 resistance=10.35 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- DOMT.CA: score=13.68 buy_ready=False sector_rank=13 price=24.64 support=22.6 resistance=26.5 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=47.05 liquidity=1360300.45 spike=0.51
- DSCW.CA: score=17.4 buy_ready=False sector_rank=11 price=1.48 support=1.38 resistance=1.66 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=43.18 liquidity=12957155.97 spike=0.98
- DTPP.CA: score=19.4 buy_ready=False sector_rank=11 price=59.22 support=44.0 resistance=69.99 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=62.72 liquidity=19044086.43 spike=0.37
- EALR.CA: score=8.27 buy_ready=False sector_rank=11 price=294.11 support=247.0 resistance=337.99 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=45.55 liquidity=868800.9 spike=0.11
- EASB.CA: score=3.61 buy_ready=False sector_rank=11 price=5.65 support=5.34 resistance=7.2 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=18.03 liquidity=3208465.55 spike=0.53
- EAST.CA: score=25.32 buy_ready=False sector_rank=13 price=34.12 support=29.31 resistance=36.09 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=55.78 liquidity=2437322169.18 spike=14.81
- EBSC.CA: score=10.1 buy_ready=False sector_rank=11 price=1.53 support=1.33 resistance=1.7 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=45.45 liquidity=697344.92 spike=0.23
- ECAP.CA: score=9.83 buy_ready=False sector_rank=11 price=28.58 support=25.51 resistance=30.4 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=48.94 liquidity=433587.18 spike=0.19
- EDFM.CA: score=1.88 buy_ready=False sector_rank=11 price=352.31 support=312.0 resistance=378.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=25.33 liquidity=477732.36 spike=0.58
- EEII.CA: score=21.62 buy_ready=False sector_rank=11 price=2.06 support=1.57 resistance=2.29 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=46.34 liquidity=9217659.26 spike=0.63
- EFIC.CA: score=10.64 buy_ready=False sector_rank=16 price=156.87 support=130.04 resistance=174.88 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=38.03 liquidity=6008277.68 spike=0.27
- EFID.CA: score=29.32 buy_ready=False sector_rank=13 price=21.5 support=17.81 resistance=21.5 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=64.53 liquidity=214765220.0 spike=4.56
- EFIH.CA: score=23.4 buy_ready=False sector_rank=2 price=24.8 support=21.4 resistance=26.18 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=51.12 liquidity=28960025.51 spike=0.53
- EGAL.CA: score=19.64 buy_ready=False sector_rank=16 price=301.69 support=276.75 resistance=318.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=52.71 liquidity=24156318.5 spike=0.35
- EGAS.CA: score=14.08 buy_ready=False sector_rank=15 price=50.0 support=43.81 resistance=61.68 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=52.24 liquidity=4062450.0 spike=0.95
- EGBE.CA: score=10.32 buy_ready=False sector_rank=7 price=0.49 support=0.48 resistance=0.51 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=49.23 liquidity=124267.12 spike=1.9
- EGCH.CA: score=16.64 buy_ready=False sector_rank=16 price=10.24 support=9.61 resistance=11.3 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=42.18 liquidity=30300589.4 spike=0.98
- EGSA.CA: score=14.4 buy_ready=False sector_rank=3 price=9.0 support=8.71 resistance=9.12 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- EGTS.CA: score=20.22 buy_ready=False sector_rank=4 price=13.09 support=11.31 resistance=14.45 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=45.54 liquidity=31394506.59 spike=1.41
- EHDR.CA: score=17.81 buy_ready=False sector_rank=11 price=2.18 support=1.86 resistance=2.28 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=49.21 liquidity=8291865.69 spike=1.06
- ELEC.CA: score=17.4 buy_ready=False sector_rank=10 price=1.62 support=1.46 resistance=1.78 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=37.21 liquidity=15622967.39 spike=0.63
- ELKA.CA: score=24.54 buy_ready=False sector_rank=11 price=1.51 support=1.36 resistance=1.63 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=47.37 liquidity=20939926.38 spike=1.57
- ELNA.CA: score=4.42 buy_ready=False sector_rank=11 price=41.28 support=38.6 resistance=44.2 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=17.19 liquidity=21217.92 spike=0.08
- ELSH.CA: score=23.4 buy_ready=False sector_rank=11 price=11.22 support=9.51 resistance=11.8 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=50.36 liquidity=15134759.34 spike=1.0
- ELWA.CA: score=1.72 buy_ready=False sector_rank=11 price=1.13 support=1.06 resistance=1.49 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=31.48 liquidity=1321996.03 spike=0.82
- EMFD.CA: score=23.64 buy_ready=False sector_rank=4 price=12.6 support=11.5 resistance=12.96 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=55.69 liquidity=88865585.09 spike=1.12
- ENGC.CA: score=21.4 buy_ready=False sector_rank=11 price=37.73 support=32.5 resistance=43.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=54.42 liquidity=10900951.47 spike=0.55
- EOSB.CA: score=11.45 buy_ready=False sector_rank=11 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=50657.04 spike=0.74
- EPCO.CA: score=15.59 buy_ready=False sector_rank=11 price=8.62 support=8.01 resistance=9.98 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=37.04 liquidity=5891563.04 spike=1.15
- EPPK.CA: score=9.4 buy_ready=False sector_rank=11 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=22.4 buy_ready=False sector_rank=3 price=134.0 support=116.83 resistance=147.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=4563987472.0 spike=9.34
- ETRS.CA: score=22.56 buy_ready=False sector_rank=11 price=11.0 support=10.31 resistance=11.58 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=52.58 liquidity=28017649.0 spike=1.58
- EXPA.CA: score=19.06 buy_ready=False sector_rank=7 price=13.99 support=13.13 resistance=15.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=39.06 liquidity=26893578.13 spike=1.83
- FAIT.CA: score=21.64 buy_ready=False sector_rank=7 price=49.44 support=42.03 resistance=50.93 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=81.69 liquidity=8064306.5 spike=2.59
- FAITA.CA: score=9.41 buy_ready=False sector_rank=7 price=1.01 support=0.98 resistance=1.03 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=67.74 liquidity=6351.88 spike=0.19
- FERC.CA: score=11.8 buy_ready=False sector_rank=16 price=65.0 support=56.0 resistance=72.69 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=35.94 liquidity=3165240.0 spike=0.32
- FWRY.CA: score=27.48 buy_ready=False sector_rank=2 price=18.0 support=15.27 resistance=18.5 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=56.28 liquidity=250469604.0 spike=2.54
- GBCO.CA: score=16.57 buy_ready=False sector_rank=17 price=21.92 support=20.9 resistance=23.67 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=36.02 liquidity=30049032.1 spike=0.36
- GDWA.CA: score=21.18 buy_ready=False sector_rank=11 price=0.55 support=0.45 resistance=0.59 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=42.24 liquidity=17136224.97 spike=1.89
- GGCC.CA: score=16.36 buy_ready=False sector_rank=11 price=0.54 support=0.5 resistance=0.62 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=8964231.42 spike=0.5
- GIHD.CA: score=23.18 buy_ready=False sector_rank=11 price=51.9 support=39.21 resistance=57.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=54.01 liquidity=41258892.31 spike=2.39
- GMCI.CA: score=5.63 buy_ready=False sector_rank=11 price=1.54 support=1.36 resistance=1.75 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=48.84 liquidity=226395.39 spike=0.58
- GRCA.CA: score=22.4 buy_ready=False sector_rank=11 price=33.61 support=24.18 resistance=37.32 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=54.03 liquidity=11416073.64 spike=0.71
- GSSC.CA: score=1.91 buy_ready=False sector_rank=11 price=227.66 support=223.0 resistance=296.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=23.96 liquidity=1506653.9 spike=0.59
- GTWL.CA: score=11.4 buy_ready=False sector_rank=11 price=120.84 support=115.25 resistance=158.99 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=34.99 liquidity=107185439.27 spike=0.42
- HDBK.CA: score=25.4 buy_ready=False sector_rank=7 price=104.94 support=92.9 resistance=111.2 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=58.94 liquidity=379001627.64 spike=7.43
- HELI.CA: score=20.92 buy_ready=False sector_rank=4 price=6.73 support=5.93 resistance=7.2 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=45.16 liquidity=77448120.11 spike=1.26
- HRHO.CA: score=20.42 buy_ready=False sector_rank=8 price=26.3 support=21.87 resistance=27.36 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=66.67 liquidity=139393309.76 spike=1.01
- ICID.CA: score=16.24 buy_ready=False sector_rank=11 price=17.8 support=16.01 resistance=17.98 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=57.05 liquidity=2619358.89 spike=1.11
- IDRE.CA: score=22.71 buy_ready=False sector_rank=11 price=43.81 support=34.5 resistance=47.25 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=57.82 liquidity=8827320.99 spike=1.24
- IFAP.CA: score=3.26 buy_ready=False sector_rank=20 price=16.02 support=15.12 resistance=19.4 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=25.71 liquidity=2795073.56 spike=0.42
- INFI.CA: score=19.4 buy_ready=False sector_rank=11 price=136.57 support=109.02 resistance=178.25 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=58.43 liquidity=52408740.31 spike=0.75
- IRON.CA: score=17.44 buy_ready=False sector_rank=16 price=24.43 support=23.13 resistance=27.22 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=51.65 liquidity=10231015.4 spike=1.4
- ISMA.CA: score=23.88 buy_ready=False sector_rank=11 price=22.12 support=18.1 resistance=22.54 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=52.78 liquidity=26110448.99 spike=2.24
- ISMQ.CA: score=21.52 buy_ready=False sector_rank=16 price=7.0 support=6.32 resistance=7.34 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=47.95 liquidity=25787090.0 spike=2.44
- ISPH.CA: score=17.18 buy_ready=False sector_rank=14 price=10.17 support=9.02 resistance=10.72 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=40.96 liquidity=43373240.07 spike=0.76
- JUFO.CA: score=10.32 buy_ready=False sector_rank=13 price=22.35 support=21.54 resistance=25.51 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=21.0 liquidity=14767069.9 spike=0.55
- KABO.CA: score=20.4 buy_ready=False sector_rank=9 price=7.45 support=6.46 resistance=7.87 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=57.08 liquidity=11503120.06 spike=0.57
- KWIN.CA: score=14.71 buy_ready=False sector_rank=11 price=69.17 support=50.52 resistance=85.83 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=47.56 liquidity=5313362.58 spike=0.41
- KZPC.CA: score=12.64 buy_ready=False sector_rank=11 price=10.97 support=9.9 resistance=14.77 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=19.76 liquidity=19824655.38 spike=1.62
- LCSW.CA: score=26.28 buy_ready=False sector_rank=6 price=41.66 support=34.0 resistance=44.38 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=60.56 liquidity=53283181.46 spike=2.44
- LUTS.CA: score=10.4 buy_ready=False sector_rank=11 price=0.65 support=0.6 resistance=0.84 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=33.69 liquidity=38415912.88 spike=0.68
- MAAL.CA: score=17.4 buy_ready=False sector_rank=11 price=6.39 support=5.66 resistance=7.55 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=37.19 liquidity=22713280.09 spike=0.65
- MASR.CA: score=20.84 buy_ready=False sector_rank=11 price=6.74 support=6.0 resistance=7.11 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=46.23 liquidity=44494822.93 spike=1.72
- MBSC.CA: score=23.4 buy_ready=False sector_rank=6 price=352.96 support=294.88 resistance=397.9 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=57.68 liquidity=34205705.73 spike=0.59
- MCQE.CA: score=19.4 buy_ready=False sector_rank=6 price=179.27 support=157.11 resistance=205.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=50.74 liquidity=32702971.99 spike=0.77
- MCRO.CA: score=19.3 buy_ready=False sector_rank=11 price=1.31 support=1.21 resistance=1.48 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=44.44 liquidity=92429010.96 spike=1.95
- MENA.CA: score=18.03 buy_ready=False sector_rank=4 price=6.68 support=5.5 resistance=7.9 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=60.96 liquidity=4626434.28 spike=0.5
- MEPA.CA: score=19.66 buy_ready=False sector_rank=11 price=1.41 support=1.19 resistance=1.5 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=54.0 liquidity=11584425.78 spike=1.13
- MFPC.CA: score=21.64 buy_ready=False sector_rank=16 price=37.9 support=36.02 resistance=44.69 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=52.16 liquidity=470551789.54 spike=4.75
- MFSC.CA: score=11.05 buy_ready=False sector_rank=11 price=35.55 support=31.12 resistance=39.48 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=47.22 liquidity=1650693.11 spike=0.89
- MHOT.CA: score=6.76 buy_ready=False sector_rank=19 price=15.44 support=14.22 resistance=17.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=43.62 liquidity=2712221.21 spike=0.47
- MICH.CA: score=25.42 buy_ready=False sector_rank=11 price=45.66 support=39.0 resistance=48.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=57.51 liquidity=18948169.38 spike=2.01
- MILS.CA: score=16.32 buy_ready=False sector_rank=11 price=138.99 support=109.05 resistance=163.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=44.72 liquidity=6919756.41 spike=0.74
- MIPH.CA: score=14.22 buy_ready=False sector_rank=14 price=793.93 support=730.0 resistance=820.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=51.77 liquidity=1039254.36 spike=0.91
- MOED.CA: score=24.4 buy_ready=False sector_rank=11 price=0.52 support=0.44 resistance=0.54 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=54.19 liquidity=63506096.93 spike=4.48
- MOIL.CA: score=13.06 buy_ready=False sector_rank=15 price=0.68 support=0.61 resistance=0.71 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=63.27 liquidity=35674.51 spike=0.19
- MOIN.CA: score=18.54 buy_ready=False sector_rank=11 price=31.99 support=27.01 resistance=35.5 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=51.84 liquidity=5140441.07 spike=0.52
- MOSC.CA: score=15.97 buy_ready=False sector_rank=11 price=283.4 support=227.0 resistance=309.1 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=54.86 liquidity=2574122.14 spike=0.22
- MPCI.CA: score=23.4 buy_ready=False sector_rank=11 price=329.9 support=276.75 resistance=362.04 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=53.15 liquidity=62292046.75 spike=0.59
- MPCO.CA: score=16.46 buy_ready=False sector_rank=20 price=1.93 support=1.67 resistance=2.58 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=43.16 liquidity=43186124.66 spike=0.44
- MPRC.CA: score=23.62 buy_ready=False sector_rank=11 price=38.69 support=30.58 resistance=40.8 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=53.49 liquidity=27474348.37 spike=1.11
- MTIE.CA: score=18.57 buy_ready=False sector_rank=17 price=6.82 support=6.15 resistance=7.72 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=44.18 liquidity=13009484.51 spike=0.33
- NAHO.CA: score=8.41 buy_ready=False sector_rank=11 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=37.5 liquidity=29933.34 spike=2.49
- NCCW.CA: score=17.4 buy_ready=False sector_rank=11 price=5.37 support=4.87 resistance=6.34 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=42.86 liquidity=12178364.98 spike=0.68
- NEDA.CA: score=12.05 buy_ready=False sector_rank=11 price=2.46 support=2.26 resistance=2.54 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=209643.66 spike=1.22
- NHPS.CA: score=14.49 buy_ready=False sector_rank=11 price=59.42 support=53.09 resistance=69.97 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=39.35 liquidity=7088152.16 spike=1.0
- NINH.CA: score=12.53 buy_ready=False sector_rank=11 price=15.42 support=13.71 resistance=18.5 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=36.27 liquidity=5125823.91 spike=0.48
- NIPH.CA: score=16.18 buy_ready=False sector_rank=14 price=280.01 support=254.57 resistance=364.88 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=41.91 liquidity=83390061.02 spike=0.57
- OBRI.CA: score=22.6 buy_ready=False sector_rank=11 price=24.68 support=20.25 resistance=26.2 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=50.49 liquidity=21809197.99 spike=2.6
- OCDI.CA: score=18.78 buy_ready=False sector_rank=4 price=24.54 support=21.6 resistance=26.64 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=46.38 liquidity=31345065.87 spike=1.19
- OCPH.CA: score=8.28 buy_ready=False sector_rank=11 price=191.86 support=163.01 resistance=224.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=41.05 liquidity=881980.42 spike=0.19
- ODIN.CA: score=22.26 buy_ready=False sector_rank=11 price=2.16 support=1.84 resistance=2.28 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=46.81 liquidity=19448042.45 spike=2.43
- OFH.CA: score=21.52 buy_ready=False sector_rank=11 price=0.74 support=0.67 resistance=0.81 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=46.21 liquidity=27955553.55 spike=1.56
- OIH.CA: score=11.98 buy_ready=False sector_rank=18 price=1.58 support=1.46 resistance=1.84 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=34.92 liquidity=81654059.36 spike=1.9
- OLFI.CA: score=11.26 buy_ready=False sector_rank=13 price=20.45 support=18.17 resistance=21.24 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=54.13 liquidity=1939662.12 spike=0.29
- ORAS.CA: score=5.0 buy_ready=False sector_rank=21 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=20.52 buy_ready=False sector_rank=4 price=10.85 support=9.16 resistance=11.15 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=57.45 liquidity=159400957.8 spike=1.56
- ORWE.CA: score=16.4 buy_ready=False sector_rank=9 price=24.56 support=22.2 resistance=26.75 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=39.78 liquidity=16238212.05 spike=0.94
- PHAR.CA: score=18.18 buy_ready=False sector_rank=14 price=103.9 support=92.11 resistance=113.97 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=43.95 liquidity=38794598.17 spike=0.7
- PHDC.CA: score=15.9 buy_ready=False sector_rank=4 price=11.17 support=10.33 resistance=12.8 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=39.14 liquidity=179208800.42 spike=1.25
- PHTV.CA: score=18.94 buy_ready=False sector_rank=11 price=336.09 support=307.0 resistance=349.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=64.68 liquidity=2259196.96 spike=1.64
- POUL.CA: score=12.32 buy_ready=False sector_rank=13 price=7.14 support=6.63 resistance=10.4 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=19.49 liquidity=96575224.07 spike=0.84
- PRCL.CA: score=18.44 buy_ready=False sector_rank=6 price=19.58 support=16.78 resistance=23.06 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=36.82 liquidity=42444153.23 spike=1.52
- PRDC.CA: score=23.48 buy_ready=False sector_rank=4 price=6.94 support=5.62 resistance=7.08 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=58.73 liquidity=17452677.44 spike=1.04
- PRMH.CA: score=9.04 buy_ready=False sector_rank=11 price=2.05 support=1.78 resistance=2.66 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=39.78 liquidity=3638052.92 spike=0.32
- RACC.CA: score=16.02 buy_ready=False sector_rank=11 price=8.23 support=6.9 resistance=8.55 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=54.37 liquidity=6595496.94 spike=1.01
- RAKT.CA: score=9.6 buy_ready=False sector_rank=11 price=22.47 support=21.35 resistance=23.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=87.5 liquidity=175198.58 spike=1.01
- RAYA.CA: score=30.02 buy_ready=False sector_rank=1 price=6.48 support=5.02 resistance=6.49 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=60.34 liquidity=66857199.32 spike=1.81
- RMDA.CA: score=11.18 buy_ready=False sector_rank=14 price=5.13 support=4.86 resistance=5.72 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=29.57 liquidity=15648224.03 spike=0.62
- ROTO.CA: score=17.79 buy_ready=False sector_rank=11 price=33.31 support=28.7 resistance=36.8 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=46.78 liquidity=8390955.9 spike=0.92
- RREI.CA: score=19.02 buy_ready=False sector_rank=11 price=2.79 support=2.41 resistance=3.06 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=40.57 liquidity=9576591.17 spike=1.02
- RTVC.CA: score=11.4 buy_ready=False sector_rank=11 price=3.11 support=2.66 resistance=3.15 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- RUBX.CA: score=16.4 buy_ready=False sector_rank=11 price=12.85 support=11.75 resistance=15.98 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=45.88 liquidity=18111394.49 spike=0.46
- SAUD.CA: score=22.58 buy_ready=False sector_rank=7 price=22.8 support=19.3 resistance=24.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=56.57 liquidity=9179142.89 spike=0.42
- SCEM.CA: score=21.4 buy_ready=False sector_rank=6 price=98.81 support=85.05 resistance=106.55 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=54.85 liquidity=38383731.65 spike=0.83
- SCFM.CA: score=9.23 buy_ready=False sector_rank=11 price=216.99 support=193.4 resistance=240.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=45.56 liquidity=1833782.54 spike=0.55
- SCTS.CA: score=1.49 buy_ready=False sector_rank=12 price=460.09 support=445.25 resistance=547.9 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=23.08 liquidity=1085812.39 spike=0.38
- SDTI.CA: score=19.98 buy_ready=False sector_rank=11 price=84.0 support=80.22 resistance=90.99 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=41.94 liquidity=24741612.0 spike=1.29
- SEIG.CA: score=10.47 buy_ready=False sector_rank=11 price=218.77 support=211.5 resistance=280.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=42.4 liquidity=1074817.03 spike=0.11
- SIPC.CA: score=11.4 buy_ready=False sector_rank=11 price=4.8 support=4.2 resistance=5.89 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=32.74 liquidity=22638821.7 spike=0.63
- SKPC.CA: score=20.24 buy_ready=False sector_rank=16 price=15.1 support=13.85 resistance=15.45 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=52.05 liquidity=55438081.0 spike=1.8
- SMFR.CA: score=15.11 buy_ready=False sector_rank=11 price=215.22 support=178.0 resistance=264.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=44.69 liquidity=1714442.53 spike=0.19
- SNFC.CA: score=18.44 buy_ready=False sector_rank=11 price=11.21 support=10.45 resistance=11.48 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=51.3 liquidity=5040262.64 spike=0.54
- SPIN.CA: score=15.84 buy_ready=False sector_rank=9 price=15.67 support=13.3 resistance=16.48 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=51.68 liquidity=2438737.78 spike=0.44
- SPMD.CA: score=6.56 buy_ready=False sector_rank=11 price=0.33 support=0.31 resistance=0.37 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=32.14 liquidity=4155271.3 spike=0.4
- SUGR.CA: score=14.83 buy_ready=False sector_rank=13 price=50.11 support=46.5 resistance=55.99 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=59.59 liquidity=4507695.21 spike=0.22
- SVCE.CA: score=10.4 buy_ready=False sector_rank=11 price=8.75 support=7.97 resistance=10.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=31.0 liquidity=42185167.5 spike=0.75
- SWDY.CA: score=21.4 buy_ready=False sector_rank=10 price=117.01 support=106.0 resistance=123.45 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=40.12 liquidity=36967086.98 spike=0.82
- TALM.CA: score=16.33 buy_ready=False sector_rank=12 price=20.24 support=17.9 resistance=21.5 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=36.4 liquidity=4930200.82 spike=0.33
- TMGH.CA: score=29.4 buy_ready=False sector_rank=4 price=86.0 support=76.5 resistance=86.48 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=56.34 liquidity=1016810078.0 spike=4.02
- TRTO.CA: score=8.4 buy_ready=False sector_rank=11 price=0.06 support=0.05 resistance=0.06 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=58.33 liquidity=489.78 spike=0.14
- UEFM.CA: score=6.16 buy_ready=False sector_rank=11 price=474.75 support=422.11 resistance=540.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=44.84 liquidity=759600.0 spike=0.46
- UEGC.CA: score=17.4 buy_ready=False sector_rank=11 price=1.46 support=1.3 resistance=1.59 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=40.91 liquidity=17748159.04 spike=0.75
- UNIP.CA: score=27.22 buy_ready=False sector_rank=11 price=0.33 support=0.27 resistance=0.33 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=57.72 liquidity=11338653.57 spike=1.91
- UNIT.CA: score=25.03 buy_ready=False sector_rank=4 price=17.08 support=14.16 resistance=19.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=38.54 liquidity=9273039.4 spike=2.18
- WCDF.CA: score=7.65 buy_ready=False sector_rank=11 price=508.9 support=489.0 resistance=565.0 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=38.6 liquidity=250378.8 spike=0.26
- WKOL.CA: score=8.92 buy_ready=False sector_rank=11 price=167.32 support=157.33 resistance=194.85 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=40.47 liquidity=1522110.11 spike=0.16
- ZEOT.CA: score=23.4 buy_ready=False sector_rank=11 price=13.08 support=9.87 resistance=13.98 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=63.21 liquidity=18939355.93 spike=0.91
- ZMID.CA: score=19.12 buy_ready=False sector_rank=4 price=6.65 support=6.01 resistance=7.2 source=Yahoo Finance as_of=2026-11-29T22:00:00+00:00 freshness=FRESH RSI=45.37 liquidity=126421628.96 spike=1.36

## Backtesting Lite
- COPR.CA: 180d return=54.36%, max drawdown=-33.46%, MA20>MA50 days last20=0, as_of=2026-11-29T22:00:00+00:00
- RAYA.CA: 180d return=19.34%, max drawdown=-37.27%, MA20>MA50 days last20=0, as_of=2026-11-29T22:00:00+00:00
- TMGH.CA: 180d return=9.21%, max drawdown=-23.43%, MA20>MA50 days last20=0, as_of=2026-11-29T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- COPR.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Copper for Commercial Investment & Real Estate Development summary=Evidence rejected for COPR.CA: source text did not clearly match COPR.CA / Copper for Commercial Investment & Real Estate Development.
- RAYA.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Raya Holding summary=Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- TMGH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Talaat Moustafa Group Holding summary=Evidence rejected for TMGH.CA: source text did not clearly match TMGH.CA / Talaat Moustafa Group Holding.
- EFID.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Edita Food Industries summary=Evidence rejected for EFID.CA: source text did not clearly match EFID.CA / Edita Food Industries.
- ADIB.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Abu Dhabi Islamic Bank Egypt summary=Evidence rejected for ADIB.CA: source text did not clearly match ADIB.CA / Abu Dhabi Islamic Bank Egypt.
- AFDI.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Al Ahly for Development & Investment summary=Evidence rejected for AFDI.CA: source text did not clearly match AFDI.CA / Al Ahly for Development & Investment.
- ASCM.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=ASEC Company for Mining ASCOM, S.A.E summary=Evidence rejected for ASCM.CA: source text did not clearly match ASCM.CA / ASEC Company for Mining ASCOM, S.A.E.
- AJWA.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=AJWA For Food Industries Co. Egypt summary=Evidence rejected for AJWA.CA: source text did not clearly match AJWA.CA / AJWA For Food Industries Co. Egypt.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for COPR.CA.
- No Yahoo or Mubasher evidence found for COPR.CA.
- Evidence rejected for COPR.CA: source text did not clearly match COPR.CA / Copper for Commercial Investment & Real Estate Development.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for RAYA.CA.
- No Yahoo or Mubasher evidence found for RAYA.CA.
- Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- Mubasher stock page returned no evidence titles for TMGH.CA.
- No Yahoo or Mubasher evidence found for TMGH.CA.
- Evidence rejected for TMGH.CA: source text did not clearly match TMGH.CA / Talaat Moustafa Group Holding.
- Mubasher stock page returned no evidence titles for EFID.CA.
- No Yahoo or Mubasher evidence found for EFID.CA.
- Evidence rejected for EFID.CA: source text did not clearly match EFID.CA / Edita Food Industries.
- Mubasher stock page returned no evidence titles for ADIB.CA.
- No Yahoo or Mubasher evidence found for ADIB.CA.
- Evidence rejected for ADIB.CA: source text did not clearly match ADIB.CA / Abu Dhabi Islamic Bank Egypt.
- Mubasher stock page returned no evidence titles for AFDI.CA.
- No Yahoo or Mubasher evidence found for AFDI.CA.
- Evidence rejected for AFDI.CA: source text did not clearly match AFDI.CA / Al Ahly for Development & Investment.
- Mubasher stock page returned no evidence titles for ASCM.CA.
- No Yahoo or Mubasher evidence found for ASCM.CA.
- Evidence rejected for ASCM.CA: source text did not clearly match ASCM.CA / ASEC Company for Mining ASCOM, S.A.E.
- Mubasher stock page returned no evidence titles for AJWA.CA.
- No Yahoo or Mubasher evidence found for AJWA.CA.
- Evidence rejected for AJWA.CA: source text did not clearly match AJWA.CA / AJWA For Food Industries Co. Egypt.
