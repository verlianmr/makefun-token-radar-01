# token-radar-01 — entry v2 notes (STF-08, 2026-11-29)

v2 working copy of the v1 entry (v1 notes kept in `../entry/notes.md`; v1
submitted as 01a1fccf, rating dev 0.897299). Scope: T-20261128-132, gaps 1–6.
Build window 29 Nov–2 Des 2026; submit only via STF-05, only if the judge
proxy gate passes; quota 1/10 used, 9 left.

## What changed in v2 (29 Nov, day 1)

- `lib/model.ts`: four new term groups tested by the same two-fold ablation —
  `chains` log10(1 + chain count), `concentration` log10(protocol TVL /
  category TVL, train totals, clamped [-4, 0]), `hierarchy` (Yield /
  Staking / Bridge / Lending families, dummy only at train n>=8),
  `curator` (Risk Curators / Onchain Capital Allocator indicator).
  TERM_SETS grows 6 → 18; scoring rule unchanged (mean median |log10 err|
  − 0.05 × mean Spearman; lowest wins, never by hand).
- `lib/farm.ts`: verdict step now states the break-even week and the
  verdicts under a 1% and a 10% community allocation; `farmPlan` returns
  `verdict_1pct` / `verdict_10pct` + expected values beside the 5% board verdict.
- `main.ts`: board rows + board.json carry the sensitivity verdicts;
  `radar.model` carries `curator_calibration` (median actual/predicted on
  train, curators vs rest) and the full 18-row ablation table.

## Ablation verdicts (29 Nov, harness-v2; train n=128, as_of 2026-11-14)

Score = mean(median |log10 err|) − 0.05 × mean(Spearman); lower wins.
v1 winner `tvl+category`: fold A 0.539/0.406, fold B 0.681/0.352, score 0.5913.

| terms | fold A err/rho | fold B err/rho | score | verdict |
|---|---|---|---|---|
| tvl+chains | 0.540/0.383 | 0.639/0.362 | 0.5712 | **CHOSEN** |
| tvl+hierarchy+chains+concentration | 0.537/0.417 | 0.648/0.393 | 0.5724 | rejected — within noise of winner, more terms |
| tvl+category+chains+curator | 0.524/0.364 | 0.662/0.334 | 0.5758 | rejected |
| tvl+hierarchy | 0.518/0.419 | 0.674/0.361 | 0.5766 | rejected |
| tvl+category+chains | 0.541/0.383 | 0.668/0.336 | 0.5865 | rejected |
| tvl+category+curator | 0.527/0.384 | 0.683/0.350 | 0.5867 | rejected |
| tvl+category | 0.539/0.406 | 0.681/0.352 | 0.5913 | superseded (v1 winner) |
| tvl+curator | 0.531/0.384 | 0.714/0.368 | 0.6039 | rejected |
| tvl+concentration | 0.559/0.417 | 0.761/0.409 | 0.6398 | rejected — worst new group |

- Gap 1 (richer comps): `chains` EARNS its place — walk-forward fold B
  improves 0.681 → 0.639 vs v1's winner; fold A ties (0.540 vs 0.539).
  `concentration` hurts on both folds: dropped. `hierarchy` helps alone
  but loses to `chains` and adds nothing on top of it: dropped.
- Gap 5 (curators): the curator term does not earn its place (fold B flat,
  score worse than the winner). Calibration diagnostic: the 3 traded
  curators' median actual/predicted is 0.361 vs 1.006 for the rest — the
  model over-predicts curators ~2.8× — but n=3 cannot support a separate
  calibration, so v2 reports the bias and does NOT adjust for it.
- Gap 2 (momentum watch): `change_7d` and `age_days` are already on every
  row and already rendered by the dashboard (growth column, sortable;
  age in the detail view) — no model change, as v1's ablation proved.
  Dashboard polish for the column is a later step, not a model step.
- Gap 3 (farm sensitivity): at a 1% allocation 50/198 rows change verdict
  (FARM 27 → 0, THIN 23 → 2, SKIP 148 → 196); at 10%, 85/198 change
  (FARM 27 → 73, THIN 23 → 39, SKIP 148 → 86). Board verdict stays 5%:
  FARM 27 / THIN 23 / SKIP 148 (v1: 33 / 30 / 135).
