# Classification of MRI Slices into Four Dementia-Stage Folders: Hand-Crafted Features vs Raw Pixels with SVM

> **Errata fix (10 Dec 2026, Phases 13/14/15 — from Phase 22 overturn notes, `phase22_crosscheck.md` §12.3).** The Phase 22 paper (`Project_Final_Report.docx` / `.pdf`) was NOT edited, and the working Phase 12 record in `working/13/final/` is unchanged (REPORT.md md5 `05341dc2bd97ac6fe3bb97b275971cc6`, README.md md5 `9a3fa1c1d9ce75cb1bf9133b01cda4a8`). The four overturn notes are adjudicated here, in the corrected documents only; no conclusion changes in any case.
>
> - **ON-1 — handcrafted arm.** The staged 65-feature handcrafted number is 0.7708 / 0.8210 (grid C=50/γ=0.01, CV F1 0.7475); the F-18 deduped 63-feature number is 0.7769 / 0.8259 (grid C=50/γ=scale, CV F1 0.7580). The paper follows F-18, and this report already did: the staged value is retained in §7 only as the disclosed pre-correction value. Measured delta, verified this phase against `phase9_10_results.json` `ablation_paired_cis.handcrafted_minus_mean_dct_dc`: +0.0061 accuracy (paired bootstrap 95% CI [−0.0162, +0.0284] — includes 0) and +0.0049 macro-F1 (CI [−0.0126, +0.0224] — includes 0). The staged number was undisclosed in construction, not inflated. No value line in this report needed changing.
> - **ON-2 — "95% is not honestly reachable" / "ceiling-limited".** The staged §8 sentence was false as written (Phase 4, Phase 5 F5-5, Phase 8 D-01 Critical, Phase 11 R-01) and is quoted in §8 only as deleted wording; "ceiling-limited" is retired and the verdict is "capacity-rich", following the measured evidence (leakage-free re-splits 0.9331–0.9487; published CNNs 0.95–0.99). No value line in this report needed changing.
> - **ON-3 — probability-verification delta.** The Phase 9+10 record text states `phase5_6_probs.npz` verified with max |Δ| = 4.95e-07 over accuracy + macro-F1, but its own machine record (`phase9_10_results.json`, `probs_npz_verification`) records max_abs_delta 0.0, every per-array accuracy and macro-F1 delta 0.0 across all 9 arrays, all 9 confusion matrices matching, and the test-index md5 matching Phase 5/6. The paper follows the machine record (0.0). The 4.95e-07 figure is recorded here and in §8, not dropped; it cannot be adjudicated from the record (possibly a probability-array delta misdescribed as an accuracy/F1 delta). Either value is effectively exact reproduction.
> - **ON-4 — checked and found absent.** No calibrated-model slope/intercept pair and no subgroup average-precision value exists anywhere in the Phase 5–10 record: the Platt diagnostic reports Brier / log-loss / ECE and per-bin reliability only, average precision was never computed for this project, and no age/sex covariates exist on disk (see §8). No value of either kind is stated in this report or the paper; the absence is recorded, not filled.


> **Phase 12 corrected report (10 Dec 2026).** This report replaces the staged
> report. Every interpretive claim that the Phases 2–11 audit found false,
> overstated or undisclosed has been rewritten against the measured numbers.
> The results tables are unchanged except for the handcrafted arm, which now
> uses 63 features (see §7): the staged 65-feature handcrafted number
> (0.7708) is retained in §7 only as the disclosed pre-correction value.
> Nothing in this report is submitted or published; the staged originals in
> `kaggle-original/13-alzheimer-stage/github/` are untouched.

## 1. Title

Classification of MRI Slices into Four Dementia-Stage Folders: A Balanced
Originals-Only Test, Four SVM Arms, and Selection by Cross-Validated Macro-F1

## 2. Abstract

This project classifies single brain MRI slices into four folder labels —
NonDemented, VeryMildDemented, MildDemented, ModerateDemented — on the
public Kaggle Augmented Alzheimer MRI Dataset. The dataset ships two folders:
6,400 original scans and 33,984 augmented files, where the rarest class
(ModerateDemented, 64 original scans) was inflated 101× to 6,464 files.
Training on the augmented folder would measure augmentation, not disease — so
this notebook uses the originals only, capped at 800 per class (64 Moderate),
for a 2,464-image subsample with a balanced test set (160 per class,
13 Moderate). Four SVM arms are compared — 63 hand-crafted features (after
removing two exact copies of one feature; see §7), PCA on 32×32 pixels, PCA
on 64×64 pixels, and hand-crafted + pixels combined — selected by 5-fold
cross-validated macro-F1.

**Scope boundary (read first).** This is image-level classification of folder
labels on a single-corpus split. It is not diagnostic staging, not a
patient-level result, and not a screening or deployment claim: the class names
are folder labels (no per-image diagnosis record exists on disk, and the
CDR mapping Non = CDR 0 / VeryMild = CDR 0.5 / Mild = CDR 1 / Moderate =
CDR 2 is **not verified from disk**), there are no subject IDs, no external
cohort, and the model outputs hard labels only with no calibrated
probabilities. Nothing in this report says anything about how the model would
do on new scans, new cohorts or new scanners.

The two pixel arms are statistically tied and are **co-selected as reference
arms**: the tuned RBF-SVM on PCA(100) of 32×32 pixels scores test accuracy
**0.9189** (95% bootstrap CI [0.8925, 0.9432]), macro-F1 **0.9370**
([0.9171, 0.9551]), CV accuracy 0.8945 ± 0.0207, CV macro-F1 0.9134 ± 0.0156;
the PCA(150) 64×64 arm scores 0.9229 ([0.8986, 0.9473]) / 0.9407
([0.9220, 0.9586]) on test and 0.9117 ± 0.0135 on CV. The paired test gap
(pixels64 − pixels32) is +0.0041, 95% CI [−0.0162, +0.0243] — it includes
zero, and 25,149 test images would be needed to separate the arms at 80%
power (McNemar p = 0.695). On the pre-stated seed-42 split the CV rule
selected pixels32; that selection does **not** replicate across split seeds
(pixels64 wins CV on 4 of 5 seeds; see §7). Hand-crafted features alone reach
only 0.7769 test accuracy — they add nothing over pixels (the combined arm
trails pixels32, 0.9108 vs 0.9189), so the handcrafted arm's contribution is
a negative result. The quality-gate verdict is **capacity-rich** (see §8):
the SVM memorises the training images (train accuracy 1.0000) while the four
stages overlap heavily and the rarest class has 64 images in total. There is
no measured classical ceiling here: 95% was not reached by this classical
pipeline on the staged split, but leakage-free stem-grouped re-splits reach
0.9331–0.9487 and published CNN work on this corpus reports 0.95–0.99.

