# ECG beat classification (N / S / V) on the VitalDB Arrhythmia Database

**Result so far:** in patient-wise 5-fold cross-validation on 240 patients (310,181 beats), gradient-boosted trees on rhythm-timing, amplitude and waveform features reach **0.916 macro-F1**. Logistic regression on the same features reaches 0.851, and always predicting the majority class reaches 0.271. These are development results. A set of 120 held-out test patients is fixed but **has not been scored yet**; the final numbers will replace these once all models are done.

This is a learning project: one dataset, one ECG lead, and development results only.

## What this project does

It classifies single heartbeats from intraoperative ECG into three types:

| Label | Meaning |
|---|---|
| N | Normal |
| S | Supraventricular ectopic |
| V | Ventricular ectopic |

Beats labeled U (unclassifiable), beats with a missing label, and the 7 beats labeled P (undocumented) are dropped.

## Data

[VitalDB Arrhythmia Database](https://doi.org/10.13026/axd6-wm13) on PhysioNet (v1.0.0, CC BY 4.0): 482 surgical patients with anesthesiologist-validated beat and rhythm labels. The signal is lead II at 500 Hz.

Development set: 240 patients, 310,181 beats after cleaning.

| Class | Beats | Share |
|---|---|---|
| N | 212,386 | 68.5% |
| S | 88,726 | 28.6% |
| V | 9,069 | 2.9% |

The data is not in this repository. The notebook downloads the annotation files from PhysioNet and each patient's waveform with the `vitaldb` package.

## How it is evaluated

- **Held-out test patients.** All 482 patients are shuffled once with a fixed seed. The first 360 form a development pool (240 are used so far; `N_DEV` in the notebook sets this). 120 of the 122 patients outside the pool are the test patients; their IDs are in `test_patients.csv`. They are never loaded during development and will be scored once, after all models are final.
- **Cross-validation.** `StratifiedGroupKFold` with 5 folds, split by patient, so no patient appears in both the training and validation part of a fold. Every model uses the same folds.
- **Metric.** Macro-F1, because N is much more common than V and accuracy would hide poor V performance.
- **Caveat.** I chose features and settings while looking at these same folds, and I looked at errors on development folds to guess at features. The cross-validated scores are therefore somewhat optimistic. The held-out test patients are there to give the unbiased number.

## Method

- **Windows:** 0.6 s (300 samples) centered on each annotated beat, z-scored per window.
- **Skipped beats:** too close to the recording edges, flagged as bad signal quality, missing label, missing neighbouring beat, or missing values in the window.
- **RR gaps:** computed from the full annotation table before any beat is skipped.
- **Models:** logistic regression (`StandardScaler`, plus a median imputer when `shape_change` is present), `HistGradientBoostingClassifier` (`max_leaf_nodes=15`, `min_samples_leaf=200`, `class_weight='balanced'`, other settings at scikit-learn defaults), and a random forest (100 trees, each tree on 30% of the beats, `min_samples_leaf=5`, `class_weight='balanced_subsample'`; faster settings, chosen for run time).

### Features

| Feature | What it is |
|---|---|
| `rrp_clean`, `rrn_clean` | Seconds since the previous beat / until the next beat |
| `rr_ratio` | Previous gap divided by next gap |
| `rr_rel` | Previous gap divided by the median of the surrounding 11 gaps (about 1 is normal; below 1 means the beat came early) |
| `std5` | Standard deviation of the previous 5 gaps (rhythm irregularity) |
| `amp_rel` | Raw peak-to-peak beat height (before z-scoring) divided by that patient's median beat height |
| `width` | Number of samples in the z-scored window where the signal is at least half of the window's peak |
| `pre` | Mean of samples 50 to 99 of the z-scored window (just before the spike) |
| `shape_change` | Root-mean-square difference between this beat's window and the previous beat's window (missing for each patient's first beat) |
| `w0` to `w29` | The window averaged in blocks of 10 samples, a coarse picture of the waveform (`w4` to `w10` roughly covers the P-wave region) |

"8 features" below means `rrp_clean`, `rrn_clean`, `rr_ratio`, `rr_rel`, `std5`, `amp_rel`, `width` and `pre`. "39 features" adds `shape_change` and `w0` to `w29`.

## Results (development cross-validation)

Macro-F1, mean ± standard deviation over the 5 folds.

| Model | Features | Macro-F1 |
|---|---|---|
| Always predict N | none | 0.271 ± 0.010 |
| Logistic regression (balanced) | 8 | 0.741 ± 0.028 |
| Logistic regression (balanced) | 39 | 0.851 ± 0.018 |
| Random forest | 39 | 0.906 ± 0.033 |
| HistGradientBoosting (balanced) | 8 | 0.841 ± 0.031 |
| HistGradientBoosting (balanced) | 39 | **0.916 ± 0.030** |
| 1-D CNN | waveform + timing features | in progress |
| Held-out test patients | final models | not yet scored |

Per fold, 39 features:

| Fold | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Logistic regression | 0.844 | 0.847 | 0.822 | 0.871 | 0.869 |
| Random forest | 0.914 | 0.888 | 0.858 | 0.912 | 0.959 |
| HistGradientBoosting | 0.916 | 0.938 | 0.864 | 0.913 | 0.951 |

HistGradientBoosting, 39 features, out-of-fold predictions (every beat is predicted by a model that never saw its patient):

| Class | Precision | Recall | F1 | Beats |
|---|---|---|---|---|
| N | 0.978 | 0.948 | 0.963 | 212,386 |
| S | 0.878 | 0.931 | 0.904 | 88,726 |
| V | 0.828 | 0.943 | 0.882 | 9,069 |

Overall accuracy 0.943. Macro-averaged precision 0.895, recall 0.940, F1 0.916.

### What the experiments showed

- **Timing and amplitude features matter most for the linear model.** Going from 4 to 8 features raised logistic regression from 0.553 to 0.710 with no class weights and from 0.615 to 0.741 with `class_weight='balanced'`. The gain was positive on all 5 folds in both settings (`results/` has the per-fold numbers).
- **Boosted trees beat logistic regression on the same features.** With 8 features, about 0.84 vs 0.74 (both balanced). With 39 features, 0.916 vs 0.851, and the trees were ahead on every fold.
- **Representing the waveform helped more than any single feature.** For HistGradientBoosting, adding `shape_change` gave +0.014 (better on 4 of 5 folds), adding the 30 waveform columns gave +0.059 (5 of 5), and adding both gave +0.075 (5 of 5), from 0.841 to 0.916.
- **Random forest and gradient boosting are a tie.** The 0.010 gap is well inside the fold-to-fold spread of about 0.03, and the forest was ahead on one fold. Two different tree ensembles landing near 0.91 suggests the features, not the algorithm, set the ceiling.
- **Tree settings barely matter.** Across the grids I ran, every setting landed within about 0.03 of the others, so I kept the simpler one.
- **Feature ablation, 8 features (drop one at a time):** removing `amp_rel` cost 0.068 macro-F1, `width` 0.033 and `pre` 0.015; every other feature cost 0.010 or less.
- **Grouped permutation importance, one fold, 39 features** (drop in macro-F1 when a group of columns is shuffled together; baseline 0.916): timing features 0.187, centre of the waveform 0.158, P-wave region 0.048, `amp_rel` 0.011, start of window 0.008, T-wave region 0.003, `width` and `pre` −0.007, `shape_change` −0.010. Near-zero or negative means the group adds nothing the other columns do not already supply, so `width`, `pre` and `shape_change` look redundant once the waveform columns are present. This is one fold and not an ablation; I have not yet retrained without them to confirm.

## Limitations

- **Development results only.** The scores above come from cross-validation on the same folds I used to choose features and settings. See "How it is evaluated".
- **Part of the data is used.** 240 of 482 patients are used for development, 120 are held out for testing, and the other 122 are unused so far.
- **Some labels follow the rhythm, not the single beat.** `rhythm_label` is the label of the whole segment a beat falls in. Patient 4127 is labeled Sinus Node Dysfunction for 772 beats (and N for 286), and its S and N beats cannot be separated from single-beat features. In an earlier fold-level error analysis (not saved in the notebook) this one patient accounted for roughly a fifth of S-called-N errors. I kept it in rather than tuning features around it.
- **Errors are concentrated in a few patients.** With the 8 timing and amplitude features, V detection was weak in patients 2428 (54% of 1,041 V beats found) and 1626 (42% of 329). I have not rechecked per-patient results after adding the waveform columns.
- **Not usable in real time as written.** `rrn_clean`, `rr_ratio` and `rr_rel` need the next beat, `rr_rel` uses a centered window, and `amp_rel` divides by the patient's median over the whole recording (and breaks for patients whose beats are mostly V). `std5` and `shape_change` use past beats only.
- **One lead, one kind of patient.** Lead II from surgical patients; the results may not transfer to other leads, wearable or ambulatory ECG, or other patient groups.

## Next steps

- 1-D CNN on the raw 300-sample window, with the timing and amplitude features (`rrp_clean`, `rrn_clean`, `rr_ratio`, `rr_rel`, `std5`, `amp_rel`) in a second branch, compared with HistGradientBoosting on the same folds.
- Retrain without `width`, `pre` and `shape_change` to check whether they are redundant.
- Score the 120 held-out test patients once, with the final models, and replace the development numbers above.
- Optionally use the full 360-patient development pool (`N_DEV = 360`), and replace the whole-recording median in `amp_rel` with a causal rolling median.

## Reproducing

1. Open `notebooks/ecg_beat_classification.ipynb` in Google Colab (File, Open notebook, GitHub tab, or upload it).
2. Run the cells in order. The first cells install `vitaldb` and download the annotation files from PhysioNet. Building the dataset downloads one waveform per patient and is the slow step; the random forest is the slowest model cell.
3. The notebook writes `test_patients.csv`, two CSVs in `results/`, and a feature cache `feats_240.csv` (ignored by git). The numbers in this README are for `N_DEV = 240`.

For a local run: `pip install -r requirements.txt`, download the annotation files, and set `DATA` in the notebook to that folder.

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── test_patients.csv                 # IDs of the 120 held-out test patients
├── notebooks/
│   └── ecg_beat_classification.ipynb
└── results/
    ├── ecg_4_vs_8_per_fold.csv
    └── ecg_4_vs_8_by_class_weight.csv
```

## Data citation

Eun D, Shim K, Lee H, et al. *VitalDB Arrhythmia Database: An Anesthesiologist-Validated Large-Scale Intraoperative Arrhythmia Dataset with Beat and Rhythm Labels* (version 1.0.0). PhysioNet. https://doi.org/10.13026/axd6-wm13. Licensed CC BY 4.0.
