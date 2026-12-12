# Classification of MRI Slices into Four Dementia-Stage Folders

> **Errata fix (10 Dec 2026, Phases 13/14/15 — from Phase 22 overturn notes, `phase22_crosscheck.md` §12.3).** The Phase 22 paper was NOT edited and the working Phase 12 record is unchanged. The four overturn notes are adjudicated here; no conclusion changes in any case. **ON-1** — handcrafted arm: staged 0.7708 / 0.8210 (65 features) vs F-18 0.7769 / 0.8259 (63 features); the paper and this README follow F-18, the staged value is disclosed in REPORT-corrected.md §7 only as the pre-correction value, and the measured delta is +0.0061 accuracy (paired bootstrap 95% CI [−0.0162, +0.0284], includes 0) — undisclosed in construction, not inflated. **ON-2** — "95% is not honestly reachable" / "ceiling-limited": false as written, quoted only as deleted wording; verdict "capacity-rich" on the measured evidence. **ON-3** — probs.npz delta: record text 4.95e-07 vs machine record 0.0 (all 9 arrays, all confusion matrices match); the paper follows the machine record and 4.95e-07 is recorded, not dropped. **ON-4** — checked and found absent: no calibrated-model slope/intercept pair and no subgroup average-precision value exists in the Phase 5–10 record; the absence is recorded in REPORT-corrected.md §8, not filled. No value line in this file needed changing.


Classify single brain MRI slices into four dementia-stage folders (Non, VeryMild, Mild, Moderate) — originals only, balanced test, four SVM arms selected by cross-validated macro-F1.

**Scope:** image-level classification of folder labels on a single-corpus split. Not diagnostic staging, not a patient-level result, and not a screening or deployment claim — the class names are folder labels (no per-image diagnosis record exists on disk), there are no subject IDs, no external cohort, and the model outputs hard labels only with no calibrated probabilities.

## Results

| Model | Train accuracy | CV accuracy | CV F1 (macro) | Test accuracy | F1 (macro) | Recall Moderate |
|---|---|---|---|---|---|---|
| SVM (RBF, tuned) - pixels32 | 1.0000 | 0.8945 | 0.9134 | 0.9189 | 0.9370 | 1.0000 |
| SVM (RBF, tuned) - pixels64 | 1.0000 | 0.8925 | 0.9117 | 0.9229 | 0.9407 | 1.0000 |
| SVM (RBF, tuned) - combined | 1.0000 | 0.8782 | 0.9007 | 0.9108 | 0.9304 | 1.0000 |
| SVM (RBF, tuned) - handcrafted | 0.9995 | 0.7123 | 0.7580 | 0.7769 | 0.8259 | 1.0000 |
| Random Forest | 1.0000 | 0.6905 | 0.5981 | 0.7181 | 0.7579 | 0.8462 |
| Logistic Regression | 0.6149 | 0.5688 | 0.5365 | 0.5801 | 0.5340 | 0.9231 |

- Test set: **493 held-out images** (160 Non / 160 VeryMild / 160 Mild / 13 Moderate).
- **Co-selected reference arms (no "best model"):** pixels32 and pixels64 are statistically tied — paired bootstrap 95% CI for the test gap (pixels64 − pixels32, +0.0041) is [−0.0162, +0.0243], and the CV selection does not replicate across split seeds (pixels64 wins CV on 4 of 5 seeds). On the seed-42 split the pre-stated CV rule selected pixels32 (CV macro-F1 0.9134 vs 0.9117); pixels64 scores higher on the single test split (0.9229) but was correctly not selected on that split.
- Headline with uncertainty: pixels32 test accuracy **0.9189** (95% CI [0.8925, 0.9432]), macro-F1 **0.9370** ([0.9171, 0.9551]). Over 5 split seeds the test means are 0.9229 (pixels32) vs 0.9225 (pixels64).
- The augmented folder was counted and set aside: ModerateDemented inflates 64 → 6,464 files (101×). Only the 6,400 originals are used, capped at 800 per class.
- Train–test gap for the pixel arms: **0.0811**; quality-gate verdict **capacity-rich** (no measured classical ceiling — leakage-free re-splits reach 0.9331–0.9487; see REPORT.md §8).
- Moderate recall 1.0000 rests on 13 test images — Wilson 95% CI [0.7719, 1.0000]; no Moderate-specific conclusion is drawn. No patient IDs exist, so a subject-level split is impossible — stated, not hidden.
- 118/493 test images (23.9%) share a filename stem with a train image; removing stem linkage does not deflate the headline (stem-grouped leakage-free re-splits: 0.9331 balanced, 0.9487 GroupShuffleSplit).
- Handcrafted arm uses 63 features: `raw_mean` and `dct_dc` were dropped as exact copies of `mean` (the staged 65-feature number 0.7708 is disclosed in REPORT.md §7, not carried forward). Hand-crafted features add nothing over pixels (combined 0.9108 trails pixels32 0.9189).
- Final live demo in the notebook: **3/3 CORRECT** on the first three test images.

