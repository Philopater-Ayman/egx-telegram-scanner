# Telegram-First EGX Scanner Report

Scan phase: Post-close tomorrow tickets
Generated UTC: 2026-12-23T19:16:51.228894+00:00
Generated Cairo: 2026-12-23 21:16
Run timing: target 15:30 Cairo | generated Cairo 2026-12-23 21:16 | cron 30 12 * * 0-4
Trigger: scheduled cron=30 12 * * 0-4 mapped to post_close; Cairo now 2026-12-23 21:11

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
- EGX30 regime: BEARISH / above MA20 20.0% / above MA50 40.0%
- EGX70 regime: BEARISH / above MA20 17.5% / above MA50 25.0%
- Sector breadth: 28.57%
- Risk mode: DEFENSIVE_NO_NEW_BUY

## Top Liquidity
- COMI.CA: liquidity=504597750.8 spike=1.74 score=24.64
- CCAP.CA: liquidity=497300664.15 spike=1.48 score=19.93
- ETEL.CA: liquidity=275820929.54 spike=0.59 score=23.04
- TMGH.CA: liquidity=197419942.85 spike=0.69 score=17.2
- NIPH.CA: liquidity=129774952.0 spike=1.74 score=9.49

## AI Narrative
- Provider: OpenRouter ERROR
- Model: openai/gpt-oss-120b:free
- Summary: OpenRouter narrative failed; local scanner summary used.

## Top Liquidity Spikes
- NAHO.CA: spike=14.91 liquidity=343341.12 outlook=WEAK_OR_RISKY score=5.44 buy_ready=False
- EASB.CA: spike=6.28 liquidity=26454141.96 outlook=WEAK_OR_RISKY score=18.44 buy_ready=False
- COSG.CA: spike=5.77 liquidity=97088726.51 outlook=BULLISH_WATCH score=73.44 buy_ready=False
- RTVC.CA: spike=4.97 liquidity=319478.72 outlook=WEAK_OR_RISKY score=0 buy_ready=False
- MOSC.CA: spike=3.06 liquidity=14122546.87 outlook=CONSTRUCTIVE score=51.44 buy_ready=False

## Sector Leaderboard
- #1 Tourism & Leisure: score=8.74 5d=3.07% 20d=3.2% aboveMA50=100.0%
- #2 Agriculture & Food Production: score=5.64 5d=0.09% 20d=7.54% aboveMA50=50.0%
- #3 Fintech & Payments: score=5.58 5d=1.91% 20d=-0.29% aboveMA50=100.0%
- #4 Telecommunications: score=5.09 5d=3.4% 20d=1.41% aboveMA50=50.0%
- #5 Textiles: score=4.57 5d=3.66% 20d=0.43% aboveMA50=50.0%
- #6 Real Estate: score=2.99 5d=0.45% 20d=-1.15% aboveMA50=46.15%
- #7 Banking & Financials: score=2.9 5d=0.36% 20d=-0.9% aboveMA50=50.0%
- #8 Investment Holding: score=2.43 5d=0.67% 20d=-3.21% aboveMA50=0.0%

## Today's Prioritized Action Tickets
- HOLD: Local scanner HOLD: EGX30/EGX70 regime and sector breadth are defensive, so no new BUY is allowed.

## Thndr Instruction
- Advisor-only signal mode is active. The scanner never executes trades.
- If action is BUY or SELL, verify current price, liquidity, and spread manually in Thndr.
- Choose position size yourself. This system no longer tracks account balances or holdings in the daily flow.

## Top 1-3 Day Outlook
- COMI.CA: BULLISH_WATCH score=86.9 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=close to resistance
- EFIH.CA: BULLISH_WATCH score=85.58 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling
- KABO.CA: BULLISH_WATCH score=85.57 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- EGTS.CA: BULLISH_WATCH score=84.99 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=No major short-term scanner risk flags.
- NCCW.CA: BULLISH_WATCH score=84.44 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- CNFN.CA: BULLISH_WATCH score=84.17 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- ZEOT.CA: BULLISH_WATCH score=83.44 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=sector is not leading
- SAUD.CA: BULLISH_WATCH score=78.9 liquidity=TRADEABLE sector=IMPROVING risk=liquidity is cooling
- COSG.CA: BULLISH_WATCH score=73.44 liquidity=ACCUMULATION_SPIKE sector=IMPROVING risk=momentum is extended; far above support; sector is not leading
- MHOT.CA: CONSTRUCTIVE score=69.74 liquidity=TRADEABLE sector=LEADING risk=liquidity is cooling; weak RSI

## BUY-Ready Candidates
- No BUY-ready candidates. Review block reasons and institution-flow status.

## Data Quality Issues
- EKHO.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ANFI.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.
- ARVA.CA: No usable market data returned. Check Yahoo symbol or add a manual fallback row.

