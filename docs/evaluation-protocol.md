# Evaluation protocol for M1 and M2

Owner: Ali Baimen. Version 1.1: only this line and Section 8 changed after the experiments. The settings were committed in ml-ai (`2178d0a`) before M2 was trained. Review by the supervisor is open. The machine-readable part is `configs/m1.json` and `configs/m2.json` in [ml-ai](https://github.com/MedPredicts/ml-ai). If this text and a config differ, the config is what runs, and the difference is a defect.

## 1. Question

Does a small neural network (MLP) estimate the target with a lower error than Ridge regression on people it has not seen?

- H0: the MLP does not reduce weighted MAE compared with Ridge.
- The MLP is called better only if the whole 95% interval of "MLP minus Ridge" is below zero on the test set.
- Any other result is reported as "no advantage shown". It is a valid result, not a failure.

## 2. Data

| | M2, systolic blood pressure (SBP) | M1, diabetes progression |
| --- | --- | --- |
| Source | NHANES, CDC/NCHS, public files | Diabetes dataset in scikit-learn, 442 rows |
| Target | Mean of the valid oscillometric SBP readings of one visit, mmHg | Progression score one year after baseline, no clinical unit |
| Inputs | Age, sex, BMI, total cholesterol, fasting plasma glucose | Age, sex, BMI, blood pressure, six blood measurements |
| Included | Fasting weight above 0, age 18 or older, at least 2 readings, all five inputs present | All rows |
| Development | Cycle 2017 to March 2020 (`P_*` files) | 354 rows |
| Test lock | Cycle August 2021 to August 2023 (`*_L` files) | 88 rows, seed 2026 |

A fasting weight of 0 means that the person gave no blood sample or did not fast for 8 to 24 hours, so these rows are excluded.

## 3. Why M2 has a new test lock

Model v2 was tested on 497 people from the 2017 to March 2020 cycle. The team saw that result after correcting the v1 data error, so those rows can no longer serve as an unseen test. They return to development data. The new test is a later survey cycle with other participants and the same type of blood pressure device. No team document or published code uses this cycle.

This is a temporal check inside the United States. It says nothing about people in Kazakhstan.

## 4. Models and selection

| Model | Role | Settings compared |
| --- | --- | --- |
| Mean | Lowest acceptable baseline | none |
| Ridge | Main baseline | M2: alpha 0.1 to 1000; M1: alpha 0.1 to 100 |
| Gradient boosting | Strong model for tables | M2: 4 settings; M1: 2 settings |
| MLP | Studied neural network | M2: 6 settings; M1: 4 settings |

1. All models use the same 5 folds of the development data.
2. Input scaling is fitted again inside every fold, on training rows only.
3. The setting with the lowest cross-validated weighted MAE is chosen for each model.
4. Each chosen model is trained once more on all development data, seed 2026.
5. Seeds 2027 and 2028 show how much the MLP depends on its random start. They are not used to choose a model.

The application serves the MLP, because the project studies the transfer of a neural network to a web system. This decision does not depend on the test. If Ridge is as good or better, the report and the model card say so.

## 5. Metrics

| Metric | Use |
| --- | --- |
| Weighted MAE | Main metric. M2 uses the fasting survey weights; M1 weights are all 1 |
| MAE, weighted RMSE | Unweighted view; sensitivity to large errors |
| Weighted bias (estimate minus measurement) | Shows systematic under- or overestimation |
| Groups, only if n is 30 or more | SBP of 150 mmHg or more and below, men, women, ages 18-39, 40-59, 60+ |

Uncertainty: paired bootstrap, 2,000 resamples of people, 95% percentile interval. All models are scored on the same resample. The bootstrap treats participants as independent and does not model the NHANES strata and clusters, so intervals may be too narrow for statements about the US population. The interval describes the average error. It is not an interval for one person's estimate.

## 6. Test lock rules

1. `medpredict train` reads development data only. It saves SHA-256 of the protocol and of the trained models.
2. `medpredict evaluate` stops if either has changed.
3. The test runs once and writes `reports/m2_test.json`. A second run is refused; `--reproduce` only compares.
4. After the test, no setting changes. A new idea needs a new model version and a new unseen test.
5. If a defect is found after the test, the old result stays in the repository with an explanation.

These checks prevent mistakes, not intent: a person could delete the report file. The Git history is the evidence.

## 7. Transfer to Java

At least 20 invented input cases (24 are generated) go through the original Python model, ONNX in Python and ONNX in Java. The largest allowed difference is 0.01 mmHg. The limit is not raised after a failure.

## 8. Status

| Step | Status |
| --- | --- |
| M1 development and test | Run on 24 December 2026, see `reports/m1_test.md` in ml-ai |
| M2 pipeline on invented data | Run on 24 December 2026; checks the code only |
| M2 development, 3,504 people | Run on 24 December 2026; model and report committed before the test (`c918ce8`) |
| M2 test, 2,827 people | Run once on 24 December 2026: MLP 10.906, Ridge 10.917 mmHg weighted MAE. Difference -0.011, 95% interval -0.172 to +0.147: **no advantage shown** |
| Python against ONNX, 24 cases | Passed, largest difference 0.000011 mmHg |
| Java parity with the v3 bundle | Not recorded yet |

Before the test, one reading error was corrected (`dc3936a`): a CDC label was not valid UTF-8, so the program stopped before it calculated any result. The model, the settings and the numeric data did not change.

M1 limit: the team already ran a local M1 benchmark on 23 October, and the dataset has only 442 rows. The M1 test is therefore a repeatable internal check, not a fully unseen one.

## Sources

NHANES codebooks: [P_GLU](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_GLU.htm), [P_BPXO](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/P_BPXO.htm), [GLU_L](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/GLU_L.htm), [BPXO_L](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/BPXO_L.htm), [TCHOL_L](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/TCHOL_L.htm), [DEMO_L](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/DEMO_L.htm).
