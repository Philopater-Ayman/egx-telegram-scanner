# Telegram-First EGX Scanner Report

Scan phase: Pre-market risk check
Generated UTC: 2026-12-07T17:32:46.915204+00:00
Generated Cairo: 2026-12-07 19:32
Run timing: target 08:45 Cairo | generated Cairo 2026-12-07 19:32 | cron 45 5 * * 0-4
Trigger: scheduled cron=45 5 * * 0-4 mapped to pre_market; Cairo now 2026-12-07 19:30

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
- EGX30 regime: BEARISH / above MA20 40.0% / above MA50 45.0%
- EGX70 regime: BEARISH / above MA20 27.5% / above MA50 30.0%
- Sector breadth: 19.05%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- EAST.CA: liquidity=816696143.27 spike=2.52 score=20.47
- FWRY.CA: liquidity=283876008.13 spike=2.72 score=29.84
- MPCO.CA: liquidity=241482441.7 spike=2.42 score=27.24
- CCAP.CA: liquidity=213242470.56 spike=0.67 score=11.63
- ABUK.CA: liquidity=211041262.46 spike=1.18 score=9.41

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- CICH.CA: spike=8.26 liquidity=22459070.0 outlook=WEAK_OR_RISKY score=23.72 buy_ready=False
- ASPI.CA: spike=5.69 liquidity=171316602.58 outlook=BULLISH_WATCH score=78.77 buy_ready=False
- SUGR.CA: spike=4.49 liquidity=107917302.62 outlook=BULLISH_WATCH score=87.57 buy_ready=False
- FWRY.CA: spike=2.72 liquidity=283876008.13 outlook=BULLISH_WATCH score=93.55 buy_ready=False
- EAST.CA: spike=2.52 liquidity=816696143.27 outlook=NEUTRAL score=46.57 buy_ready=False

