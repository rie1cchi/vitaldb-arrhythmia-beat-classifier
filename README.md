# ECG beat classification on the VitalDB Arrhythmia Database

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/<USER>/ecg-beat-classification/blob/main/notebooks/ecg_beat_classification.ipynb)

**Result:** on 240 patients, with patient-separated 5-fold cross-validation, adding four rhythm-timing and beat-amplitude features raised a class-balanced logistic regression's macro-F1 from **0.61 to 0.75**. The gain appeared on every fold. Always predicting the majority class (N) scores 0.271 (± 0.013 across folds).

This is a learning project. It uses a sample of the dataset, one model family so far, and no untouched test set (see Limitations).

## What this project does

It classifies single heartbeats from intraoperative ECG into three types:

| Label | Meaning |
|---|---|
| N | Normal |
| S | Supraventricular |
| V | Ventricular |

Beats labeled U (unclassifiable) are dropped.

## Data

[VitalDB Arrhythmia Database](https://doi.org/10.13026/axd6-wm13) on PhysioNet (v1.0.0, CC BY 4.0): 482 surgical patients, beat and rhythm labels checked by anesthesiologists. I used a random sample of 240 patients (310,638 beats after cleaning: N 212,724 (68%), S 88,841 (29%), V 9,073 (3%)). Lead II at 500 Hz.

The data is not in this repository. The notebook reads the annotation files from a local folder and downloads waveforms with the `vitaldb` package.

## Method

- **Windows:** 0.6 s (300 samples) centered on each annotated beat, z-scored per window.
- **Skipped beats:** too close to the recording edges, flagged as bad signal, missing label, or missing neighboring beats.
- **RR gaps:** computed from the full annotation table before any beat is skipped.
- **Splitting:** `StratifiedGroupKFold` with 5 folds, split by patient, so no patient appears in both training and test data.
- **Metric:** macro-F1, because N is much more common than V and accuracy would hide poor V performance.
- **Model:** `StandardScaler` + `LogisticRegression`, compared with and without `class_weight='balanced'`.

### Features

Baseline (4):

| Feature | What it is |
|---|---|
| `rrp_clean` | RR interval before the beat (s) |
| `rrn_clean` | RR interval after the beat (s) |
| `width` | beat shape measurement from the window |
| `pre` | beat shape measurement from the window |

Added (4):

| Feature | What it is |
|---|---|
| `std5` | std of the previous 5 RR gaps (needs at least 3) |
| `rr_rel` | previous RR divided by the rolling median of 11 RR gaps |
| `rr_ratio` | previous RR divided by next RR |
| `amp_rel` | beat height (max − min before z-scoring) divided by that patient's median beat height |

## Results

Macro-F1, mean over 5 patient-wise folds (`results/ecg_4_vs_8_by_class_weight.csv` has the per-fold numbers):

| Class weight | 4 features | 8 features | Gain | Gain range across folds |
|---|---|---|---|---|
| None | 0.570 | 0.712 | +0.142 | +0.11 to +0.20 |
| balanced | 0.614 | 0.748 | +0.134 | +0.11 to +0.17 |

- The gain from the four added features was positive on all folds, with both class-weight settings.
- `class_weight='balanced'` helped with both feature sets.
- In an earlier ablation on a 120-patient sample, `std5` produced most of the gain, and `rr_rel` and `rr_ratio` added little on their own. I have not repeated that ablation at 240 patients.
- With 120 patients the per-fold gain ranged from +0.01 to +0.35. With 240 it narrowed to +0.11 to +0.20. I did not test the cause, but fewer patients per fold is the likely one.
- Macro-F1 hides a trade-off. In one held-out fold the balanced model found 94% of V beats, but only 54% of the beats it called V were V (mostly S beats).

## Limitations

- **A sample, not the full dataset.** 240 of 482 patients, with a limited number of labeled minutes per patient and a single lead.
- **No untouched test set.** I chose the features and the class-weight setting while looking at the same cross-validation folds, so the scores are somewhat optimistic.
- **V beats are concentrated in a few patients**, so per-fold V results are noisy.
- **Some labels follow the rhythm, not the single beat.** Patient 4127 has the rhythm label Sinus Node Dysfunction, and its S and N beats look almost the same. The model called nearly all of that patient's S beats N. Beat-level features cannot see a label that depends on a longer stretch of rhythm.
- **`amp_rel` uses a whole-recording median per patient.** It would not work in real time, and it breaks for patients whose beats are mostly V.
- **Only logistic regression so far.**

## Next steps

- Compare a gradient-boosted tree model (`HistGradientBoostingClassifier`) on the same folds.
- Hold out a set of patients that I do not look at until the end.
- Try rhythm features over longer windows (20 to 30 beats).
- Replace the whole-recording median in `amp_rel` with a causal rolling median.
- Later: a 1-D CNN on the raw windows.

## Reproducing

1. Download the annotation files from [PhysioNet](https://doi.org/10.13026/axd6-wm13) (free account required) and put them in a folder.
2. `pip install -r requirements.txt`
3. Open `notebooks/ecg_beat_classification.ipynb` (or use the Colab badge), set `DATA` to your folder, and run all cells in order.

```
ecg-beat-classification/
├── README.md
├── requirements.txt
├── notebooks/ecg_beat_classification.ipynb
└── results/
    ├── ecg_4_vs_8_per_fold.csv
    └── ecg_4_vs_8_by_class_weight.csv
```

## Data citation

Eun D, Shim K, Lee H, et al. *VitalDB Arrhythmia Database: An Anesthesiologist-Validated Large-Scale Intraoperative Arrhythmia Dataset with Beat and Rhythm Labels* (version 1.0.0). PhysioNet. https://doi.org/10.13026/axd6-wm13. Licensed CC BY 4.0.
