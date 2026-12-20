# Human Activity Recognition Using Motion Sensor Data

A health technology and machine learning portfolio project using the UCI Human Activity Recognition (HAR) dataset. The project investigates whether simple time-domain features derived from smartphone motion signals can distinguish six everyday activities in participants not seen during training.

## Research question

How accurately can a compact set of accelerometer and gyroscope features classify walking, walking upstairs, walking downstairs, sitting, standing, and lying down?

## Dataset and methods

- **Data:** 30 adult volunteers wearing a waist-mounted smartphone; 10,299 labeled, preprocessed windows (128 readings at 50 Hz, 2.56 seconds per window, 50% overlap).
- **Signals:** Nine channels: three axes each of total acceleration, body acceleration, and gyroscope angular velocity. These are smartphone data, not Apple Watch data.
- **Feature engineering:** Mean, standard deviation, range, and root mean square per channel (36 features), calculated from the supplied signal windows instead of using the precomputed 561-feature matrix.
- **Evaluation design:** Official subject-disjoint split: 7,352 training windows from 21 people and 2,947 test windows from 9 other people. Verified zero overlapping participant IDs. Labels and IDs excluded from model inputs.
- **Models:** Majority-class baseline; logistic regression with standard scaling fitted on training data only; random forest with 200 trees and random seed 42.
- **Metrics:** Accuracy, macro precision, macro recall, macro F1, normalized confusion matrices, and per-participant accuracy. No hyperparameter search.

## Signal exploration

One example window per activity from the training set illustrates how motion fluctuations and orientation vary. Sitting and standing appear similar in these samples, motivating class-specific error analysis.

![Example acceleration signals](outputs/sensor_signals.png)

## Held-out test performance

| Model | Accuracy | Macro precision | Macro recall | Macro F1 |
| --- | ---: | ---: | ---: | ---: |
| Majority-class baseline | 0.1822 | 0.0304 | 0.1667 | 0.0514 |
| Logistic regression | 0.8269 | 0.8279 | 0.8203 | 0.8219 |
| Random forest | 0.8110 | 0.8077 | 0.8044 | 0.8052 |

Both trained models substantially exceeded the baseline. Logistic regression achieved slightly higher overall accuracy and macro F1 on this held-out split, although random forest had higher recall for selected activities.

## Error analysis

![Row-normalized confusion matrices](outputs/confusion_matrices.png)

- **Posture confusion:** Logistic regression classified 19.6% of actual sitting windows as standing. Random forest had higher sitting recall (87.0% versus 79.4%).
- **Movement confusion:** Random forest classified 23.8% of walking windows as walking upstairs. The walking and stair-related activities share motion patterns.
- **Lying down:** Recall was 96.1% for logistic regression and 100.0% for random forest on this particular test set; this does not guarantee perfect performance in new settings.

## Cross-participant generalization

![Held-out subject performance](outputs/subject_accuracy.png)

Logistic regression accuracy varied from 59.5% to 94.3% across the nine test participants. Random forest accuracy varied from 62.6% to 92.7%. The overall average masks these differences; the source of the variation was not established.

## Reproduce the analysis

1. Clone or download this repository.
2. From the repository root, use Python 3.12 and install the independently verified package versions:
   ```bash
   python -m pip install -r requirements.txt
   jupyter lab
   ```
3. Open `Human_Activity_Recognition.ipynb` and run all cells. The notebook downloads the official data archive into `data/` if needed. For an offline run, place the official outer archive at `data/har.zip`.
4. The notebook writes aggregate CSV tables and figures to `outputs/`. The cached data and raw participant-level sensor records are not distributed here.

**Reproducibility check:** The original Colab execution yielded accuracies of 0.8263 and 0.8113 for logistic regression and random forest, respectively. The packaged analysis was independently executed against a fresh copy of the official dataset with the package versions in `requirements.txt`, obtaining 0.8269 and 0.8110. Results are close but not identical; runtime/library differences are a possible explanation, not independently established. The figures and CSVs above are from the packaged execution.

## Project files

- `Human_Activity_Recognition.ipynb` — data loading, validation, feature extraction, modeling and evaluation.
- `data/README.md` — data source and access notes.
- `outputs/` — figures, overall/class/participant metrics, and row-normalized confusion matrices.
- `requirements.txt` — Python dependencies.

## Limitations and responsible use

This is an exploratory, noncommercial educational analysis of a small controlled study using one smartphone placement and six known activity categories. The original windows overlap, so windows within a person are not independent. Only nine held-out participants were evaluated. No cross-validation, confidence intervals, external validation, hyperparameter optimization, or testing on smartwatches or free-living settings was conducted. These results do not establish statistical superiority of one model, clinical validity, or suitability for real-world deployment.

## Source

Reyes-Ortiz, J., Anguita, D., Ghio, A., Oneto, L., & Parra, X. (2013). *Human Activity Recognition Using Smartphones* [Dataset]. UCI Machine Learning Repository. [https://doi.org/10.24432/C54S4K](https://doi.org/10.24432/C54S4K).

Anguita, D., Ghio, A., Oneto, L., Parra, X., & Reyes-Ortiz, J. L. (2013). *A Public Domain Dataset for Human Activity Recognition Using Smartphones*. ESANN 2013.

[UCI dataset page](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones). See `data/README.md` for dataset terms.

## Development note

AI tools were used during project development.
