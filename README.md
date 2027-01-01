# ECG heartbeat classification

I built a classifier that labels each heartbeat in an ECG as normal (N), supraventricular (S) or ventricular (V). This classifier uses the VitalDB Arrhythmia Database (lead II, 500 Hz, 482 surgical patients). Gradient-boosted trees scored a 0.916 macro-F1 in cross-validation on 240 patients (310,181 beats). Logistic regression scored 0.851 on the same features, while a dummy classifier that always guesses "normal" scored 0.271. I have yet to score the remaining held-out test patients, so these reflect development numbers rather than final results. 

## Test strategy details

- I split by patient into 5 folds such that no patient would appear in both training and validation. I chose to score with macro-F1 specifically as V constitutes only 3% of the total beats in the database.
- Before modeling, I set aside 120 patients (IDs in `test_patients.csv`) and have not loaded them yet. They will be scored once, at the end.
- Features and settings were developed using the same folds that were tested with cross-validation, so the current cross-validated scores I'm reporting are somewhat optimistic.

## Results (cross-validation, mean ± std over 5 folds)

| Model | Macro-F1 |
|---|---|
| Always predict N | 0.271 ± 0.010 |
| Logistic regression | 0.851 ± 0.018 |
| Random forest | 0.906 ± 0.033 |
| Gradient boosting | 0.916 ± 0.030 |

Gradient boosting per class (F1): N 0.963, S 0.904, V 0.882.

## What I found

- Adding a coarse summary of each beat's waveform (30 averaged blocks) helped more than any other features I'd tried before, raising gradient boosting from 0.841 to 0.916.
- For the simplest model (logistic regression), the timing between beats and a beat's height compared with that patient's typical beat ranked as the most important features. 
- The random forest and gradient boosting can be considered tied in score, since the folds vary by only about 0.03. Ultimately, the features seem to set the macro-F1 score ceiling more than the algorithm choice does; the waveform coarse summary feature, for instance, resulted in an increase of macro-F1 of around 0.1 for every model. 

## Limitations

- These are development numbers only, since the test patients are still unscored.
- Some labels in the annotated database I am using may be based on the overall the rhythm segment, rather than the single beat itself. For example, patient 4127's S and N beats can't be told apart from single-beat features, so S and N beats were likely labeled based on the overall rhythm's shape. 
- Some features use the next beat or the patient's whole-recording median, so this classifier, in its current form, wouldn't work in real time. 
- All recordings are lead II from patients having surgery, so this model is currently only tested on that signal and setting. It would be valuable to test whether this classifier will still score similarly on other leads, wearable or ambulatory ECG, or people outside the operating room.

## Run it

Open `notebooks/ecg_beat_classification.ipynb` in Google Colab and run the cells in order; the number of development patients is set by `N_DEV`.

Data: Eun D, Shim K, Lee H, et al. VitalDB Arrhythmia Database v1.0.0. PhysioNet. https://doi.org/10.13026/axd6-wm13 (CC BY 4.0)