## Sector Leaderboard
- #1 Technology & Distribution: score=13.44 5d=6.61% 20d=18.04% aboveMA50=100.0%
- #2 Fintech & Payments: score=7.55 5d=1.76% 20d=3.65% aboveMA50=50.0%
- #3 Agriculture & Food Production: score=5.99 5d=3.29% 20d=-1.82% aboveMA50=50.0%
- #4 Education: score=5.36 5d=2.66% 20d=-1.61% aboveMA50=66.67%
- #5 Real Estate: score=4.43 5d=1.1% 20d=0.86% aboveMA50=38.46%
- #6 Banking & Financials: score=4.24 5d=1.22% 20d=1.98% aboveMA50=40.0%
- #7 Textiles: score=3.84 5d=-1.58% 20d=3.7% aboveMA50=50.0%
- #8 Food, Beverages & Tobacco: score=3.57 5d=-0.36% 20d=2.35% aboveMA50=57.14%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- MPCO.CA: BULLISH_WATCH score=100 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=No major short-term scanner risk flags.
- FWRY.CA: BULLISH_WATCH score=93.55 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=momentum is extended; close to resistance
- SCEM.CA: BULLISH_WATCH score=90.77 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- SDTI.CA: BULLISH_WATCH score=89.77 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- SUGR.CA: BULLISH_WATCH score=87.57 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- ICID.CA: BULLISH_WATCH score=83.77 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- FAIT.CA: BULLISH_WATCH score=80.24 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- ARAB.CA: BULLISH_WATCH score=79.43 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=below MA20
- OCDI.CA: BULLISH_WATCH score=79.43 liquidity=TRADEABLE sector=IMPROVING risk=No major short-term scanner risk flags.
- MENA.CA: BULLISH_WATCH score=79.43 liquidity=TRADEABLE sector=IMPROVING risk=No major short-term scanner risk flags.

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=9.51 buy_ready=False sector_rank=12 price=222.42 support=201.06 resistance=269.99 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=39.21 liquidity=3805606.17 spike=0.39
- ABUK.CA: score=9.41 buy_ready=False sector_rank=11 price=72.45 support=68.05 resistance=84.6 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=31.82 liquidity=211041262.46 spike=1.18
- ACAMD.CA: score=9.39 buy_ready=False sector_rank=12 price=1.84 support=1.82 resistance=2.1 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=34.48 liquidity=100295179.98 spike=1.34
- ACGC.CA: score=9.11 buy_ready=False sector_rank=7 price=13.5 support=12.74 resistance=14.2 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=48.61 liquidity=3569224.5 spike=0.42
- ADCI.CA: score=1.62 buy_ready=False sector_rank=12 price=230.65 support=217.26 resistance=266.29 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=19.26 liquidity=1909781.95 spike=0.92
- ADIB.CA: score=17.7 buy_ready=False sector_rank=6 price=47.08 support=44.5 resistance=50.44 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=39.37 liquidity=23324751.15 spike=0.39
- ADPC.CA: score=10.67 buy_ready=False sector_rank=12 price=2.95 support=2.71 resistance=3.25 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=48.72 liquidity=4962917.83 spike=0.72
- AFDI.CA: score=19.99 buy_ready=False sector_rank=12 price=51.02 support=40.0 resistance=54.9 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=69.08 liquidity=10352315.23 spike=1.14
- AFMC.CA: score=7.76 buy_ready=False sector_rank=12 price=130.18 support=125.01 resistance=166.23 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=34.33 liquidity=8047076.25 spike=0.33
- AJWA.CA: score=19.71 buy_ready=False sector_rank=12 price=318.0 support=206.4 resistance=327.7 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=73.74 liquidity=20677950.0 spike=0.28
- ALCN.CA: score=8.61 buy_ready=False sector_rank=9 price=31.13 support=30.35 resistance=33.89 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=37.09 liquidity=3200226.17 spike=0.31
- ALUM.CA: score=8.17 buy_ready=False sector_rank=12 price=19.88 support=17.93 resistance=22.5 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=45.13 liquidity=463064.82 spike=0.13
- AMER.CA: score=17.77 buy_ready=False sector_rank=5 price=4.03 support=3.37 resistance=4.74 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=44.93 liquidity=71614598.86 spike=0.73
- AMES.CA: score=8.71 buy_ready=False sector_rank=12 price=35.37 support=34.51 resistance=54.49 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=22.93 liquidity=109990156.42 spike=0.41
- AMIA.CA: score=9.71 buy_ready=False sector_rank=12 price=15.59 support=14.5 resistance=18.43 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=32.17 liquidity=10528737.78 spike=0.93
- AMOC.CA: score=9.58 buy_ready=False sector_rank=15 price=11.8 support=11.54 resistance=13.77 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=20.9 liquidity=46921272.96 spike=0.46
- APSW.CA: score=1.01 buy_ready=False sector_rank=12 price=7.34 support=7.21 resistance=8.07 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=17.24 liquidity=306026.63 spike=0.89
- ARAB.CA: score=23.01 buy_ready=False sector_rank=5 price=0.26 support=0.24 resistance=0.29 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=56.82 liquidity=162274721.05 spike=2.12
- ARCC.CA: score=20.11 buy_ready=False sector_rank=10 price=67.16 support=64.35 resistance=74.2 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=40.32 liquidity=20638806.41 spike=0.91
- AREH.CA: score=17.71 buy_ready=False sector_rank=12 price=1.12 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=54.0 liquidity=11462453.01 spike=0.66
- ASCM.CA: score=21.71 buy_ready=False sector_rank=12 price=54.85 support=42.51 resistance=61.9 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=64.21 liquidity=11244907.89 spike=0.45
- ASPI.CA: score=22.71 buy_ready=False sector_rank=12 price=0.33 support=0.29 resistance=0.36 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=54.13 liquidity=171316602.58 spike=5.69
- ATLC.CA: score=4.99 buy_ready=False sector_rank=18 price=5.09 support=4.9 resistance=6.06 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=34.83 liquidity=4698034.51 spike=0.41
- ATQA.CA: score=18.05 buy_ready=False sector_rank=11 price=10.06 support=9.36 resistance=11.01 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=43.6 liquidity=33306377.77 spike=0.66
- AXPH.CA: score=17.57 buy_ready=False sector_rank=12 price=1302.77 support=1238.91 resistance=1415.42 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=39.34 liquidity=10121220.28 spike=2.43
- BINV.CA: score=9.12 buy_ready=False sector_rank=14 price=52.95 support=49.0 resistance=57.98 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=56.9 liquidity=490581.76 spike=0.07
- BIOC.CA: score=17.71 buy_ready=False sector_rank=12 price=367.2 support=307.41 resistance=446.13 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=43.06 liquidity=42814787.02 spike=0.23
- BTFH.CA: score=10.29 buy_ready=False sector_rank=18 price=2.13 support=2.08 resistance=2.59 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=22.45 liquidity=49781512.8 spike=0.54
- CAED.CA: score=15.91 buy_ready=False sector_rank=12 price=101.71 support=89.03 resistance=116.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=51.82 liquidity=4197775.08 spike=0.18
- CANA.CA: score=19.28 buy_ready=False sector_rank=6 price=33.25 support=31.17 resistance=34.89 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=55.4 liquidity=25684627.5 spike=1.29
- CCAP.CA: score=11.63 buy_ready=False sector_rank=14 price=5.7 support=5.47 resistance=6.35 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=34.62 liquidity=213242470.56 spike=0.67
- CCRS.CA: score=20.41 buy_ready=False sector_rank=12 price=2.23 support=1.85 resistance=2.49 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=69.49 liquidity=28009170.42 spike=1.35
- CEFM.CA: score=5.12 buy_ready=False sector_rank=12 price=120.74 support=113.3 resistance=138.99 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=40.94 liquidity=409308.59 spike=0.24
- CERA.CA: score=15.71 buy_ready=False sector_rank=12 price=1.01 support=0.96 resistance=1.19 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=37.5 liquidity=13124741.82 spike=0.45
- CFGH.CA: score=2.67 buy_ready=False sector_rank=12 price=0.11 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=4183.7 spike=1.98
- CICH.CA: score=15.29 buy_ready=False sector_rank=18 price=10.0 support=9.62 resistance=10.87 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=20.9 liquidity=22459070.0 spike=8.26
- CIEB.CA: score=17.11 buy_ready=False sector_rank=6 price=23.52 support=21.9 resistance=24.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=51.33 liquidity=4418490.81 spike=0.42
- CIRA.CA: score=19.91 buy_ready=False sector_rank=4 price=38.97 support=35.8 resistance=40.11 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=46.56 liquidity=6763516.5 spike=0.38
- CLHO.CA: score=15.66 buy_ready=False sector_rank=13 price=13.91 support=13.12 resistance=15.15 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=46.09 liquidity=23721932.91 spike=0.83
- CNFN.CA: score=6.99 buy_ready=False sector_rank=18 price=3.93 support=3.63 resistance=4.32 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=43.59 liquidity=1705627.89 spike=0.31
- COMI.CA: score=14.7 buy_ready=False sector_rank=6 price=125.5 support=123.86 resistance=131.36 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=36.21 liquidity=40167279.0 spike=0.12
- COPR.CA: score=20.77 buy_ready=False sector_rank=12 price=0.49 support=0.36 resistance=0.54 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=67.56 liquidity=65655324.23 spike=1.53
- COSG.CA: score=11.41 buy_ready=False sector_rank=12 price=1.32 support=1.27 resistance=1.49 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=47.27 liquidity=5701358.75 spike=0.31
- CPCI.CA: score=1.92 buy_ready=False sector_rank=12 price=540.16 support=530.51 resistance=581.66 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=22.55 liquidity=2214655.89 spike=0.83
- CSAG.CA: score=18.79 buy_ready=False sector_rank=9 price=34.34 support=29.39 resistance=36.81 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=59.24 liquidity=6382981.87 spike=0.76
- DAPH.CA: score=11.13 buy_ready=False sector_rank=12 price=88.07 support=79.01 resistance=98.1 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=46.42 liquidity=3420991.07 spike=0.17
- DEIN.CA: score=13.71 buy_ready=False sector_rank=12 price=10.35 support=7.9 resistance=12.42 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- DOMT.CA: score=7.95 buy_ready=False sector_rank=8 price=24.55 support=22.77 resistance=26.5 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=47.13 liquidity=522006.63 spike=0.22
- DSCW.CA: score=7.15 buy_ready=False sector_rank=12 price=1.43 support=1.38 resistance=1.66 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=31.71 liquidity=6438461.79 spike=0.54
- DTPP.CA: score=15.71 buy_ready=False sector_rank=12 price=56.41 support=47.21 resistance=69.99 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=37.64 liquidity=10079959.28 spike=0.21
- EALR.CA: score=8.33 buy_ready=False sector_rank=12 price=290.88 support=274.0 resistance=337.99 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=47.48 liquidity=2617338.28 spike=0.51
- EASB.CA: score=1.6 buy_ready=False sector_rank=12 price=5.6 support=5.34 resistance=7.2 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=27.82 liquidity=889375.18 spike=0.19
- EAST.CA: score=20.47 buy_ready=False sector_rank=8 price=33.48 support=31.6 resistance=36.09 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=37.45 liquidity=816696143.27 spike=2.52
- EBSC.CA: score=6.47 buy_ready=False sector_rank=12 price=1.53 support=1.4 resistance=1.7 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=42.86 liquidity=763242.02 spike=0.29
- ECAP.CA: score=7.16 buy_ready=False sector_rank=12 price=27.8 support=26.86 resistance=30.4 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=38.85 liquidity=1448574.56 spike=0.64
- EDFM.CA: score=2.25 buy_ready=False sector_rank=12 price=356.46 support=312.0 resistance=378.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=30.89 liquidity=1118214.99 spike=1.71
- EEII.CA: score=20.26 buy_ready=False sector_rank=12 price=2.06 support=1.73 resistance=2.29 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=52.63 liquidity=9553966.61 spike=0.65
- EFIC.CA: score=18.95 buy_ready=False sector_rank=11 price=158.1 support=146.11 resistance=174.88 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=42.89 liquidity=9901487.18 spike=0.61
- EFID.CA: score=21.43 buy_ready=False sector_rank=8 price=21.2 support=18.9 resistance=22.03 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=54.8 liquidity=11343844.81 spike=0.24
- EFIH.CA: score=19.28 buy_ready=False sector_rank=2 price=23.51 support=23.1 resistance=26.18 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=37.66 liquidity=78442291.26 spike=1.44
- EGAL.CA: score=9.05 buy_ready=False sector_rank=11 price=291.5 support=285.32 resistance=318.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=28.76 liquidity=40025282.0 spike=0.68
- EGAS.CA: score=10.14 buy_ready=False sector_rank=15 price=49.17 support=47.61 resistance=61.68 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=46.44 liquidity=4560615.67 spike=0.98
- EGBE.CA: score=12.13 buy_ready=False sector_rank=6 price=0.5 support=0.48 resistance=0.51 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=55.42 liquidity=75617.69 spike=1.18
- EGCH.CA: score=16.05 buy_ready=False sector_rank=11 price=10.29 support=9.61 resistance=11.3 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=41.18 liquidity=15577464.99 spike=0.53
- EGSA.CA: score=2.28 buy_ready=False sector_rank=19 price=8.92 support=8.85 resistance=9.12 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=16.67 liquidity=642.24 spike=0.06
- EGTS.CA: score=18.77 buy_ready=False sector_rank=5 price=13.0 support=11.71 resistance=14.45 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=45.97 liquidity=21249436.0 spike=0.9
- EHDR.CA: score=9.14 buy_ready=False sector_rank=12 price=2.06 support=1.9 resistance=2.28 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=42.19 liquidity=3434790.34 spike=0.51
- ELEC.CA: score=10.08 buy_ready=False sector_rank=16 price=1.57 support=1.5 resistance=1.78 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=28.21 liquidity=9619214.48 spike=0.5
- ELKA.CA: score=11.47 buy_ready=False sector_rank=12 price=1.42 support=1.38 resistance=1.63 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=39.58 liquidity=6761535.7 spike=0.52
- ELNA.CA: score=7.71 buy_ready=False sector_rank=12 price=41.28 support=39.22 resistance=44.2 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ELSH.CA: score=14.09 buy_ready=False sector_rank=12 price=10.86 support=10.01 resistance=11.8 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=43.21 liquidity=4380152.8 spike=0.3
- ELWA.CA: score=0.92 buy_ready=False sector_rank=12 price=1.08 support=1.06 resistance=1.4 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=31.58 liquidity=207055.45 spike=0.2
- EMFD.CA: score=22.77 buy_ready=False sector_rank=5 price=12.8 support=11.5 resistance=13.09 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=16951155.45 spike=0.26
- ENGC.CA: score=15.06 buy_ready=False sector_rank=12 price=36.92 support=34.4 resistance=43.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=36.24 liquidity=8348977.63 spike=0.42
- EOSB.CA: score=10.61 buy_ready=False sector_rank=12 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=85199.59 spike=1.41
- EPCO.CA: score=7.45 buy_ready=False sector_rank=12 price=8.47 support=8.02 resistance=9.98 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=43.48 liquidity=1746717.34 spike=0.45
- EPPK.CA: score=7.71 buy_ready=False sector_rank=12 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=9.28 buy_ready=False sector_rank=19 price=129.5 support=126.0 resistance=147.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=22.96 liquidity=75527119.5 spike=0.15
- ETRS.CA: score=10.63 buy_ready=False sector_rank=12 price=10.93 support=10.61 resistance=11.58 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=49.39 liquidity=2924496.46 spike=0.18
- EXPA.CA: score=9.7 buy_ready=False sector_rank=6 price=13.66 support=13.55 resistance=15.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=23.08 liquidity=12119028.92 spike=0.77
- FAIT.CA: score=13.95 buy_ready=False sector_rank=6 price=48.09 support=43.07 resistance=50.93 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=60.15 liquidity=1251013.26 spike=0.38
- FAITA.CA: score=14.71 buy_ready=False sector_rank=6 price=1.01 support=0.98 resistance=1.03 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=62.86 liquidity=17345.74 spike=0.5
- FERC.CA: score=8.16 buy_ready=False sector_rank=11 price=65.37 support=61.0 resistance=72.69 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=47.48 liquidity=2110732.02 spike=0.27
- FWRY.CA: score=29.84 buy_ready=False sector_rank=2 price=18.62 support=16.65 resistance=18.8 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=63.92 liquidity=283876008.13 spike=2.72
- GBCO.CA: score=14.55 buy_ready=False sector_rank=21 price=21.86 support=21.1 resistance=23.67 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=36.52 liquidity=18377680.65 spike=0.27
- GDWA.CA: score=8.77 buy_ready=False sector_rank=12 price=0.53 support=0.45 resistance=0.59 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=40.88 liquidity=3064797.77 spike=0.4
- GGCC.CA: score=11.03 buy_ready=False sector_rank=12 price=0.52 support=0.5 resistance=0.62 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=36.31 liquidity=5323318.24 spike=0.34
- GIHD.CA: score=10.56 buy_ready=False sector_rank=12 price=48.81 support=45.17 resistance=57.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=43.51 liquidity=4853812.97 spike=0.32
- GMCI.CA: score=-1.27 buy_ready=False sector_rank=12 price=1.53 support=1.4 resistance=1.75 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=12.9 liquidity=23771.61 spike=0.07
- GRCA.CA: score=11.07 buy_ready=False sector_rank=12 price=32.72 support=28.01 resistance=37.32 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=49.14 liquidity=2364150.97 spike=0.19
- GSSC.CA: score=-0.82 buy_ready=False sector_rank=12 price=229.71 support=223.0 resistance=296.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=19.82 liquidity=474580.87 spike=0.18
- GTWL.CA: score=8.71 buy_ready=False sector_rank=12 price=49.7 support=49.7 resistance=158.99 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=17.3 liquidity=14594156.72 spike=0.07
- HDBK.CA: score=14.7 buy_ready=False sector_rank=6 price=101.32 support=97.31 resistance=111.2 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=37.79 liquidity=13874355.48 spike=0.25
- HELI.CA: score=16.77 buy_ready=False sector_rank=5 price=6.34 support=6.03 resistance=7.2 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=35.11 liquidity=39575105.15 spike=0.77
- HRHO.CA: score=16.29 buy_ready=False sector_rank=18 price=26.6 support=22.92 resistance=27.36 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=78.03 liquidity=58364071.64 spike=0.4
- ICID.CA: score=19.42 buy_ready=False sector_rank=12 price=17.87 support=16.01 resistance=18.5 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=61.07 liquidity=5493399.09 spike=2.11
- IDRE.CA: score=8.07 buy_ready=False sector_rank=12 price=39.87 support=38.01 resistance=47.25 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=40.54 liquidity=2364171.33 spike=0.37
- IFAP.CA: score=4.85 buy_ready=False sector_rank=3 price=15.83 support=15.39 resistance=18.1 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=33.97 liquidity=1450946.13 spike=0.29
- INFI.CA: score=17.71 buy_ready=False sector_rank=12 price=135.74 support=115.05 resistance=178.25 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=40.23 liquidity=59543439.33 spike=0.8
- IRON.CA: score=13.01 buy_ready=False sector_rank=11 price=24.81 support=23.5 resistance=27.22 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=44.23 liquidity=4961875.84 spike=0.62
- ISMA.CA: score=10.1 buy_ready=False sector_rank=12 price=20.73 support=18.1 resistance=22.54 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=46.47 liquidity=2389319.02 spike=0.23
- ISMQ.CA: score=14.04 buy_ready=False sector_rank=11 price=6.9 support=6.32 resistance=7.34 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=46.26 liquidity=5986591.88 spike=0.65
- ISPH.CA: score=15.66 buy_ready=False sector_rank=13 price=10.2 support=9.7 resistance=10.72 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=39.62 liquidity=19950710.03 spike=0.48
- JUFO.CA: score=9.43 buy_ready=False sector_rank=8 price=22.09 support=21.57 resistance=25.51 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=27.65 liquidity=10400369.69 spike=0.45
- KABO.CA: score=22.54 buy_ready=False sector_rank=7 price=7.61 support=6.66 resistance=8.22 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=61.4 liquidity=15046560.75 spike=0.56
- KWIN.CA: score=6.45 buy_ready=False sector_rank=12 price=65.7 support=63.61 resistance=85.83 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=40.62 liquidity=2741135.27 spike=0.3
- KZPC.CA: score=7.37 buy_ready=False sector_rank=12 price=10.66 support=9.9 resistance=14.77 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=32.07 liquidity=8657913.3 spike=0.56
- LCSW.CA: score=18.11 buy_ready=False sector_rank=10 price=39.84 support=35.57 resistance=44.38 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=47.72 liquidity=11180458.6 spike=0.48
- LUTS.CA: score=8.71 buy_ready=False sector_rank=12 price=0.59 support=0.57 resistance=0.84 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=24.11 liquidity=43753019.74 spike=0.74
- MAAL.CA: score=15.71 buy_ready=False sector_rank=12 price=6.18 support=5.66 resistance=7.55 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=36.16 liquidity=17663267.63 spike=0.47
- MASR.CA: score=15.71 buy_ready=False sector_rank=12 price=6.45 support=6.0 resistance=7.11 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=40.86 liquidity=18220585.11 spike=0.74
- MBSC.CA: score=10.11 buy_ready=False sector_rank=10 price=328.05 support=315.0 resistance=397.9 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=32.76 liquidity=24225835.5 spike=0.49
- MCQE.CA: score=13.24 buy_ready=False sector_rank=10 price=176.5 support=167.03 resistance=205.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=38.31 liquidity=7132718.0 spike=0.19
- MCRO.CA: score=8.71 buy_ready=False sector_rank=12 price=1.25 support=1.22 resistance=1.48 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=26.67 liquidity=12040986.25 spike=0.28
- MENA.CA: score=21.75 buy_ready=False sector_rank=5 price=6.65 support=5.75 resistance=7.9 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=51.96 liquidity=15694705.13 spike=1.49
- MEPA.CA: score=9.88 buy_ready=False sector_rank=12 price=1.31 support=1.25 resistance=1.5 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=41.46 liquidity=4167255.23 spike=0.47
- MFPC.CA: score=18.05 buy_ready=False sector_rank=11 price=39.2 support=36.02 resistance=45.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=50.82 liquidity=117077231.08 spike=0.61
- MFSC.CA: score=6.54 buy_ready=False sector_rank=12 price=34.12 support=32.01 resistance=39.48 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=44.96 liquidity=833688.05 spike=0.54
- MHOT.CA: score=5.8 buy_ready=False sector_rank=17 price=15.66 support=14.22 resistance=17.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=41.04 liquidity=338694.48 spike=0.05
- MICH.CA: score=15.78 buy_ready=False sector_rank=12 price=45.26 support=39.5 resistance=48.5 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=45.78 liquidity=4074169.27 spike=0.38
- MILS.CA: score=3.59 buy_ready=False sector_rank=12 price=131.21 support=124.0 resistance=163.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=30.27 liquidity=2883471.11 spike=0.38
- MIPH.CA: score=11.81 buy_ready=False sector_rank=13 price=783.19 support=748.0 resistance=820.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=57.04 liquidity=148806.1 spike=0.15
- MOED.CA: score=17.81 buy_ready=False sector_rank=12 price=0.52 support=0.44 resistance=0.54 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=55.17 liquidity=13547915.7 spike=1.05
- MOIL.CA: score=0.01 buy_ready=False sector_rank=15 price=0.66 support=0.63 resistance=0.71 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=33.67 liquidity=256353.13 spike=1.09
- MOIN.CA: score=8.53 buy_ready=False sector_rank=12 price=29.99 support=28.0 resistance=35.5 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=42.99 liquidity=3819226.47 spike=0.37
- MOSC.CA: score=12.42 buy_ready=False sector_rank=12 price=279.22 support=250.1 resistance=309.1 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=55.49 liquidity=715640.86 spike=0.06
- MPCI.CA: score=17.71 buy_ready=False sector_rank=12 price=314.11 support=300.43 resistance=362.04 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=39.57 liquidity=46929288.25 spike=0.48
- MPCO.CA: score=27.24 buy_ready=False sector_rank=3 price=2.08 support=1.83 resistance=2.58 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=55.93 liquidity=241482441.7 spike=2.42
- MPRC.CA: score=21.71 buy_ready=False sector_rank=12 price=38.66 support=33.51 resistance=40.8 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=49.95 liquidity=13634608.75 spike=0.56
- MTIE.CA: score=9.84 buy_ready=False sector_rank=21 price=6.63 support=6.15 resistance=7.72 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=42.51 liquidity=5295792.15 spike=0.14
- NAHO.CA: score=-1.29 buy_ready=False sector_rank=12 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=27.27 liquidity=1638.04 spike=0.14
- NCCW.CA: score=6.2 buy_ready=False sector_rank=12 price=5.26 support=5.07 resistance=6.34 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=30.57 liquidity=5490056.86 spike=0.33
- NEDA.CA: score=9.74 buy_ready=False sector_rank=12 price=2.46 support=2.34 resistance=2.54 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=29596.26 spike=0.2
- NHPS.CA: score=8.17 buy_ready=False sector_rank=12 price=59.52 support=53.38 resistance=69.97 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=44.34 liquidity=2465020.82 spike=0.42
- NINH.CA: score=6.81 buy_ready=False sector_rank=12 price=14.86 support=13.71 resistance=18.5 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=37.42 liquidity=1098792.95 spike=0.12
- NIPH.CA: score=9.66 buy_ready=False sector_rank=13 price=255.02 support=250.01 resistance=364.88 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=22.53 liquidity=71487717.64 spike=0.54
- OBRI.CA: score=8.5 buy_ready=False sector_rank=12 price=22.71 support=20.25 resistance=26.2 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=43.32 liquidity=2792126.26 spike=0.36
- OCDI.CA: score=22.77 buy_ready=False sector_rank=5 price=25.23 support=22.16 resistance=26.64 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=46.24 liquidity=26123671.36 spike=0.88
- OCPH.CA: score=-0.15 buy_ready=False sector_rank=12 price=186.44 support=180.0 resistance=224.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=29.76 liquidity=1139148.41 spike=0.28
- ODIN.CA: score=7.06 buy_ready=False sector_rank=12 price=2.09 support=1.94 resistance=2.28 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=46.34 liquidity=1355661.72 spike=0.2
- OFH.CA: score=10.09 buy_ready=False sector_rank=12 price=0.73 support=0.67 resistance=0.81 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=48.5 liquidity=3378948.13 spike=0.21
- OIH.CA: score=15.63 buy_ready=False sector_rank=14 price=1.57 support=1.46 resistance=1.8 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=38.6 liquidity=14530650.36 spike=0.4
- OLFI.CA: score=9.48 buy_ready=False sector_rank=8 price=20.04 support=19.32 resistance=21.24 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=39.74 liquidity=3047022.02 spike=0.47
- ORAS.CA: score=5.0 buy_ready=False sector_rank=20 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=18.77 buy_ready=False sector_rank=5 price=11.0 support=9.52 resistance=11.4 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=60.91 liquidity=57644796.0 spike=0.63
- ORWE.CA: score=5.61 buy_ready=False sector_rank=7 price=23.62 support=23.6 resistance=26.75 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=16.47 liquidity=6075914.54 spike=0.39
- PHAR.CA: score=16.66 buy_ready=False sector_rank=13 price=102.61 support=98.11 resistance=113.97 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=43.84 liquidity=37129839.16 spike=0.76
- PHDC.CA: score=16.77 buy_ready=False sector_rank=5 price=11.1 support=10.81 resistance=12.8 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=36.93 liquidity=33203986.14 spike=0.26
- PHTV.CA: score=11.73 buy_ready=False sector_rank=12 price=335.0 support=312.0 resistance=349.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=62.27 liquidity=25125.0 spike=0.02
- POUL.CA: score=11.43 buy_ready=False sector_rank=8 price=6.81 support=6.63 resistance=10.4 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=25.1 liquidity=41330243.77 spike=0.42
- PRCL.CA: score=10.84 buy_ready=False sector_rank=10 price=18.78 support=16.78 resistance=23.06 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=46.96 liquidity=4733837.21 spike=0.2
- PRDC.CA: score=11.81 buy_ready=False sector_rank=5 price=6.4 support=5.8 resistance=7.08 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=50.1 liquidity=5038278.48 spike=0.31
- PRMH.CA: score=13.85 buy_ready=False sector_rank=12 price=2.04 support=1.84 resistance=2.66 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=41.89 liquidity=12470668.69 spike=1.07
- RACC.CA: score=15.16 buy_ready=False sector_rank=12 price=8.3 support=6.96 resistance=8.55 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=53.41 liquidity=4447721.1 spike=0.7
- RAKT.CA: score=-1.1 buy_ready=False sector_rank=12 price=21.36 support=20.31 resistance=23.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=192453.61 spike=0.95
- RAYA.CA: score=26.4 buy_ready=False sector_rank=1 price=6.61 support=5.43 resistance=6.75 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=64.5 liquidity=34081511.02 spike=0.79
- RMDA.CA: score=6.64 buy_ready=False sector_rank=13 price=5.07 support=4.92 resistance=5.72 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=31.52 liquidity=7981290.6 spike=0.41
- ROTO.CA: score=11.44 buy_ready=False sector_rank=12 price=30.55 support=29.52 resistance=36.8 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=36.7 liquidity=5732462.96 spike=0.74
- RREI.CA: score=8.43 buy_ready=False sector_rank=12 price=2.61 support=2.41 resistance=3.06 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=41.75 liquidity=2721848.83 spike=0.32
- RTVC.CA: score=9.71 buy_ready=False sector_rank=12 price=3.11 support=2.77 resistance=3.15 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- RUBX.CA: score=17.15 buy_ready=False sector_rank=12 price=13.11 support=12.03 resistance=15.98 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=42.3 liquidity=45666206.01 spike=1.22
- SAUD.CA: score=18.7 buy_ready=False sector_rank=6 price=22.0 support=20.4 resistance=24.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=45.55 liquidity=10137820.0 spike=0.45
- SCEM.CA: score=21.87 buy_ready=False sector_rank=10 price=98.9 support=92.15 resistance=106.55 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=46.93 liquidity=89215812.28 spike=1.88
- SCFM.CA: score=1.44 buy_ready=False sector_rank=12 price=210.0 support=205.51 resistance=240.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=27.02 liquidity=730170.0 spike=0.25
- SCTS.CA: score=15.57 buy_ready=False sector_rank=4 price=511.53 support=445.25 resistance=563.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=59.36 liquidity=2429767.49 spike=0.41
- SDTI.CA: score=23.65 buy_ready=False sector_rank=12 price=89.1 support=80.22 resistance=97.96 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=56.1 liquidity=53158484.69 spike=1.97
- SEIG.CA: score=11.99 buy_ready=False sector_rank=12 price=222.5 support=211.5 resistance=254.5 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=43.49 liquidity=4284015.0 spike=0.9
- SIPC.CA: score=8.7 buy_ready=False sector_rank=12 price=4.63 support=4.57 resistance=5.89 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=32.09 liquidity=8990191.6 spike=0.29
- SKPC.CA: score=16.05 buy_ready=False sector_rank=11 price=14.75 support=13.85 resistance=15.55 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=45.22 liquidity=16647130.25 spike=0.47
- SMFR.CA: score=18.98 buy_ready=False sector_rank=12 price=223.92 support=201.0 resistance=264.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=52.68 liquidity=7271354.1 spike=0.74
- SNFC.CA: score=21.63 buy_ready=False sector_rank=12 price=11.52 support=10.95 resistance=11.69 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=58.52 liquidity=7924354.87 spike=0.92
- SPIN.CA: score=15.99 buy_ready=False sector_rank=7 price=15.5 support=13.79 resistance=16.48 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=49.91 liquidity=3449974.5 spike=0.71
- SPMD.CA: score=4.12 buy_ready=False sector_rank=12 price=0.31 support=0.31 resistance=0.37 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=32.84 liquidity=3414744.87 spike=0.52
- SUGR.CA: score=29.43 buy_ready=False sector_rank=8 price=54.35 support=47.1 resistance=55.99 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=61.38 liquidity=107917302.62 spike=4.49
- SVCE.CA: score=15.71 buy_ready=False sector_rank=12 price=8.95 support=8.4 resistance=10.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=44.77 liquidity=50378761.33 spike=0.89
- SWDY.CA: score=17.46 buy_ready=False sector_rank=16 price=116.89 support=112.02 resistance=123.45 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=38.01 liquidity=15548590.83 spike=0.38
- TALM.CA: score=11.9 buy_ready=False sector_rank=4 price=19.85 support=19.15 resistance=21.5 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=45.95 liquidity=5758544.66 spike=0.53
- TMGH.CA: score=21.77 buy_ready=False sector_rank=5 price=87.3 support=76.6 resistance=89.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=58.72 liquidity=153897159.58 spike=0.57
- TRTO.CA: score=4.71 buy_ready=False sector_rank=12 price=0.06 support=0.06 resistance=0.06 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=1794.6 spike=0.58
- UEFM.CA: score=-0.84 buy_ready=False sector_rank=12 price=468.61 support=463.5 resistance=540.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=23.83 liquidity=454551.69 spike=0.4
- UEGC.CA: score=15.71 buy_ready=False sector_rank=12 price=1.41 support=1.37 resistance=1.59 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=38.1 liquidity=14560559.24 spike=0.7
- UNIP.CA: score=13.53 buy_ready=False sector_rank=12 price=0.32 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=54.95 liquidity=2823780.21 spike=0.5
- UNIT.CA: score=10.7 buy_ready=False sector_rank=5 price=16.31 support=14.16 resistance=19.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=44.96 liquidity=2930091.4 spike=0.7
- WCDF.CA: score=1.29 buy_ready=False sector_rank=12 price=498.12 support=466.66 resistance=565.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=22.8 liquidity=577321.07 spike=0.6
- WKOL.CA: score=8.21 buy_ready=False sector_rank=12 price=169.06 support=160.06 resistance=193.0 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=39.93 liquidity=2499213.94 spike=0.48
- ZEOT.CA: score=16.62 buy_ready=False sector_rank=12 price=12.83 support=10.75 resistance=13.98 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=58.94 liquidity=4909874.18 spike=0.24
- ZMID.CA: score=19.77 buy_ready=False sector_rank=5 price=6.72 support=6.01 resistance=7.2 source=Yahoo Finance as_of=2026-12-05T22:00:00+00:00 freshness=FRESH RSI=45.31 liquidity=40737875.21 spike=0.44