## Ranked Scanner Results
- AALR.CA: score=-0.54 buy_ready=False sector_rank=10 price=209.14 support=200.06 resistance=238.9 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=28.49 liquidity=880897.68 spike=0.18
- ABUK.CA: score=14.63 buy_ready=False sector_rank=20 price=69.29 support=66.87 resistance=84.6 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=45.66 liquidity=14753919.89 spike=0.1
- ACAMD.CA: score=8.58 buy_ready=False sector_rank=10 price=1.59 support=1.57 resistance=2.02 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=17.24 liquidity=71908769.11 spike=0.84
- ACGC.CA: score=10.24 buy_ready=False sector_rank=5 price=13.21 support=12.81 resistance=14.1 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=40.34 liquidity=4409405.54 spike=0.57
- ADCI.CA: score=-0.89 buy_ready=False sector_rank=10 price=206.85 support=204.67 resistance=254.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=11.58 liquidity=532845.62 spike=0.37
- ADIB.CA: score=14.16 buy_ready=False sector_rank=7 price=45.6 support=44.26 resistance=48.85 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=36.42 liquidity=19518304.15 spike=0.39
- ADPC.CA: score=0.65 buy_ready=False sector_rank=10 price=2.78 support=2.65 resistance=3.13 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=25.71 liquidity=2070346.6 spike=0.58
- AFDI.CA: score=9.33 buy_ready=False sector_rank=10 price=48.1 support=44.1 resistance=54.9 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=40.1 liquidity=1752763.94 spike=0.19
- AFMC.CA: score=3.28 buy_ready=False sector_rank=10 price=121.18 support=116.0 resistance=142.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=34.53 liquidity=3706047.95 spike=0.31
- AJWA.CA: score=14.42 buy_ready=False sector_rank=10 price=304.4 support=259.0 resistance=327.7 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=38.29 liquidity=6842607.46 spike=0.16
- ALCN.CA: score=0.3 buy_ready=False sector_rank=15 price=29.16 support=27.98 resistance=32.3 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=25.65 liquidity=2238234.11 spike=0.31
- ALUM.CA: score=4.27 buy_ready=False sector_rank=10 price=18.91 support=18.01 resistance=22.5 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=38.14 liquidity=692956.94 spike=0.25
- AMER.CA: score=9.2 buy_ready=False sector_rank=6 price=3.52 support=3.37 resistance=4.26 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=31.79 liquidity=43602574.16 spike=0.53
- AMES.CA: score=10.58 buy_ready=False sector_rank=10 price=32.5 support=31.25 resistance=41.6 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=28.0 liquidity=24524500.0 spike=0.27
- AMIA.CA: score=0.67 buy_ready=False sector_rank=10 price=14.29 support=14.11 resistance=16.56 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=23.18 liquidity=1089412.44 spike=0.13
- AMOC.CA: score=9.39 buy_ready=False sector_rank=12 price=11.04 support=10.48 resistance=12.53 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=27.34 liquidity=23683736.56 spike=0.36
- APSW.CA: score=0.7 buy_ready=False sector_rank=10 price=7.33 support=7.21 resistance=7.6 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=30.0 liquidity=125922.07 spike=0.46
- ARAB.CA: score=14.2 buy_ready=False sector_rank=6 price=0.3 support=0.25 resistance=0.32 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=64.04 liquidity=815.1 spike=0.0
- ARCC.CA: score=8.98 buy_ready=False sector_rank=18 price=56.4 support=53.69 resistance=64.56 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=19.2 liquidity=33551176.51 spike=1.01
- AREH.CA: score=8.58 buy_ready=False sector_rank=10 price=1.05 support=0.98 resistance=1.33 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=26.67 liquidity=17725533.25 spike=0.9
- ASCM.CA: score=11.58 buy_ready=False sector_rank=10 price=48.0 support=44.0 resistance=61.9 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=34.83 liquidity=18379200.0 spike=0.55
- ASPI.CA: score=8.55 buy_ready=False sector_rank=10 price=0.31 support=0.29 resistance=0.34 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=33.85 liquidity=9974724.67 spike=0.41
- ATLC.CA: score=6.37 buy_ready=False sector_rank=11 price=4.98 support=4.75 resistance=5.73 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=42.01 liquidity=2905207.51 spike=0.27
- ATQA.CA: score=6.29 buy_ready=False sector_rank=20 price=9.1 support=8.82 resistance=10.35 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=36.16 liquidity=3658473.15 spike=0.12
- AXPH.CA: score=0.72 buy_ready=False sector_rank=10 price=1217.56 support=1200.0 resistance=1346.99 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=2.95 liquidity=1144506.46 spike=0.49
- BINV.CA: score=0.73 buy_ready=False sector_rank=8 price=48.42 support=48.0 resistance=54.98 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=24.82 liquidity=756659.31 spike=0.4
- BIOC.CA: score=9.58 buy_ready=False sector_rank=10 price=317.8 support=301.5 resistance=408.8 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=31.53 liquidity=27901567.73 spike=0.39
- BTFH.CA: score=10.47 buy_ready=False sector_rank=11 price=2.05 support=2.01 resistance=2.26 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=31.43 liquidity=57765431.66 spike=1.0
- CAED.CA: score=2.05 buy_ready=False sector_rank=10 price=91.06 support=88.2 resistance=108.79 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=27.4 liquidity=3470114.39 spike=0.39
- CANA.CA: score=11.16 buy_ready=False sector_rank=7 price=30.31 support=30.2 resistance=33.98 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=19.78 liquidity=14773881.8 spike=0.77
- CCAP.CA: score=19.93 buy_ready=False sector_rank=8 price=5.8 support=5.24 resistance=5.94 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=52.5 liquidity=497300664.15 spike=1.48
- CCRS.CA: score=17.58 buy_ready=False sector_rank=10 price=2.23 support=1.95 resistance=2.61 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=52.75 liquidity=15027260.99 spike=0.59
- CEFM.CA: score=-0.26 buy_ready=False sector_rank=10 price=113.8 support=109.01 resistance=129.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=27.86 liquidity=162051.2 spike=0.26
- CERA.CA: score=7.82 buy_ready=False sector_rank=10 price=0.92 support=0.9 resistance=1.07 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=23.08 liquidity=9239353.63 spike=0.75
- CFGH.CA: score=-1.42 buy_ready=False sector_rank=10 price=0.1 support=0.1 resistance=0.11 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=1020.0 spike=0.81
- CICH.CA: score=6.21 buy_ready=False sector_rank=11 price=9.92 support=9.25 resistance=10.4 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=42.14 liquidity=742809.61 spike=0.35
- CIEB.CA: score=8.98 buy_ready=False sector_rank=7 price=23.06 support=22.4 resistance=24.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=38.82 liquidity=1822731.54 spike=0.27
- CIRA.CA: score=2.77 buy_ready=False sector_rank=19 price=36.12 support=34.6 resistance=38.62 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=33.39 liquidity=3814849.81 spike=0.45
- CLHO.CA: score=8.01 buy_ready=False sector_rank=16 price=12.7 support=11.77 resistance=14.97 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=26.03 liquidity=18411685.02 spike=0.87
- CNFN.CA: score=17.53 buy_ready=False sector_rank=11 price=3.95 support=3.62 resistance=4.16 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=40.7 liquidity=5306785.56 spike=1.88
- COMI.CA: score=24.64 buy_ready=False sector_rank=7 price=127.99 support=122.1 resistance=128.51 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=57.53 liquidity=504597750.8 spike=1.74
- COPR.CA: score=12.58 buy_ready=False sector_rank=10 price=0.44 support=0.4 resistance=0.54 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=32.55 liquidity=13203621.19 spike=0.28
- COSG.CA: score=26.58 buy_ready=False sector_rank=10 price=1.55 support=1.24 resistance=1.62 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=66.67 liquidity=97088726.51 spike=5.77
- CPCI.CA: score=0.42 buy_ready=False sector_rank=10 price=464.02 support=431.2 resistance=558.17 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=29.09 liquidity=842660.3 spike=0.25
- CSAG.CA: score=8.14 buy_ready=False sector_rank=15 price=34.26 support=33.3 resistance=37.69 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=40.25 liquidity=1078641.79 spike=0.13
- DAPH.CA: score=8.66 buy_ready=False sector_rank=10 price=78.05 support=72.5 resistance=94.5 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=20.85 liquidity=12818073.95 spike=1.04
- DEIN.CA: score=-1.42 buy_ready=False sector_rank=10 price=8.66 support=8.66 resistance=12.42 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=0.21 liquidity=0.0 spike=0.0
- DOMT.CA: score=-1.53 buy_ready=False sector_rank=13 price=22.14 support=21.6 resistance=25.49 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=23.17 liquidity=108109.62 spike=0.14
- DSCW.CA: score=5.03 buy_ready=False sector_rank=10 price=1.34 support=1.32 resistance=1.51 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=10.53 liquidity=6450382.28 spike=0.8
- DTPP.CA: score=6.5 buy_ready=False sector_rank=10 price=52.1 support=49.2 resistance=62.5 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=28.62 liquidity=5927052.13 spike=0.35
- EALR.CA: score=4.42 buy_ready=False sector_rank=10 price=278.99 support=271.25 resistance=311.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=37.11 liquidity=847850.58 spike=0.3
- EASB.CA: score=15.58 buy_ready=False sector_rank=10 price=4.82 support=4.1 resistance=5.95 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=34.08 liquidity=26454141.96 spike=6.28
- EAST.CA: score=16.36 buy_ready=False sector_rank=13 price=33.53 support=32.66 resistance=36.09 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=50.31 liquidity=20738036.01 spike=0.06
- EBSC.CA: score=12.2 buy_ready=False sector_rank=10 price=1.62 support=1.42 resistance=1.88 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=57.45 liquidity=1619246.7 spike=0.31
- ECAP.CA: score=-1.34 buy_ready=False sector_rank=10 price=26.32 support=24.8 resistance=30.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=24.13 liquidity=86198.0 spike=0.09
- EDFM.CA: score=14.07 buy_ready=False sector_rank=10 price=358.96 support=344.02 resistance=366.71 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=51.96 liquidity=834940.94 spike=1.83
- EEII.CA: score=1.8 buy_ready=False sector_rank=10 price=1.91 support=1.88 resistance=2.14 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=32.35 liquidity=3228895.05 spike=0.45
- EFIC.CA: score=3.41 buy_ready=False sector_rank=20 price=141.52 support=140.01 resistance=170.9 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=10.36 liquidity=5780950.65 spike=0.74
- EFID.CA: score=18.36 buy_ready=False sector_rank=13 price=21.56 support=20.4 resistance=22.03 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=46.42 liquidity=14619339.76 spike=0.43
- EFIH.CA: score=24.23 buy_ready=False sector_rank=3 price=24.25 support=23.01 resistance=25.28 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=54.08 liquidity=11193339.25 spike=0.41
- EGAL.CA: score=7.63 buy_ready=False sector_rank=20 price=278.2 support=265.01 resistance=306.2 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=27.89 liquidity=12822516.76 spike=0.37
- EGAS.CA: score=0.37 buy_ready=False sector_rank=12 price=45.67 support=45.08 resistance=52.88 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=13.38 liquidity=1980479.47 spike=0.67
- EGBE.CA: score=5.17 buy_ready=False sector_rank=7 price=0.49 support=0.48 resistance=0.5 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=45.45 liquidity=12768.7 spike=0.32
- EGCH.CA: score=8.97 buy_ready=False sector_rank=20 price=9.59 support=9.1 resistance=10.62 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=28.25 liquidity=9341954.8 spike=0.5
- EGSA.CA: score=6.04 buy_ready=False sector_rank=4 price=8.92 support=8.9 resistance=9.12 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- EGTS.CA: score=22.48 buy_ready=False sector_rank=6 price=12.67 support=11.01 resistance=14.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=41.67 liquidity=34078929.99 spike=1.64
- EHDR.CA: score=0.92 buy_ready=False sector_rank=10 price=1.94 support=1.85 resistance=2.2 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=28.57 liquidity=2342121.33 spike=0.43
- ELEC.CA: score=16.09 buy_ready=False sector_rank=9 price=1.51 support=1.46 resistance=1.64 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=36.36 liquidity=19719379.8 spike=1.25
- ELKA.CA: score=8.8 buy_ready=False sector_rank=10 price=1.36 support=1.28 resistance=1.54 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=32.35 liquidity=10317467.39 spike=1.11
- ELNA.CA: score=9.58 buy_ready=False sector_rank=10 price=41.28 support=39.22 resistance=41.28 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ELSH.CA: score=21.02 buy_ready=False sector_rank=10 price=10.71 support=9.5 resistance=11.5 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=44.92 liquidity=22840242.47 spike=1.22
- ELWA.CA: score=0.68 buy_ready=False sector_rank=10 price=0.97 support=0.91 resistance=1.16 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=18.18 liquidity=108015.32 spike=0.16
- EMFD.CA: score=3.4 buy_ready=False sector_rank=6 price=12.06 support=11.7 resistance=13.09 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=23.94 liquidity=3201375.35 spike=0.11
- ENGC.CA: score=7.95 buy_ready=False sector_rank=10 price=35.3 support=32.2 resistance=39.4 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=36.04 liquidity=4378788.41 spike=0.78
- EOSB.CA: score=9.58 buy_ready=False sector_rank=10 price=1.61 support=1.53 resistance=1.69 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=7100.1 spike=0.18
- EPCO.CA: score=6.78 buy_ready=False sector_rank=10 price=8.35 support=8.03 resistance=9.24 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=50.23 liquidity=3205531.75 spike=0.93
- EPPK.CA: score=7.58 buy_ready=False sector_rank=10 price=9.78 support=9.78 resistance=9.78 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ETEL.CA: score=23.04 buy_ready=False sector_rank=4 price=146.22 support=129.03 resistance=146.99 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=72.59 liquidity=275820929.54 spike=0.59
- ETRS.CA: score=21.58 buy_ready=False sector_rank=10 price=11.53 support=10.75 resistance=11.77 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=63.79 liquidity=15023116.92 spike=0.54
- EXPA.CA: score=11.16 buy_ready=False sector_rank=7 price=13.11 support=12.7 resistance=14.45 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=29.1 liquidity=10422449.73 spike=0.8
- FAIT.CA: score=3.59 buy_ready=False sector_rank=7 price=46.9 support=45.05 resistance=50.93 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=31.55 liquidity=428197.01 spike=0.13
- FAITA.CA: score=10.17 buy_ready=False sector_rank=7 price=1.02 support=1.0 resistance=1.03 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=63.64 liquidity=7810.14 spike=0.24
- FERC.CA: score=0.63 buy_ready=False sector_rank=20 price=56.45 support=50.6 resistance=68.39 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=24.39 liquidity=3002519.09 spike=0.91
- FWRY.CA: score=16.77 buy_ready=False sector_rank=3 price=17.86 support=16.93 resistance=18.94 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=7534026.94 spike=0.09
- GBCO.CA: score=7.23 buy_ready=False sector_rank=21 price=18.7 support=17.85 resistance=22.85 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=14.45 liquidity=20777626.95 spike=0.33
- GDWA.CA: score=1.12 buy_ready=False sector_rank=10 price=0.5 support=0.49 resistance=0.56 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=21.98 liquidity=2540251.42 spike=0.5
- GGCC.CA: score=15.52 buy_ready=False sector_rank=10 price=0.5 support=0.46 resistance=0.55 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=40.57 liquidity=9628393.71 spike=1.16
- GIHD.CA: score=18.05 buy_ready=False sector_rank=10 price=50.79 support=45.17 resistance=55.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=53.34 liquidity=6472830.09 spike=0.42
- GMCI.CA: score=9.41 buy_ready=False sector_rank=10 price=1.54 support=1.42 resistance=1.68 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=35.71 liquidity=315140.97 spike=1.76
- GRCA.CA: score=15.48 buy_ready=False sector_rank=10 price=31.36 support=28.56 resistance=35.99 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=43.11 liquidity=8547168.17 spike=1.18
- GSSC.CA: score=7.97 buy_ready=False sector_rank=10 price=229.54 support=215.4 resistance=239.85 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=42.78 liquidity=389988.45 spike=0.46
- GTWL.CA: score=15.58 buy_ready=False sector_rank=10 price=41.0 support=37.25 resistance=137.7 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=53.19 liquidity=32843665.0 spike=0.34
- HDBK.CA: score=2.06 buy_ready=False sector_rank=7 price=94.39 support=91.5 resistance=106.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=33.59 liquidity=2901926.14 spike=0.07
- HELI.CA: score=9.2 buy_ready=False sector_rank=6 price=6.05 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=30.22 liquidity=14234724.8 spike=0.35
- HRHO.CA: score=13.47 buy_ready=False sector_rank=11 price=24.92 support=24.25 resistance=27.75 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=36.26 liquidity=49975240.99 spike=0.38
- ICID.CA: score=11.16 buy_ready=False sector_rank=10 price=19.0 support=16.09 resistance=19.65 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=66.23 liquidity=1579185.0 spike=0.36
- IDRE.CA: score=4.19 buy_ready=False sector_rank=10 price=38.53 support=37.41 resistance=43.99 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=39.16 liquidity=613166.4 spike=0.21
- IFAP.CA: score=10.34 buy_ready=False sector_rank=2 price=15.87 support=15.31 resistance=17.1 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=49.44 liquidity=1088856.56 spike=0.17
- INFI.CA: score=21.58 buy_ready=False sector_rank=10 price=141.53 support=123.13 resistance=151.77 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=59.64 liquidity=15226080.33 spike=0.33
- IRON.CA: score=-0.48 buy_ready=False sector_rank=20 price=23.31 support=22.51 resistance=26.52 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=29.21 liquidity=1888156.58 spike=0.33
- ISMA.CA: score=6.09 buy_ready=False sector_rank=10 price=19.45 support=18.02 resistance=22.2 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=36.32 liquidity=2510178.2 spike=0.45
- ISMQ.CA: score=-0.11 buy_ready=False sector_rank=20 price=6.38 support=6.18 resistance=7.2 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=27.14 liquidity=2265952.74 spike=0.3
- ISPH.CA: score=13.01 buy_ready=False sector_rank=16 price=9.49 support=9.04 resistance=10.49 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=36.68 liquidity=13610111.64 spike=0.38
- JUFO.CA: score=8.36 buy_ready=False sector_rank=13 price=19.75 support=19.54 resistance=22.82 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=19.41 liquidity=12344895.5 spike=0.67
- KABO.CA: score=24.99 buy_ready=False sector_rank=5 price=7.98 support=6.81 resistance=8.22 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=52.86 liquidity=61976175.39 spike=2.08
- KWIN.CA: score=20.02 buy_ready=False sector_rank=10 price=65.4 support=60.0 resistance=72.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=45.17 liquidity=8941946.01 spike=2.25
- KZPC.CA: score=11.14 buy_ready=False sector_rank=10 price=9.46 support=8.85 resistance=11.96 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=29.19 liquidity=15104195.54 spike=1.28
- LCSW.CA: score=8.96 buy_ready=False sector_rank=18 price=31.85 support=29.72 resistance=44.38 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=23.44 liquidity=19015310.18 spike=0.67
- LUTS.CA: score=8.58 buy_ready=False sector_rank=10 price=0.51 support=0.5 resistance=0.69 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=20.83 liquidity=30943262.95 spike=0.6
- MAAL.CA: score=15.58 buy_ready=False sector_rank=10 price=5.8 support=5.7 resistance=6.54 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=35.97 liquidity=14247323.47 spike=0.49
- MASR.CA: score=8.58 buy_ready=False sector_rank=10 price=6.02 support=5.85 resistance=6.8 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=25.36 liquidity=11853373.94 spike=0.57
- MBSC.CA: score=14.2 buy_ready=False sector_rank=18 price=320.0 support=295.55 resistance=354.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=36.66 liquidity=24032960.0 spike=1.12
- MCQE.CA: score=7.81 buy_ready=False sector_rank=18 price=165.5 support=160.03 resistance=183.4 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=26.15 liquidity=9848574.0 spike=0.56
- MCRO.CA: score=13.58 buy_ready=False sector_rank=10 price=1.19 support=1.13 resistance=1.35 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=36.67 liquidity=18371778.99 spike=0.65
- MENA.CA: score=6.44 buy_ready=False sector_rank=6 price=6.2 support=5.8 resistance=7.13 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=30.77 liquidity=4246875.87 spike=0.73
- MEPA.CA: score=2.6 buy_ready=False sector_rank=10 price=1.23 support=1.2 resistance=1.42 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=29.17 liquidity=4020012.75 spike=0.75
- MFPC.CA: score=7.63 buy_ready=False sector_rank=20 price=35.27 support=34.65 resistance=45.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=20.0 liquidity=14727094.5 spike=0.09
- MFSC.CA: score=-0.89 buy_ready=False sector_rank=10 price=32.09 support=31.14 resistance=35.97 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=23.57 liquidity=537411.23 spike=0.88
- MHOT.CA: score=11.03 buy_ready=False sector_rank=1 price=15.46 support=14.67 resistance=16.99 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=31.79 liquidity=2630627.23 spike=0.58
- MICH.CA: score=9.86 buy_ready=False sector_rank=10 price=40.65 support=40.0 resistance=48.5 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=25.94 liquidity=14922818.81 spike=1.14
- MILS.CA: score=5.63 buy_ready=False sector_rank=10 price=127.7 support=120.0 resistance=141.72 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=39.78 liquidity=2049201.85 spike=0.59
- MIPH.CA: score=4.18 buy_ready=False sector_rank=16 price=750.0 support=730.0 resistance=797.79 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=17.39 liquidity=1110000.0 spike=3.03
- MOED.CA: score=9.56 buy_ready=False sector_rank=10 price=0.45 support=0.44 resistance=0.53 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=24.79 liquidity=14285007.53 spike=1.49
- MOIL.CA: score=9.45 buy_ready=False sector_rank=12 price=0.68 support=0.65 resistance=0.69 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=45.0 liquidity=58523.18 spike=0.35
- MOIN.CA: score=1.94 buy_ready=False sector_rank=10 price=25.42 support=24.89 resistance=33.2 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=11.54 liquidity=3359507.21 spike=0.96
- MOSC.CA: score=16.7 buy_ready=False sector_rank=10 price=272.91 support=261.12 resistance=309.1 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=31.82 liquidity=14122546.87 spike=3.06
- MPCI.CA: score=17.88 buy_ready=False sector_rank=10 price=307.0 support=280.01 resistance=332.31 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=42.07 liquidity=87055069.0 spike=1.15
- MPCO.CA: score=23.84 buy_ready=False sector_rank=2 price=2.2 support=1.85 resistance=2.28 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=74.51 liquidity=123029856.87 spike=1.29
- MPRC.CA: score=8.58 buy_ready=False sector_rank=10 price=29.89 support=28.0 resistance=40.8 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=33.42 liquidity=12089727.61 spike=0.77
- MTIE.CA: score=8.86 buy_ready=False sector_rank=21 price=6.47 support=6.21 resistance=7.17 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=41.84 liquidity=4629925.38 spike=0.15
- NAHO.CA: score=12.92 buy_ready=False sector_rank=10 price=0.12 support=0.12 resistance=0.13 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=57.14 liquidity=343341.12 spike=14.91
- NCCW.CA: score=23.0 buy_ready=False sector_rank=10 price=5.47 support=5.1 resistance=5.83 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=53.33 liquidity=40002540.6 spike=2.21
- NEDA.CA: score=8.9 buy_ready=False sector_rank=10 price=2.46 support=2.34 resistance=2.44 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=126161.1 spike=1.6
- NHPS.CA: score=0.06 buy_ready=False sector_rank=10 price=56.0 support=53.0 resistance=63.88 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=34.38 liquidity=1485400.0 spike=0.41
- NINH.CA: score=3.81 buy_ready=False sector_rank=10 price=13.24 support=12.91 resistance=15.77 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=17.78 liquidity=5233454.15 spike=0.94
- NIPH.CA: score=9.49 buy_ready=False sector_rank=16 price=219.25 support=210.0 resistance=291.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=24.25 liquidity=129774952.0 spike=1.74
- OBRI.CA: score=10.06 buy_ready=False sector_rank=10 price=21.84 support=20.01 resistance=24.8 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=39.46 liquidity=4487464.83 spike=0.63
- OCDI.CA: score=9.2 buy_ready=False sector_rank=6 price=23.08 support=22.2 resistance=26.1 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=19.67 liquidity=11207555.64 spike=0.47
- OCPH.CA: score=4.45 buy_ready=False sector_rank=10 price=178.84 support=170.0 resistance=196.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=38.15 liquidity=875242.94 spike=0.52
- ODIN.CA: score=4.62 buy_ready=False sector_rank=10 price=1.97 support=1.84 resistance=2.25 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=35.42 liquidity=1046241.41 spike=0.27
- OFH.CA: score=9.06 buy_ready=False sector_rank=10 price=0.64 support=0.62 resistance=0.78 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=20.11 liquidity=15189739.82 spike=1.24
- OIH.CA: score=16.37 buy_ready=False sector_rank=8 price=1.51 support=1.42 resistance=1.63 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=37.5 liquidity=31403223.67 spike=1.2
- OLFI.CA: score=-0.71 buy_ready=False sector_rank=13 price=18.84 support=18.5 resistance=20.7 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=11.7 liquidity=927267.13 spike=0.31
- ORAS.CA: score=5.0 buy_ready=False sector_rank=17 price=71.05 support=71.05 resistance=71.05 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=0.0 spike=0.0
- ORHD.CA: score=11.2 buy_ready=False sector_rank=6 price=10.1 support=9.7 resistance=11.41 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=29.03 liquidity=26733034.51 spike=0.29
- ORWE.CA: score=5.81 buy_ready=False sector_rank=5 price=22.86 support=22.0 resistance=25.3 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=27.71 liquidity=3983880.89 spike=0.28
- PHAR.CA: score=8.01 buy_ready=False sector_rank=16 price=94.72 support=92.5 resistance=105.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=29.38 liquidity=10378375.81 spike=0.49
- PHDC.CA: score=16.22 buy_ready=False sector_rank=6 price=11.05 support=10.68 resistance=11.83 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=42.51 liquidity=100573753.59 spike=1.01
- PHTV.CA: score=7.81 buy_ready=False sector_rank=10 price=335.0 support=325.01 resistance=358.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=238185.0 spike=0.34
- POUL.CA: score=10.36 buy_ready=False sector_rank=13 price=6.1 support=5.91 resistance=7.22 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=14.17 liquidity=15391318.46 spike=0.35
- PRCL.CA: score=7.59 buy_ready=False sector_rank=18 price=17.0 support=16.52 resistance=19.88 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=29.98 liquidity=7628580.0 spike=0.6
- PRDC.CA: score=24.76 buy_ready=False sector_rank=6 price=6.44 support=5.98 resistance=7.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=39.82 liquidity=23297228.29 spike=2.78
- PRMH.CA: score=11.5 buy_ready=False sector_rank=10 price=2.05 support=1.83 resistance=2.15 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=925318.73 spike=0.18
- RACC.CA: score=11.56 buy_ready=False sector_rank=10 price=8.08 support=7.4 resistance=8.4 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=45.33 liquidity=2985535.73 spike=0.6
- RAKT.CA: score=10.61 buy_ready=False sector_rank=10 price=22.35 support=20.3 resistance=22.95 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=48.58 liquidity=38240.85 spike=0.17
- RAYA.CA: score=8.1 buy_ready=False sector_rank=14 price=5.82 support=5.43 resistance=6.75 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=31.41 liquidity=13234360.29 spike=0.31
- RMDA.CA: score=7.82 buy_ready=False sector_rank=16 price=4.88 support=4.65 resistance=5.5 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=31.25 liquidity=9809049.11 spike=0.78
- ROTO.CA: score=1.94 buy_ready=False sector_rank=10 price=29.94 support=28.7 resistance=34.7 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=34.62 liquidity=3368699.16 spike=0.85
- RREI.CA: score=7.18 buy_ready=False sector_rank=10 price=2.5 support=2.26 resistance=2.93 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=36.49 liquidity=3604445.0 spike=0.41
- RTVC.CA: score=3.9 buy_ready=False sector_rank=10 price=2.96 support=2.82 resistance=3.11 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=0.0 liquidity=319478.72 spike=4.97
- RUBX.CA: score=8.58 buy_ready=False sector_rank=10 price=7.61 support=7.56 resistance=13.94 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=15.2 liquidity=37858084.07 spike=0.98
- SAUD.CA: score=20.16 buy_ready=False sector_rank=7 price=23.0 support=21.7 resistance=24.65 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=56.39 liquidity=29026253.0 spike=0.46
- SCEM.CA: score=8.96 buy_ready=False sector_rank=18 price=82.55 support=80.5 resistance=101.7 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=16.8 liquidity=30260684.82 spike=0.78
- SCFM.CA: score=-0.82 buy_ready=False sector_rank=10 price=184.08 support=173.03 resistance=220.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=26.94 liquidity=602309.77 spike=0.33
- SCTS.CA: score=-1.28 buy_ready=False sector_rank=19 price=478.51 support=445.25 resistance=563.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=23.93 liquidity=764180.49 spike=0.11
- SDTI.CA: score=9.58 buy_ready=False sector_rank=10 price=85.18 support=82.25 resistance=97.96 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=33.26 liquidity=13513295.97 spike=0.54
- SEIG.CA: score=0.53 buy_ready=False sector_rank=10 price=207.09 support=192.51 resistance=237.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=33.58 liquidity=953028.16 spike=0.41
- SIPC.CA: score=15.58 buy_ready=False sector_rank=10 price=4.27 support=4.01 resistance=4.96 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=35.62 liquidity=19411283.27 spike=1.5
- SKPC.CA: score=7.63 buy_ready=False sector_rank=20 price=14.42 support=14.27 resistance=15.55 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=27.22 liquidity=10043919.39 spike=0.31
- SMFR.CA: score=7.49 buy_ready=False sector_rank=10 price=208.39 support=200.0 resistance=241.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=40.94 liquidity=910039.13 spike=0.11
- SNFC.CA: score=14.5 buy_ready=False sector_rank=10 price=12.3 support=11.16 resistance=12.5 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=79.31 liquidity=7919859.42 spike=0.64
- SPIN.CA: score=9.28 buy_ready=False sector_rank=5 price=14.71 support=13.8 resistance=16.1 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=39.0 liquidity=1456540.07 spike=0.46
- SPMD.CA: score=9.42 buy_ready=False sector_rank=10 price=0.31 support=0.3 resistance=0.34 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=39.24 liquidity=3847973.45 spike=0.84
- SUGR.CA: score=25.14 buy_ready=False sector_rank=13 price=56.63 support=49.12 resistance=58.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=71.98 liquidity=65420449.61 spike=2.89
- SVCE.CA: score=13.58 buy_ready=False sector_rank=10 price=8.49 support=8.05 resistance=9.21 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=37.72 liquidity=19889437.56 spike=0.63
- SWDY.CA: score=9.59 buy_ready=False sector_rank=9 price=111.0 support=106.5 resistance=121.06 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=32.27 liquidity=30132171.0 spike=0.09
- TALM.CA: score=3.08 buy_ready=False sector_rank=19 price=19.51 support=18.86 resistance=20.8 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=34.02 liquidity=4122560.6 spike=0.89
- TMGH.CA: score=17.2 buy_ready=False sector_rank=6 price=84.34 support=76.6 resistance=91.54 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=47.08 liquidity=197419942.85 spike=0.69
- TRTO.CA: score=6.58 buy_ready=False sector_rank=10 price=0.06 support=0.05 resistance=0.06 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=50.0 liquidity=20.4 spike=0.01
- UEFM.CA: score=4.43 buy_ready=False sector_rank=10 price=428.28 support=428.0 resistance=470.87 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=31.15 liquidity=2476743.23 spike=2.69
- UEGC.CA: score=19.0 buy_ready=False sector_rank=10 price=1.41 support=1.3 resistance=1.51 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=43.75 liquidity=24856608.82 spike=1.71
- UNIP.CA: score=14.2 buy_ready=False sector_rank=10 price=0.31 support=0.28 resistance=0.34 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=40.3 liquidity=6659887.22 spike=1.48
- UNIT.CA: score=12.92 buy_ready=False sector_rank=6 price=16.88 support=14.73 resistance=18.23 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=54.06 liquidity=720320.2 spike=0.18
- WCDF.CA: score=5.71 buy_ready=False sector_rank=10 price=495.2 support=466.66 resistance=529.97 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=40.69 liquidity=132218.4 spike=0.23
- WKOL.CA: score=1.87 buy_ready=False sector_rank=10 price=159.58 support=154.26 resistance=178.0 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=31.85 liquidity=1297864.15 spike=0.54
- ZEOT.CA: score=22.54 buy_ready=False sector_rank=10 price=13.22 support=11.7 resistance=13.98 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=51.92 liquidity=38504995.82 spike=2.48
- ZMID.CA: score=9.2 buy_ready=False sector_rank=6 price=6.15 support=5.9 resistance=7.07 source=Yahoo Finance as_of=2026-12-21T22:00:00+00:00 freshness=FRESH RSI=30.57 liquidity=37167771.58 spike=0.49