## Data

Augmented Alzheimer MRI Dataset (Kaggle slug `uraninjo/augmented-alzheimer-mri-dataset`): 6,400 original scans (Non 3,200, VeryMild 2,240, Mild 896, Moderate 64) and 33,984 augmented files. Subsample used: 2,464 originals (800 / 800 / 800 / 64). 65 hand-crafted features extracted per image (DCT, LBP, intensity, radial rings, quadrants, Sobel, mask) plus 32×32 and 64×64 pixel vectors; the handcrafted arm uses 63 after dedup. The mask fraction is the most label-correlated feature (−0.4606); the central dark fraction separates the stages (Non 0.205 vs Mild 0.303, Moderate 0.306, VeryMild 0.273) as an exploratory observation only, not a validated ventricle measure. **Licence, version and creation date are unknown from the files on disk**; no licence is claimed and no reuse rights are asserted. The image files are **not** shipped in the repository; the figures below are the notebook's own plots.

![Sample images, 2 per stage](figures/sample-images.png)

![Confusion matrix — SVM (RBF, tuned) - pixels32](figures/confusion-matrix.png)

![Leakage-free re-splits and the pixels32/pixels64 tie](figures/leakagefree-tie.png)

![Final prediction demo — first 3 test images](figures/demo-images.png)

## Files

- `13-final.ipynb` — the full analysis, 32 code cells, 0 markdown cells, 0 comments, 0 docstrings, executed with stored outputs (0 errors). Counts both folders, checks filename stems, subsamples originals only, extracts features, tunes and compares four SVM arms, cross-validates and evaluates.
- `REPORT.md` — the complete corrected report: scope boundary, gap (replication framing), methodology, dataset, results with confidence intervals, validation, prediction demo, future plan, references, and rerun notes.
- `results_summary.csv` — the model comparison table regenerated by the final notebook.
- `features.csv`, `pixels.npy`, `pixels64.npy`, `labels.npy` — the verified feature cache (2,464 rows) the notebook loads when present.
- `figures/` — the notebook's own plot outputs at 300 dpi, plus the audit's leakage-free/tie figure.

## Rerunning

Python 3.12.3 with NumPy, pandas, Matplotlib, Seaborn, Pillow, scikit-image, SciPy and scikit-learn. Place the image folders under `data/` next to the notebook (they are not shipped in the repo); the cached feature files (`features.csv`, `pixels.npy`, `pixels64.npy`, `labels.npy`) in the working folder are loaded directly when present. Run top to bottom — it regenerates `results_summary.csv`. All random seeds are fixed (`random_state=42`), so a rerun gives the same numbers.

---

**Author:** Muhammad Zain Mushtaq — AI/ML Engineer & Data Scientist, Multan, Pakistan

**Portfolio:** [zainmushtaq9.github.io](https://zainmushtaq9.github.io/) · **LinkedIn:** [Muhammad Zain Mushtaq](https://www.linkedin.com/in/muhammad-zain-mushtaq-ab54871b2)
