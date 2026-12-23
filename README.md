# ECG beat classification (N / S / V) on the VitalDB Arrhythmia Database

Beat-level classification of intraoperative ECG into normal (N), supraventricular ectopic (S)
and ventricular ectopic (V) beats, with patient-wise cross-validation and feature ablations.
A learning project built with numpy, pandas and scikit-learn.

## Data
- [VitalDB Arrhythmia Database](https://physionet.org/content/vitaldb-arrhythmia/1.0.0/)
  (PhysioNet, CC BY 4.0): 482 surgical patients, lead II ECG at 500 Hz, beat and rhythm labels
  validated by anesthesiologists. Waveforms are downloaded with the `vitaldb` package using the
  case IDs in the annotation files. The raw data is not included in this repo.
- This project uses a sample of **120 patients, 159,097 beats**:
  N 103,481 (66.0%), S 49,967 (31.9%), V 3,324 (2.1%). V beats come from 60 patients, and
  8 patients hold about 60% of them.
- Each beat is a 0.6 s window (300 samples) around the annotated R-peak, z-scored per window.
  Beats are skipped for bad signal quality, missing labels, missing neighbors, NaNs, or windows
  running off the recording. The rare U class is dropped.

## Method
- **Features.** Baseline (4): previous RR interval, next RR interval, beat width, pre-peak mean.
  Engineered (4 more):
  - `std5`: rolling std of the last 5 RR gaps (rhythm irregularity)
  - `rr_rel`: RR gap relative to the local median gap (removes heart rate)
  - `rr_ratio`: previous gap / next gap
  - `amp_rel`: raw beat height divided by that patient's median beat height (z-scoring removes
    absolute height, which separates V beats)
- **Validation.** `StratifiedGroupKFold` with 5 folds, grouped by patient, so no patient appears
  in both train and test.
- **Metric.** Macro-F1. Accuracy is misleading here: always predicting N gives about 66% of
  beats correct but a macro-F1 of only 0.26.
- **Model.** `StandardScaler` + `LogisticRegression`.

## Results (5-fold patient-wise CV, macro-F1)

| Features     | Mean  | Per-fold range |
|--------------|-------|----------------|
| Always-N     | 0.263 | n/a            |
| 4 features   | 0.563 | 0.47 to 0.64   |
| 8 features   | 0.731 | 0.62 to 0.81   |

Per-fold scores are in [`results/ecg_4_vs_8_per_fold.csv`](results/ecg_4_vs_8_per_fold.csv).

- The 8-feature model beat the 4-feature model on **all five folds** (gain +0.012 to +0.345,
  mean +0.168).
- The size of the gain varied a lot between folds. I haven't determined why.
- In an earlier exploratory run (before `amp_rel` was added), `std5` gave the largest gain of
  the single added features, while `rr_rel` and `rr_ratio` did not help a linear model.
- With `amp_rel` included, a grid search preferred `class_weight=None` over `'balanced'`
  (inner-CV macro-F1 0.744 vs 0.708 on one train split); custom class weights tied with None.
- The main remaining error is N vs S confusion: on one held-out fold, about 6,900 of 31,028
  beats were N/S mix-ups.

## Limitations
- 118 of 482 patients; only about 20 labeled minutes per patient; a single ECG lead.
- V beats are concentrated in a few patients, so V results vary by fold.
- `amp_rel` normalizes by each patient's whole-recording median, which a real-time system would
  not have, and which would be wrong for a patient who is mostly V.
- Hyperparameters were chosen with cross-validation; there is no final untouched test set.
- Per-class results across all five folds and the cause of the fold-to-fold variation are not
  yet analyzed.

## Next steps
Tree-based model (HistGradientBoosting) on the same features, window-size variants for `std5`,
a run on all 482 patients, then a CNN on the waveform plus RR inputs.

## Reproducing
`pip install -r requirements.txt`, then run `notebooks/ecg_beat_classification.ipynb` top to
bottom (it downloads waveforms from VitalDB and takes a while).

## Citation
Eun D, Shim K, Lee H, Lim Y, Lim H, Lee H, Lee H-C. VitalDB Arrhythmia Database (v1.0.0).
PhysioNet. https://doi.org/10.13026/axd6-wm13
