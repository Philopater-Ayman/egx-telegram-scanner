# Telegram-First EGX Scanner Report

Scan phase: Pre-market risk check
Generated UTC: 2026-12-14T23:25:50.750400+00:00
Generated Cairo: 2026-12-15 01:25
Run timing: target 08:45 Cairo | generated Cairo 2026-12-15 01:25 | cron 45 5 * * 0-4
Trigger: scheduled cron=45 5 * * 0-4 mapped to pre_market; Cairo now 2026-12-15 01:21

## Control Center
- Action tickets: 0 prioritized signal(s)
- BUY-ready candidates: 0
- Data quality issues: 3
- Tradeable price/liquidity tickers: 187/187
- Top sector: Agriculture & Food Production

## Market Context
- Market trend: Unavailable
- Source: Market context unavailable
- As of: None
- Freshness: MISSING
- EGX30 regime: BEARISH / above MA20 30.0% / above MA50 25.0%
- EGX70 regime: BEARISH / above MA20 15.0% / above MA50 17.5%
- Sector breadth: 14.29%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- CCAP.CA: liquidity=972253150.31 spike=3.02 score=20.04
- HRHO.CA: liquidity=181335692.06 spike=1.06 score=12.64
- ARAB.CA: liquidity=93252784.08 spike=1.26 score=19.22
- SCEM.CA: liquidity=90652667.22 spike=2.16 score=9.98
- TMGH.CA: liquidity=90175240.2 spike=0.31 score=19.7

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- RTVC.CA: spike=20.0 liquidity=177857.78 outlook=WEAK_OR_RISKY score=10 buy_ready=False
- IFAP.CA: spike=3.19 liquidity=21901281.11 outlook=BULLISH_WATCH score=84.97 buy_ready=False
- NINH.CA: spike=3.16 liquidity=20508081.3 outlook=WEAK_OR_RISKY score=23 buy_ready=False
- CCAP.CA: spike=3.02 liquidity=972253150.31 outlook=CONSTRUCTIVE score=66 buy_ready=False
- CPCI.CA: spike=2.92 liquidity=6735259.55 outlook=WEAK_OR_RISKY score=22 buy_ready=False

