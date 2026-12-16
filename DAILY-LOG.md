# Daily Log — Silvia Code Studio

Append-only. One entry per day: what was uploaded or verified, the result, and the next step. No code in this repo.

## 2026-11-24 — Day 1

- **Inventory completed:** 17 families inventoried, ~92 compiled versions on disk, 56 successful (compile 0/0 + backtest/execution). Full inventory in the private working files.
- **Public repo created:** `silvia-code-studio-performance` — README + PERFORMANCE.md (7 verified winners) + this log.
- **Private repo #1 uploaded:** `crash-m1-ema-cross-v36` (Private) — EMA Cross EA v3.6 + v3.6.3-E, with `.mq5`, `.ex5`, best `.set` files and backtest reports.
  - Crash M1, 2026-01-01 → 2026-11-16, $10,000: **+$358.52 laptop / +$351.76 VM, 6,829 trades, 72.05% win, PF 1.101, MaxDD $121.10** (in-sample only).
- **Private repo #2 uploaded (same day):** `gold-m30-combo10-flip-v45` (Private) — Combo10 Flip EA v4.5, Gold M30, with `.mq5`, `.ex5`, best `.set` and backtest reports.
  - XAUUSDmicro M30, 2026, $10,000: **+$216.02, 429 trades, 44.99% win, PF 1.355, MaxDD $38.65** (in-sample only).
- **Next:** Private repo #3 `halftrend-boom-h4-singleind` (Boom H4, +$444.09 laptop).

## 2026-11-25 — Day 2

- **New-build check (before picking the item):** Combo10 Pro series found — `SteadymoveHalfTrendPro` + `SteadymoveSuperTrendPro` (indicators, `~/workspace/goals/mql5-profile-value/combo10-pro-series/`). v1.00 compiled 0 errors / 0 warnings with non-repaint execution evidence (EURUSD H1 snapshots A/B byte-identical). BUT: GPT review v1.00 (25 Nov ~08:50 PKT) verdict **AMEND AND RESUBMIT** (MTF closed-bar commitment defect, panel fix partial, SuperTrend ATR recovery wrong) and a v1.01 fix is in progress — the `.mq5` files on disk no longer match the REPORT.md md5s (mid-edit) while the `.ex5` files still match v1.00. **NOT appended to the queue yet** — v1.01 will be appended once it compiles 0/0 with re-QA evidence. Risk Reward v1.09 (25 Nov 02:25) and Chart Info Panel revisions are updates to already-queued items (Day 5 / Day 8), not new builds.
- **Private repo #3 uploaded:** `halftrend-boom-h4-singleind` (Private) — SingleInd HalfTrend EA v1.0, Boom 500 H4, with `.mq5`, `.ex5`, three `.set` files (best: rollover 256), matrix report and tester artefacts.
  - Boom 500 H4, 2026-01-01 → 2026-11-16, $10,000: **+$444.09 laptop / +$419.84 VM, 203 trades, 55.67% win, PF 1.59, MaxDD $75.51** (in-sample only). Rollover sweep N=256: +$470.66, 176 trades, PF 1.934.
- **Next:** Private repo #4 `stc-hull-crash-h4-singleind` (Crash H4, +$258.61 laptop).

## 2026-11-26 — Day 3

- **New-build check (before picking the item):** scanned the sr-reverse-ea folder and MQL5 goal folders — the only new .mq5 files are 7 diagnostic/probe scripts for the MQL5 article project (project-v5: PanelProbe, VerifyC10P1, ReattachC10P1, ValidateInputs, MoneyCheck, ExportBuffers, MTFBoundary) — no .ex5, no backtest, no compile report. Diagnostic files are excluded per inventory rules, so **nothing was appended to the queue**.
- **Private repo #4 uploaded:** `stc-hull-crash-h4-singleind` (Private) — SingleInd STC-Hull EA v1.0, Crash 500 H4, with `.mq5`, `.ex5`, three `.set` files (best: rollover 31), matrix report and tester artefacts.
  - Crash 500 H4, 2026-01-01 to 2026-11-16, $10,000: **+$258.61 laptop / +$242.32 VM, 258 trades, 52.33% win, PF 1.45, MaxDD $57.18** (in-sample only). Rollover sweep N=31: +$248.05, 257 trades, PF 1.432.
