# Telegram-First EGX Scanner Report

Scan phase: Post-close tomorrow tickets
Generated UTC: 2026-12-24T19:07:05.436216+00:00
Generated Cairo: 2026-12-24 21:07
Run timing: target 15:30 Cairo | generated Cairo 2026-12-24 21:07 | cron 30 12 * * 0-4
Trigger: scheduled cron=30 12 * * 0-4 mapped to post_close; Cairo now 2026-12-24 21:01

## Control Center
- Action tickets: 0 prioritized signal(s)
- BUY-ready candidates: 0
- Data quality issues: 3
- Tradeable price/liquidity tickers: 187/187
- Top sector: Textiles

## Market Context
- Market trend: Unavailable
- Source: Market context unavailable
- As of: None
- Freshness: MISSING
- EGX30 regime: BEARISH / above MA20 20.0% / above MA50 45.0%
- EGX70 regime: BEARISH / above MA20 15.0% / above MA50 25.0%
- Sector breadth: 33.33%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- COMI.CA: liquidity=285620385.07 spike=0.98 score=23.76
- ARAB.CA: liquidity=240495402.43 spike=2.6 score=25.91
- CCAP.CA: liquidity=215319047.07 spike=0.66 score=19.06
- COSG.CA: liquidity=186122335.12 spike=8.32 score=23.68
- ETEL.CA: liquidity=178033509.0 spike=0.39 score=17.93

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- COSG.CA: spike=8.32 liquidity=186122335.12 outlook=CONSTRUCTIVE score=59.7 buy_ready=False
- CIEB.CA: spike=7.09 liquidity=71898097.64 outlook=NEUTRAL score=46.4 buy_ready=False
- ECAP.CA: spike=6.38 liquidity=8975598.94 outlook=WEAK_OR_RISKY score=24.7 buy_ready=False
- APSW.CA: spike=3.85 liquidity=1243984.1 outlook=CONSTRUCTIVE score=56.7 buy_ready=False
- RTVC.CA: spike=3.82 liquidity=303113.33 outlook=WEAK_OR_RISKY score=0 buy_ready=False