## Sector Leaderboard
- #1 Agriculture & Food Production: score=8.97 5d=5.46% 20d=-3.91% aboveMA50=50.0%
- #2 Tourism & Leisure: score=6.15 5d=-0.45% 20d=-5.11% aboveMA50=100.0%
- #3 Transportation & Logistics: score=4.45 5d=1.3% 20d=0.97% aboveMA50=50.0%
- #4 Technology & Distribution: score=4.42 5d=-5.45% 20d=0.32% aboveMA50=100.0%
- #5 Telecommunications: score=2.19 5d=1.22% 20d=-0.57% aboveMA50=50.0%
- #6 Banking & Financials: score=2.17 5d=-0.97% 20d=-1.43% aboveMA50=40.0%
- #7 Food, Beverages & Tobacco: score=1.93 5d=-1.56% 20d=-5.52% aboveMA50=57.14%
- #8 Fintech & Payments: score=1.79 5d=-2.62% 20d=-3.46% aboveMA50=50.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- IFAP.CA: BULLISH_WATCH score=84.97 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=below MA50
- CSAG.CA: BULLISH_WATCH score=84.45 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- MHOT.CA: BULLISH_WATCH score=84.15 liquidity=TRADEABLE sector=LEADING risk=momentum is extended
- SUGR.CA: BULLISH_WATCH score=76.93 liquidity=TRADEABLE sector=IMPROVING risk=No major short-term scanner risk flags.
- ARAB.CA: BULLISH_WATCH score=76 liquidity=TRADEABLE sector=LAGGING risk=sector is not leading
- SDTI.CA: BULLISH_WATCH score=76 liquidity=TRADEABLE sector=LAGGING risk=sector is not leading
- GIHD.CA: BULLISH_WATCH score=74 liquidity=ACCUMULATION_SPIKE sector=LAGGING risk=momentum is extended; sector is not leading
- EAST.CA: BULLISH_WATCH score=72.93 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- SAUD.CA: BULLISH_WATCH score=72.17 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- CIEB.CA: BULLISH_WATCH score=72.17 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=6.95 buy_ready=False sector_rank=15 price=214.12 support=201.06 resistance=254.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=41.5 liquidity=4379182.14 spike=0.76
- ABUK.CA: score=9.02 buy_ready=False sector_rank=18 price=68.5 support=67.53 resistance=84.6 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=29.29 liquidity=28486684.0 spike=0.19
- ACAMD.CA: score=12.57 buy_ready=False sector_rank=15 price=1.85 support=1.81 resistance=2.1 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=49659498.84 spike=0.64
- ACGC.CA: score=9.1 buy_ready=False sector_rank=13 price=13.58 support=12.74 resistance=14.1 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=52.06 liquidity=2350399.23 spike=0.3
- ADCI.CA: score=-1.48 buy_ready=False sector_rank=15 price=217.32 support=216.0 resistance=260.52 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=5.13 liquidity=949688.43 spike=0.67
- ADIB.CA: score=13.87 buy_ready=False sector_rank=6 price=46.0 support=44.5 resistance=49.75 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=46.93 liquidity=16425726.0 spike=0.33
- ADPC.CA: score=7.18 buy_ready=False sector_rank=15 price=2.85 support=2.71 resistance=3.13 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=51.02 liquidity=2610428.91 spike=0.57
- AFDI.CA: score=11.85 buy_ready=False sector_rank=15 price=48.45 support=40.0 resistance=54.9 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=67.66 liquidity=3285394.55 spike=0.35
- AFMC.CA: score=9.17 buy_ready=False sector_rank=15 price=122.66 support=120.51 resistance=166.23 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=35.93 liquidity=5603722.27 spike=0.29
- AJWA.CA: score=13.57 buy_ready=False sector_rank=15 price=315.54 support=232.0 resistance=327.7 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=78.51 liquidity=26891266.15 spike=0.45
- ALCN.CA: score=9.35 buy_ready=False sector_rank=3 price=30.12 support=30.02 resistance=33.89 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=37.98 liquidity=3569852.62 spike=0.43
- ALUM.CA: score=5.58 buy_ready=False sector_rank=15 price=19.1 support=17.93 resistance=22.5 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=53.04 liquidity=1015356.02 spike=0.33
- AMER.CA: score=15.7 buy_ready=False sector_rank=14 price=3.68 support=3.37 resistance=4.51 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=46.98 liquidity=30442818.95 spike=0.36
- AMES.CA: score=7.57 buy_ready=False sector_rank=15 price=32.9 support=32.55 resistance=54.49 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=31.25 liquidity=43561608.92 spike=0.25
- AMIA.CA: score=8.91 buy_ready=False sector_rank=15 price=15.11 support=14.5 resistance=17.75 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=33.95 liquidity=10838644.51 spike=1.17
- AMOC.CA: score=8.31 buy_ready=False sector_rank=17 price=11.03 support=10.95 resistance=13.77 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=22.18 liquidity=57811614.81 spike=0.64
- APSW.CA: score=8.31 buy_ready=False sector_rank=15 price=7.37 support=7.21 resistance=7.92 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=45.45 liquidity=662172.38 spike=2.54
- ARAB.CA: score=19.22 buy_ready=False sector_rank=14 price=0.27 support=0.24 resistance=0.29 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=61.04 liquidity=93252784.08 spike=1.26
- ARCC.CA: score=13.44 buy_ready=False sector_rank=20 price=62.79 support=62.5 resistance=74.2 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=35.32 liquidity=38188187.87 spike=1.39
- AREH.CA: score=7.41 buy_ready=False sector_rank=15 price=1.04 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=55.56 liquidity=4843193.5 spike=0.26
- ASCM.CA: score=18.57 buy_ready=False sector_rank=15 price=53.01 support=42.51 resistance=61.9 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=70.81 liquidity=12520802.57 spike=0.46
- ASPI.CA: score=12.57 buy_ready=False sector_rank=15 price=0.3 support=0.29 resistance=0.34 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=45.98 liquidity=17503677.82 spike=0.69
- ATLC.CA: score=13.04 buy_ready=False sector_rank=16 price=5.18 support=4.9 resistance=6.06 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=49.64 liquidity=8521679.88 spike=0.72
- ATQA.CA: score=14.02 buy_ready=False sector_rank=18 price=9.49 support=9.36 resistance=11.01 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=35.57 liquidity=11790546.54 spike=0.28
- AXPH.CA: score=6.3 buy_ready=False sector_rank=15 price=1270.14 support=1238.91 resistance=1415.42 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=36.06 liquidity=2735881.59 spike=0.86
- BINV.CA: score=6.65 buy_ready=False sector_rank=12 price=51.12 support=49.0 resistance=55.44 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=51.78 liquidity=651166.55 spike=0.2
- BIOC.CA: score=8.57 buy_ready=False sector_rank=15 price=321.61 support=320.3 resistance=430.12 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=21.82 liquidity=41396672.48 spike=0.41
- BTFH.CA: score=14.52 buy_ready=False sector_rank=16 price=2.15 support=2.08 resistance=2.51 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=52.94 liquidity=33787101.0 spike=0.47
- CAED.CA: score=11.13 buy_ready=False sector_rank=15 price=93.83 support=89.03 resistance=111.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=43.94 liquidity=7560540.06 spike=0.57
- CANA.CA: score=15.87 buy_ready=False sector_rank=6 price=32.66 support=31.2 resistance=33.99 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=52.12 liquidity=14404986.87 spike=0.96
- CCAP.CA: score=20.04 buy_ready=False sector_rank=12 price=5.76 support=5.24 resistance=6.35 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=48.79 liquidity=972253150.31 spike=3.02
- CCRS.CA: score=20.55 buy_ready=False sector_rank=15 price=2.56 support=1.85 resistance=2.61 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=87.95 liquidity=53112295.77 spike=2.49
- CEFM.CA: score=4.08 buy_ready=False sector_rank=15 price=117.17 support=111.0 resistance=138.99 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=44.37 liquidity=514610.63 spike=0.46
- CERA.CA: score=8.93 buy_ready=False sector_rank=15 price=0.96 support=0.96 resistance=1.14 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=31.75 liquidity=9364433.99 spike=0.55
- CFGH.CA: score=2.57 buy_ready=False sector_rank=15 price=0.11 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- CICH.CA: score=-0.03 buy_ready=False sector_rank=16 price=9.81 support=9.62 resistance=10.79 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=457665.95 spike=0.18
- CIEB.CA: score=13.25 buy_ready=False sector_rank=6 price=23.41 support=22.3 resistance=24.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=52.41 liquidity=1385989.04 spike=0.16
- CIRA.CA: score=9.71 buy_ready=False sector_rank=9 price=37.22 support=36.02 resistance=40.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=46.47 liquidity=5186048.87 spike=0.36
- CLHO.CA: score=4.55 buy_ready=False sector_rank=21 price=12.83 support=12.82 resistance=14.97 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=25.93 liquidity=8016235.27 spike=0.38
- CNFN.CA: score=6.75 buy_ready=False sector_rank=16 price=3.72 support=3.62 resistance=4.25 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=44.79 liquidity=3991913.43 spike=1.12
- COMI.CA: score=13.87 buy_ready=False sector_rank=6 price=124.8 support=123.86 resistance=129.49 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=41.68 liquidity=27519274.27 spike=0.09
- COPR.CA: score=18.57 buy_ready=False sector_rank=15 price=0.44 support=0.36 resistance=0.54 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=54.09 liquidity=33352427.82 spike=0.76
- COSG.CA: score=9.55 buy_ready=False sector_rank=15 price=1.32 support=1.27 resistance=1.49 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=48.28 liquidity=6978594.76 spike=0.38
- CPCI.CA: score=9.14 buy_ready=False sector_rank=15 price=505.84 support=504.0 resistance=580.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=9.93 liquidity=6735259.55 spike=2.92
- CSAG.CA: score=19.33 buy_ready=False sector_rank=3 price=36.35 support=32.6 resistance=37.69 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=58.05 liquidity=5552534.97 spike=0.55
- DAPH.CA: score=7.87 buy_ready=False sector_rank=15 price=81.61 support=79.01 resistance=98.1 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=47.38 liquidity=5300487.93 spike=0.35
- DEIN.CA: score=6.57 buy_ready=False sector_rank=15 price=8.66 support=7.9 resistance=12.42 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=59.18 liquidity=0.0 spike=0.0
- DOMT.CA: score=7.1 buy_ready=False sector_rank=7 price=23.94 support=22.77 resistance=26.5 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=39.51 liquidity=328696.21 spike=0.23
- DSCW.CA: score=7.95 buy_ready=False sector_rank=15 price=1.38 support=1.36 resistance=1.66 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=36.36 liquidity=5377738.54 spike=0.59
- DTPP.CA: score=7.04 buy_ready=False sector_rank=15 price=52.75 support=51.5 resistance=68.9 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=24.93 liquidity=7471351.75 spike=0.3
- EALR.CA: score=9.31 buy_ready=False sector_rank=15 price=294.04 support=274.0 resistance=314.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=51.45 liquidity=2746333.68 spike=0.8
- EASB.CA: score=5.63 buy_ready=False sector_rank=15 price=5.45 support=5.34 resistance=6.74 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=39.44 liquidity=1058744.21 spike=0.44
- EAST.CA: score=14.88 buy_ready=False sector_rank=7 price=33.95 support=31.6 resistance=36.09 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=59.16 liquidity=6108080.44 spike=0.02
- EBSC.CA: score=14.61 buy_ready=False sector_rank=15 price=1.68 support=1.4 resistance=1.88 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=69.81 liquidity=6403296.28 spike=1.32
- ECAP.CA: score=-1.66 buy_ready=False sector_rank=15 price=26.71 support=26.51 resistance=30.28 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=25.0 liquidity=772373.04 spike=0.54
- EDFM.CA: score=-1.23 buy_ready=False sector_rank=15 price=349.48 support=312.0 resistance=375.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=26.69 liquidity=204096.33 spike=0.38
- EEII.CA: score=9.54 buy_ready=False sector_rank=15 price=2.01 support=1.84 resistance=2.2 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=58.33 liquidity=3975611.14 spike=0.44
- EFIC.CA: score=2.29 buy_ready=False sector_rank=18 price=147.42 support=146.11 resistance=172.94 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=31.17 liquidity=5271149.45 spike=0.58
- EFID.CA: score=18.77 buy_ready=False sector_rank=7 price=21.03 support=19.35 resistance=22.03 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=56.89 liquidity=26968725.67 spike=0.6
- EFIH.CA: score=9.72 buy_ready=False sector_rank=8 price=23.1 support=23.01 resistance=26.18 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=31.11 liquidity=16249487.37 spike=0.35
- EGAL.CA: score=7.02 buy_ready=False sector_rank=18 price=286.0 support=285.01 resistance=318.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=29.78 liquidity=20919184.0 spike=0.53
- EGAS.CA: score=3.73 buy_ready=False sector_rank=17 price=48.02 support=47.63 resistance=52.95 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=41.35 liquidity=1418606.85 spike=0.44
- EGBE.CA: score=6.87 buy_ready=False sector_rank=6 price=0.5 support=0.48 resistance=0.51 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=58.62 liquidity=3862.49 spike=0.06
- EGCH.CA: score=14.02 buy_ready=False sector_rank=18 price=9.79 support=9.61 resistance=11.3 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=47.47 liquidity=10516094.89 spike=0.49
- EGSA.CA: score=2.88 buy_ready=False sector_rank=5 price=8.92 support=8.9 resistance=9.12 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=2140.8 spike=0.3
- EGTS.CA: score=12.96 buy_ready=False sector_rank=14 price=12.01 support=11.21 resistance=14.27 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=46.38 liquidity=20834648.15 spike=1.13
- EHDR.CA: score=7.38 buy_ready=False sector_rank=15 price=2.02 support=1.9 resistance=2.25 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=48.08 liquidity=2813738.77 spike=0.54
- ELEC.CA: score=9.35 buy_ready=False sector_rank=19 price=1.51 support=1.5 resistance=1.78 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=43.33 liquidity=7526554.18 spike=0.52
- ELKA.CA: score=7.36 buy_ready=False sector_rank=15 price=1.38 support=1.38 resistance=1.6 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=40.54 liquidity=4792563.34 spike=0.43
- ELNA.CA: score=6.57 buy_ready=False sector_rank=15 price=41.28 support=39.22 resistance=42.84 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ELSH.CA: score=5.33 buy_ready=False sector_rank=15 price=10.32 support=10.01 resistance=11.76 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=49.13 liquidity=2762075.68 spike=0.22
- ELWA.CA: score=4.76 buy_ready=False sector_rank=15 price=0.97 support=0.97 resistance=1.29 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=22.22 liquidity=2176197.97 spike=2.51
- EMFD.CA: score=13.7 buy_ready=False sector_rank=14 price=12.28 support=11.5 resistance=13.09 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=58.41 liquidity=20418790.6 spike=0.35
- ENGC.CA: score=3.71 buy_ready=False sector_rank=15 price=36.02 support=35.95 resistance=43.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=34.72 liquidity=3140980.06 spike=0.29
- EOSB.CA: score=8.93 buy_ready=False sector_rank=15 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=66515.54 spike=1.15
- EPCO.CA: score=13.74 buy_ready=False sector_rank=15 price=8.56 support=8.02 resistance=9.24 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=57.44 liquidity=5832784.29 spike=1.67
- EPPK.CA: score=6.57 buy_ready=False sector_rank=15 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=14.88 buy_ready=False sector_rank=5 price=132.65 support=129.03 resistance=147.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=37.71 liquidity=59356362.17 spike=0.12
- ETRS.CA: score=18.57 buy_ready=False sector_rank=15 price=11.6 support=10.61 resistance=11.75 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=66.89 liquidity=10474719.14 spike=0.58
- EXPA.CA: score=10.27 buy_ready=False sector_rank=6 price=13.09 support=13.07 resistance=14.77 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=10.26 liquidity=24453494.74 spike=1.7
- FAIT.CA: score=9.39 buy_ready=False sector_rank=6 price=48.08 support=43.28 resistance=50.93 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=69.9 liquidity=1522405.18 spike=0.5
- FAITA.CA: score=8.89 buy_ready=False sector_rank=6 price=1.03 support=1.0 resistance=1.03 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=91.67 liquidity=17893.16 spike=0.66
- FERC.CA: score=2.76 buy_ready=False sector_rank=18 price=62.82 support=61.0 resistance=69.67 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=42.98 liquidity=742281.12 spike=0.15
- FWRY.CA: score=20.72 buy_ready=False sector_rank=8 price=17.97 support=16.65 resistance=18.94 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=59.52 liquidity=33667728.15 spike=0.36
- GBCO.CA: score=8.19 buy_ready=False sector_rank=10 price=19.9 support=19.85 resistance=23.67 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=27.32 liquidity=59384146.06 spike=1.04
- GDWA.CA: score=6.37 buy_ready=False sector_rank=15 price=0.51 support=0.45 resistance=0.58 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=48.18 liquidity=1806734.06 spike=0.3
- GGCC.CA: score=8.26 buy_ready=False sector_rank=15 price=0.5 support=0.5 resistance=0.59 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=38.95 liquidity=3693469.5 spike=0.34
- GIHD.CA: score=23.19 buy_ready=False sector_rank=15 price=53.0 support=45.17 resistance=56.88 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=63.95 liquidity=35843476.0 spike=2.31
- GMCI.CA: score=-2.22 buy_ready=False sector_rank=15 price=1.49 support=1.43 resistance=1.75 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=20.0 liquidity=209569.99 spike=1.0
- GRCA.CA: score=5.82 buy_ready=False sector_rank=15 price=30.55 support=28.01 resistance=36.25 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=48.52 liquidity=3256629.92 spike=0.35
- GSSC.CA: score=4.88 buy_ready=False sector_rank=15 price=231.39 support=223.0 resistance=296.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=43.65 liquidity=313533.45 spike=0.16
- GTWL.CA: score=7.57 buy_ready=False sector_rank=15 price=46.53 support=37.25 resistance=154.48 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=14.72 liquidity=41702557.94 spike=0.3
- HDBK.CA: score=13.87 buy_ready=False sector_rank=6 price=98.14 support=97.6 resistance=110.99 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=35.93 liquidity=10233842.86 spike=0.21
- HELI.CA: score=14.7 buy_ready=False sector_rank=14 price=6.31 support=6.03 resistance=7.1 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=50.34 liquidity=19874852.91 spike=0.43
- HRHO.CA: score=12.64 buy_ready=False sector_rank=16 price=25.16 support=23.71 resistance=27.75 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=45.44 liquidity=181335692.06 spike=1.06
- ICID.CA: score=18.41 buy_ready=False sector_rank=15 price=18.31 support=16.01 resistance=18.5 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=77.05 liquidity=7340771.75 spike=2.75
- IDRE.CA: score=5.97 buy_ready=False sector_rank=15 price=39.25 support=38.01 resistance=46.49 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=47.38 liquidity=3404113.25 spike=0.85
- IFAP.CA: score=26.78 buy_ready=False sector_rank=1 price=16.57 support=15.39 resistance=17.57 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=59.49 liquidity=21901281.11 spike=3.19
- INFI.CA: score=11.57 buy_ready=False sector_rank=15 price=134.7 support=123.13 resistance=176.99 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=32.63 liquidity=37222458.36 spike=0.5
- IRON.CA: score=7.02 buy_ready=False sector_rank=18 price=24.1 support=23.5 resistance=26.65 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=46.62 liquidity=3004016.85 spike=0.43
- ISMA.CA: score=11.43 buy_ready=False sector_rank=15 price=20.2 support=18.1 resistance=22.49 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=53.49 liquidity=6817682.06 spike=1.02
- ISMQ.CA: score=10.69 buy_ready=False sector_rank=18 price=6.61 support=6.32 resistance=7.34 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=50.82 liquidity=6666713.93 spike=0.77
- ISPH.CA: score=11.68 buy_ready=False sector_rank=21 price=9.59 support=9.53 resistance=10.72 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=35.35 liquidity=40101746.03 spike=1.07
- JUFO.CA: score=13.82 buy_ready=False sector_rank=7 price=21.75 support=21.57 resistance=24.95 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=44.9 liquidity=8044194.0 spike=0.44
- KABO.CA: score=12.75 buy_ready=False sector_rank=13 price=7.02 support=6.66 resistance=8.22 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=42.91 liquidity=12474827.79 spike=0.49
- KWIN.CA: score=4.67 buy_ready=False sector_rank=15 price=66.09 support=63.61 resistance=77.4 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=46.72 liquidity=2104305.48 spike=0.49
- KZPC.CA: score=6.78 buy_ready=False sector_rank=15 price=9.77 support=9.7 resistance=13.4 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=39.5 liquidity=4208955.28 spike=0.33
- LCSW.CA: score=8.86 buy_ready=False sector_rank=20 price=34.75 support=34.6 resistance=44.38 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=29.55 liquidity=30748954.5 spike=1.6
- LUTS.CA: score=7.57 buy_ready=False sector_rank=15 price=0.57 support=0.55 resistance=0.83 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=30.74 liquidity=43250140.26 spike=0.79
- MAAL.CA: score=14.57 buy_ready=False sector_rank=15 price=5.85 support=5.66 resistance=7.35 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=46.32 liquidity=22509331.28 spike=0.71
- MASR.CA: score=11.4 buy_ready=False sector_rank=15 price=6.19 support=6.0 resistance=6.93 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=47.01 liquidity=8830517.9 spike=0.42
- MBSC.CA: score=7.66 buy_ready=False sector_rank=20 price=310.65 support=306.0 resistance=397.9 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=29.44 liquidity=16803679.47 spike=0.38
- MCQE.CA: score=10.62 buy_ready=False sector_rank=20 price=170.1 support=167.03 resistance=205.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=37.77 liquidity=8968522.82 spike=0.31
- MCRO.CA: score=7.57 buy_ready=False sector_rank=15 price=1.22 support=1.21 resistance=1.47 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=31.58 liquidity=27794451.79 spike=0.92
- MENA.CA: score=-1.36 buy_ready=False sector_rank=14 price=6.03 support=6.0 resistance=7.9 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=21.77 liquidity=947698.95 spike=0.09
- MEPA.CA: score=7.36 buy_ready=False sector_rank=15 price=1.26 support=1.25 resistance=1.45 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=43.75 liquidity=2787440.02 spike=0.48
- MFPC.CA: score=14.02 buy_ready=False sector_rank=18 price=36.9 support=36.02 resistance=45.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=51.45 liquidity=43462408.5 spike=0.25
- MFSC.CA: score=4.8 buy_ready=False sector_rank=15 price=33.8 support=32.01 resistance=38.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=47.96 liquidity=234166.39 spike=0.21
- MHOT.CA: score=19.02 buy_ready=False sector_rank=2 price=15.59 support=14.22 resistance=16.99 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=64.04 liquidity=4615014.21 spike=0.9
- MICH.CA: score=14.07 buy_ready=False sector_rank=15 price=42.8 support=39.5 resistance=48.5 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=47.52 liquidity=16033436.11 spike=1.25
- MILS.CA: score=5.41 buy_ready=False sector_rank=15 price=129.46 support=124.0 resistance=163.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=44.98 liquidity=842137.34 spike=0.14
- MIPH.CA: score=2.73 buy_ready=False sector_rank=21 price=767.53 support=748.0 resistance=820.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=46.13 liquidity=194185.1 spike=0.24
- MOED.CA: score=10.27 buy_ready=False sector_rank=15 price=0.48 support=0.44 resistance=0.53 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=54.72 liquidity=5705464.79 spike=0.6
- MOIL.CA: score=3.35 buy_ready=False sector_rank=17 price=0.66 support=0.65 resistance=0.7 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=42.16 liquidity=42891.74 spike=0.3
- MOIN.CA: score=-2.1 buy_ready=False sector_rank=15 price=27.9 support=27.6 resistance=33.96 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=34.4 liquidity=336529.8 spike=0.07
- MOSC.CA: score=8.22 buy_ready=False sector_rank=15 price=277.32 support=250.1 resistance=309.1 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=49.34 liquidity=1648390.12 spike=0.19
- MPCI.CA: score=13.57 buy_ready=False sector_rank=15 price=307.15 support=300.54 resistance=362.04 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=40.27 liquidity=77427599.06 spike=0.95
- MPCO.CA: score=21.4 buy_ready=False sector_rank=1 price=2.21 support=1.83 resistance=2.28 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=82.22 liquidity=85790661.11 spike=0.9
- MPRC.CA: score=7.57 buy_ready=False sector_rank=15 price=32.24 support=31.18 resistance=40.8 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=32.37 liquidity=13429121.34 spike=0.79
- MTIE.CA: score=15.69 buy_ready=False sector_rank=10 price=6.87 support=6.15 resistance=7.35 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=69.28 liquidity=56001917.01 spike=1.29
- NAHO.CA: score=-2.43 buy_ready=False sector_rank=15 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=33.33 liquidity=2037.4 spike=0.21
- NCCW.CA: score=16.87 buy_ready=False sector_rank=15 price=5.59 support=5.07 resistance=6.34 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=61.83 liquidity=20969918.5 spike=1.15
- NEDA.CA: score=6.65 buy_ready=False sector_rank=15 price=2.46 support=2.34 resistance=2.46 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=84670.74 spike=0.82
- NHPS.CA: score=5.76 buy_ready=False sector_rank=15 price=57.15 support=53.38 resistance=67.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=48.55 liquidity=1196492.43 spike=0.34
- NINH.CA: score=11.89 buy_ready=False sector_rank=15 price=13.94 support=13.5 resistance=17.27 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=26.89 liquidity=20508081.3 spike=3.16
- NIPH.CA: score=7.54 buy_ready=False sector_rank=21 price=231.66 support=229.0 resistance=364.88 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=10.65 liquidity=73676684.24 spike=0.72
- OBRI.CA: score=4.67 buy_ready=False sector_rank=15 price=21.62 support=20.25 resistance=25.8 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=48.84 liquidity=2104058.48 spike=0.31
- OCDI.CA: score=14.7 buy_ready=False sector_rank=14 price=24.5 support=22.16 resistance=26.37 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=61.75 liquidity=10103163.0 spike=0.41
- OCPH.CA: score=-1.63 buy_ready=False sector_rank=15 price=183.42 support=182.0 resistance=219.8 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=30.66 liquidity=801361.97 spike=0.39
- ODIN.CA: score=6.63 buy_ready=False sector_rank=15 price=2.01 support=1.94 resistance=2.25 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=45.0 liquidity=2057070.17 spike=0.46
- OFH.CA: score=13.28 buy_ready=False sector_rank=15 price=0.72 support=0.67 resistance=0.79 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=50.62 liquidity=8711423.19 spike=0.69
- OIH.CA: score=10.0 buy_ready=False sector_rank=12 price=1.54 support=1.46 resistance=1.74 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=30.77 liquidity=19314265.26 spike=0.61
- OLFI.CA: score=1.62 buy_ready=False sector_rank=7 price=19.42 support=19.4 resistance=21.03 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=24.74 liquidity=2843262.79 spike=0.81
- ORAS.CA: score=5.0 buy_ready=False sector_rank=11 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=14.7 buy_ready=False sector_rank=14 price=10.45 support=9.52 resistance=11.41 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=59.83 liquidity=56777910.81 spike=0.62
- ORWE.CA: score=7.75 buy_ready=False sector_rank=13 price=23.16 support=23.01 resistance=26.5 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=24.5 liquidity=12258518.44 spike=0.9
- PHAR.CA: score=11.54 buy_ready=False sector_rank=21 price=96.83 support=96.03 resistance=112.39 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=36.99 liquidity=16117837.95 spike=0.48
- PHDC.CA: score=14.7 buy_ready=False sector_rank=14 price=11.27 support=10.81 resistance=12.37 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=42.86 liquidity=59799073.23 spike=0.54
- PHTV.CA: score=8.87 buy_ready=False sector_rank=15 price=342.43 support=312.0 resistance=358.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=66.77 liquidity=302365.68 spike=0.29
- POUL.CA: score=10.77 buy_ready=False sector_rank=7 price=6.53 support=6.46 resistance=8.39 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=31.61 liquidity=28369135.34 spike=0.42
- PRCL.CA: score=11.75 buy_ready=False sector_rank=20 price=17.52 support=16.78 resistance=20.84 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=44.29 liquidity=8098988.13 spike=0.53
- PRDC.CA: score=7.49 buy_ready=False sector_rank=14 price=6.36 support=5.8 resistance=7.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=57.31 liquidity=4790523.82 spike=0.46
- PRMH.CA: score=2.4 buy_ready=False sector_rank=15 price=1.94 support=1.88 resistance=2.44 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=30.0 liquidity=4831451.8 spike=0.56
- RACC.CA: score=7.86 buy_ready=False sector_rank=15 price=8.04 support=6.96 resistance=8.4 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=57.75 liquidity=1295637.95 spike=0.25
- RAKT.CA: score=9.67 buy_ready=False sector_rank=15 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=48.58 liquidity=104843.85 spike=0.43
- RAYA.CA: score=21.77 buy_ready=False sector_rank=4 price=6.25 support=5.56 resistance=6.75 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=58.87 liquidity=16010187.5 spike=0.36
- RMDA.CA: score=13.04 buy_ready=False sector_rank=21 price=5.03 support=4.92 resistance=5.65 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=47.73 liquidity=9506398.6 spike=0.72
- ROTO.CA: score=6.17 buy_ready=False sector_rank=15 price=31.05 support=29.52 resistance=35.9 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=52.03 liquidity=1600751.66 spike=0.36
- RREI.CA: score=14.99 buy_ready=False sector_rank=15 price=2.72 support=2.41 resistance=2.98 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=63.64 liquidity=8098245.21 spike=1.16
- RTVC.CA: score=11.75 buy_ready=False sector_rank=15 price=3.11 support=2.96 resistance=3.11 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=177857.78 spike=20.0
- RUBX.CA: score=13.57 buy_ready=False sector_rank=15 price=12.24 support=12.03 resistance=15.19 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=45.11 liquidity=13020385.44 spike=0.52
- SAUD.CA: score=18.17 buy_ready=False sector_rank=6 price=23.6 support=21.7 resistance=24.65 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=59.57 liquidity=6305660.5 spike=0.26
- SCEM.CA: score=9.98 buy_ready=False sector_rank=20 price=88.45 support=88.4 resistance=106.55 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=28.65 liquidity=90652667.22 spike=2.16
- SCFM.CA: score=-0.41 buy_ready=False sector_rank=15 price=185.34 support=183.02 resistance=240.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=22.16 liquidity=2024283.44 spike=0.74
- SCTS.CA: score=13.95 buy_ready=False sector_rank=9 price=503.58 support=445.25 resistance=563.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=63.6 liquidity=3419308.11 spike=0.52
- SDTI.CA: score=18.85 buy_ready=False sector_rank=15 price=88.25 support=80.22 resistance=97.96 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=56.48 liquidity=30052743.25 spike=1.14
- SEIG.CA: score=4.56 buy_ready=False sector_rank=15 price=213.13 support=211.05 resistance=250.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=46.52 liquidity=989562.61 spike=0.35
- SIPC.CA: score=8.57 buy_ready=False sector_rank=15 price=4.28 support=4.2 resistance=5.69 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=20.0 liquidity=13031659.04 spike=0.82
- SKPC.CA: score=17.16 buy_ready=False sector_rank=18 price=14.74 support=13.85 resistance=15.55 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=62.39 liquidity=55834028.37 spike=1.57
- SMFR.CA: score=12.59 buy_ready=False sector_rank=15 price=217.77 support=201.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=54.58 liquidity=4024607.45 spike=0.49
- SNFC.CA: score=14.85 buy_ready=False sector_rank=15 price=12.04 support=11.0 resistance=12.18 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=89.52 liquidity=9160345.01 spike=1.06
- SPIN.CA: score=4.91 buy_ready=False sector_rank=13 price=14.71 support=13.79 resistance=16.1 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=55.16 liquidity=2161943.42 spike=0.62
- SPMD.CA: score=7.51 buy_ready=False sector_rank=15 price=0.31 support=0.31 resistance=0.35 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=45.9 liquidity=2938981.48 spike=0.56
- SUGR.CA: score=22.25 buy_ready=False sector_rank=7 price=53.5 support=49.01 resistance=55.98 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=59.57 liquidity=24813193.0 spike=1.24
- SVCE.CA: score=12.57 buy_ready=False sector_rank=15 price=8.5 support=8.4 resistance=10.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=43.78 liquidity=42015950.5 spike=0.94
- SWDY.CA: score=7.82 buy_ready=False sector_rank=19 price=111.5 support=111.22 resistance=123.23 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=32.28 liquidity=16695675.5 spike=0.52
- TALM.CA: score=6.99 buy_ready=False sector_rank=9 price=19.99 support=19.15 resistance=20.8 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=47.27 liquidity=2458989.86 spike=0.35
- TMGH.CA: score=19.7 buy_ready=False sector_rank=14 price=86.05 support=76.6 resistance=91.54 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=64.93 liquidity=90175240.2 spike=0.31
- TRTO.CA: score=3.57 buy_ready=False sector_rank=15 price=0.06 support=0.06 resistance=0.06 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=4.8 spike=0.0
- UEFM.CA: score=-2.02 buy_ready=False sector_rank=15 price=464.62 support=450.01 resistance=523.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=6.89 liquidity=410259.46 spike=0.61
- UEGC.CA: score=7.57 buy_ready=False sector_rank=15 price=1.37 support=1.36 resistance=1.59 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=34.62 liquidity=12285502.44 spike=0.72
- UNIP.CA: score=6.19 buy_ready=False sector_rank=15 price=0.3 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=51.58 liquidity=3624788.73 spike=0.8
- UNIT.CA: score=7.37 buy_ready=False sector_rank=14 price=16.01 support=14.16 resistance=18.23 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=62.0 liquidity=1674037.64 spike=0.43
- WCDF.CA: score=4.97 buy_ready=False sector_rank=15 price=499.28 support=466.66 resistance=565.0 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=47.62 liquidity=400422.56 spike=0.6
- WKOL.CA: score=5.95 buy_ready=False sector_rank=15 price=162.91 support=160.06 resistance=187.99 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=44.51 liquidity=1384409.21 spike=0.4
- ZEOT.CA: score=20.57 buy_ready=False sector_rank=15 price=13.45 support=10.75 resistance=13.98 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=64.53 liquidity=12404988.62 spike=0.64
- ZMID.CA: score=14.7 buy_ready=False sector_rank=14 price=6.26 support=6.01 resistance=7.2 source=Yahoo Finance as_of=2026-12-12T22:00:00+00:00 freshness=FRESH RSI=48.19 liquidity=37358160.19 spike=0.47