- **Next:** Private repo #5 `gold-h1-combo10-flip-v45` (Gold H1 cb0, +$248.86, thin-sample flag).

## 2026-11-27 — Day 4

- **New-build check (before picking the item):** scanned the sr-reverse-ea folder and MQL5 goal folders — the newest .mq5 files are the same 7 diagnostic/probe scripts for the MQL5 article project (project-v5: PanelProbe, VerifyC10P1, ReattachC10P1, ValidateInputs, MoneyCheck, ExportBuffers, MTFBoundary, 26 Nov 01:43–01:58) already noted on Day 3 — no .ex5, no backtest, no compile report. Nothing new since Day 3, so **nothing was appended to the queue**.
- **Private repo #5 uploaded:** `gold-h1-combo10-flip-v45` (Private) — Combo10 Flip EA v4.5, Gold H1 cb0 optimisation, with `.mq5`, `.ex5`, `Gold-H1-v45.set`, H1 + summary backtest reports, README, and `tester-results-cb0-optimised/` (6 CSVs: trade / signals / daily, h1 + h2).
  - XAUUSDmicro H1, 2026, $10,000: **+$248.86, 152 trades, 47.37% win, PF 1.803, MaxDD $60.17** (in-sample only). Thin-sample flag: GPT picks M30 first (429 trades, net/DD 5.59 vs H1 4.14). cb0 = TIME-CLOSE OFF, pure flip-only.
- **PERFORMANCE.md:** no change needed — the Gold H1 cb0 row (+$248.86, 152 trades, MaxDD $60.17) was already in the table since Day 1.
- **Next:** Private repo #6 `risk-reward-ratio-indicator` (28 Nov).

## 2026-11-28 — Day 5

- **New-build check (before picking the item):** scanned `sr-reverse-ea/` and all MQL5 goal folders — no `.mq5`/`.ex5` modified since 27 Nov except the Day 4 package copies (already uploaded). The only other recent files are the same 7 article project-v5 diagnostic scripts (no .ex5, no backtest). **Nothing appended to the queue.**
- **Private repo #6 uploaded:** `risk-reward-ratio-indicator` (Private) — RiskRewardRatio indicator v1.10, with `.mq5`, both `.ex5` builds (AVX2 + X64 Regular), `description.md`, logos, 3 screenshots, QA report and GPT review notes.
  - Compile 0 errors / 0 warnings, 1451 ms; terminal-tested 24–25 Nov 2026 — EURUSD H1, Risk:Reward **1:2.00 verified** (Entry 1.11209, SL 1.11109, TP 1.11409, Risk 100 pts / 10 pips, Reward 200 pts / 20 pips, Lot 0.10). Indicator, not an EA — no backtest, no profit claim. GPT v1.10: corrections accepted, final sign-off awaits native Windows + connected demo tests (external). Same v1.10 code published on MQL5 Market 25 Nov as Steadymove Trade Planner (product 211310, FREE).
  - Note: the demo account number in `REPORT.md` was redacted before upload; no credential in any uploaded file.
- **PERFORMANCE.md:** no change — an indicator adds no profit row.
- **Next:** complete private repo `crash-m1-ema-cross-v36` — add `tester-results/` (15 files) + 2 extra root reports (29 Nov).

## 2026-11-29 — Day 6

