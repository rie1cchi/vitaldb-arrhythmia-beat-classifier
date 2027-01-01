# ECG heartbeat classification

I built a classifier that labels each heartbeat in an ECG as normal (N), supraventricular (S) or ventricular (V). It uses the VitalDB Arrhythmia Database (lead II, 500 Hz, 482 surgical patients). Gradient-boosted trees reach 0.916 macro-F1 in cross-validation on 240 patients (310,181 beats). Logistic regression gets 0.851 on the same features, and always guessing "normal" gets 0.271. I haven't scored my held-out test patients yet, so these are development numbers.

## How I tested it

- I split by patient into 5 folds, so no patient appears in both training and validation. I scored with macro-F1 because V is only 3% of beats.
- Before modeling, I set aside 120 patients (IDs in `test_patients.csv`) and have not loaded them. They will be scored once, at the end.
- I chose features and settings on the same folds, so the cross-validated scores are somewhat optimistic.

## Results (cross-validation, mean ± std over 5 folds)

| Model | Macro-F1 |
|---|---|
| Always predict N | 0.271 ± 0.010 |
| Logistic regression | 0.851 ± 0.018 |
| Random forest | 0.906 ± 0.033 |
| Gradient boosting | 0.916 ± 0.030 |

Gradient boosting per class (F1): N 0.963, S 0.904, V 0.882.

## What I found

- Adding a coarse summary of each beat's waveform (30 averaged blocks) helped more than any other feature. It raised gradient boosting from 0.841 to 0.916.
- For the simple model, the timing between beats and a beat's height compared with that patient's typical beat mattered most.
- The random forest and gradient boosting tied, since the folds vary by about 0.03. The features seem to set the ceiling more than the algorithm does.
- [One thing that surprised you or that you got wrong and fixed.]

## Limitations

- These are development numbers only. The test patients are still unscored.
- Some labels follow the rhythm segment, not the single beat. For example, patient 4127's S and N beats can't be told apart from single-beat features.
- Some features use the next beat or the patient's whole-recording median, so this wouldn't work in real time as written.
- One lead, surgical patients only.

## Run it

Open `notebooks/ecg_beat_classification.ipynb` in Google Colab and run the cells in order. The number of development patients is set by `N_DEV`.

Data: Eun D, Shim K, Lee H, et al. VitalDB Arrhythmia Database v1.0.0. PhysioNet. https://doi.org/10.13026/axd6-wm13 (CC BY 4.0)