## 3. Gap — a replication, not a first

This dataset's augmented folder is a trap. ModerateDemented grows from 64
original scans to 6,464 augmented files — a 101× inflation — so a notebook
that trains on the augmented folder is mostly learning its own augmentation
transforms, and its accuracy is weaker evidence as a disease result. The
second trap is the test mix: on the natural 50%-majority test mix the same
pipeline family scores 0.9313, but that number hides behind the easy
NonDemented majority (160 Non / 112 VeryMild / 45 Mild / 3 Moderate;
test n=320). The third trap is the filename stems: stems 27–32 appear in all
four classes, so they are not patient or scan IDs and cannot support a
**patient-level** split — and the data carries no patient IDs at all. (A
stem-grouped split is constructible — see §8 — but a stem-grouped split is
not a subject-level split.)

**What this notebook does, stated honestly:** it re-implements an
originals-only, balanced-test, CV-selected classical protocol as one
reproducible CPU-only notebook, and it measures the traps instead of assuming
them. Every element of that protocol is precedented on this exact corpus —
originals-only training and a leakage-aware protocol with explicit upper-bound
framing (Deenadayalan, Shantharajah & Ramu 2026, test accuracy 0.9594);
PCA(100) + SVM + 5-fold CV (Al-Hatab et al. 2026, winning model 0.9719);
leakage auditing of this exact Kaggle export (Santhoshkumar & Lanitha 2026).
This notebook scores **below** the published slice-level range (0.95–0.99)
and **above** the leakage-aware / subject-level range (0.59–0.85) — exactly
where an honest balanced-test protocol on an image-level split should land.
No "first", "novel" or "missing notebook" claim is made: the earlier
packaging claim (that bundling these elements in one notebook was itself a
contribution) is an **unverified packaging observation**, not a defensible
novelty claim — it cannot be checked against the Kaggle Code tab from the
record, and its load-bearing element (CV-based selection) does not replicate
across seeds (§7). Novelty class: **C — replication**.

**Stem linkage, measured.** 118 of the 493 test images (23.9%; same-class
114) share a filename stem with a train image. Stems are provably not patient
IDs, so this is not proven subject leakage — but if a stem indexes one source
volume, about 1 in 4 test images shares a source volume with training. The
measured consequence (Phase 6) is favourable and is reported in full in §8:
removing stem linkage does **not** deflate the headline — stem-grouped
leakage-free re-splits score higher (LF-B 0.9331, LF-A 0.9487), and
stem-linked test images score *lower* (0.8983, n=118) than stem-clean ones
(0.9253, n=375) on the staged split. The slice-level upper-bound caveat
stands, because no subject-level split is possible from disk.

## 4. What this notebook does

- **Originals-only training.** The augmented folder is counted and then set aside: 6,400 original scans are used, capped at 800 per class (all 64 Moderate scans kept), for a 2,464-image subsample. No augmented file enters training or testing. (The augmented folder also contains 195 exact-duplicate groups — 657 byte-identical files under different names — counted from disk; the folder is unused by this project.)
- **Balanced test set.** The test set is 160 NonDemented, 160 VeryMildDemented, 160 MildDemented and 13 ModerateDemented (493 images) — accuracy can no longer hide behind the easy majority class, so the number is smaller and means more.
- **Four arms, selected by CV — and co-selected as tied.** Hand-crafted (63 features after dedup), pixels32 (PCA 100 on 32×32 pixels, 89.14% variance), pixels64 (PCA 150 on 64×64 pixels, 84.98% variance) and combined (65 + PCA 100; see §7) are each tuned by 3-fold grid search and compared on 5-fold CV macro-F1. On the seed-42 split the CV rule selected pixels32 (0.9134) even though pixels64 wins on the single test split (0.9229 vs 0.9189) — and the CV selection is the pre-stated rule, correctly followed. But the two arms are statistically tied (paired CIs include 0) and the selection does not replicate across seeds, so **no "best model" claim is made**: pixels32 and pixels64 are reported jointly as co-selected reference arms.
- **A ventricle proxy — exploratory only.** The central dark fraction (`cen_dark50`, the dark share of the central 16×16 region) separates the stages in the expected direction (Non 0.205 vs Mild 0.303, Moderate 0.306, VeryMild 0.273), consistent with ventricular enlargement. This is an **exploratory observation, not a validated ventricle/biomarker measure**: there is no segmentation or anatomical validation, and the combined arm that contains it trails pixels32 alone. It is never cited as evidence the model learned anatomy.
- **Stem analysis.** Filename stems are checked across classes before any split is designed: stems 27–32 appear in all four classes, proving they are not patient IDs, so the honest split is a stratified image-level split and that limitation is stated. The notebook now also computes the stem-linkage magnitude from the actual split (118/493, 23.9%).

## 5. Methodology