- **New-build check (before picking the item):** scanned `sr-reverse-ea/` and all MQL5 goal folders — the only `.mq5`/`.ex5` modified since 28 Nov are the same article project-v5 diagnostic scripts (HelloLinux, CompileCheck, 28 Nov, no backtest, no trading code). **Nothing appended to the queue.**
- **Private repo `crash-m1-ema-cross-v36` completed:** added `tester-results/` (15 files: tester exports for all three verified v3.6 settings, MFE analysis, v3.6.3 optimisation grids) + 2 root backtest reports.
  - EMA 1 / SMA 55: **+$324.27, 1,309 trades, 54.55% win, PF 1.176, MaxDD $173.66** (in-sample only). Best expectancy of the trio (+$0.2477/trade) but highest MaxDD.
  - EMA 191 / SMA 66: **+$283.22, 2,541 trades, 64.34% win, PF 1.110, MaxDD $148.46** (in-sample only).
  - Winning setting unchanged: EMA 152 / SMA 7, **+$358.52 laptop / +$351.76 VM, 6,829 trades, 72.05% win, PF 1.101, MaxDD $121.10**.
- **PERFORMANCE.md:** no change — the Crash M1 rows were already in the table since Day 1.
- **Next:** complete private repo `gold-m30-combo10-flip-v45` — add `tester-results/` (7 files) (30 Nov).

## 2026-11-30 — Day 7

- **New-build check (before picking the item):** scanned `sr-reverse-ea/` and all MQL5 goal folders — no `.mq5`/`.ex5` modified since 29 Nov. The only recent files are the same article project-v5 diagnostic scripts (no .ex5, no backtest). **Nothing appended to the queue.**
- **Private repo `gold-m30-combo10-flip-v45` completed:** added `tester-results/` (7 files: per-trade, daily and signals CSVs for H1 + H2 2026) + updated root README with the tester-results row.
  - XAUUSDmicro M30, 2026, $10,000: **+$216.02, 429 trades, 44.99% win, PF 1.355, MaxDD $38.65** (in-sample only). CSV cross-check: 213 H1 trades, pl +$159.32; 216 H2 trades, pl +$56.70 — sums match the backtest report exactly.
- **PERFORMANCE.md:** no change — the Gold M30 row (+$216.02, 429 trades, MaxDD $38.65) was already in the table since Day 1.
- **Next:** Private repo `chart-info-panel` (1 Dec).


## 2026-12-01 — Day 8

- **New-build check (before picking the item):** scanned `sr-reverse-ea/` and all MQL5 goal folders — no `.mq5`/`.ex5` modified since 30 Nov. The only recent files are the same article project-v5 diagnostic scripts (HelloLinux, CompileCheck, 28 Nov, no backtest, no trading code). **Nothing appended to the queue.**
- **Private repo #7 uploaded:** `chart-info-panel` (Private) — Steadymove Chart Info Panel v1.05 indicator, with `.mq5`, `.ex5`, `description.md`, logo, 5 panel-crop screenshots and the full build & test report.
  - Compile 0 errors / 0 warnings, 1883 ms, cpu='AVX2 + FMA3' (MetaEditor F7, Wine 11.6, 24 Nov 2026). Terminal-tested: ATR shift-1 H1 106.1 / M5 22.3 / M1 11.1 pts; orphan regression 11/11 PASS; GMT battery 39/39 on three host timezones; all four corners verified live. Indicator, not an EA — no backtest, no profit claim.
  - Still owed: live-feed countdown ticking (demo login failed 3x on 25 Nov, not faked). Demo account number in `REPORT.md` redacted before upload; no credential in any uploaded file.
- **PERFORMANCE.md:** no change — an indicator adds no profit row.
- **Next:** Private repo `combo10-step-m1-indicator-v131` (2 Dec).

## 2026-12-02 — Day 9