## Sector Leaderboard
- #1 Textiles: score=8.04 5d=6.44% 20d=-0.45% aboveMA50=75.0%
- #2 Fintech & Payments: score=6.03 5d=3.4% 20d=-0.35% aboveMA50=100.0%
- #3 Tourism & Leisure: score=5.67 5d=2.26% 20d=3.56% aboveMA50=100.0%
- #4 Agriculture & Food Production: score=5.47 5d=0.05% 20d=7.97% aboveMA50=50.0%
- #5 Telecommunications: score=4.82 5d=2.91% 20d=1.82% aboveMA50=50.0%
- #6 Banking & Financials: score=4.4 5d=0.97% 20d=0.41% aboveMA50=50.0%
- #7 Real Estate: score=4.28 5d=3.53% 20d=0.16% aboveMA50=38.46%
- #8 Non-bank Financial Services: score=2.79 5d=2.65% 20d=-2.17% aboveMA50=20.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- SPIN.CA: BULLISH_WATCH score=99.04 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=No major short-term scanner risk flags.
- ARAB.CA: BULLISH_WATCH score=91.28 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- KABO.CA: BULLISH_WATCH score=89.04 liquidity=ACCUMULATION_SPIKE sector=LEADING risk=momentum is extended; far above support; close to resistance
- EFIH.CA: BULLISH_WATCH score=86.03 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- ZEOT.CA: BULLISH_WATCH score=85.7 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- AREH.CA: BULLISH_WATCH score=78.7 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- ACGC.CA: BULLISH_WATCH score=76.04 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling; below MA20
- COMI.CA: BULLISH_WATCH score=74.4 liquidity=TRADEABLE sector=IMPROVING risk=momentum is extended
- GIHD.CA: BULLISH_WATCH score=72.7 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling; sector is not leading
- SAUD.CA: BULLISH_WATCH score=72.4 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling; momentum is extended

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=0.02 buy_ready=False sector_rank=12 price=207.64 support=200.06 resistance=238.9 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=31.28 liquidity=1336371.04 spike=0.29
- ABUK.CA: score=15.36 buy_ready=False sector_rank=17 price=69.13 support=66.87 resistance=84.6 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=50.41 liquidity=17328470.76 spike=0.12
- ACAMD.CA: score=8.68 buy_ready=False sector_rank=12 price=1.6 support=1.57 resistance=2.02 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=23.4 liquidity=46175818.29 spike=0.54
- ACGC.CA: score=16.45 buy_ready=False sector_rank=1 price=13.39 support=12.81 resistance=14.1 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=46.11 liquidity=4049457.46 spike=0.56
- ADCI.CA: score=-0.91 buy_ready=False sector_rank=12 price=207.52 support=204.67 resistance=247.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=13.93 liquidity=412964.81 spike=0.3
- ADIB.CA: score=13.26 buy_ready=False sector_rank=6 price=45.7 support=44.26 resistance=48.85 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=38.13 liquidity=8500885.64 spike=0.17
- ADPC.CA: score=3.56 buy_ready=False sector_rank=12 price=2.85 support=2.65 resistance=3.13 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=31.58 liquidity=2878066.7 spike=0.81
- AFDI.CA: score=8.46 buy_ready=False sector_rank=12 price=47.39 support=44.1 resistance=54.9 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=35.22 liquidity=777290.77 spike=0.09
- AFMC.CA: score=7.96 buy_ready=False sector_rank=12 price=119.89 support=116.0 resistance=142.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=35.09 liquidity=3278751.7 spike=0.29
- AJWA.CA: score=12.68 buy_ready=False sector_rank=12 price=305.0 support=259.0 resistance=327.7 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=31.64 liquidity=12864290.0 spike=0.31
- ALCN.CA: score=0.87 buy_ready=False sector_rank=15 price=29.2 support=27.98 resistance=32.3 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=27.39 liquidity=2395714.06 spike=0.33
- ALUM.CA: score=6.39 buy_ready=False sector_rank=12 price=18.98 support=18.01 resistance=22.5 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=36.34 liquidity=711123.64 spike=0.26
- AMER.CA: score=9.71 buy_ready=False sector_rank=7 price=3.53 support=3.37 resistance=4.26 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=29.45 liquidity=49698781.35 spike=0.6
- AMES.CA: score=10.68 buy_ready=False sector_rank=12 price=32.1 support=31.25 resistance=41.6 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=30.97 liquidity=21955435.96 spike=0.25
- AMIA.CA: score=10.9 buy_ready=False sector_rank=12 price=14.24 support=14.07 resistance=16.56 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=21.72 liquidity=14075271.45 spike=1.61
- AMOC.CA: score=11.72 buy_ready=False sector_rank=11 price=11.09 support=10.48 resistance=12.53 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=34.51 liquidity=28209167.61 spike=0.48
- APSW.CA: score=13.92 buy_ready=False sector_rank=12 price=7.49 support=7.21 resistance=7.69 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=61.11 liquidity=1243984.1 spike=3.85
- ARAB.CA: score=25.91 buy_ready=False sector_rank=7 price=0.29 support=0.25 resistance=0.32 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=60.64 liquidity=240495402.43 spike=2.6
- ARCC.CA: score=7.65 buy_ready=False sector_rank=21 price=55.41 support=53.69 resistance=64.56 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=18.76 liquidity=26933027.81 spike=0.79
- AREH.CA: score=24.3 buy_ready=False sector_rank=12 price=1.14 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=47.22 liquidity=63179243.81 spike=2.81
- ASCM.CA: score=3.85 buy_ready=False sector_rank=12 price=47.0 support=44.0 resistance=61.9 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=23.61 liquidity=5172350.0 spike=0.15
- ASPI.CA: score=11.75 buy_ready=False sector_rank=12 price=0.31 support=0.29 resistance=0.34 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=35.48 liquidity=6069621.61 spike=0.25
- ATLC.CA: score=6.81 buy_ready=False sector_rank=8 price=4.97 support=4.75 resistance=5.73 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=42.51 liquidity=2696677.16 spike=0.25
- ATQA.CA: score=18.08 buy_ready=False sector_rank=17 price=9.6 support=8.82 resistance=10.35 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=38.36 liquidity=43569150.53 spike=1.36
- AXPH.CA: score=0.56 buy_ready=False sector_rank=12 price=1216.21 support=1200.0 resistance=1329.78 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=2.64 liquidity=879319.8 spike=0.39
- BINV.CA: score=1.87 buy_ready=False sector_rank=9 price=49.85 support=48.0 resistance=54.98 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=34.64 liquidity=1813991.59 spike=0.99
- BIOC.CA: score=9.68 buy_ready=False sector_rank=12 price=313.1 support=301.5 resistance=408.8 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=30.93 liquidity=17862981.55 spike=0.26
- BTFH.CA: score=17.12 buy_ready=False sector_rank=8 price=2.06 support=2.01 resistance=2.26 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=35.29 liquidity=87504038.97 spike=1.5
- CAED.CA: score=-0.16 buy_ready=False sector_rank=12 price=90.57 support=88.2 resistance=108.79 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=28.87 liquidity=1157846.88 spike=0.14
- CANA.CA: score=9.88 buy_ready=False sector_rank=6 price=30.03 support=29.9 resistance=33.98 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=2.53 liquidity=21423732.82 spike=1.06
- CCAP.CA: score=19.06 buy_ready=False sector_rank=9 price=5.73 support=5.24 resistance=5.94 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=55.22 liquidity=215319047.07 spike=0.66
- CCRS.CA: score=17.68 buy_ready=False sector_rank=12 price=2.18 support=1.95 resistance=2.61 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=10333669.02 spike=0.4
- CEFM.CA: score=-0.08 buy_ready=False sector_rank=12 price=113.8 support=109.01 resistance=129.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=32.07 liquidity=236362.61 spike=0.38
- CERA.CA: score=1.11 buy_ready=False sector_rank=12 price=0.91 support=0.9 resistance=1.07 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=22.96 liquidity=2432010.43 spike=0.21
- CFGH.CA: score=-1.32 buy_ready=False sector_rank=12 price=0.1 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=1020.0 spike=0.81
- CICH.CA: score=8.88 buy_ready=False sector_rank=8 price=10.03 support=9.25 resistance=10.3 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=46.43 liquidity=763894.81 spike=0.37
- CIEB.CA: score=22.76 buy_ready=False sector_rank=6 price=22.99 support=22.4 resistance=24.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=35.24 liquidity=71898097.64 spike=7.09
- CIRA.CA: score=10.53 buy_ready=False sector_rank=13 price=36.3 support=34.6 resistance=38.62 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=36.16 liquidity=5864954.58 spike=0.72
- CLHO.CA: score=8.11 buy_ready=False sector_rank=18 price=12.89 support=11.77 resistance=14.97 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=28.53 liquidity=11069287.79 spike=0.54
- CNFN.CA: score=7.93 buy_ready=False sector_rank=8 price=3.88 support=3.62 resistance=4.16 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=41.67 liquidity=1815033.01 spike=0.64
- COMI.CA: score=23.76 buy_ready=False sector_rank=6 price=129.97 support=122.1 resistance=129.97 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=62.6 liquidity=285620385.07 spike=0.98
- COPR.CA: score=17.68 buy_ready=False sector_rank=12 price=0.45 support=0.4 resistance=0.54 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=43.46 liquidity=26119164.75 spike=0.55
- COSG.CA: score=23.68 buy_ready=False sector_rank=12 price=1.63 support=1.24 resistance=1.71 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=76.92 liquidity=186122335.12 spike=8.32
- CPCI.CA: score=0.8 buy_ready=False sector_rank=12 price=465.64 support=431.2 resistance=550.01 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=29.8 liquidity=1117070.4 spike=0.34
- CSAG.CA: score=8.98 buy_ready=False sector_rank=15 price=34.55 support=33.3 resistance=37.69 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=44.42 liquidity=1504168.77 spike=0.18
- DAPH.CA: score=3.75 buy_ready=False sector_rank=12 price=76.84 support=72.5 resistance=94.5 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=20.3 liquidity=5073437.6 spike=0.42
- DEIN.CA: score=-1.32 buy_ready=False sector_rank=12 price=8.66 support=8.66 resistance=12.42 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=0.21 liquidity=0.0 spike=0.0
- DOMT.CA: score=3.63 buy_ready=False sector_rank=14 price=21.85 support=21.6 resistance=25.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=22.65 liquidity=1761328.53 spike=2.6
- DSCW.CA: score=5.8 buy_ready=False sector_rank=12 price=1.35 support=1.32 resistance=1.51 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=18.75 liquidity=7120021.63 spike=0.88
- DTPP.CA: score=5.77 buy_ready=False sector_rank=12 price=52.1 support=49.2 resistance=62.5 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=29.13 liquidity=5093504.25 spike=0.31
- EALR.CA: score=4.28 buy_ready=False sector_rank=12 price=280.49 support=271.25 resistance=311.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=43.19 liquidity=595199.76 spike=0.22
- EASB.CA: score=4.25 buy_ready=False sector_rank=12 price=4.7 support=4.1 resistance=5.95 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=33.83 liquidity=3568159.96 spike=0.85
- EAST.CA: score=16.66 buy_ready=False sector_rank=14 price=33.12 support=32.66 resistance=36.09 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=43.46 liquidity=26790667.78 spike=0.08
- EBSC.CA: score=10.76 buy_ready=False sector_rank=12 price=1.55 support=1.42 resistance=1.88 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=51.92 liquidity=4081070.82 spike=0.77
- ECAP.CA: score=12.66 buy_ready=False sector_rank=12 price=26.55 support=24.8 resistance=30.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=33.09 liquidity=8975598.94 spike=6.38
- EDFM.CA: score=13.75 buy_ready=False sector_rank=12 price=358.96 support=344.02 resistance=362.8 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=61.71 liquidity=66766.56 spike=0.16
- EEII.CA: score=5.2 buy_ready=False sector_rank=12 price=1.92 support=1.88 resistance=2.14 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=32.35 liquidity=3515210.8 spike=0.49
- EFIC.CA: score=0.35 buy_ready=False sector_rank=17 price=141.76 support=140.01 resistance=170.9 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=11.94 liquidity=1996264.24 spike=0.28
- EFID.CA: score=15.31 buy_ready=False sector_rank=14 price=21.69 support=20.4 resistance=22.03 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=58.96 liquidity=6646987.42 spike=0.2
- EFIH.CA: score=20.77 buy_ready=False sector_rank=2 price=24.01 support=23.01 resistance=25.2 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=50.11 liquidity=5370772.94 spike=0.2
- EGAL.CA: score=8.36 buy_ready=False sector_rank=17 price=275.09 support=265.01 resistance=306.2 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=26.92 liquidity=20909865.71 spike=0.63
- EGAS.CA: score=0.25 buy_ready=False sector_rank=11 price=45.59 support=45.08 resistance=52.88 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=16.98 liquidity=1530775.44 spike=0.52
- EGBE.CA: score=9.92 buy_ready=False sector_rank=6 price=0.49 support=0.48 resistance=0.5 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=49.18 liquidity=138425.19 spike=3.01
- EGCH.CA: score=10.36 buy_ready=False sector_rank=17 price=9.65 support=9.1 resistance=10.62 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=32.86 liquidity=15077670.85 spike=0.83
- EGSA.CA: score=5.93 buy_ready=False sector_rank=5 price=8.92 support=8.9 resistance=9.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- EGTS.CA: score=22.51 buy_ready=False sector_rank=7 price=12.59 support=11.01 resistance=14.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=43.73 liquidity=69900322.94 spike=2.9
- EHDR.CA: score=5.45 buy_ready=False sector_rank=12 price=1.95 support=1.85 resistance=2.2 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=30.23 liquidity=6445809.01 spike=1.16
- ELEC.CA: score=15.39 buy_ready=False sector_rank=16 price=1.52 support=1.46 resistance=1.64 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=39.39 liquidity=10375948.51 spike=0.67
- ELKA.CA: score=8.92 buy_ready=False sector_rank=12 price=1.35 support=1.28 resistance=1.54 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=34.37 liquidity=10438243.38 spike=1.12
- ELNA.CA: score=9.68 buy_ready=False sector_rank=12 price=41.28 support=39.22 resistance=41.28 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ELSH.CA: score=15.68 buy_ready=False sector_rank=12 price=10.44 support=9.5 resistance=11.5 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=42.63 liquidity=10319970.91 spike=0.54
- ELWA.CA: score=1.15 buy_ready=False sector_rank=12 price=0.96 support=0.91 resistance=1.16 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=20.1 liquidity=465275.85 spike=0.69
- EMFD.CA: score=10.71 buy_ready=False sector_rank=7 price=11.9 support=11.7 resistance=13.09 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=21.52 liquidity=15735429.0 spike=0.54
- ENGC.CA: score=2.05 buy_ready=False sector_rank=12 price=34.64 support=32.2 resistance=39.4 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=31.24 liquidity=3369536.66 spike=0.61
- EOSB.CA: score=6.68 buy_ready=False sector_rank=12 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=436.31 spike=0.01
- EPCO.CA: score=7.81 buy_ready=False sector_rank=12 price=8.3 support=8.03 resistance=9.24 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=47.91 liquidity=2127995.55 spike=0.6
- EPPK.CA: score=7.68 buy_ready=False sector_rank=12 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=17.93 buy_ready=False sector_rank=5 price=145.5 support=129.03 resistance=147.45 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=75.19 liquidity=178033509.0 spike=0.39
- ETRS.CA: score=20.57 buy_ready=False sector_rank=12 price=11.48 support=10.75 resistance=11.77 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=60.26 liquidity=8893188.29 spike=0.33
- EXPA.CA: score=5.27 buy_ready=False sector_rank=6 price=13.24 support=12.7 resistance=14.4 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=34.52 liquidity=3511671.62 spike=0.27
- FAIT.CA: score=9.39 buy_ready=False sector_rank=6 price=46.89 support=45.05 resistance=50.93 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=39.27 liquidity=625231.25 spike=0.2
- FAITA.CA: score=10.98 buy_ready=False sector_rank=6 price=1.02 support=1.0 resistance=1.03 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=63.64 liquidity=37026.0 spike=1.09
- FERC.CA: score=2.79 buy_ready=False sector_rank=17 price=55.35 support=50.6 resistance=68.39 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=19.59 liquidity=4058760.04 spike=1.19
- FWRY.CA: score=20.27 buy_ready=False sector_rank=2 price=17.81 support=16.93 resistance=18.94 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=48.86 liquidity=9867701.44 spike=0.12
- GBCO.CA: score=7.85 buy_ready=False sector_rank=20 price=18.79 support=17.85 resistance=22.85 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=17.36 liquidity=66949600.02 spike=1.03
- GDWA.CA: score=3.82 buy_ready=False sector_rank=12 price=0.5 support=0.49 resistance=0.56 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=23.33 liquidity=5143945.48 spike=1.0
- GGCC.CA: score=17.08 buy_ready=False sector_rank=12 price=0.49 support=0.46 resistance=0.55 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=38.74 liquidity=14678740.68 spike=1.7
- GIHD.CA: score=20.74 buy_ready=False sector_rank=12 price=50.4 support=45.17 resistance=55.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=53.96 liquidity=9061617.87 spike=0.58
- GMCI.CA: score=11.41 buy_ready=False sector_rank=12 price=1.51 support=1.42 resistance=1.68 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=41.67 liquidity=747203.87 spike=3.49
- GRCA.CA: score=8.38 buy_ready=False sector_rank=12 price=30.57 support=28.56 resistance=35.99 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=43.07 liquidity=2703121.65 spike=0.42
- GSSC.CA: score=7.91 buy_ready=False sector_rank=12 price=229.54 support=215.4 resistance=239.85 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=45.34 liquidity=226096.89 spike=0.3
- GTWL.CA: score=15.68 buy_ready=False sector_rank=12 price=40.0 support=37.25 resistance=129.7 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=47.85 liquidity=20588160.0 spike=0.24
- HDBK.CA: score=16.08 buy_ready=False sector_rank=6 price=98.0 support=91.5 resistance=104.94 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=36.66 liquidity=76224694.0 spike=1.66
- HELI.CA: score=14.71 buy_ready=False sector_rank=7 price=6.17 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=38.85 liquidity=35174035.15 spike=0.83
- HRHO.CA: score=17.12 buy_ready=False sector_rank=8 price=25.29 support=24.25 resistance=27.75 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=38.54 liquidity=87613869.89 spike=0.7
- ICID.CA: score=12.04 buy_ready=False sector_rank=12 price=18.75 support=16.09 resistance=19.65 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=64.97 liquidity=362625.0 spike=0.08
- IDRE.CA: score=4.54 buy_ready=False sector_rank=12 price=38.32 support=37.41 resistance=43.99 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=35.48 liquidity=864230.95 spike=0.3
- IFAP.CA: score=10.97 buy_ready=False sector_rank=4 price=15.9 support=15.31 resistance=17.1 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=51.53 liquidity=3782848.41 spike=0.61
- INFI.CA: score=21.68 buy_ready=False sector_rank=12 price=142.5 support=123.13 resistance=151.39 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=61.87 liquidity=45774420.0 spike=0.97
- IRON.CA: score=0.58 buy_ready=False sector_rank=17 price=23.45 support=22.51 resistance=26.52 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=26.71 liquidity=2219378.42 spike=0.39
- ISMA.CA: score=9.14 buy_ready=False sector_rank=12 price=19.85 support=18.02 resistance=22.2 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=43.46 liquidity=3459458.07 spike=0.62
- ISMQ.CA: score=16.46 buy_ready=False sector_rank=17 price=6.55 support=6.18 resistance=7.2 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=41.35 liquidity=21789649.83 spike=2.55
- ISPH.CA: score=13.11 buy_ready=False sector_rank=18 price=9.4 support=9.04 resistance=10.49 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=38.55 liquidity=18604272.45 spike=0.53
- JUFO.CA: score=8.66 buy_ready=False sector_rank=14 price=20.0 support=19.54 resistance=22.7 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=19.17 liquidity=11414420.0 spike=0.7
- KABO.CA: score=29.6 buy_ready=False sector_rank=1 price=8.33 support=6.81 resistance=8.35 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=64.32 liquidity=46612672.04 spike=1.6
- KWIN.CA: score=7.35 buy_ready=False sector_rank=12 price=64.74 support=60.0 resistance=72.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=44.14 liquidity=1669903.5 spike=0.42
- KZPC.CA: score=5.83 buy_ready=False sector_rank=12 price=9.4 support=8.85 resistance=11.96 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=32.37 liquidity=5151199.79 spike=0.43
- LCSW.CA: score=7.65 buy_ready=False sector_rank=21 price=30.89 support=29.72 resistance=44.38 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=19.29 liquidity=16840331.86 spike=0.59
- LUTS.CA: score=8.68 buy_ready=False sector_rank=12 price=0.5 support=0.5 resistance=0.69 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=23.95 liquidity=17005099.16 spike=0.33
- MAAL.CA: score=10.68 buy_ready=False sector_rank=12 price=5.76 support=5.7 resistance=6.54 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=33.57 liquidity=13387824.53 spike=0.46
- MASR.CA: score=8.68 buy_ready=False sector_rank=12 price=6.01 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=28.46 liquidity=14186401.2 spike=0.69
- MBSC.CA: score=11.95 buy_ready=False sector_rank=21 price=317.9 support=295.55 resistance=354.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=37.66 liquidity=8300368.84 spike=0.4
- MCQE.CA: score=1.86 buy_ready=False sector_rank=21 price=164.45 support=160.03 resistance=183.4 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=22.18 liquidity=4213866.72 spike=0.25
- MCRO.CA: score=13.68 buy_ready=False sector_rank=12 price=1.2 support=1.13 resistance=1.34 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=27101759.88 spike=1.0
- MENA.CA: score=12.98 buy_ready=False sector_rank=7 price=6.3 support=5.8 resistance=7.13 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=37.04 liquidity=4270839.43 spike=0.72
- MEPA.CA: score=22.68 buy_ready=False sector_rank=12 price=1.3 support=1.2 resistance=1.42 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=46.67 liquidity=24153156.71 spike=3.77
- MFPC.CA: score=8.36 buy_ready=False sector_rank=17 price=35.22 support=34.65 resistance=45.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=25.69 liquidity=34896364.63 spike=0.21
- MFSC.CA: score=-0.87 buy_ready=False sector_rank=12 price=32.04 support=31.14 resistance=35.97 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=23.33 liquidity=454006.81 spike=0.75
- MHOT.CA: score=9.53 buy_ready=False sector_rank=3 price=15.41 support=14.7 resistance=16.99 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=32.0 liquidity=3262790.09 spike=0.7
- MICH.CA: score=1.59 buy_ready=False sector_rank=12 price=40.7 support=40.0 resistance=48.5 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=22.8 liquidity=1905451.94 spike=0.16
- MILS.CA: score=8.18 buy_ready=False sector_rank=12 price=125.14 support=120.0 resistance=141.72 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=40.53 liquidity=2501548.59 spike=0.72
- MIPH.CA: score=-0.67 buy_ready=False sector_rank=18 price=750.0 support=730.0 resistance=796.99 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=17.39 liquidity=217500.0 spike=0.64
- MOED.CA: score=4.58 buy_ready=False sector_rank=12 price=0.44 support=0.44 resistance=0.53 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=22.31 liquidity=5898528.75 spike=0.61
- MOIL.CA: score=11.79 buy_ready=False sector_rank=11 price=0.68 support=0.65 resistance=0.69 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=48.98 liquidity=69473.3 spike=0.46
- MOIN.CA: score=3.77 buy_ready=False sector_rank=12 price=25.07 support=24.89 resistance=33.2 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=14.0 liquidity=4573620.32 spike=1.26
- MOSC.CA: score=15.61 buy_ready=False sector_rank=12 price=272.43 support=261.12 resistance=293.95 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=35.32 liquidity=6046856.12 spike=1.94
- MPCI.CA: score=14.68 buy_ready=False sector_rank=12 price=299.77 support=280.01 resistance=332.31 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=41.24 liquidity=46978753.6 spike=0.62
- MPCO.CA: score=21.19 buy_ready=False sector_rank=4 price=2.17 support=1.85 resistance=2.28 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=67.35 liquidity=50580273.55 spike=0.53
- MPRC.CA: score=1.14 buy_ready=False sector_rank=12 price=29.7 support=28.0 resistance=40.8 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=30.42 liquidity=2464387.26 spike=0.16
- MTIE.CA: score=12.79 buy_ready=False sector_rank=20 price=6.44 support=6.21 resistance=7.17 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=43.07 liquidity=10094848.21 spike=0.45
- NAHO.CA: score=7.68 buy_ready=False sector_rank=12 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=57.14 liquidity=2806.25 spike=0.12
- NCCW.CA: score=18.51 buy_ready=False sector_rank=12 price=5.4 support=5.1 resistance=5.83 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=55.81 liquidity=7832953.94 spike=0.43
- NEDA.CA: score=3.89 buy_ready=False sector_rank=12 price=2.36 support=2.34 resistance=2.44 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=313818.63 spike=3.45
- NHPS.CA: score=1.21 buy_ready=False sector_rank=12 price=55.39 support=53.0 resistance=63.88 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=33.07 liquidity=2527113.33 spike=0.68
- NINH.CA: score=2.34 buy_ready=False sector_rank=12 price=13.23 support=12.91 resistance=15.77 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=18.53 liquidity=3657869.96 spike=0.64
- NIPH.CA: score=8.11 buy_ready=False sector_rank=18 price=217.73 support=210.0 resistance=284.8 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=25.9 liquidity=37242715.77 spike=0.51
- OBRI.CA: score=8.4 buy_ready=False sector_rank=12 price=21.98 support=20.01 resistance=24.8 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=41.69 liquidity=2717848.92 spike=0.38
- OCDI.CA: score=9.95 buy_ready=False sector_rank=7 price=23.14 support=22.2 resistance=26.1 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=21.41 liquidity=27117603.3 spike=1.12
- OCPH.CA: score=4.9 buy_ready=False sector_rank=12 price=177.02 support=170.0 resistance=193.95 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=37.43 liquidity=1224093.33 spike=0.74
- ODIN.CA: score=9.69 buy_ready=False sector_rank=12 price=1.97 support=1.84 resistance=2.25 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=37.78 liquidity=5374071.43 spike=1.32
- OFH.CA: score=11.42 buy_ready=False sector_rank=12 price=0.68 support=0.62 resistance=0.78 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=34.98 liquidity=32345744.14 spike=2.37
- OIH.CA: score=17.8 buy_ready=False sector_rank=9 price=1.51 support=1.42 resistance=1.63 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=51253123.34 spike=1.87
- OLFI.CA: score=-0.22 buy_ready=False sector_rank=14 price=18.92 support=18.5 resistance=20.7 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=17.86 liquidity=1120934.32 spike=0.38
- ORAS.CA: score=5.0 buy_ready=False sector_rank=19 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=11.71 buy_ready=False sector_rank=7 price=10.07 support=9.7 resistance=11.41 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=29.63 liquidity=24642094.85 spike=0.28
- ORWE.CA: score=20.4 buy_ready=False sector_rank=1 price=23.28 support=22.0 resistance=25.3 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=40.24 liquidity=11382942.58 spike=0.81
- PHAR.CA: score=8.11 buy_ready=False sector_rank=18 price=94.18 support=92.5 resistance=105.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=28.07 liquidity=11954644.16 spike=0.57
- PHDC.CA: score=16.71 buy_ready=False sector_rank=7 price=11.14 support=10.68 resistance=11.7 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=16036865.99 spike=0.17
- PHTV.CA: score=10.57 buy_ready=False sector_rank=12 price=335.0 support=325.01 resistance=358.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=1345025.0 spike=1.77
- POUL.CA: score=10.66 buy_ready=False sector_rank=14 price=6.25 support=5.91 resistance=7.22 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=24.81 liquidity=33781231.25 spike=0.79
- PRCL.CA: score=10.31 buy_ready=False sector_rank=21 price=17.22 support=16.52 resistance=19.88 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=34.57 liquidity=16889495.87 spike=1.33
- PRDC.CA: score=15.2 buy_ready=False sector_rank=7 price=6.4 support=5.98 resistance=7.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=45.92 liquidity=5486246.48 spike=0.66
- PRMH.CA: score=8.64 buy_ready=False sector_rank=12 price=2.02 support=1.83 resistance=2.15 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=962063.37 spike=0.19
- RACC.CA: score=12.96 buy_ready=False sector_rank=12 price=8.08 support=7.4 resistance=8.4 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=39.26 liquidity=2275263.34 spike=0.47
- RAKT.CA: score=8.77 buy_ready=False sector_rank=12 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=65.92 liquidity=87165.0 spike=0.41
- RAYA.CA: score=8.58 buy_ready=False sector_rank=10 price=5.8 support=5.43 resistance=6.75 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=28.49 liquidity=9811088.92 spike=0.24
- RMDA.CA: score=15.31 buy_ready=False sector_rank=18 price=4.95 support=4.65 resistance=5.3 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=40.51 liquidity=14306494.4 spike=1.1
- ROTO.CA: score=10.24 buy_ready=False sector_rank=12 price=30.02 support=28.7 resistance=34.7 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=38.58 liquidity=4397329.67 spike=1.08
- RREI.CA: score=5.17 buy_ready=False sector_rank=12 price=2.49 support=2.26 resistance=2.93 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=38.57 liquidity=1485347.26 spike=0.17
- RTVC.CA: score=3.98 buy_ready=False sector_rank=12 price=2.82 support=2.82 resistance=3.11 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=303113.33 spike=3.82
- RUBX.CA: score=8.68 buy_ready=False sector_rank=12 price=7.17 support=7.15 resistance=13.94 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=15.29 liquidity=23559530.41 spike=0.6
- SAUD.CA: score=18.76 buy_ready=False sector_rank=6 price=23.09 support=21.7 resistance=24.65 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=66.21 liquidity=25644331.42 spike=0.4
- SCEM.CA: score=4.98 buy_ready=False sector_rank=21 price=82.19 support=80.5 resistance=101.7 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=13.32 liquidity=6335534.15 spike=0.16
- SCFM.CA: score=-0.99 buy_ready=False sector_rank=12 price=183.7 support=173.03 resistance=220.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=27.91 liquidity=331762.19 spike=0.18
- SCTS.CA: score=0.07 buy_ready=False sector_rank=13 price=479.73 support=445.25 resistance=563.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=27.65 liquidity=1402250.82 spike=0.2
- SDTI.CA: score=9.68 buy_ready=False sector_rank=12 price=85.31 support=82.25 resistance=97.96 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=22.95 liquidity=15404852.81 spike=0.6
- SEIG.CA: score=4.02 buy_ready=False sector_rank=12 price=205.55 support=192.51 resistance=237.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=35.61 liquidity=338335.31 spike=0.16
- SIPC.CA: score=11.48 buy_ready=False sector_rank=12 price=4.26 support=4.01 resistance=4.96 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=36.36 liquidity=6801260.77 spike=0.53
- SKPC.CA: score=13.69 buy_ready=False sector_rank=17 price=14.5 support=14.27 resistance=15.55 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=40.0 liquidity=8336572.0 spike=0.26
- SMFR.CA: score=4.48 buy_ready=False sector_rank=12 price=207.55 support=200.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=43.26 liquidity=798859.96 spike=0.11
- SNFC.CA: score=16.68 buy_ready=False sector_rank=12 price=12.3 support=11.16 resistance=12.5 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=77.64 liquidity=10243846.06 spike=0.81
- SPIN.CA: score=23.44 buy_ready=False sector_rank=1 price=15.46 support=13.8 resistance=16.1 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=55.56 liquidity=5284444.45 spike=1.88
- SPMD.CA: score=9.09 buy_ready=False sector_rank=12 price=0.31 support=0.3 resistance=0.34 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=42.11 liquidity=3405588.32 spike=0.78
- SUGR.CA: score=19.66 buy_ready=False sector_rank=14 price=56.5 support=49.12 resistance=58.5 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=69.52 liquidity=22138395.0 spike=0.94
- SVCE.CA: score=10.68 buy_ready=False sector_rank=12 price=8.41 support=8.05 resistance=9.21 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=32.12 liquidity=12624561.94 spike=0.4
- SWDY.CA: score=13.9 buy_ready=False sector_rank=16 price=110.62 support=106.5 resistance=121.06 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=36.96 liquidity=9514979.54 spike=0.03
- TALM.CA: score=8.98 buy_ready=False sector_rank=13 price=19.71 support=18.86 resistance=20.8 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=43.4 liquidity=4318243.99 spike=0.98
- TMGH.CA: score=17.71 buy_ready=False sector_rank=7 price=84.9 support=78.3 resistance=91.54 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=43.58 liquidity=75669418.66 spike=0.28
- TRTO.CA: score=7.54 buy_ready=False sector_rank=12 price=0.06 support=0.05 resistance=0.06 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=3198.72 spike=1.43
- UEFM.CA: score=0.58 buy_ready=False sector_rank=12 price=420.07 support=416.11 resistance=470.87 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=27.93 liquidity=1284154.01 spike=1.31
- UEGC.CA: score=17.38 buy_ready=False sector_rank=12 price=1.4 support=1.3 resistance=1.51 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=42.42 liquidity=28682143.91 spike=1.85
- UNIP.CA: score=10.17 buy_ready=False sector_rank=12 price=0.31 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=38.81 liquidity=3492301.15 spike=0.77
- UNIT.CA: score=13.23 buy_ready=False sector_rank=7 price=16.7 support=14.73 resistance=18.23 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=50.6 liquidity=522409.42 spike=0.13
- WCDF.CA: score=6.05 buy_ready=False sector_rank=12 price=490.96 support=466.66 resistance=529.97 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=41.32 liquidity=369692.87 spike=0.62
- WKOL.CA: score=1.88 buy_ready=False sector_rank=12 price=158.64 support=154.26 resistance=178.0 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=31.13 liquidity=1197732.0 spike=0.51
- ZEOT.CA: score=25.66 buy_ready=False sector_rank=12 price=13.45 support=11.7 resistance=13.9 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=59.11 liquidity=40309488.03 spike=2.99
- ZMID.CA: score=9.71 buy_ready=False sector_rank=7 price=6.1 support=5.9 resistance=7.07 source=Yahoo Finance as_of=2026-12-22T22:00:00+00:00 freshness=FRESH RSI=31.22 liquidity=56873458.91 spike=0.79