## Backtesting Lite
- COSG.CA: 180d return=20.16%, max drawdown=-40.72%, MA20>MA50 days last20=1, as_of=2026-12-21T22:00:00+00:00
- SUGR.CA: 180d return=29.49%, max drawdown=-22.61%, MA20>MA50 days last20=13, as_of=2026-12-21T22:00:00+00:00
- KABO.CA: 180d return=36.41%, max drawdown=-38.3%, MA20>MA50 days last20=6, as_of=2026-12-21T22:00:00+00:00
- These checks are historical context only, not a prediction or guarantee.

## Evidence
- COSG.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Cairo Oil & Soap Company summary=Evidence rejected for COSG.CA: source text did not clearly match COSG.CA / Cairo Oil & Soap Company.
- SUGR.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Delta Sugar summary=Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- KABO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=El Nasr Clothing and Textiles summary=Evidence rejected for KABO.CA: source text did not clearly match KABO.CA / El Nasr Clothing and Textiles.
- PRDC.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Pioneers Properties For Urban Development summary=Evidence rejected for PRDC.CA: source text did not clearly match PRDC.CA / Pioneers Properties For Urban Development.
- COMI.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Commercial International Bank Egypt summary=Evidence rejected for COMI.CA: source text did not clearly match COMI.CA / Commercial International Bank Egypt.
- EFIH.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=E-Finance For Digital and Financial Investments summary=Evidence rejected for EFIH.CA: source text did not clearly match EFIH.CA / E-Finance For Digital and Financial Investments.
- MPCO.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Mansoura Poultry summary=Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- ETEL.CA: status=REJECTED_TICKER_MISMATCH latest=n/a age_days=n/a sources=0 expected=Telecom Egypt summary=Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.

