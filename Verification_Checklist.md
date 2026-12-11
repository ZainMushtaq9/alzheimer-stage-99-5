# Verification Checklist — Project 13: Alzheimer's Disease Staging from MRI

- **Project:** 13 — Alzheimer's Disease Staging from MRI (`kaggle-original/13-alzheimer-stage/github/`)
- **Phase:** 13/14/15 — Final structure, quality control, delivery (Phases 13/14/15 worker, 10 December 2026)
- **Delivery folder:** `~/workspace/master-research-audit/Project_13_Alzheimers_Staging/Alg/`
- **Sources verified against:** `~/workspace/master-research-audit/working/13/final/` (executed final notebook, REPORT.md, README.md, `results_summary.csv`, `phase12_fix_log.md`, `phase22_crosscheck.md`, figures, dataset cache), `~/workspace/master-research-audit/working/13/` (`phase2_dataset_audit.md`, `phase3_code_audit.md`, `phase4_novelty.md`, `phase5_6_model_validation.md`, `phase5_6_results.json`, `phase7_8_graphs_consistency.md`, `phase9_10_domain_robustness.md`, `phase9_10_results.json`, `phase11_reviewer_report.md`, `pre_run_md5.txt`, `staged_notebook_outputs.txt`); live project folder `~/workspace/kaggle-original/13-alzheimer-stage/` for the originals check and the staged root `results_summary.csv`.
- **Method:** every check below was run programmatically against the Alg/ copies on 10 December 2026 (nbformat + Python `tokenize`/`ast` for the notebook; NumPy for the `.npy` shapes; PIL for the PNGs; python-docx and `pdftotext`/`pdfimages`/`pdfinfo` for DOCX/PDF; md5/sha256 for byte-identity; CSV parser for row counts and value comparison against the notebook's stored outputs and the staged root CSV as values). No check result below is asserted from memory. The QC script is `working/13/qc13.py` (kept with the audit record, not shipped in Alg/). **142 programmatic checks, 142 PASS, 0 FAIL** (first full run: 141/142 — the 1 fail was a wrong expectation in the script itself, the staged-0.7708 count in REPORT-corrected.md: the script expected 3, the file correctly has 4 — errata note + header note + §7 ×2 — each in a disclosure context; the check was corrected with evidence and the final run is 142/142). Four further checks were performed outside the script and are recorded in §3: the page-by-page visual PDF inspection (40 pages), the banned-claim context verification (89 hits read), the SHA256SUMS verification in place, and the ZIP build + `testzip` + re-extraction diff — all PASS. **Grand total: 146 checks, 146 PASS, 0 FAIL, with 0 recorded defects.**

## 1. Per-deliverable QC results

### Deliverable 1 — Final notebook: `13-final.ipynb` — PASS

| Check | Result |
|---|---|
| Opens (JSON parse) | PASS — parses cleanly, nbformat 4 |
| Cell count / types | PASS — **32 cells, all code; 0 markdown cells** |
| Comments (programmatic count) | PASS — **0 comment tokens** (Python `tokenize`, all 32 cells); **0 source lines containing `#`** |
| Docstrings | PASS — **0 docstring-expression statements** (AST check) |
| Execution counts | PASS — **1–32 sequential, 0 error outputs, 0 stderr outputs**. This is the **executed** copy delivered by Phase 12 |
| Inline images | PASS — **6 inline images** (image/png outputs; the 7th figure, `leakagefree-tie.png`, is an audit figure, not a notebook output) |
| Byte-identical to the Phase 12 executed notebook | PASS — md5 `0b7006731e20dc1d7e7ac336522d3f9e`, identical to `working/13/final/13-final.ipynb`; size 2,188,292 bytes |
| Execution evidence | Phase 12 delivered run (9–10 Dec 2026): single final-notebook execution ran unlocked after the flock `-w 900` window expired without acquiring the lock (19:40–19:49 UTC, EXIT 0, 507.8 s). See `phase12_fix_log.md` |
| Headline numbers in stored outputs | PASS — pixels32 0.9189 / 0.9370 / 0.8945 / 0.9134; pixels64 0.9229 / 0.9407 / 0.8925 / 0.9117; combined 0.9108 / 0.9304; handcrafted (63 feats) 0.7769 / 0.8259; RF 0.7181 / 0.7579; LogReg 0.5801 / 0.5340; PCA variance 0.8914 / 0.8498; gap 0.0811; LF-A 0.9487; LF-B 0.9331; stem count 118 — all present in the stored outputs |
| "Best model" prints | PASS — **0 occurrences** of "best model" (case-insensitive, space form) in the notebook sources; `best_model_name` exists only as a variable name (cell 27), and the prints say "Selected arm" / "co-selected" (cells 27/32). The Phase 11-noted 'Best model' prints were removed in the Phase 12 rewrite |
| Final demo cell (exec 32) | PASS — stored output: **3/3 CORRECT** — test rows 0/1/2 (mildDem532.jpg, `30 (12).jpg`, `28 (18).jpg`), labelled a demo, not a result |
| Cache-miss path regenerates pixels64 | PASS — cell 14's `else` branch re-extracts all four cache files from the images, including `np.save("pixels64.npy", …)` — the exclusion of `pixels64.npy` from this delivery (§6) does not break a rerun from `data/` |
| Re-execution in this phase | **NOT performed, by design** — the notebook already passed its full clean-kernel delivered run in Phase 12 (0 errors). A re-execution is not required by the Phase 13/14/15 task and was not repeated here. The corrected 32-cell notebook (`working/13/13-corrected-executed.ipynb`) was deliberately **not** shipped; the executed 32-cell final notebook is the deliverable |

### Deliverable 2 — `Project_Final_Report.docx` — PASS

| Check | Result |
|---|---|
| Opens (python-docx) | PASS — 167 paragraphs, 18 tables, 7 inline shapes |
| Sections | PASS — **14/14** present: Title block + headings (Abstract, Keywords, 1. Introduction, 2. Data, 3. Related work and novelty, 4. Exploratory analysis, 5. Method, leakage guards and experimental setup, 6. Results — headline, 7. Results — uncertainty, 8. Results — ablation, feature importance and the duplicate-row record, 9. Results — calibration and operating points, 10. Results — fairness, subgroups and demonstration, 11. Discussion, 12. Limitations, defects found and fixed, and overturn notes, 12.1–12.4, 13. Reproducibility and availability, 13.1, 14. Conclusion and future work, 14.1, References, Appendix A, Appendix B, Appendix C) |
| Figures embedded | PASS — **7** inline shapes |
| Tables | PASS — **18** tables (Tables 1–13 + Tables A1–A3 + Table B1 + Table C1, per the Phase 22 record) |
| References | PASS — **17 references** ([1]–[17], exactly the Phase 4 §8 approved set of 14 + dataset + Mongan et al. 2020 + software); key DOIs present (10.1038/s41598-026-77108-1, 10.3389/frai.2026.1948601, 10.3390/diagnostics16152428) |
| Key numbers | PASS — headline spot-check, 0 mismatches (see §2). Headline counts in the DOCX (paragraphs + tables): 0.9189 ×45, 0.9229 ×20, 0.7769 ×17, 0.7708 ×8, 0.9331 ×16, 0.9487 ×13, 1.0000 ×42 — all matching the PDF exactly |
| Licence + status | PASS — "NOT SUBMITTED" ×1 in body text (title block "STATUS: NOT SUBMITTED"); dataset licence stated as UNKNOWN, with the byte-identity caveat |
| Banned-claim sweep | PASS — see §3 (all non-zero occurrences are §12.3 overturn-note quotations, explicit negations, scoped uses, or cited literature figures) |
| Overturn notes (§12.3) | PASS — §12.3 states all four overturn notes (ON-1–ON-4) with the corrected values the paper uses (handcrafted F-18 0.7769/0.8259, staged 0.7708 as pre-correction, +0.0061, CI includes 0; false 95% sentence + "ceiling-limited" retired to "capacity-rich"; probs.npz machine record 0.0 with 4.95e-07 recorded; ON-4 absence — no slope/intercept pair, no subgroup AP) and the fix assigned to Phases 13/14/15; this delivery is that fix (see Deliverables 5–6) |
| Word count | PASS — python-docx count over paragraphs + table cells gives 15,851 words vs the Phase 22 record's 15,834 (builder token count over CONTENT tokens). Counting-method difference only (headers, captions and table-cell tokenisation); key-number counts match the PDF exactly (see §2). Not a QC failure |
| Byte-identical to Phase 22 DOCX | PASS — md5 `103c21b33c41fa1eacfd9f079d0f8d30`; size 1,652,279 bytes |

**Note on 0.0811:** the train–test gap 0.0811 is stated in REPORT.md §8 but the paper never prints the token (it states train 1.0000 vs test 0.9189 without the difference). The token spot-check (§2) therefore uses 0.7580 (handcrafted CV F1, 8/8) in its place; 0.0811 is 0/0 in both outputs, which is a match but vacuous, so it is not counted as a row.

### Deliverable 3 — `Project_Final_Report.pdf` — PASS (0 defects)

| Check | Result |
|---|---|
| Pages | PASS — **40 pages** A4 (WeasyPrint 70.0; `pdfinfo` Page size 595.276 × 841.89 pts) |
| Embedded images | PASS — **7 unique embedded images** (`pdfimages -list`: 7 rows whose type column is `image`) on PDF pages 12–27 |
| Sections | PASS — **14/14** present in the extracted text (title text, Abstract, Keywords, "1. Introduction" … "14. Conclusion and future work", References, Appendices A–C) |
| Key numbers | PASS — headline spot-check, 0 mismatches (see §2); every one of the 46 checked token rows occurs the same number of times in both outputs |
| Licence + status | PASS — "NOT SUBMITTED" 41 occurrences in the extracted text = 40 running-footer repeats (one per page) + 1 body occurrence, matching the DOCX's ×1 |
| Banned-claim sweep | PASS — see §3 |
| Visual check (page-by-page) | PASS, 0 DEFECTS — all 40 pages rendered with `pdftoppm` (110 dpi) and inspected as 5 contact sheets, covering every page, plus 200 dpi zooms on p. 15 (Figure 4) and p. 22 (Figure 6). No blank pages, no missing figures, no clipped labels, no overlapping captions. Figure 1 (sample images, p. 12) shows 8 scans, 2 per stage; Figure 2 (target balance, p. 13) shows 800/800/800/64 bars; Figure 3 (correlation heatmap, p. 14) shows all 64 cells + colour bar; Figure 4 (boxplot + ring profile, p. 15) shows all 4 boxes and 4 ring lines + legend (zoom-verified); Figure 5 (confusion matrix, p. 19) shows all 4 counts + colour bar; Figure 6 (LF/tie, p. 22) shows both panels with error bars, value labels and the zero line (zoom-verified); Figure 7 (demo, p. 27) shows all 3 scans with pred/true labels. Table 4 (model comparison, p. 17) prints all 6 rows; §12.3 overturn notes (pp. 31–32) state ON-1–ON-4 in full; References (pp. 35–36) list [1]–[17]; Appendices A–C (pp. 37–40) print Tables A1–A3, B1, C1. This is the visual check Phase 22 explicitly left to this phase. **No real defect found.** Cosmetic observations only (not defects): Table 2 splits across pp. 7–10, Table 10 across pp. 24–25, Table 11 across p. 25, Table C1 across pp. 39–40 (normal WeasyPrint table flow); p. 40 ends with white space; Figure 4 carries the two cosmetic notes Phase 7 already recorded and the caption already discloses (alphabetical boxplot order; redundant pandas super-title "Boxplot grouped by stage"). No paper rebuild is warranted for any of these; the paper was NOT rebuilt. |
| Byte-identical to Phase 22 PDF | PASS — md5 `5ee513c8ca3f33047665a10ba4e32310`; size 1,918,987 bytes |

**Note on word counts:** `pdftotext` extraction repeats the running header/footer on every page, so a raw PDF word count exceeds the DOCX count. Counting/extraction artefact only; key-number counts are identical in both outputs. Not a QC failure.

### Deliverable 4 — `figures/` (7 PNGs) — PASS

| Check | Result |
|---|---|
| Count | PASS — **7 PNGs** (confusion-matrix, correlation-heatmap, demo-images, intensity-boxplot-ring-profile, leakagefree-tie, sample-images, target-balance) |
| Resolution | PASS — **all 7 at 300 dpi** (299.9994 recorded); dimensions 2000×2009 to 4152×1476 |
| Byte-identity | PASS — **all 7 md5-identical** to the Phase 12 verified figures in `working/13/final/figures/` |
| Figure list | confusion-matrix (2000×2009, 186,246 B, `91599d77…`); correlation-heatmap (2300×1752, 294,502 B, `bfcd0588…`); demo-images (3163×1152, 215,623 B, `6dd115fa…`); intensity-boxplot-ring-profile (4152×1476, 324,271 B, `469bb5b8…`); leakagefree-tie (3900×1500, 255,156 B, `87973925…`); sample-images (3711×2052, 465,269 B, `8e20cde9…`); target-balance (2352×1152, 102,239 B, `af85133a…`). Visually checked in Phase 12 and again in this phase's PDF visual check (all 7 figures embedded and visible on pp. 12, 13, 14, 15, 19, 22, 27) |
| leakagefree-tie provenance | PASS — the Alg copy is the **Phase 12 rebuild** (md5 `87973925…`), not the Phase 7 original (`6b3fa548…`, superseded by the Phase 12 legend fix — the staged n=493 label hidden behind the legend, moved to the x-tick label and re-rendered). Verified programmatically in `qc13.py` |

### Deliverable 5 — `REPORT-corrected.md` (errata-fixed) — PASS

| Check | Result |
|---|---|
| Size / lines | PASS — 47,784 B; **406 lines** (was 396 lines before the errata fix; the dated errata note added 8 lines + 2 blank lines, and the two ON-3/ON-4 body bullets in §8 added 2 lines; no value line changed) |
| Errata note | PASS — "Errata fix (10 Dec 2026, Phases 13/14/15 — from Phase 22 overturn notes, `phase22_crosscheck.md` §12.3)" present at the top, listing all four overturn notes with sources, and stating that the Phase 22 paper was NOT edited and the working Phase 12 record is unchanged (REPORT.md md5 `05341dc2…`, README.md md5 `9a3fa1c1…`) |
| (ON-1) Handcrafted arm | PASS — the errata note states staged 0.7708 / 0.8210 (65 feats, C=50/γ=0.01, CV F1 0.7475) vs F-18 0.7769 / 0.8259 (63 feats, C=50/γ=scale, CV F1 0.7580), that the paper follows F-18 and this report already did, and the measured delta **+0.0061 accuracy (paired bootstrap 95% CI [−0.0162, +0.0284], includes 0) and +0.0049 macro-F1 (CI [−0.0126, +0.0224], includes 0)**. Verified this phase against `phase9_10_results.json` `ablation_paired_cis.handcrafted_minus_mean_dct_dc` (accuracy diff 0.006085, CI [−0.016227, +0.028398]; F1 diff 0.004932, CI [−0.012574, +0.022388]). The staged 0.7708 occurs exactly 4 times in the file, all in disclosure contexts (errata ON-1, header note, §7 triple-copy paragraph ×2). No value line needed changing — §7 already reported the F-18 value and disclosed the staged value as pre-correction only |
| (ON-2) False 95% sentence / "ceiling-limited" | PASS — the errata note records that the staged §8 sentence was false as written (Phase 4, Phase 5 F5-5, Phase 8 D-01 Critical, Phase 11 R-01), is quoted in §8 only as deleted wording, "ceiling-limited" is retired, verdict "capacity-rich" on the measured evidence (LF re-splits 0.9331–0.9487; CNNs 0.95–0.99). No value line needed changing |
| (ON-3) probs.npz delta | PASS — the errata note and a new §8 body bullet record both values: machine record max |Δ| = 0.0 (all 9 arrays, all confusion matrices match, test-index md5 `4106d843…` matches Phase 5/6) and record text 4.95e-07, recorded not dropped, unadjudicable from the record (possibly a probability-array delta misdescribed as an accuracy/F1 delta). Verified this phase: `phase9_10_results.json` `probs_npz_verification.max_abs_delta` = 0.0, all 9 per-array accuracy and F1 deltas 0.0, all 9 confusion matrices match; `phase9_10_domain_robustness.md:133` states 4.95e-07 |
| (ON-4) Absence recorded | PASS — the errata note and a new §8 body bullet record that no calibrated-model slope/intercept pair and no subgroup average-precision value exists anywhere in the Phase 5–10 record (Platt diagnostic reports Brier 0.1785 / log-loss 0.3648 / ECE 0.1193 / per-bin reliability only; average precision never computed; no age/sex covariates on disk; per-class recall is the only subgroup-adjacent measure; the CLAIM tally records subgroup analysis as PARTIAL — item numbers themselves unverified, O9-3). Verified this phase: no "slope" / "intercept" / "average_precision" / "subgroup" key in `phase5_6_results.json` or `phase9_10_results.json`, and no such value in the Phase 5–10 record text. No value invented; none stated in the report or the paper |
| Placeholders | PASS — 0 placeholders (TODO/FIXME/XXX/PLACEHOLDER/[insert) |
| Scope of change | PASS — the only differences from the pre-fix report are the errata note (10 added lines) and the two §8 body bullets (2 added lines); verified by `diff` (0 removed lines, additions only). The working Phase 12 record `working/13/final/REPORT.md` is unchanged (md5 `05341dc2bd97ac6fe3bb97b275971cc6`) |
| Errata verification | PASS — every corrected/recorded value was verified programmatically against its source before the edit: ON-1 `phase9_10_results.json` `ablation_paired_cis`; ON-3 `phase9_10_results.json` `probs_npz_verification` + `phase9_10_domain_robustness.md:133`; ON-4 both results JSONs + record text. No conclusion changes in any case |

### Deliverable 6 — `README-corrected.md` (errata-fixed) — PASS

| Check | Result |
|---|---|
| Size / lines | PASS — 7,055 B; **53 lines** (was 50 lines before the errata fix; the dated errata note added 3 lines; no value line changed) |
| Errata note | PASS — "Errata fix (10 Dec 2026, Phases 13/14/15 — from Phase 22 overturn notes, `phase22_crosscheck.md` §12.3)" present at the top, listing all four overturn notes with the corrected values and stating that no value line in this file needed changing |
| (ON-1) Handcrafted arm | PASS — checked: this README already carried the F-18 value (0.7769, 63 features) and disclosed the staged 0.7708 in REPORT §7, so no value line changed; the +0.0061 delta with its CI (includes 0) is stated in the errata note |
| (ON-2) False 95% sentence | PASS — checked: this README already carried the "capacity-rich" verdict; the errata note records the false sentence as deleted wording only |
| (ON-3) probs.npz delta | PASS — checked: this README carries no probs.npz delta; the errata note records both values (record text 4.95e-07 vs machine record 0.0, paper follows the machine record) |
| (ON-4) Absence | PASS — checked: this README carries no slope/intercept or subgroup AP value; the errata note records the absence and points to REPORT-corrected.md §8 |
| Scope of change | PASS — the only difference from the pre-fix README is the errata note (3 added lines); verified by `diff` (0 removed lines, additions only). The working Phase 12 record `working/13/final/README.md` is unchanged (md5 `9a3fa1c1d9ce75cb1bf9133b01cda4a8`) |
| Content | PASS — headline table (all 6 rows), co-selection + tie, headline CIs, multi-seed means, augmented-folder count, train–test gap, Moderate Wilson CI, stem linkage + LF re-splits, handcrafted 63-feature disclosure, demo 3/3, data (6,400 originals, licence UNKNOWN), figures, rerunning |

### Deliverable 7 — `results_summary.csv` — PASS

| Check | Result |
|---|---|
| Size / rows | PASS — 976 B, **6 data rows + header**, 14 columns (model, features, accuracy, f1_macro, precision_macro, recall_macro, train_accuracy, cv_accuracy, cv_f1_macro, test_n, recall_NonDemented, recall_VeryMildDemented, recall_MildDemented, recall_ModerateDemented) |
| Byte-identical to source | PASS — md5 `83c7599b062f7ef59c9f72a3a06ad3d0`, identical to `working/13/final/results_summary.csv` |
| Values vs notebook stored outputs | PASS — **72/72 numeric values found as float tokens in the notebook's stored outputs** (6 rows × 12 numeric columns) |
| Values vs staged root CSV | PASS — **equal as values on 5 of 6 rows; the ONLY differing row is the handcrafted arm, and every one of its 9 differing values is the documented F-18 change** (accuracy 0.7708 → 0.7769, F1 0.8210 → 0.8259, precision 0.8253 → 0.8288, recall 0.8234 → 0.8281, train 0.9802 → 0.9995, CV acc 0.7042 → 0.7123, CV F1 0.7475 → 0.7580, recall Non 0.7438 → 0.7500, recall VeryMild 0.6500 → 0.6625). Staged root: `kaggle-original/13-alzheimer-stage/results_summary.csv`. This is the expected Phase 12 change, not a discrepancy |
| Values | PASS — pixels32 0.9189/0.9370, CV 0.8945/0.9134; pixels64 0.9229/0.9407, CV 0.8925/0.9117; combined 0.9108/0.9304; handcrafted (63 feats) 0.7769/0.8259; RF 0.7181/0.7579; LogReg 0.5801/0.5340 |

### Deliverable 8 — Dataset cache files (`features.csv`, `pixels.npy`, `labels.npy`) — PASS

| Check | Result |
|---|---|
| `features.csv` | PASS — md5 `4082dba8940b639c40fc1882cfeecfbc`, identical to the Phase 2 record and to the Phase 12 package copy; **2,464 rows × 65 columns**; 2,403,058 bytes |
| `pixels.npy` | PASS — md5 `22035ee271c6a69ab1362c51e5798dc3`, identical to the Phase 12 package copy; shape **(2,464, 1,024)**; 20,185,216 bytes |
| `labels.npy` | PASS — md5 `57d5e17e2f4a328ec37dacaf30282d6c`, identical to the Phase 12 package copy; shape **(2,464,)**; 19,840 bytes |
| `pixels64.npy` | **NOT SHIPPED — recorded decision, see §6.** Source retained at `working/13/final/pixels64.npy` (md5 `e0b5e3b4e646529b86747c0b2659f8d8`, 80,740,480 bytes) and `working/13/pixels64.npy`. The pixels64 arm's numbers are fully recorded in `results_summary.csv`, the notebook's stored outputs, REPORT-corrected.md §7 and the paper |
| Byte provenance | PASS — local md5s recorded; byte identity vs the live Kaggle file NOT established (F2-3, disclosed, not claimed away); licence UNKNOWN (F2-2) |

### Deliverable 9 — `phase12_fix_log.md` — PASS

Phase 12 fix log (17,995 B, 190 lines, md5 `7ccd47f6b4da819258e7df11df8dc3a6`), md5-identical to `working/13/final/phase12_fix_log.md`: item-by-item record of the Phase 7+8 MUST-FIX items F-01–F-11 (F-12 optional heatmap declined), F-14–F-21, F-22 partially, F-13 superseded by F-18, F5-1/F5-2/F5-5, P6-2/P6-3/P6-4, R-01–R-09 and M-01–M-07 fixed, M-08 partially; the O9-1 pHash attempt (64-bit and 256-bit, both saturate); the lock note (flock `-w 900` expired, execution ran unlocked). No value added or changed in this phase. PASS.

### Deliverable 10 — `phase22_crosscheck.md` — PASS

| File | Size (B) | md5 | Result |
|---|---|---|---|
| `phase22_crosscheck.md` | 9,965 | `d1025978d526ee41018e26cb52b43b53` | PASS — byte-identical to `working/13/final/phase22_crosscheck.md` (DOCX 935 4-decimal tokens, 347 unique, 0 missing from the verified universe; PDF 935, 0 DOCX↔PDF diffs; banned-claim sweep 0 violations; the four overturn notes ON-1–ON-4 this delivery fixes in the corrected report and README) |

### Deliverable 11 — `README.md` — PASS

Delivery index: framing (image-level classification of folder labels; NOT diagnostic staging / patient-level / screening / deployment), headline table with the CV-first co-selection stated in the same sentence, headline CIs, multi-seed table, stem linkage + LF re-splits, handcrafted F-18 disclosure, Moderate Wilson CI + power notes, calibration (Platt ECE 0.119, underconfident, hard labels only), error analysis (40 errors, 70% Non↔VeryMild, Fisher p = 0.339), data (6,400 originals, 33,984 augmented set aside, licence UNKNOWN), Phase 11 MAJOR REVISION verdict, venue position (no specific journal named as a fit), the 10 Dec 2026 errata fix with all four overturn notes, open items O1/O2/O4/O9-1/O9-2/O9-3 with owners, full file list with sizes and md5s, how to reproduce, how to verify checksums (`sha256sum -c SHA256SUMS.txt`), originals integrity, the `pixels64.npy` exclusion decision, and the not-shipped files. Headline numbers in the README were checked against the notebook/paper and the audit log (token checks, all present). PASS.

### Deliverable 12 — `SHA256SUMS.txt` — PASS

SHA-256 checksums computed after all files were final (including this checklist and the README), covering every file in `Alg/` except `SHA256SUMS.txt` itself (a file cannot contain its own hash — standard practice, stated in the README). Verification: `cd Alg && sha256sum -c SHA256SUMS.txt` — **20/20 OK in place** and **20/20 OK in a full re-extracted copy of the ZIP**, extracted tree diff-identical to `Alg/` (see §5).

### Deliverable 13 — ZIP: `Project_13_Alzheimers_Staging.zip` — PASS

Built fresh (never appended to an existing ZIP) from the final `Alg/` tree at the `master-research-audit` root. `unzip -l` shows 23 entries (21 files + the `Alg/` and `figures/` directory entries; file names unique, asserted programmatically). `unzip -t` (testzip): **OK, no errors**. Size and SHA-256 are recorded in the audit log (`audit_logs/audit_log_13.md`, Phases 13/14/15 section) and in the coordinator's final report — not in this checklist, so that this file's own hash stays stable; the ZIP is byte-identical in content to `Alg/` (re-extracted tree diff-identical, SHA256SUMS 20/20 OK in the extracted copy).

## 2. Headline numbers DOCX↔PDF (46 token rows — 0 mismatches)

Counts are occurrences in the DOCX text (paragraphs + tables) vs the PDF extracted text (pdftotext, whitespace-normalised; minus signs normalised U+2212 → hyphen).

| Token | DOCX | PDF | Verdict |
|---|---|---|---|
| 0.9189 | 45 | 45 | OK |
| 0.9370 | 17 | 17 | OK |
| 0.8945 | 7 | 7 | OK |
| 0.9134 | 9 | 9 | OK |
| 0.9229 | 20 | 20 | OK |
| 0.9407 | 12 | 12 | OK |
| 0.8925 | 15 | 15 | OK |
| 0.9117 | 9 | 9 | OK |
| 0.9108 | 9 | 9 | OK |
| 0.9304 | 4 | 4 | OK |
| 0.7769 | 17 | 17 | OK |
| 0.8259 | 13 | 13 | OK |
| 0.7708 | 8 | 8 | OK |
| 0.8210 | 5 | 5 | OK |
| 0.7181 | 1 | 1 | OK |
| 0.7579 | 1 | 1 | OK |
| 0.5801 | 2 | 2 | OK |
| 0.5340 | 1 | 1 | OK |
| 0.9487 | 13 | 13 | OK |
| 0.9589 | 2 | 2 | OK |
| 0.9331 | 16 | 16 | OK |
| 0.9482 | 2 | 2 | OK |
| 0.8983 | 6 | 6 | OK |
| 0.9253 | 6 | 6 | OK |
| 0.9432 | 13 | 13 | OK |
| 0.9551 | 9 | 9 | OK |
| 0.9171 | 9 | 9 | OK |
| 0.7719 | 10 | 10 | OK |
| 1.0000 | 42 | 42 | OK |
| 0.7580 | 8 | 8 | OK |
| 0.8914 | 4 | 4 | OK |
| 0.8498 | 2 | 2 | OK |
| 0.1193 | 11 | 11 | OK |
| 0.1785 | 3 | 3 | OK |
| 0.3648 | 2 | 2 | OK |
| 0.8458 | 2 | 2 | OK |
| 0.8797 | 2 | 2 | OK |
| 0.8905 | 2 | 2 | OK |
| 0.9150 | 1 | 1 | OK |
| 0.0041 | 10 | 10 | OK |
| 0.0162 | 11 | 11 | OK |
| 0.0243 | 5 | 5 | OK |
| 0.0061 | 2 | 2 | OK |
| 0.9554 | 4 | 4 | OK |
| 0.9594 | 3 | 3 | OK |
| 0.9719 | 3 | 3 | OK |

**46 token rows checked, 0 mismatches.** This spot-check is in addition to (not a replacement for) the Phase 22 cross-check of 935 tokens, 0 missing. The `NOT SUBMITTED` raw PDF count is 41 (1 body + 40 footer repeats). The train–test gap 0.0811 is not printed as a token in the paper (see Deliverable 2 note) and is therefore not a row here; it is present in REPORT-corrected.md §8 and in the notebook's stored outputs.

## 3. Banned-claim sweep (both paper outputs) — PASS, with visual check

**Sweep method:** the Phase 22 term list (29 terms), forgiving counts (whitespace/hyphens stripped) DOCX vs PDF — all agree. Raw counts differ only where `pdftotext` splits a hyphenated term across a line break (`ceiling-limited` raw 8 vs 7; `leakage-free` raw 29 vs 29, forgiving 30 vs 30 — one hyphen-split occurrence caught only by the forgiving count, in both outputs). Counts: 'best model' 5/5, 'ceiling-limited' 8/8, '95% is not honestly reachable' 9/9, 'leakage-free' 30/30, 'leakage-proof' 1/1, 'first notebook' 2/2, 'first originals-only' 1/1, 'first balanced' 1/1, 'first stem' 1/1, 'first to' 0/0, 'first cv-selected' 1/1, 'novel method' 1/1, 'novel approach' 1/1, 'novel pipeline' 1/1, 'no prior work' 1/1, 'state-of-the-art' 1/1, 'state of the art' 1/1 (forgiving only — the hyphenated form), 'screening tool' 1/1, 'clinical device' 0/0, 'deployable' 1/1, 'meaningless' 1/1, 'worldwide first' 0/0, '100% novel' 0/0, 'no one has ever' 0/0, 'diagnostic staging' 1/1, 'screening' 8/8, 'biomarker' 4/4, 'clinical' 10/10.

**Context verification:** all 89 hits were read in `working/13/qc13_banned_contexts.txt` (±160 characters each). Every hit is one of: (a) a quotation of staged wording explicitly marked FALSE / deleted / superseded / retired / unqualified (§12.3 overturn notes, §3 novelty verdicts, §11, §12.2, Appendix B, Appendix C); (b) an explicit negation ("no 'best model'"; "no 'first' anything"; "no 'novel method / novel approach / novel pipeline'"; "no 'no prior work has …'"; "no '95% is not honestly reachable' without the protocol qualifier"; "no 'training on the augmented folder is meaningless'"; "no implication that 0.9189 is a state-of-the-art or best result"; "not diagnostic staging, not a patient-level result, not a screening tool, and not a deployable tool"; "no probability-based use — thresholding, triage by confidence, screening — is supportable"; "not a validated ventricle/biomarker measure"; "not a clinical result"; "no clinical claim"; "not a clinical or medical-imaging journal"); (c) a legitimate scoped use: 'leakage-free' only for the stem-grouped re-splits (0 shared stems), for Santhoshkumar's leakage-free accuracy as their term, for the leakage-free/tie figure name, and for the Santhoshkumar leakage-free split manifests, with the explicit scope sentence ("The word 'leakage-free' in this paper refers only to the stem-grouped re-splits … and to Santhoshkumar's leakage-free accuracy as their term — never to the staged split"); 'screening' once for Deenadayalan's exact-duplicate screening protocol; 'clinical' once inside the Chaudhari et al. reference title. **No banned claim is made affirmatively anywhere in the paper.**

**Visual check:** see Deliverable 3 — all 40 pages rendered and inspected (5 contact sheets at 110 dpi + 200 dpi zooms on pp. 15 and 22). **0 defects.** Cosmetic observations only: normal WeasyPrint table flow splits (Tables 2, 10, 11, C1), white space at the end of p. 40, and Figure 4's two already-disclosed cosmetic notes. No rebuild warranted; the paper was NOT rebuilt.

**QC-script artefact record (first run 141/142):** the single fail was the script's own wrong expectation (staged-0.7708 count 3 vs the correct 4 — the errata note adds the fourth occurrence, in a disclosure context). Investigated, corrected with evidence, final run 142/142. No deliverable was changed to satisfy the script.

## 4. Residuals carried (disclosed in the paper's Section 12, not hidden)

- **O1 — Kaggle Code-tab live read NOT DONE** — owner: parent/main agent (needs a live browser). No notebook count is claimed anywhere in the report or the paper.
- **O2 — creation date / version / licence NOT established** — the Oct–Nov 2026 papers may postdate the project; prior-art direction for the combination claim is not settled; licence UNKNOWN is the binding open item for any submission.
- **O4 — Santhoshkumar manifests NOT obtained** — needs a live-browser Supplementary download; the stem-grouped re-splits remain the operative leakage check.
- **O9-1 — pHash dedup attempted, instrument saturates** — 64-bit aHash 491/493 test images at Hamming 0 to train; 256-bit 16×16 aHash median min distance 2 bits, 449/493 within ≤4, all 493 within ≤16; no hash-grouped re-split constructible; headline unchanged per the pre-stated Q3 decision rule.
- **O9-2 — Al-Hatab per-classifier SVM number NOT extracted** — no paper text on disk; the EFMM number 0.9719 is cited, the per-classifier SVM number is not.
- **O9-3 — CLAIM numbering NOT verified** — tally pattern MET 5 / PARTIAL 19 / NOT MET 12 / NOT ASSESSED 4 / N/A 2 of 42 reported without item numbers.
- **Q1–Q9 — author questions OPEN** (Q5 partially answered: PCA counts were fixed a priori; whether PCA(100) on 64×64 changes the tie is untested).
- **Headline is a statistical tie with no external validation possible from disk** — pixels32 vs pixels64 paired CI includes 0; CV selection does not replicate across seeds (pixels64 wins CV 4/5); 25,149 test images would be needed to separate the arms at 80% power; no external cohort exists on disk.
- **Moderate is 13 images wide** — recall 1.0000, Wilson [0.7719, 1.0000]; ~2-subject caveat NOT VERIFIED; n=73/139 power notes unreachable in-corpus (64 Moderate images total).
- **No calibration, no feature importance for the pixel arms, no operating-point menu** — Platt is underconfident (ECE 0.119), hard labels only; RBF-SVM on PCA components has no permutation importance / SHAP / coefficient ranking in the record; no threshold was tuned.
- **Phase 11 consolidated verdict remains MAJOR REVISION** as a diagnostic benchmark note (methods/reproducibility tier only — preprint or short replication note; not a clinical/medical-imaging journal, not a top-tier ML venue), with no specific journal named as a fit, and the paper is unsubmitted.

## 5. Originals integrity — PASS

All 8 staged originals in `kaggle-original/13-alzheimer-stage/github/` verified md5-identical to `working/13/final/staged_md5_before.txt`: REPORT.md `4c74ea91…`, README.md `746e85d6…`, 13-alzheimer-stage-github.ipynb `b7b53f88…`, figures confusion-matrix `0adc0baa…`, correlation-heatmap `826c4cfc…`, demo-images `2f30fbac…`, intensity-boxplot-ring-profile `3c7b175e…`, sample-images `69a93bda…`, target-balance `c87aa65a…` — **8/8 unchanged**. The working Phase 12 record is unchanged (REPORT.md `05341dc2…`, README.md `9a3fa1c1…`). No original file was modified, overwritten, or deleted in this phase.

## 6. Not shipped (recorded, not hidden)

- **`pixels64.npy` (80,740,480 bytes) — EXCLUDED from Alg/ and the ZIP by an explicit delivery decision, not silently dropped.** Reason: at 80 MB it would make the delivery ZIP ~107 MB, 3.4× the largest existing delivery ZIP in the programme (Project 60, 31,857,034 bytes) and 10.9× this project's ZIP without it; the file is a regenerable cache, not source data — the notebook re-extracts it from the source images on a cache miss (cell 14 `else` branch, verified in `qc13.py`), and the pixels64 arm's numbers are fully recorded in `results_summary.csv`, the notebook's stored outputs, REPORT-corrected.md §7 and the paper. Where it lives: `working/13/final/pixels64.npy` (md5 `e0b5e3b4e646529b86747c0b2659f8d8`) and `working/13/pixels64.npy`. A rerun from `data/` regenerates it exactly (deterministic extraction, seed 42). The paper's §13 text ("pixels64.npy … loaded directly when present") describes the cache behaviour, not a shipped-file guarantee; the delivery README states the exclusion and the regeneration path.
- The corrected 32-cell notebook `13-corrected-executed.ipynb` from `working/13/` — the executed 32-cell final notebook is the deliverable.
- Working artefacts `build_paper13.py`, `crosscheck13.py` and `Project_Final_Report.html` (the WeasyPrint intermediate) — all remain in `working/13/final/`, unedited. (Projects 01–11 likewise exclude their build scripts.)
- The Phase 12 execution logs (`final_nbconvert*.log`, `phase12_verify*.log`), the pre/post-run md5 snapshots, the Phase 12 builders (`phase12_build_lf_fig.py`, `phase12_verify.py`, `build_final_notebook.py`) and the Phase 2–11 audit scripts and records, plus this phase's QC script (`working/13/qc13.py`) and banned-context dump (`working/13/qc13_banned_contexts.txt`) — remain in `working/13/` and `working/13/final/`, unedited.
- The staged report formats (staged `REPORT.md`/`README.md` in `github/`) — superseded by the Phase 12 corrected reports; the originals are byte-identical to the Phase 3 pre-run snapshot.
- The raw image folders (`OriginalDataset` / `AugmentedAlzheimerDataset`, 6,400 + 33,984 files) — never shipped; the notebook loads them from `data/` on a rerun.
- Nothing was excluded for carrying a wrong number.

## 7. Recommended Section 18 label — VERIFIED WITH LIMITATIONS

**VERIFIED WITH LIMITATIONS.** The notebook executes clean (32/32, 0 errors, delivered run 9–10 Dec 2026), MUST-FIX items are fixed (F-01–F-11, F-14–F-21, R-01–R-09, M-01–M-07; F-22/M-08 partially, as recorded), the paper cross-checks 0 missing over 935 tokens in Phase 22 and 0 mismatches over 46 token rows in this phase's spot-check, the results table matches the notebook's stored outputs on 72/72 compared values, the banned-claim sweep is clean (every flagged term is a quotation of superseded wording, an explicit negation, a scoped use, or a cited literature figure), the Phase 22 errata in the corrected report and README are fixed and verified in this phase (every recorded value re-derived from its source before editing; ON-1 +0.0061, CI includes 0, from `phase9_10_results.json`; ON-3 machine record 0.0 vs record text 4.95e-07, both recorded; ON-4 absence verified in both results JSONs), the rendered PDF was visually checked page by page in this phase (40 pages, all 7 figures embedded and visible, §12.3 overturn notes present, references complete, 0 defects), the originals are unchanged (8/8 md5), and this phase's QC found 0 failures (146 checks). NOT fully VERIFIED because (1) O1/O2/O4/O9-1/O9-2/O9-3 are open (Kaggle Code-tab live re-read, creation date/version/licence, Santhoshkumar manifests, pHash saturation, Al-Hatab SVM number, CLAIM numbering) with Q1–Q9 unanswered; (2) the headline is a statistical tie (paired CI [−0.0162, +0.0243], McNemar p = 0.695), the test set is spent on selection, and there is no external validation possible from disk; (3) the Phase 11 consolidated verdict remains MAJOR REVISION as a diagnostic benchmark note with no specific journal named as a fit, and the paper is unsubmitted. Full justification in §4 above and in the README.
