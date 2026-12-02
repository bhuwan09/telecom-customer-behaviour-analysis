# Evaluating Predictive Models for Telecom Customer Behaviour

Class imbalance, calibration and explainability — MSc research computing artefact.

This Python/Google Colab framework compares logistic regression, random forest and XGBoost across six imbalance policies on IBM Telco and Iranian Churn. It evaluates discrimination, calibration, hypothetical economic benefit and SHAP explanation stability using repeated nested group-aware cross-validation and a separate hold-out set.

## Contents
- `notebooks/`: original implementation and additional testing code, with saved outputs and metadata removed; source cells unchanged.
- `results/`: public evidence archives derived from the actual FULL and TEST runs; aggregate tables, charts, configuration and completion records. See `manifest.csv` for member-level provenance and exclusions.
- `data/README.md`: dataset access and exact archive requirements.
- `docs/REPRODUCIBILITY.md`: Colab and local instructions.
- `docs/LIMITATIONS.md`: methodological and testing limitations.
- `docs/VALIDATION.md`: package checks and original archive hashes.
- `requirements.txt`: recorded package versions plus unpinned supporting dependencies.

## Quick start
Open the implementation notebook in Google Colab, place the original `data.zip` in `MyDrive/MSc_Project`, and follow the reproducibility guide. Run the testing notebook after obtaining the original FULL archive or generating a new FULL run. Public result archives are not drop-in inputs to the testing notebook.

## Recorded results
| Dataset | Selected model/policy | Outer mean AP | Hold-out AP |
|---|---|---:|---:|
| IBM Telco | XGBoost / none | 0.6632 | 0.6427 |
| Iranian Churn | XGBoost / class weighting | 0.9361 | 0.9504 |

The FULL run completed. The additional TEST run completed with failures: 329 ECE comparisons exceeded the original 1e-9 tolerance. All 14,910 comparisons fall within a post-hoc 1e-7 absolute tolerance; this does not replace the original test status. See limitations.

## Access and privacy
Raw datasets and row-level predictions/local explanations are not published in this package. The public archives are filtered copies, not byte-identical originals. Original archives may be supplied separately to authorised markers subject to dataset terms and privacy review. No signed documents, personal identifiers or credentials are included. Confirm rights to publish code and derived evidence before making the repository public. No licence is asserted for third-party datasets or dependencies.