1. **Locate** the local folders `OriginalDataset` and `AugmentedAlzheimerDataset` under `data/`; count both (originals 6,400; augmented 33,984).
2. **Check stems:** distinct filename stems per class (Non 2,567, VeryMild 1,799, Mild 724, Moderate 58) and stems shared across all four classes (27–32) — proving stems are not patient IDs.
3. **Subsample** originals only, capped at 800 per class (64 Moderate kept): 2,464 images, stratified 80/20 split with `random_state=42` — train 1,971, test 493 (160/160/160/13).
4. **Extract** per image: 65 hand-crafted features (DCT zigzag bands 17, LBP 10, intensity 9, radial rings 11, quadrants+symmetry 6, Sobel 4, mask 1, dark/bright+central 7) plus raw 32×32 and 64×64 pixel vectors. Cached to `features.csv` (2,464×65), `pixels.npy` (2,464×1,024), `pixels64.npy` (2,464×4,096) and `labels.npy`, and reloaded on later runs. **Dedup (Phase 12):** three of the 65 extracted features are the same feature — `raw_mean` is exactly `mean` and `dct_dc` is exactly 64×`mean` on all 2,464 rows — so the handcrafted SVM arm drops `raw_mean` and `dct_dc` and uses the remaining 63 features with `mean` kept. The combined, Random Forest and logistic-regression arms keep the staged 65-feature set (see §7 for the measured effect and why this is disclosed, not hidden).
5. **Explore:** feature distributions, label correlations, mean intensity / ring profile / central dark fraction by stage, intensity boxplot and radial ring profile.
6. **Build four arms:** hand-crafted (63 features), pixels32 (PCA 100), pixels64 (PCA 150), combined (65 + PCA 100). Each arm's RBF-SVM is tuned by 3-fold grid search over C (5, 10, 50) × gamma (scale, 0.01), scoring macro-F1. **The grid is a fixed 6-point grid, chosen a priori; no broader search was run**, and grid selection is seed-sensitive (C=5 vs 10, gamma=scale vs 0.01 across seeds) — the staged hyperparameters are a single-draw outcome, not tuned optima in any strong sense. The PCA component counts (100 for 32×32, 150 for 64×64) were also fixed a priori in the notebook code; whether PCA(100) on 64×64 pixels would change the tie was not tested.
7. **Compare** Random Forest and logistic regression on the hand-crafted arm for reference.
8. **Validate** each arm with 5-fold stratified cross-validation on the training images only, scoring accuracy and macro-F1; select by CV macro-F1. Per-fold scores and standard deviations are reported in §7 — the mean is never quoted without its SD.
9. **Evaluate** on the 493-image balanced test set: accuracy, macro precision/recall/F1, per-class recall, classification report and confusion matrix. All metrics are saved to `results_summary.csv`. Confidence intervals in §7/§8 come from the audit (bootstrap B=2,000, seed 42; Wilson intervals for per-class recall); the notebook itself prints point estimates only.

## 6. Dataset