## Backtesting Lite
- IFAP.CA: 180d return=-16.27%, max drawdown=-30.14%, MA20>MA50 days last20=0, as_of=2026-12-12T22:00:00+00:00
- GIHD.CA: 180d return=51.21%, max drawdown=-56.09%, MA20>MA50 days last20=0, as_of=2026-12-12T22:00:00+00:00
- SUGR.CA: 180d return=21.2%, max drawdown=-22.61%, MA20>MA50 days last20=6, as_of=2026-12-12T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- IFAP.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=International Agricultural Products summary=Evidence rejected for IFAP.CA: source text did not clearly match IFAP.CA / International Agricultural Products.
- GIHD.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Gharbia Islamic Housing Development Company summary=Evidence rejected for GIHD.CA: source text did not clearly match GIHD.CA / Gharbia Islamic Housing Development Company.
- SUGR.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Delta Sugar summary=Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- RAYA.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Raya Holding summary=Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- MPCO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Mansoura Poultry summary=Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- FWRY.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Fawry For Banking Technology and Electronic Payments summary=Evidence rejected for FWRY.CA: source text did not clearly match FWRY.CA / Fawry For Banking Technology and Electronic Payments.
- ZEOT.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Extracted Oil & Derivatives Co. summary=Evidence rejected for ZEOT.CA: source text did not clearly match ZEOT.CA / Extracted Oil & Derivatives Co..
- CCRS.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Gulf Canadian Company for Arab Real Estate Investment summary=Evidence rejected for CCRS.CA: source text did not clearly match CCRS.CA / Gulf Canadian Company for Arab Real Estate Investment.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for IFAP.CA.
- No Yahoo or Mubasher evidence found for IFAP.CA.
- Evidence rejected for IFAP.CA: source text did not clearly match IFAP.CA / International Agricultural Products.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for GIHD.CA.
- No Yahoo or Mubasher evidence found for GIHD.CA.
- Evidence rejected for GIHD.CA: source text did not clearly match GIHD.CA / Gharbia Islamic Housing Development Company.
- Mubasher stock page returned no evidence titles for SUGR.CA.
- No Yahoo or Mubasher evidence found for SUGR.CA.
- Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- Mubasher stock page returned no evidence titles for RAYA.CA.
- No Yahoo or Mubasher evidence found for RAYA.CA.
- Evidence rejected for RAYA.CA: source text did not clearly match RAYA.CA / Raya Holding.
- Mubasher stock page returned no evidence titles for MPCO.CA.
- No Yahoo or Mubasher evidence found for MPCO.CA.
- Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- Mubasher stock page returned no evidence titles for FWRY.CA.
- No Yahoo or Mubasher evidence found for FWRY.CA.
- Evidence rejected for FWRY.CA: source text did not clearly match FWRY.CA / Fawry For Banking Technology and Electronic Payments.
- Mubasher stock page returned no evidence titles for ZEOT.CA.
- No Yahoo or Mubasher evidence found for ZEOT.CA.
- Evidence rejected for ZEOT.CA: source text did not clearly match ZEOT.CA / Extracted Oil & Derivatives Co..
- Mubasher stock page returned no evidence titles for CCRS.CA.
- No Yahoo or Mubasher evidence found for CCRS.CA.
- Evidence rejected for CCRS.CA: source text did not clearly match CCRS.CA / Gulf Canadian Company for Arab Real Estate Investment.