- **New-build check (before picking the item):** scanned `sr-reverse-ea/` and all MQL5 goal folders — no `.mq5`/`.ex5` modified since 1 Dec 2026. **Nothing appended to the queue.**
- **Private repo #7 uploaded:** `combo10-step-m1-indicator-v131` (Private) — Combo10 Step M1 indicator v1.3.1, with `.mq5`, `.ex5`, v1.3 build report, v1.3.1 fix note, and the non-repaint test report.
  - Compile 0 errors / 0 warnings, 1678 ms; non-repaint proven on v1.1 engine (102,189 signals reproduced bit-for-bit over 1,000,221 bars); speed fix: Boom 500 M1 999,071 bars in **0.8 s vs 6.0 s (~7.5×)**, signals identical (BUY 0 / SELL 3). Indicator, not an EA — no backtest, no profit claim; **no profitable edge found** on Step/Crash/Boom; Step preset disabled.
  - Note: the demo account number in the test report was redacted before upload; no credential in any uploaded file.
- **PERFORMANCE.md:** no change — an indicator adds no profit row.
- **Next:** Private repo `ema-ea-universal-v16` (3 Dec).

## 2026-12-04 — Day 10

- **New-build check (before picking the item):** scanned `sr-reverse-ea/` and all MQL5 goal folders — no `.mq5`/`.ex5` modified since 2 Dec. The only recent `.mq5` files are the 4 diagnostic scripts for the MQL5 tester-report article series (ExportSummary, PFWinCheck, DrawdownWalk, RecoveryCheck, 3 Dec, no `.ex5`, no backtest, diagnostics excluded per inventory rules). **Nothing appended to the queue.**
- **Private repo #7 uploaded:** `ema-ea-universal-v16` (Private) — EMA EA Universal v1.6 (windowed AND, 10 bars), with `.mq5`, `.ex5`, defaults doc, compile report, GPT review, correction log, 6 backtest reports (filter ON + filter OFF), EURUSD sweep report, and `tester-results/` (6 tester configs + 6 log excerpts).
  - Compile 0 errors / 0 warnings, 2849 ms, cpu AVX2 + FMA3 (MetaEditor F7, Wine 11.6).
  - At DEFAULT settings (1% move filter ON) v1.6 does NOT win: EURUSD M1 0 trades ($0.00 — no ≥1% M1 candle in the year); XAUUSD M1 2 trades, 0 wins, **−$345.92**; XAUUSDmicro M1 2 trades, 0 wins, **−$393.46** (in-sample only).
  - With the 1% filter OFF: XAUUSD M1 81 trades, 34 wins, **+$803.43**, PF 1.11, MaxDD $1,910.04 — first profitable run of the EMA EA project, but a thin edge (net/DD 0.42). XAUUSDmicro M1 +$491.18, PF 1.06, MaxDD $2,157.80. EURUSD M1 filter OFF: 21 trades, balance −$290.91 (deal P/L +$49.36, swap −$340.27 on up to 43-day holds).
  - EURUSD sweep best: SL 1.0% / TP 2.0% (sltp1020) +$436.75, 14 trades, PF 1.57, MaxDD $805.41.
  - Note: the demo account number in the backtest reports was redacted before upload; no credential in any uploaded file. No `.set` file exists for this EA — the defaults doc is the settings reference.
- **PERFORMANCE.md:** added the XAUUSD M1 filter-OFF row (+$803.43, thin-edge caveat) to Verified winners and the defaults-lose row to Recorded failures.
- **Next:** Private repo #8 `mt5-on-linux-wine-install-guide` (5 Dec).

## 2026-12-05 — Day 11

- **New-build check (before picking the item):** scanned `sr-reverse-ea/` and all MQL5 goal folders — no `.mq5`/`.ex5` modified since 3 Dec. The only recent `.mq5` files are the 4 diagnostic scripts for the MQL5 tester-report article series (ExportSummary, PFWinCheck, DrawdownWalk, RecoveryCheck, 3 Dec, no `.ex5`, no backtest, diagnostics excluded per inventory rules). **Nothing appended to the queue.**
- **Private repo #8 uploaded:** `mt5-on-linux-wine-install-guide` (Private) — full MT5-on-Linux procedure (Wine 11.6, MT5 build 6295), with README (12-step procedure), the Roman Urdu zero-to-end guide, the recovery guide, 2 launch scripts and 2 tester configs.
  - Verified 2 Nov 2026: terminal + MetaEditor launch (no debugger dialog — Wine 11.6 first success after 5/5 vanilla Wine versions failed identically); GUI compile F7: Wine116Test 0 errors / 0 warnings, 762 ms, cpu='AVX2 + FMA3'; Strategy Tester auto-start, Test passed (2000 ticks, 507 bars, final balance 10000.00 USD, trade-free test EA). Prefix re-checked 5 Dec 2026: 2,180 files / 1,079,706,697 bytes; Wine 11.6 confirmed. Docs repo — no EA, no backtest, no profit claim.
  - Note: the demo account number was redacted to `<your-demo-login>` in all 3 files that contained it; no credential in any uploaded file. Official installer + Wine tarball NOT uploaded (download + SHA256-verify per the guide).