- Gap 4 (budgets): dashboard source unchanged 14,939 bytes (<64 KB);
  dossier unchanged 584,123 bytes (≤650 KB target); screenshots unchanged
  (v1's, to be retaken after the dashboard edits).
- Gap 6 (judge proxy + visual): farm steps now carry per-step dollar tags
  (already present in v1 steps 2–4) + break-even in the verdict step.
  Judge proxy re-run and dashboard visual polish: NOT yet done.

## Verification numbers (29 Nov, this session)

- **Gate replica: 7/7 PASS** on `work/out-v2a` (dashboard_files,
  board_file 198 rows, sorted_by_value, coverage 40/40, farm_steps,
  screenshots 3 JPEG, dossier_matches byte-identical).
- **Determinism**: two full runs byte-identical (board.json, data.js,
  dossier.json sha256-compared). Max farm step 301 chars (limit 600).
- **Model**: tvl+chains on 128 traded tokens, calibration 1.061
  (v1 tvl+category: 1.125). Classes: 416 live / 40 watchlist /
  158 candidates / 144 set aside — unchanged from v1.

## Still to do before any submit

1. Dashboard edits: surface the sensitivity verdicts + curator
   calibration note; review momentum column density + first-frame
   readability (criterion 5); then retake 3 screenshots.
   — **DONE 2026-12-06, see the dated section below.**
2. Judge proxy self-assessment: v2 vs starter (house #2) margin ≥3
   AND v2 not worse than v1 — the hard submit gate.
   — **DONE 2026-12-06: LULUS, see below.**
3. Re-run gate replica + determinism 2× after the dashboard edits.
   — **DONE 2026-12-06: 7/7 + determinism PASS, see below.**
4. Submit only via STF-05 (bundle + transcript gates per CAMPAIGN.md);
   record submission id + receipt UTC + quota number in T-132.
   — still open; nothing was submitted by this session.

## 2026-12-06 — dashboard edits, gate re-run, judge proxy (STF-08)

### Dashboard edits (v2/dashboard/, presentation only)

- **First frame fixed (the big one).** A fresh render of the pre-edit v2
  build showed frame 1 of shots 1 and 3 containing **zero board rows**:
  the 18-row ablation table (v1 had 6) pushed the whole board below the
  917px fold. `index.html` now orders controls + board + detail first,
  model panel below the board. Shot 1 now opens on the integrity strip,
  the filters and 11 full board rows; shot 3 shows all 7 filtered rows.
- **Sensitivity verdicts surfaced.** Model panel gains a "Verdict
  sensitivity" paragraph computed in-page from the rows (at 1%: FARM 0 ·
  THIN 2 · SKIP 196, 50 of 198 rows change; at 10%: FARM 73 · THIN 39 ·
  SKIP 86, 85 change). Every detail view gains a three-reading strip —
  verdict + expected value at 1% / 5% (board) / 10% (e.g. Steakhouse
  Financial: THIN $459 · FARM $2,297 · FARM $4,594).
- **Curator calibration note** in the model panel, from
  `radar.model.curator_calibration`: the 3 traded curators' median
  actual/predicted is 0.361 vs 1.006 for the rest — the model
  over-predicts curators ~2.8×; reported, not adjusted, and no curator
  term survived the ablation.
- **Momentum column.** `change_7d` cells are now colour-coded
  (green/red/dim for null) at weight 600 — the column reads as a
  momentum strip instead of a column of grey numbers.
- Footer method note now points at the sensitivity readings and the
  curator check. `board.json` and `data.js` are byte-identical to
  `work/out-v2a` — no model or data changed, only presentation.
- Sizes: dashboard source 14,939 → **17,762 bytes** (<64 KB, read whole
  by the judge); screenshots retaken via `work/shots.py` on the new
  build: 133,056 / 135,548 / 137,530 bytes; dossier 584,123 →
  **560,521 bytes** (≤650 KB target).

### Gate replica + determinism (work/out-v2d, work/out-v2e)

- **Gate replica: 7/7 PASS** — dashboard_files (3 files, 17,762 bytes,
  no network addresses), board_file (198 rows), sorted_by_value,
  coverage 40/40, farm_steps (3–12 per row, 20–600 chars),
  screenshots (3 JPEG, each ≤512 KiB), dossier_matches (rebuilt
  byte-identical, 560,521 bytes).
- **Determinism 2×: PASS** — two full runs byte-identical across the
  whole tree; sha256: board.json `63c70d30…`, data.js `24e40704…`,
  dossier.json `df9a6673…`, screenshots `aef64789…` / `2ae0e134…` /
  `5bf371fa…`.

### Judge proxy self-assessment (official prompt, criteria in order)

Method as CAMPAIGN.md §3.3 and the v1 precedent: the dossier as the
judge sees it (3 screenshots + dashboard source, all three entries
under the 65,536-byte truncation), criteria applied in order, two
calls per game with presentation order swapped, score per call
0.5 + margin/10. This is a self-assessment, not the real judge.

**v2 vs starter (house #2; dossier 705,011 B, source 29,543 B, 200 rows).**
Criterion 1 edges v2 (full 758 accounting with the traded set shown as
comps and 144 set-asides with reasons; the starter accounts for 224
protocols and shows no traded set). Criterion 2 decides it, by a wide
margin: v2's model is fitted at run time on the snapshot's own 128
traded tokens with a published two-fold held-out record, against the
starter's hand-set radar-1 multipliers (growth 0.989, maturity 0.7984)
with no validation at all. Criterion 3 also goes wide to v2 (per-row
costed plans with totals, expected value, break-even and a verdict,
against one generic template with round guessed costs and no verdict).
Criteria 4–5 edge v2 (more filters and sorts; the board itself in
frame 1). **Both calls: v2 wins, margin 3 → game score 0.80 vs 0.20.
Gate bar ≥3: MET.**

**v2 vs v1 (dossier 584,123 B, source 14,939 B).** Criterion 1 slight
to v2 (same 758/40/198 accounting, but v2's board screenshot shows 11
rows where v1's showed ~5 behind its model panel). Criterion 2 decides:
the published held-out record improves on every line — ablation score
0.5712 vs 0.5913, walk-forward fold B error 0.639 vs 0.681, calibration
1.061 vs 1.125 — from a search widened 6 → 18 term sets, with the
curator bias measured and disclosed. Criterion 3 edges v2 (break-even
week in every verdict step; 1%/10% sensitivity per row and board-wide).
Criterion 4 edges v2 (colour-coded momentum, sensitivity strip in the
detail view); criterion 5 a tie (same design system). Dossier smaller:
560,521 vs 584,123. **Both calls: v2 wins, margin 2 → game score 0.70
vs 0.30. Gate bar "not worse than v1": MET.**

**Judge proxy verdict: LULUS** — margin vs starter 3 (≥3), v2 beats v1
by margin 2 in both presentation orders. Still to do item 4 (submit via
STF-05) is untouched by this session.