## Backtesting Lite
- KABO.CA: 180d return=40.47%, max drawdown=-38.3%, MA20>MA50 days last20=7, as_of=2026-12-22T22:00:00+00:00
- ARAB.CA: 180d return=54.26%, max drawdown=-25.96%, MA20>MA50 days last20=19, as_of=2026-12-22T22:00:00+00:00
- ZEOT.CA: 180d return=59.51%, max drawdown=-38.04%, MA20>MA50 days last20=20, as_of=2026-12-22T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- KABO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=El Nasr Clothing and Textiles summary=Evidence rejected for KABO.CA: source text did not clearly match KABO.CA / El Nasr Clothing and Textiles.
- ARAB.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Arab Developers Holding summary=Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- ZEOT.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Extracted Oil & Derivatives Co. summary=Evidence rejected for ZEOT.CA: source text did not clearly match ZEOT.CA / Extracted Oil & Derivatives Co..
- AREH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Real Estate Egyptian Consortium S.A.E summary=Evidence rejected for AREH.CA: source text did not clearly match AREH.CA / Real Estate Egyptian Consortium S.A.E.
- COMI.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Commercial International Bank Egypt summary=Evidence rejected for COMI.CA: source text did not clearly match COMI.CA / Commercial International Bank Egypt.
- COSG.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Cairo Oil & Soap Company summary=Evidence rejected for COSG.CA: source text did not clearly match COSG.CA / Cairo Oil & Soap Company.
- SPIN.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Alexandria Spinning and Weaving summary=Evidence rejected for SPIN.CA: source text did not clearly match SPIN.CA / Alexandria Spinning and Weaving.
- CIEB.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Credit Agricole Egypt summary=Evidence rejected for CIEB.CA: source text did not clearly match CIEB.CA / Credit Agricole Egypt.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for KABO.CA.
- No Yahoo or Mubasher evidence found for KABO.CA.
- Evidence rejected for KABO.CA: source text did not clearly match KABO.CA / El Nasr Clothing and Textiles.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for ARAB.CA.
- No Yahoo or Mubasher evidence found for ARAB.CA.
- Evidence rejected for ARAB.CA: source text did not clearly match ARAB.CA / Arab Developers Holding.
- Mubasher stock page returned no evidence titles for ZEOT.CA.
- No Yahoo or Mubasher evidence found for ZEOT.CA.
- Evidence rejected for ZEOT.CA: source text did not clearly match ZEOT.CA / Extracted Oil & Derivatives Co..
- Mubasher stock page returned no evidence titles for AREH.CA.
- No Yahoo or Mubasher evidence found for AREH.CA.
- Evidence rejected for AREH.CA: source text did not clearly match AREH.CA / Real Estate Egyptian Consortium S.A.E.
- Mubasher stock page returned no evidence titles for COMI.CA.
- No Yahoo or Mubasher evidence found for COMI.CA.
- Evidence rejected for COMI.CA: source text did not clearly match COMI.CA / Commercial International Bank Egypt.
- Mubasher stock page returned no evidence titles for COSG.CA.
- No Yahoo or Mubasher evidence found for COSG.CA.
- Evidence rejected for COSG.CA: source text did not clearly match COSG.CA / Cairo Oil & Soap Company.
- Mubasher stock page returned no evidence titles for SPIN.CA.
- No Yahoo or Mubasher evidence found for SPIN.CA.
- Evidence rejected for SPIN.CA: source text did not clearly match SPIN.CA / Alexandria Spinning and Weaving.
- Mubasher stock page returned no evidence titles for CIEB.CA.
- No Yahoo or Mubasher evidence found for CIEB.CA.
- Evidence rejected for CIEB.CA: source text did not clearly match CIEB.CA / Credit Agricole Egypt.