## Warnings
- OpenRouter API error: 404
- Mubasher stock page returned no evidence titles for COSG.CA.
- No Yahoo or Mubasher evidence found for COSG.CA.
- Evidence rejected for COSG.CA: source text did not clearly match COSG.CA / Cairo Oil & Soap Company.
- Gemini grounding skipped because market regime is defensive; local fallback evidence used.
- Mubasher stock page returned no evidence titles for SUGR.CA.
- No Yahoo or Mubasher evidence found for SUGR.CA.
- Evidence rejected for SUGR.CA: source text did not clearly match SUGR.CA / Delta Sugar.
- Mubasher stock page returned no evidence titles for KABO.CA.
- No Yahoo or Mubasher evidence found for KABO.CA.
- Evidence rejected for KABO.CA: source text did not clearly match KABO.CA / El Nasr Clothing and Textiles.
- Mubasher stock page returned no evidence titles for PRDC.CA.
- No Yahoo or Mubasher evidence found for PRDC.CA.
- Evidence rejected for PRDC.CA: source text did not clearly match PRDC.CA / Pioneers Properties For Urban Development.
- Mubasher stock page returned no evidence titles for COMI.CA.
- No Yahoo or Mubasher evidence found for COMI.CA.
- Evidence rejected for COMI.CA: source text did not clearly match COMI.CA / Commercial International Bank Egypt.
- Mubasher stock page returned no evidence titles for EFIH.CA.
- No Yahoo or Mubasher evidence found for EFIH.CA.
- Evidence rejected for EFIH.CA: source text did not clearly match EFIH.CA / E-Finance For Digital and Financial Investments.
- Mubasher stock page returned no evidence titles for MPCO.CA.
- No Yahoo or Mubasher evidence found for MPCO.CA.
- Evidence rejected for MPCO.CA: source text did not clearly match MPCO.CA / Mansoura Poultry.
- Mubasher stock page returned no evidence titles for ETEL.CA.
- No Yahoo or Mubasher evidence found for ETEL.CA.
- Evidence rejected for ETEL.CA: source text did not clearly match ETEL.CA / Telecom Egypt.