- **PERFORMANCE.md:** no change — a guide adds no profit row.
- **Next:** archive families (clearly labelled losing/untested) — SR Reverse first, one per day, same rule.

## 2026-12-06 — Day 12

- **New-build check (before picking the item):** scanned `sr-reverse-ea/` and all MQL5 goal folders — no `.mq5`/`.ex5` modified since 5 Dec 2026. **Nothing appended to the queue.**
- **Private repo #9 uploaded:** `sr-reverse-ea-archive` (Private) — SR Reverse EA family v1.2–v2.6, clearly labelled ARCHIVE / ALL LOSING, pattern search closed. 27 root files (README + 13 `.mq5` + 13 `.ex5`) + `reports/` (33 backtest reports + 13 compile reports, all 0 errors / 0 warnings).
  - Every version lost overall: v1.5 −$9,062.76 / −$9,964.17; v2.0 −$530.62 (68.24% win — "win rate is high and the runs STILL lose"); v2.4 Crash OOS −$947.32; v2.5 Boom OOS **−$3,138.13** (27,912 trades — "LAST untested lead … STOP here"); v2.6 base run −$282.20. Best: none. v1.4's in-window positives (Crash BUY ONLY +$2,562.56, Boom SELL ONLY +$3,703.82) are narrow in-window runs, not a working strategy.
  - Excluded deliberately: v1.0 (first EA, per Sir's order), v1.1/v1.3 (source-only, never compiled), v2.1 source (file does not exist — its backtest report is included).
  - Note: the demo account number was redacted to `<your-demo-login>` in all 14 report files that contained it; no credential in any uploaded file. README carries the AVX2 warning + in-sample 2026 / never-traded-live caveat.
- **PERFORMANCE.md:** no change — an archive adds no profit row.
- **Next:** archive family SuperTrend (7 Dec).

## 2026-12-07 — Day 13

- **New-build check (before picking the item):** scanned `sr-reverse-ea/` and all MQL5 goal folders — no `.mq5`/`.ex5` modified since 6 Dec 2026. The only recent files are run-log `.md` files (Toto, Value Shop, MQL5 hourly log), no new code. **Nothing appended to the queue.**
- **Private repo #10 uploaded:** `supertrend-ea` (Private) — SuperTrend EA family v1.0 / v1.1 / v1.1-Gold, clearly labelled ARCHIVE / ALL LOSING. 16 root files (README + 3 `.mq5` + 3 `.ex5` + least-loss `.set` + 7 reports + matrix summary) + `tester-results/` (61 per-run JSONs).
  - v1.0 Step Index, all 5 TFs lose: M5 least-loss −$150.10 (2,516 trades, 37.72% win, PF 0.984, MaxDD $672.20); M1 worst −$2,379.10 (13,569 trades). Compile 0 errors / 0 warnings, 1240 ms.
  - v1.1 PC/LC grid ("qatra qatra"), 36 combos, M1/M5/M15: NOT ONE profitable — best M15 PC $0.30 / LC OFF −$136.20; user's combo (M1 PC $0.30 / LC $0.50) −$2,316.50, loss-close fires 59% vs 41% profit-close.
  - v1.1-Gold matrix (24 cells): best Gold M15 +$95.74 (489 trades, PF 1.143); total −$11,225.10 — thin single cells, no edge claimed.
  - MFE: 91.43% of losing trades had first been at least 2 points in profit; 58% of M5 trades showed more than $5 open profit yet still lost.
  - Note: v1.1 and v1.1-Gold are DIFFERENT builds sharing a version number — the README carries the filename warning. No credential in any uploaded file. README carries the AVX2 warning + in-sample 2026 / never-traded-live caveat.
- **PERFORMANCE.md:** no change — an archive adds no profit row.
- **Next:** archive family Universal Trend Scalper (8 Dec).


## 2026-12-08 — Day 14

- **New-build check (before picking the item):** scanned `sr-reverse-ea/`, `universal-trend-scalper/`, `strategy-lab/`, `nova-strategy/`, `sr-ea/`, `market-structure-strategy/`, `mt5-desktop/` and all MQL5 goal folders — no `.mq5`/`.ex5` modified since 7 Dec 2026. **Nothing appended to the queue.**
- **Private repo #13 uploaded:** `universal-trend-scalper` (Private) — Universal Trend Scalper EA v1.0–v1.4, clearly labelled ARCHIVE / DEAD, pattern search closed. 19 root files (README + 5 `.mq5` + 5 `.ex5` + 3 `.set` + 5 per-version READMEs) + `reports/` (5 compile reports + 40 backtest reports, all versions 0 errors / 0 warnings).
  - Best in-sample: config E (XAUUSD M5, 2026-08-08→2026-11-08) **+$1,889.30**, 1,296 trades, 67.90% win, PF 1.05, MaxDD $3,390.30; variant D **+$2,131.50**, 1,323 trades, 67.95%, PF 1.05, MaxDD $3,106.30.
  - Out-of-sample (2026-05-08→2026-08-08) EVERY variant lost: E −$441.10, D −$1,181.80 (worst of the four), B −$338.70, C −$617.80. The edge did not survive unseen data. The planned 15-run sweep was STOPPED after D failed OOS (curve-fitting guard); forward demo testing proposed, not started.
  - ADX slope filter made things worse (A→B −$2,119.80); profit concentrated in SELLs, Asian/US sessions and August — fragile, possibly overfit. Cost headroom ~$1.46–$1.61/trade.
  - Note: the demo account number was redacted to `<your-demo-login>` in the 3 report files that contained it; no credential in any uploaded file. README carries the AVX2 warning + in-sample 2026 / never-traded-live caveat.
- **PERFORMANCE.md:** no change — an archive adds no profit row.
- **Next:** archive family Strategy Lab (9 Dec).


## Day 15 — 9 Dec 2026: PRIVATE `strategy-lab-ea` — Strategy Lab EA v1.0/v1.1, ARCHIVE / ALL LOSING

Uploaded https://github.com/Sahir-Silvia/strategy-lab-ea (Private, verified): 8 root files (StrategyLabEA-v1.0/v1.1 .mq5 + .ex5, 2 compile reports, README, v1.1-ex5-info.txt) + reports/ (112 files: 109 per-run backtest reports + 3 stage summaries). Commits: ef45df5 (root), d1f0f58 (reports batch 1, 64 files), e73fa29 (reports batch 2, 48 files).

Verified result — NO EDGE DEMONSTRATED: 12 classic strategies, 72 Stage 1 runs (22/72 positive in-sample). Top 3 in-sample — EMA_CROSS XAUUSD M15 +$1,578.90 (191 tr, PF 1.40), MA_CROSS Step M15 +$1,009.34 (190 tr, PF 1.25), MACD_RSI XAUUSD M15 +$1,372.05 (210 tr, PF 1.29) — ALL FAILED out-of-sample: EMA_CROSS −$828.70 (PF 0.79), MA_CROSS −$90.87 (PF 0.98), MACD_RSI −$605.95 (PF 0.90). Stage 3 tuning also failed OOS (best tuned MACD_RSI RSI 55–75: in-sample +$1,795.15, OOS −$615.20). Stage 4 money management (v1.1, martingale R1 / grid R2) also failed OOS (EMA R1: in-sample +$2,865.35, OOS −$396.05, PF 0.84). Stop rule applied — no further tuning of these configs. No preset issued, no forward demo proposed. No .set files exist (presets only for OOS passers).

PERFORMANCE.md unchanged (archive adds no profit row). Next step: Day 16 — Nova Trend EA archive (next archive family).

## 2026-12-10 — Day 16

- **New-build check (before picking the item):** scanned `sr-reverse-ea/` and all MQL5 goal folders — no `.mq5`/`.ex5` modified since 9 Dec 2026. **Nothing appended to the queue.**
- **Private repo #10 uploaded:** `nova-trend-ea` (Private) — Nova Trend EA v1.0, clearly labelled ARCHIVE / ALL LOSING. 4 root files (README + NOVA-PROJECT-README + `.mq5` + `.ex5`) + `reports/` (2 stage summaries + 24 per-run backtest reports + compile report + unit-test leg report).
  - Compile 0 errors / 0 warnings, 2609 ms, cpu='AVX2 + FMA3' (MetaEditor F7, Wine 11.6). Unit tests: hand-calculated vs independent Python reference 30/30 PASS; EA leg 45,828 signals checked, 0 mismatches. Zero built-in indicator calls (grep proof).
  - Stage 5 (XAUUSD / EURUSD / Step Index × M5/M15, 2026-08-08 → 2026-11-08, $10,000 demo): only 1 of 12 runs positive — NVP-2F XAUUSD M5 **+$505.92** (680 trades, PF 1.03) — and it **fails the predeclared month rule** (Aug +$1,288.88 = 254.8% of net). All other 2F runs negative (−$35.65 to −$1,031.33); all 3F runs negative or zero trades. Sum of the 12 runs: **−$4,061.09**. Zero candidates.
  - Stage 5B (Boom 500 / Crash 500 × M1/M5/M15, same period, lot 0.20): all 12 runs negative or zero; best 2F Crash M15 −$182.96 (PF 0.89). M1 win rates only ~37–38% vs ~66.7% break-even for 2:1 SL:TP; M1 spread filter blocked ~90% of signals; 3F zero signals on M5/M15 both symbols. Zero candidates.
  - Verdict: **NO EDGE DEMONSTRATED — 0 of 24 runs is a candidate.** Stop rule applied: no out-of-sample run, no tick modelling, no forward demo, no tuning. No `.set` file exists for this EA.
  - Note: the demo account number was redacted to `<your-demo-login>` in the 2 files that contained it; no credential in any uploaded file.
- **PERFORMANCE.md:** no change — an archive adds no profit row.
- **Next:** archive family S&R Zone (11 Dec).


## 2026-12-11 — Day 17

Day 17 — 11 Dec 2026: PRIVATE sr-zone-ea-shved — S&R Zone EA (Shved) archive, GATE NOT PASSED. 8 root files (README + SRZoneEA .mq5/.ex5 + Standalone v1.0 .mq5/.ex5 + ShvedZoneEngine.mqh + Phase A report + radius correction) + reports/ (15 tester log segments, commit 1857e56). Phase A (2026-08-08 → 2026-11-07, 92 days, real ticks, $10,000 demo): NO cell passes the gate — best Step Index M15 Mode B +$88.12, 65 trades, PF ~1.19 (gate 1.20), month rule fail (Sep ~+$105 = 119% of net); Boom/Crash M5 0 trades (all signals spread-blocked). No .set file exists. PERFORMANCE.md unchanged (archive adds no profit row). Next step: Market Structure archive (Day 18).

## Day 18 — 12 Dec 2026

- Uploaded PRIVATE `market-structure-ea` — Market Structure EA v1.25, clearly labelled ARCHIVE / NO EDGE DEMONSTRATED, frozen 7 Nov 2026. 7 root files (README + .mq5 + .ex5 + frozen-spec index + build report + development & validation research reports) + `reports/` (30 files: build reports V1–V25, four frozen spec documents, recovery tests).
- Verified result: compile 0 errors / 0 warnings, 3943 ms; recovery harness 763/763 checks; runner verify 474/474. Development research: only R5 positive (+$0.60, 7 trades); Validation: no round profitable (R3 −$0.40, R5 −$1.00, R1/R7/R8 zero trades). Trade counts far too small for any profitability conclusion; Test split never run; never traded live.
- Next step: Day 19 — PRIVATE `steadymove-halftrend-pro` indicator archive.

## Day 19 — 13 Dec 2026: Steadymove HalfTrend Pro v1.05 (Private)

Uploaded PRIVATE `steadymove-halftrend-pro` — HalfTrend indicator v1.05, published on MQL5 Market 25 Nov 2026 as product 211376 (FREE), validation PASSED 0 errors. QA: forward oracle 6688/6688, arrow alignment 0 mismatches, MTF 178/178, 12:00 cases 37/37. No profit claim — indicator, not an EA; Combo10 found no profitable edge on Step/Crash/Boom. Next: Steadymove SuperTrend Pro v1.05.


## 2026-12-14 — Day 20 (upload blocked)

- **New-build check (before picking the item):** scanned `sr-reverse-ea/` and all MQL5 goal folders — no `.mq5`/`.ex5` modified since the 13 Dec run. Range Break EA is still in active development and already queued. **Nothing appended to the queue.**
- **Today's item NOT completed:** `steadymove-supertrend-pro` — Steadymove SuperTrend Pro v1.05 indicator (Combo10 Pro Phase 1), MQL5 Market product 211382, FREE, validation PASSED 0 errors in ~51s; QA: forward oracle 6688/6688, arrow alignment 0 mismatches, MTF 116/116, 12:00 cases 26/26. No profit claim — indicator, not an EA.
  - The PRIVATE repo was created (description set, visibility Private verified) but the browser file transfer failed for every file in four attempts; GitHub showed no error and no commit was made, so the repo is still empty. The package (7 root files + screenshots/ 9 + qa-evidence/ 6, demo login redacted) is ready locally.
  - The queue item stays UNCHECKED and will be retried first on the next run — no skipping ahead.
- **PERFORMANCE.md:** no change — an indicator adds no profit row, and nothing was uploaded today.
- **Next:** retry `steadymove-supertrend-pro` upload into the existing empty private repo.

## Day 20 — 15 Dec 2026
- Uploaded PRIVATE `steadymove-supertrend-pro` — Steadymove SuperTrend Pro v1.05 indicator (Combo10 Pro Phase 1), published on MQL5 Market 25 Nov 2026 as product 211382 (FREE, validation PASSED 0 errors in ~51s). 7 root files (.mq5/.ex5 X64 Regular, description, reports, logo) + screenshots/ (9 files) + qa-evidence/ (6 files). QA: forward oracle 6688/6688, arrow alignment 0 mismatches, MTF 116/116, 12:00 cases 26/26. No profit claim — indicator, not an EA; Combo10 found no profitable edge. (14 Dec attempt created the empty private repo but file transfer failed; completed today.)
- Next: `range-break-ea` (numbers to be re-verified at upload time).


## Day 21 — 16 Dec 2026: range-break-ea (Private) — queue complete

Uploaded PRIVATE `range-break-ea`: Range Break EA v1.8.11-Recovery (compile 0 errors, 3 accepted warnings), clearly labelled ARCHIVE / PROJECT STOPPED. Model 1 backtests looked strong (T2 final +$5,423.50) but Model 4 real ticks invalidated the edge for T2/T14/T13 (stop-loss fills far beyond SL on tick jumps; worst loss -$701.92 vs ~$25 planned); only T5 stayed positive (validation +$421.29, final +$216.84). Project stopped 14 Dec 2026; never traded live. This was the last item in the upload queue — all repos are now uploaded.
