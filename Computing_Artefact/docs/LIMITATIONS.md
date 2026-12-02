# Research limitations

- Exact predictor profiles are grouped, but this does not establish customer identity or temporal independence. Iranian Status and Customer Value provenance remains uncertain. Ablation is post-hoc; removing Status creates shared reduced profiles (7 groups, 19 hold-out observations).
- Repeated CV folds overlap; Friedman/Nemenyi results are exploratory. Only two datasets are studied.
- Inner out-of-fold calibration/threshold scores reuse tuned parameters; outer evaluation is separate. Threshold-only policy duplicates baseline ranking scores.
- SMOTE on one-hot predictors may generate fractional indicators. Calibration depends on sample size and binning.
- Economic benefit assumes perfect retention and hypothetical values/costs, not realised revenue.
- SHAP stability uses a fixed reference sample, which may include training rows; it does not establish causal effects. Duplicate threshold explanations may inflate stability.
- The TEST archive retains 329 ECE failures at absolute tolerance 1e-9; maximum difference is about 1.92e-8. All comparisons meet 1e-7 post-hoc; no revised test execution is claimed. The selected Iranian baseline was reproduced, not the full 360-record experiment.
- Exact IBM dataset provenance and redistribution rights are unconfirmed. Row-level evidence is withheld from the public package; exact independent verification requires authorised access to originals.