The data are the Augmented Alzheimer MRI Dataset — brain MRI slices in four dementia stages, in `OriginalDataset` and `AugmentedAlzheimerDataset` folders. Kaggle slug: `uraninjo/augmented-alzheimer-mri-dataset` (dataset page: https://www.kaggle.com/datasets/uraninjo/augmented-alzheimer-mri-dataset; base dataset `tourist55/alzheimers-dataset-4-class-of-images`). **Licence, version and creation date are unknown from the files on disk** — no licence file, no licence field in any on-disk record, and no Kaggle page metadata was recorded. No licence is claimed here, and no publication reuse rights are asserted; the images are used for internal audit only and are **not** shipped in the repository. The corpus derives from OASIS-1 cross-sectional data per the published record, but whether the OASIS data-use terms travel with this Kaggle re-export is unknown from disk. The image files are **not** shipped in the repository; the figures in this report are the notebook's own plots.

| Item | Value |
|---|---|
| OriginalDataset images | 6,400 (Non 3,200, VeryMild 2,240, Mild 896, Moderate 64) |
| AugmentedAlzheimerDataset images | 33,984 (Non 9,600, VeryMild 8,960, Mild 8,960, Moderate 6,464) |
| Moderate inflation | 64 → 6,464 files (101×) |
| Original imbalance | Non : Moderate = 3,200 : 64 = 50:1 |
| Subsample used (originals only) | 2,464 (800 / 800 / 800 / 64) |
| Distinct filename stems | Non 2,567, VeryMild 1,799, Mild 724, Moderate 58 |
| Stems in all four classes | 27, 28, 29, 30, 31, 32 (not patient IDs) |
| Hand-crafted features | 65 extracted per image; 63 used by the handcrafted arm (see §5 step 4) |
| Pixel vectors | 32×32 (1,024) and 64×64 (4,096) |
| Feature cache | `features.csv` 2,464×65, `pixels.npy`, `pixels64.npy`, `labels.npy` |
| Train images | 1,971 |
| Test images | 493 (160 / 160 / 160 / 13) |
| Stem-linked test images | 118 / 493 (23.9%) share a filename stem with a train image |

Mean pixel intensity by stage: NonDemented 74.37 ± 6.66, VeryMildDemented 69.98 ± 7.53, MildDemented 67.54 ± 5.44, ModerateDemented 69.61 ± 5.24. Central-ring (ring_0) mean: Non 119.9, VeryMild 104.6, Mild 98.2, Moderate 98.0. Central dark fraction: Non 0.205, VeryMild 0.273, Mild 0.303, Moderate 0.306 (exploratory observation only — see §4).

![Sample images, 2 per stage](figures/sample-images.png)

![Target balance — subsample (800 / 800 / 800 / 64)](figures/target-balance.png)

![Correlation among key features](figures/correlation-heatmap.png)

![Mean intensity by stage and radial ring profile by stage](figures/intensity-boxplot-ring-profile.png)

## 7. Results

All numbers below come from the executed final notebook outputs and `results_summary.csv`, plus the audit's confidence intervals, multi-seed repeat, error analysis and calibration measurements (each labelled as such). Nothing is estimated or rounded beyond the four decimals shown.

### Model comparison (test set, n = 493)

| Model | Features | Train accuracy | CV accuracy | CV F1 (macro) | Test accuracy | F1 (macro) | Precision (macro) | Recall (macro) | Recall Non | Recall VeryMild | Recall Mild | Recall Moderate |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| SVM (RBF, tuned) - pixels32 | PCA(100) on 32×32 pixels | 1.0000 | 0.8945 | 0.9134 | 0.9189 | 0.9370 | 0.9371 | 0.9375 | 0.9000 | 0.8625 | 0.9875 | 1.0000 |
| SVM (RBF, tuned) - pixels64 | PCA(150) on 64×64 pixels | 1.0000 | 0.8925 | 0.9117 | 0.9229 | 0.9407 | 0.9411 | 0.9406 | 0.9062 | 0.8812 | 0.9750 | 1.0000 |
| SVM (RBF, tuned) - combined | 65 hand-crafted + PCA(100) | 1.0000 | 0.8782 | 0.9007 | 0.9108 | 0.9304 | 0.9310 | 0.9312 | 0.8938 | 0.8375 | 0.9938 | 1.0000 |
| SVM (RBF, tuned) - handcrafted | 63 hand-crafted features (mean kept) | 0.9995 | 0.7123 | 0.7580 | 0.7769 | 0.8259 | 0.8288 | 0.8281 | 0.7500 | 0.6625 | 0.9000 | 1.0000 |
| Random Forest | 65 hand-crafted features | 1.0000 | 0.6905 | 0.5981 | 0.7181 | 0.7579 | 0.7930 | 0.7475 | 0.7250 | 0.5125 | 0.9062 | 0.8462 |
| Logistic Regression | 65 hand-crafted features | 0.6149 | 0.5688 | 0.5365 | 0.5801 | 0.5340 | 0.5177 | 0.6589 | 0.7250 | 0.3375 | 0.6500 | 0.9231 |

**Co-selected reference arms (no "best model").** On the seed-42 split the
pre-stated CV rule selected pixels32 (CV macro-F1 0.9134 vs 0.9117 for
pixels64), and pixels64 scores higher on the single test split (0.9229
accuracy, 0.9407 F1) but was correctly not selected — the CV number decides
on that split. That is a procedural statement about one split, not a property
of the arms: the two arms are statistically tied (paired bootstrap 95% CI for
the test gap includes 0; see below) and are reported jointly as co-selected
reference arms.

SVM tuning (3-fold grid, macro-F1): handcrafted (63 features) C=50, gamma=scale, best CV F1 0.7188; pixels32 C=5, gamma=scale, 0.8782; pixels64 C=5, gamma=scale, 0.8813; combined C=10, gamma=scale, 0.8781. PCA variance explained: pixels32 0.8914, pixels64 0.8498, combined 0.8914.

**Confidence intervals (audit; bootstrap B=2,000, seed 42).** pixels32 test
accuracy 0.9189 [0.8925, 0.9432] (Wilson [0.8914, 0.9399]); macro-F1 0.9370
[0.9171, 0.9551]. pixels64 test accuracy 0.9229 [0.8986, 0.9473]; macro-F1
0.9407 [0.9220, 0.9586]. Paired difference pixels64 − pixels32: accuracy
+0.0041 [−0.0162, +0.0243]; macro-F1 +0.0037 [−0.0122, +0.0195] — both
include 0. Per-class recall, pixels32 (Wilson 95% CI): NonDemented 0.9000
[0.8437, 0.9375] (144/160); VeryMildDemented 0.8625 [0.8006, 0.9074]
(138/160); MildDemented 0.9875 [0.9556, 0.9966] (158/160);
ModerateDemented 1.0000 [0.7719, 1.0000] (13/13). The Moderate bootstrap CI
is degenerate [1.0000, 1.0000] (resampling 13/13 always returns 1.0000) and
is never quoted; the Wilson interval is the honest one.

**Per-fold CV (5-fold, training data only; means ± sample SD).**

| Model | CV acc folds | CV acc mean ± SD | CV F1 folds | CV F1 mean ± SD |
|---|---|---|---|---|
| pixels32 | 0.8709, 0.8832, 0.8858, 0.9137, 0.9188 | 0.8945 ± 0.0207 | 0.8996, 0.8975, 0.9113, 0.9331, 0.9252 | 0.9134 ± 0.0156 |
| pixels64 | 0.8658, 0.8934, 0.8807, 0.9112, 0.9112 | 0.8925 ± 0.0197 | 0.8954, 0.9058, 0.9074, 0.9306, 0.9193 | 0.9117 ± 0.0135 |
| combined | 0.8532, 0.8680, 0.8680, 0.9010, 0.9010 | 0.8782 ± 0.0217 | 0.8857, 0.8853, 0.8976, 0.9229, 0.9119 | 0.9007 ± 0.0165 |
| handcrafted (63) | 0.7038, 0.7056, 0.7056, 0.7107, 0.7360 | 0.7123 ± 0.0135 | 0.7590, 0.7603, 0.7607, 0.7362, 0.7738 | 0.7580 ± 0.0136 |
| Random Forest | 0.6759, 0.7132, 0.6574, 0.7005, 0.7056 | 0.6905 ± 0.0232 | 0.6111, 0.6189, 0.6567, 0.5282, 0.5755 | 0.5981 ± 0.0486 |
| Logistic Regression | 0.5494, 0.5457, 0.5406, 0.6371, 0.5711 | 0.5688 ± 0.0399 | 0.5402, 0.5111, 0.5236, 0.5837, 0.5238 | 0.5365 ± 0.0283 |

CV F1 t-intervals (df=4) overlap almost completely: pixels32 [0.8940,
0.9327] vs pixels64 [0.8949, 0.9285]. Fold-to-fold F1 spreads reach 0.036
(pixels32) and 0.129 (Random Forest). CV underestimates test here (CV acc
0.8945 vs test 0.9189), the opposite of the usual CV-optimism pattern — the
single test split happens to be easier than the average CV fold.

**Multi-seed repeat (audit; 5 seeds, pixels32 + pixels64, identical
protocol).** Test accuracy means 0.9229 ± 0.0100 (pixels32, range
0.9087–0.9351) vs 0.9225 ± 0.0162 (pixels64, range 0.9047–0.9432); test
macro-F1 means 0.9403 vs 0.9402. Test ranking: pixels64 wins 3, pixels32
wins 1, tie 1 (seed 7 flips, seed 123 ties exactly). CV ranking: pixels64
wins 4, pixels32 wins 1; mean CV F1 0.9121 ± 0.0092 vs 0.9185 ± 0.0077.
The headline 0.9189 is a single draw with seed-to-seed SD 0.0100 — the same
order as the bootstrap CI half-width — and it sits near the middle of its
own seed distribution (mean 0.9229), so it is not a lucky draw. But the
seed-42 CV margin (+0.0017) is a single-draw outcome: the selection rule
that produced "pixels32" picks pixels64 on 4 of 5 seeds.

| Seed | pixels32 test acc / F1 | pixels32 CV F1 | pixels64 test acc / F1 | pixels64 CV F1 |
|---|---|---|---|---|
| 42 (staged) | 0.9189 / 0.9370 | 0.9134 | 0.9229 / 0.9407 | 0.9117 |
| 1 | 0.9351 / 0.9498 | 0.8990 | 0.9432 / 0.9563 | 0.9102 |
| 7 | 0.9229 / 0.9405 | 0.9148 | 0.9047 / 0.9265 | 0.9271 |
| 123 | 0.9087 / 0.9294 | 0.9242 | 0.9087 / 0.9294 | 0.9254 |
| 2026 | 0.9290 / 0.9450 | 0.9089 | 0.9331 / 0.9483 | 0.9180 |

**The triple copy and the handcrafted arm (Phase 12 change, disclosed).**
The 65 extracted hand-crafted features contain three copies of one
direction: `raw_mean` is exactly `mean`, and `dct_dc` is exactly 64×`mean`,
on all 2,464 rows — after scaling, three identical columns. The staged
handcrafted number (0.7708 / 0.8210, grid C=50/γ=0.01, CV F1 0.7475) therefore
rested on triple-weighting one direction in an RBF kernel plus a grid flip,
and it is **not** carried forward as the handcrafted result. Dropping any
*one* copy moves the arm by −0.0467 (paired CI [−0.0771, −0.0162]) — a
weighting artefact of the two-copy intermediate state, not evidence the mean
direction matters at triple weight. Removing the duplication entirely costs
nothing: one surviving copy scores 0.7769 / 0.8259 (CV F1 0.7580, grid
C=50/γ=scale), zero copies 0.7748 / 0.8244. The final notebook therefore drops
`raw_mean` + `dct_dc`, keeps `mean` (63 features), and the table above reports
the re-verified 0.7769 / 0.8259 (re-verified in Phase 12 under the notebook's
exact protocol; per-class recalls 0.7500 / 0.6625 / 0.9000 / 1.0000;
confusion matrix [[120, 21, 19, 0], [27, 106, 27, 0], [4, 12, 144, 0],
[0, 0, 0, 13]]). The staged 0.7708 is not inflated relative to the clean
number — the clean number is slightly higher — but it was undisclosed in
construction, and it is replaced, not hidden. The combined arm keeps the
staged 65-feature set: dropping `raw_mean` from it gives identical
predictions (verified independently in the audit and again in Phase 12),
so the combined row (0.9108 / 0.9304) is unaffected by the dedup either way.
Random Forest and logistic regression also keep the staged 65-feature set;
their rows are unchanged.

**The handcrafted arm is a negative result.** 63 hand-crafted features reach
only 0.7769 while raw pixels reach 0.9189, and adding the features to pixels
*hurts* (combined 0.9108 < pixels32 0.9189). Hand-crafted features add
nothing here. Their EDA value (mean intensity, ring profile, `cen_dark50`
direction) survives as description; their modelling value does not.

**Baselines (audit — the notebook carried none).** Dummy most-frequent
0.3245 acc / 0.1225 F1; dummy stratified 0.3509 / 0.2882; single-feature
LogReg on `mean` 0.4320 / 0.3304, on `cen_dark50` 0.3773 / 0.2410; 8×8
downsampled-pixel SVM 0.8458 / 0.8797. The headline is not a majority-class
or single-feature artefact. No justified classical model is missing: kNN
(k=5) on the same PCA(100) features 0.8540 / 0.8790; linear LogReg 0.6329 /
0.6909 — both trail RBF-SVM clearly. Deep models are the known gap (CNNs
report 0.95–0.99 on this corpus) and are out of scope for this CPU-only
notebook.

**Resolution curve (audit; 16×16 arm new).** 8×8: 0.8458 / 0.8797 (CV F1
0.8490); 16×16: 0.8905 / 0.9150 (CV F1 0.8962); 32×32: 0.9189 / 0.9370;
64×64: 0.9229 / 0.9407. Pixels32 − pixels8x8 accuracy +0.0730, 95% CI
[0.0426, 0.1034]; vs 16×16 +0.0284 [0.0041, 0.0527]. The task is not mostly
solved at 8×8; 32×32 does real work; returns diminish after it (64×64 adds
+0.0041 — the tie). PCA(50) on pixels32 scores 0.8905 / 0.9146 and PCA(150)
0.9189 / 0.9371 with no CV gain, so PCA(100) is not cherry-picked.

### Classification report — SVM (RBF, tuned) - pixels32, test set (n = 493)

| Class | Precision | Recall | F1-score | Support |
|---|---|---|---|---|
| NonDemented | 0.9000 | 0.9000 | 0.9000 | 160 |
| VeryMildDemented | 0.9079 | 0.8625 | 0.8846 | 160 |
| MildDemented | 0.9405 | 0.9875 | 0.9634 | 160 |
| ModerateDemented | 1.0000 | 1.0000 | 1.0000 | 13 |
| **Accuracy** | | | **0.9189** | **493** |
| Macro avg | 0.9371 | 0.9375 | 0.9370 | 493 |
| Weighted avg | 0.9183 | 0.9189 | 0.9182 | 493 |

ModerateDemented recall 1.0000 (13/13) carries Wilson 95% CI [0.7719,
1.0000] wherever it appears — it is compatible with a true recall as low as
0.77, and P(13/13 | true recall 0.90) = 0.254. No Moderate-specific
conclusion is drawn anywhere in this report.

Confusion matrix (rows = true, columns = predicted): [[144, 12, 4, 0], [16, 138, 6, 0], [0, 2, 158, 0], [0, 0, 0, 13]]. The errors sit where the stages blur: NonDemented vs VeryMildDemented.

![Confusion matrix — SVM (RBF, tuned) - pixels32 (test set, n=493)](figures/confusion-matrix.png)

### Error analysis (audit; 40 test errors)

Non ↔ VeryMild is the weak spot: 28/40 errors (70.0%) — VeryMild →
Non 16, Non → VeryMild 12, VeryMild → Mild 6, Non → Mild 4, Mild →
VeryMild 2. No error touches Moderate in either direction, and no error
crosses more than one stage boundary except the 4 Non → Mild cases.
Per-class error rates (within class): Non 0.1000 (16/160), VeryMild 0.1375
(22/160), Mild 0.0125 (2/160), Moderate 0.0000 (0/13). Errors are not
concentrated on stem-linked images (12/118 = 10.17% vs 28/375 = 7.47%;
Fisher exact p = 0.339) — this corroborates §8 from the error side. Errors
are low-margin: correct predictions median decision margin 1.117 vs errors
1.025; 39/40 errors sit below the median-correct margin (Mann–Whitney U =
15,781, p = 3.59e-15). Two caveats: one correct prediction has a near-zero
margin (0.011 — a lucky guess, not a confident one) and one error has a
margin of 1.167 (above the correct median — a confident error). The margin
is therefore a useful triage signal but not a certifier.

### Feature correlations with the stage label (top 10 by |r|)

mask_frac −0.4606, dct_dc −0.3674, raw_mean −0.3674, mean −0.3674, q_tr −0.3576, q_bl −0.3562, q_br −0.3466, p75 −0.3465, ring_2 −0.3458, q_tl −0.3279. Mean intensity and the DCT DC coefficient are perfectly correlated with each other (r = 1.00) — and `raw_mean` is a third copy of the same feature (see the triple-copy note above); the three identical correlations are one feature counted three times, not three independent signals.

## 8. Validation

- **Scope boundary.** This is image-level classification of folder labels on a single-corpus split. It provides no evidence about patient-level staging, generalisation to new cohorts, or clinical utility. The four classes are folder labels, not verified diagnoses; the CDR mapping is not verified from disk; the task is one 2D slice → one label, a proxy task, not staging. There is no external cohort, no subject-level split, and no calibration (see below). No screening or deployment claim is made.
- **Cross-validation:** 5-fold stratified CV on the 1,971 training images. On the seed-42 split pixels32 leads on CV macro-F1 (0.9134 ± 0.0156) and CV accuracy (0.8945 ± 0.0207); its test accuracy (0.9189) and test macro-F1 (0.9370) sit above CV, with bootstrap 95% CIs [0.8925, 0.9432] and [0.9171, 0.9551] — the CIs, not the test-above-CV pattern, are what bound the "lucky split" question. The headline is a single draw (seed SD 0.0100 over 5 seeds; see §7).
- **Train/test gap:** co-selected arms train accuracy 1.0000 vs test 0.9189 (gap 0.0811). The SVM memorises the training images; the CV score, not the train score and not the single test split, is the estimate to quote for held-out images from this same corpus. It says nothing about new scans, cohorts or scanners.
- **Overfit / underfit verdict:** capacity-rich. 95% was not reached by this classical pipeline on the staged split (0.9189, 95% CI 0.8925–0.9432). The earlier "ceiling-limited" verdict and its sentence — "95% is not honestly reachable here … forcing 95% here would need leakage" — were false as written and are deleted: leakage-free stem-grouped re-splits reach 0.9331–0.9487 (below), and published CNN work on this corpus reports 0.95–0.99 (Deenadayalan 0.9594; Al-Hatab 0.9719). Two ceilings must be kept apart. The **slice-level** ceiling on this corpus is 0.95–0.99 (published CNNs). The **leakage-aware / subject-level** ceiling on this image family is 0.59–0.85 (Santhoshkumar & Lanitha 0.589–0.628; Chaudhari 0.741 subject-level; Bains & Bansal 0.854 deduped). This project's 0.9189 sits in the middle regime (balanced test, image-level split, leakage measured but not removed). **No classical ceiling is established**: this project's 0.9189 is a lower bound on what classical methods can reach on this corpus, not a ceiling.
- **Stem linkage and leakage-free re-splits (audit).** 118/493 test images (23.9%) share a filename stem with a train image. Two stem-grouped re-splits (0 shared stems) were built and the pixels32 arm refit under the notebook's exact protocol. Variant A (global GroupShuffleSplit by stem; train 2,074 / test 390): pixels32 0.9487 / F1 0.9589 (95% CI [0.9256, 0.9692]). Variant B (globally stem-grouped **and** balanced — same n=493 and class mix as the staged test): pixels32 **0.9331** / F1 0.9482 (95% CI [0.9087, 0.9554]), +0.0142 over the staged headline on the identical test mix. On the staged split itself, stem-linked test images score lower (0.8983, n=118) than stem-clean ones (0.9253, n=375). **The headline does not deflate when stem linkage is removed — it rises.** Two caveats: the LF test sets are different draws, so the deltas conflate leakage removal with test-set variation (the +0.0142 sits inside the bootstrap CIs — the honest statement is "no measured deflation", not "leakage-free is better"); and stem grouping is a proxy for subject separation, not proof of it — stems are provably not patient IDs, so the slice-level upper-bound caveat stands because subject IDs do not exist.

![Leakage-free re-splits and the pixels32/pixels64 tie](figures/leakagefree-tie.png)

- **Perceptual-hash cross-check (audit, Phase 12).** A local perceptual-hash audit of the 2,464-image subsample was attempted at two resolutions, with the decision rule stated before running (the staged headline stays the headline whatever the check finds). It is uninformative on this corpus: with 64-bit average-hash, 491/493 test images have an exact-hash (Hamming distance 0) twin in training and the median minimum distance is 0; with 64-bit difference-hash, 314/493 at distance 0. With a finer 256-bit (16×16) average-hash, the median minimum Hamming distance to a train image is 2 bits (mean 2.14, max 10), 449/493 test images lie within 4 bits and all 493 within 16 bits. The hashes saturate because downsampled grayscale slices of the same anatomy are near-identical — the instrument cannot separate near-duplicates from ordinary slices, so no hash-grouped re-split is constructible from it (any threshold either includes nearly all test images or an arbitrary subset). Exact-md5 duplicates across the split: 0. The Santhoshkumar manifests remain the proper hash-based instrument (open item O4); the stem-grouped re-splits above remain the operative leakage check.
- **Santhoshkumar & Lanitha 2026 bounds, not contradicts.** Their leakage-free accuracy of 0.589–0.628 on the full KAAD export (including the augmented folder) differs from this project on four axes at once — perceptual-hash near-duplicates vs filename stems; full export vs originals only; weaker models (naive 0.680) vs this pipeline; a different test mix — so no direct contradiction is possible. What it bounds is the claim space: on this image family, a hash-deduplicated, leakage-free evaluation of the full export lands at 0.59–0.63, and subject-level evaluation at 0.59–0.85. The two leakage estimates agree strikingly on magnitude (~1 in 4 test images has a near-twin in training by both measures).
- **Moderate class.** 13/13 correct, Wilson 95% CI [0.7719, 1.0000]. If the corpus is 200 patients × 32 slices (Zolfaghari et al. 2025), the 64 Moderate images come from ~2 subjects, and the 13-image test set from at most 1–2 subjects — **NOT VERIFIED from disk** (no subject metadata exists to check); it is an inference from the published description of the same corpus, flagged as such. Power: the smallest Moderate test n with a Wilson lower bound ≥ 0.95 (all correct) is 73; n=139 for a ±0.05 margin on a recall of 0.90. The corpus has 64 Moderate images total, so no in-corpus test set can ever settle the Moderate recall question.
- **Calibration (audit).** The staged model outputs hard labels only, with no calibrated probabilities. Post-hoc Platt scaling (sigmoid, cv=3) is systematically **underconfident** in every confidence bin: ECE 0.1193, Brier 0.1785, log-loss 0.3648; e.g. the [0.5, 0.6) bin has mean confidence 0.569 but observed accuracy 0.882; calibrated accuracy is unchanged at 0.9189. No probability-based use — thresholding, triage by confidence, screening — is supportable, and the Platt diagnostic is a limitation, not a fix (it was fitted on training folds of a model that memorises its training set). The decision-function margin must not be presented as a certifier (see §7 error analysis).
- **Probability-verification record (audit, Phases 9+10; overturn note ON-3).** `phase5_6_probs.npz` was recomputed against `phase5_6_results.json` before reuse. The machine record (`phase9_10_results.json`, `probs_npz_verification`) gives max |Δ| = 0.0 over accuracy + macro-F1 across all 9 stored prediction arrays, every per-array delta 0.0, all 9 confusion matrices matching exactly, and the test-index md5 (`4106d843e8d9cc1f77932f2449e861ad`) matching Phase 5/6 — that is the value the paper follows. The Phase 9+10 record text states 4.95e-07 for the same check; the figure is recorded here, not dropped, and cannot be adjudicated from the record (possibly a probability-array delta misdescribed as an accuracy/F1 delta). Either value is effectively exact reproduction; no conclusion changes.
- **Absences recorded, not filled (overturn note ON-4).** No calibrated-model slope/intercept pair exists anywhere in the Phase 5–10 record — the Platt diagnostic reports Brier (0.1785), log-loss (0.3648), ECE (0.1193) and per-bin reliability only — and no subgroup average-precision value exists anywhere: average precision was never computed for this project and no age/sex covariates exist on disk (per-class recall is the only subgroup-adjacent measure; the CLAIM tally records subgroup analysis as PARTIAL for this reason — item numbers themselves remain unverified, O9-3). The Project 11 ON-1/ON-2 failure modes therefore have no counterpart here, and no value of either kind is stated in this report or in the paper.
- **Power / sample size (audit).** McNemar pixels32 vs pixels64: discordants 14 vs 12, χ² = 0.154, p = 0.695; n = 25,149 test images needed to distinguish 0.9189 from 0.9229 at 80% power (paired). Headline CI width 0.0507; halving it needs ~1,972 test images.
- **Scale note (from the notebook):** on the same kind of small CPU pipeline, an earlier verified run on a 50% originals subsample reached 0.9313 test accuracy — but on an easy test mix (test n=320: 160 Non / 112 VeryMild / 45 Mild / 3 Moderate). On this balanced test (160 per class) the same pipeline family scores lower, because accuracy can no longer hide behind the easy majority class. That is the point of the balanced test: the number is smaller and means more.
- **Data quality:** 0 missing values, 0 non-finite values, 0 duplicate feature rows in the 2,464-row feature table.
- **Reporting checklists.** A CLAIM assessment (Mongan et al. 2020) was applied post-hoc in the audit: MET 5 / PARTIAL 19 / NOT MET 12 / NOT ASSESSED 4 / N/A 2 of 42 — methods reported well, evaluation reporting thin (no CIs, no failure analysis, no explainability, no prior-work comparison, no ethics/data-use statement in the staged report; this corrected report closes the CI, failure-analysis and prior-work gaps). **The item titles/numbering behind that tally have not been verified against the published CLAIM checklist**, so no CLAIM item numbers are cited here; the full item-by-item table belongs to the final research report (Phase 22) after that verification. TRIPOD+AI applies in principle; its distinct gaps are external validation (absent), calibration (absent; hard labels only) and outcome definition (a folder label with no timing, no follow-up, no adjudication).

## 9. Final prediction demo

The last notebook cell runs the selected arm (SVM - pixels32, co-selected with pixels64) live on the first 3 test rows, showing each scan with its prediction:

| Test row | File | Predicted | True | Verdict |
|---|---|---|---|---|
| 0 | mildDem532.jpg | MildDemented | MildDemented | CORRECT |
| 1 | 30 (12).jpg | MildDemented | MildDemented | CORRECT |
| 2 | 28 (18).jpg | NonDemented | NonDemented | CORRECT |

**Correct: 3 / 3.** This is a demo on the first 3 test rows (a convenience sample), not validation.

![Final prediction demo — first 3 test images](figures/demo-images.png)

## 10. Future plan

1. **Patient-level split:** obtain subject IDs and re-split by patient — the single most important validation this dataset currently cannot support (no subject IDs exist on disk, so this cannot be done from the current corpus).
2. **More Moderate images:** 64 Moderate scans in total is the binding limit; 13 test images cannot support a tight recall estimate (n=73 needed for a Wilson lower bound ≥ 0.95; unreachable in-corpus). A Moderate claim needs a different dataset.
3. **Fine-tuned CNN:** compare the PCA-pixel SVM against a convolutional model on raw slices, keeping the same balanced test so the comparison is fair.
4. **Augmentation done honestly:** test augmentation of the training images only (never the test set, never the augmented folder as a data source) and measure CV macro-F1.
5. **Feature pruning:** the hand-crafted features that add nothing to the combined arm have been pruned in the handcrafted arm (`raw_mean` and `dct_dc` dropped; combined 0.9108 trails pixels32 0.9189 on test accuracy). The combined arm's 65-feature set is retained and disclosed (see §7).
6. **Calibration:** the model outputs hard labels only; no probability-based use (thresholding, triage, screening) is supportable without a proper calibration study on held-out data — post-hoc Platt probabilities are systematically underconfident (ECE 0.119).
7. **External validation:** validate on an independent cohort before any clinical-adjacent claim (the literature shows the cost: Islam et al. 2026 drop from 0.945 internal to 0.616 external on this image family).
8. **Reporting and data use:** verify the CLAIM item numbering against Mongan et al. 2020 before citing it; establish the dataset licence and OASIS data-use terms before any publication-facing reuse claim.

## 11. References

- Augmented Alzheimer MRI Dataset — brain MRI slices in four dementia stages, `OriginalDataset` (6,400 images) and `AugmentedAlzheimerDataset` (33,984 images). Kaggle slug `uraninjo/augmented-alzheimer-mri-dataset`; https://www.kaggle.com/datasets/uraninjo/augmented-alzheimer-mri-dataset (base dataset `tourist55/alzheimers-dataset-4-class-of-images`). Licence, version and creation date unknown from the files on disk; images not shipped in this repository.
- Santhoshkumar, V. & Lanitha, B. (2026). Patient-level and duplicate-image data leakage inflate reported accuracy in OASIS and KAAD MRI benchmarks. *Sci. Rep.* DOI 10.1038/s41598-026-77108-1.
- Deenadayalan, T., Shantharajah, S. P. & Ramu, S. P. (2026). A hybrid CNN–BiLSTM network with additive attention for automated four-stage classification of Alzheimer's disease from brain MRI. *Front. Artif. Intell.* DOI 10.3389/frai.2026.1948601.
- Al-Hatab, M. M. M., Al-Mallah, R. H. A., Qasim, M. A., Mohammed, M. F., Rassem, T. H. & Ahmed, A. A. (2026). PCA-Enhanced Deep Features for Alzheimer's Disease Stage Classification with EFMM. *Diagnostics* 16:2428. DOI 10.3390/diagnostics16152428.
- Islam, K., Hossen, B., Manjar, M. T. A. & Sultana, S. (2026). ConvNeXt-KAN: a Kolmogorov-Arnold Network head for robust multi-class staging of Alzheimer's disease from brain MRI. *Front. Artif. Intell.* 9:1903281. DOI 10.3389/frai.2026.1903281.
- Zolfaghari, S., Joudaki, A. & Sarbaz, Y. (2025). A hybrid learning approach for MRI-based detection of Alzheimer's disease stages using dual CNNs and ensemble classifier. *Sci. Rep.* 15:25342. DOI 10.1038/s41598-025-11743-y.
- Wen, J. et al. (2020). Convolutional neural networks for classification of Alzheimer's disease: overview and reproducible evaluation. *Med. Image Anal.* 101694. arXiv:1904.07773.
- Yagis, E. et al. (2021). Effect of data leakage in brain MRI classification using 2D convolutional neural networks. *Sci. Rep.* 11:22544. DOI 10.1038/s41598-021-01681-w.
- Bains, H. & Bansal, K. (2026). Explainable deep transfer learning for multistage Alzheimer's disease classification from brain MRI. *Nat. Resour. Hum. Health* 6(23s):01–26. (Abstract level only.)
- Chaudhari, M. M., Agrawal, D. M. & G, D. G. S. (2026). Machine learning for Alzheimer's disease prediction: a critical survey and leakage-aware comparative study on tabular clinical and MRI datasets. *Acta Innovations*. DOI 10.62441/actainnovations.vi.2024. (Abstract level only.)
- Qasim, M. A., Al-Hatab, M. M. M. & Albak, L. H. (2026). Deep feature-based multi-class Alzheimer's disease classification with statistical performance evaluation. *Int. J. Artif. Intell.* 15(1):695–706. DOI 10.11591/ijai.v15.i1.pp695-706. (Record level only.)
- Butt, N. A. et al. (2026). Subject-wise validation for trustworthy AI: an explainable transfer learning framework for Alzheimer's disease classification. *Front. Neurosci.* DOI 10.3389/fnins.2026.1970598. (Abstract via secondary summary.)
- Qabajeh, I. et al. (2026). Systematic survey of 62 ML/DL Alzheimer's studies, 2017–2026. *Discover Computing*. (Via summary; full citation details unverified.)
- Murugan, S. et al. (2021). DEMNET: four-class staging with SMOTE-based balancing. (As tabulated in Deenadayalan et al. 2026, Table 1; primary not read.)
- Yedavalli, R. & Bair, A. (2024). Deep learning-based classification of Alzheimer's stages: a multiclass approach using MRI data. *J. High Sch. Sci.* 8(4). (Snippet level only.)
- Mongan, J., Moy, L. & Kahn, C. E. (2020). Checklist for Artificial Intelligence in Medical Imaging (CLAIM). *Radiology: Artificial Intelligence* 2(2):e200039. (Cited for the reporting checklist; item numbering not yet verified against the published checklist — see §8.)
- Scikit-learn — SVC with grid search, StandardScaler, PCA, StratifiedKFold cross-validation, classification metrics.
- Scikit-image, SciPy — LBP, Sobel, Otsu thresholding, DCT feature extraction.
- NumPy / pandas / Matplotlib / Seaborn — numerical work, data handling and figures.

## 12. Reproducibility

- **Notebook:** `13-final.ipynb` — 32 code cells, 0 markdown cells, 0 comments, 0 docstrings, all executed with stored outputs (execution counts 1–32, 0 errors). Run top to bottom; it regenerates `results_summary.csv`.
- **Files needed:** the image folders under `data/` (`OriginalDataset` + `AugmentedAlzheimerDataset`) — **not shipped in the repository**; place them under `data/` next to the notebook to rerun the image-loading cells. The cached feature files in the working folder (`features.csv` 2,464×65, `pixels.npy`, `pixels64.npy`, `labels.npy`) are loaded directly when present and match the subsample.
- **Environment:** Python 3.12.3; NumPy, pandas, Matplotlib, Seaborn, Pillow, scikit-image, SciPy, scikit-learn. Random seeds are fixed (`random_state=42`) for the subsample, the split, PCA, the SVM grid and the CV folds, so a rerun gives the same numbers.
- **Split rule (exact):** originals only, capped at 800 per class (64 Moderate), stratified 80/20 split, `random_state=42`. Train 1,971 images, test 493 images (160 / 160 / 160 / 13).
- **Expected outputs:** co-selected arms SVM (RBF, tuned) - pixels32 test accuracy 0.9189, macro-F1 0.9370, CV accuracy 0.8945, CV macro-F1 0.9134, and SVM (RBF, tuned) - pixels64 test accuracy 0.9229, macro-F1 0.9407, CV accuracy 0.8925, CV macro-F1 0.9117; handcrafted arm (63 features) test accuracy 0.7769, macro-F1 0.8259; quality-gate verdict `capacity-rich`; final demo 3/3 CORRECT.
- **Figures:** all figures in `figures/` are the notebook's own stored plot outputs at 300 dpi, extracted unchanged, plus the audit's leakage-free/tie figure (`leakagefree-tie.png`, built from the verified Phase 5+6 record).
- **Strongest claim (the paper in one sentence):** a fully reproduced, leakage-checked classical baseline (PCA + tuned RBF-SVM) on the 6,400-image Kaggle 4-class corpus: test accuracy 0.9189 (95% CI 0.8925–0.9432), macro-F1 0.9370 (0.9171–0.9551) on a balanced image-level test, with the 32×32 and 64×64 arms statistically tied and co-selected; stem-grouped leakage-free re-splits score higher (0.9331–0.9487), so the headline is not inflated by stem linkage as measured — while subject-level generalisation remains unmeasured because no subject IDs exist.