## Backtesting Lite
- FWRY.CA: 180d return=4.02%, max drawdown=-25.88%, MA20>MA50 days last20=0, as_of=2026-12-05T22:00:00+00:00
- SUGR.CA: 180d return=20.14%, max drawdown=-22.61%, MA20>MA50 days last20=1, as_of=2026-12-05T22:00:00+00:00
- MPCO.CA: 180d return=31.65%, max drawdown=-42.18%, MA20>MA50 days last20=0, as_of=2026-12-05T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- FWRY.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Fawry For Banking Technology and Electronic Payments summary=Evidence rejected for FWRY.CA: source text did not clearly match FWRY.CA / Fawry For Banking Technology and Electronic Payments.
- SUGR.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Delta Sugar summary=Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- MPCO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Mansoura Poultry summary=Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- RAYA.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Raya Holding summary=Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- SDTI.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=SHARM DREAMS Co. for Touristic Investment S.A.E summary=Evidence rejected for SDTI.CA: source text did not clearly match SDTI.CA / SHARM DREAMS Co. for Touristic Investment S.A.E.
- ARAB.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Arab Developers Holding summary=Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- EMFD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Emaar Misr for Development summary=Evidence rejected for EMFD.CA: source text did not clearly match EMFD.CA / Emaar Misr for Development.
- OCDI.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Sixth of October Development and Investment summary=Evidence rejected for OCDI.CA: source text did not clearly match OCDI.CA / Sixth of October Development and Investment.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for FWRY.CA.
- No Yahoo or Mubasher evidence found for FWRY.CA.
- Evidence rejected for FWRY.CA: source text did not clearly match FWRY.CA / Fawry For Banking Technology and Electronic Payments.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for SUGR.CA.
- No Yahoo or Mubasher evidence found for SUGR.CA.
- Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- Mubasher stock page returned no evidence titles for MPCO.CA.
- No Yahoo or Mubasher evidence found for MPCO.CA.
- Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- Mubasher stock page returned no evidence titles for RAYA.CA.
- No Yahoo or Mubasher evidence found for RAYA.CA.
- Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- Mubasher stock page returned no evidence titles for SDTI.CA.
- No Yahoo or Mubasher evidence found for SDTI.CA.
- Evidence rejected for SDTI.CA: source text did not clearly match SDTI.CA / SHARM DREAMS Co. for Touristic Investment S.A.E.
- Mubasher stock page returned no evidence titles for ARAB.CA.
- No Yahoo or Mubasher evidence found for ARAB.CA.
- Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- Mubasher stock page returned no evidence titles for EMFD.CA.
- No Yahoo or Mubasher evidence found for EMFD.CA.
- Evidence rejected for EMFD.CA: source text did not clearly match EMFD.CA / Emaar Misr for Development.
- Mubasher stock page returned no evidence titles for OCDI.CA.
- No Yahoo or Mubasher evidence found for OCDI.CA.
- Evidence rejected for OCDI.CA: source text did not clearly match OCDI.CA / Sixth of October Development and Investment.
