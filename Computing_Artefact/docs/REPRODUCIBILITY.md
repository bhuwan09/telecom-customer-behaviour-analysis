# Reproducibility guide

## Google Colab (recommended)
1. Download the notebooks from this repository. Upload each separately at https://colab.research.google.com/ using File > Upload notebook. Save copies in Drive if desired.
2. Create `MyDrive/MSc_Project/` and place the original `data.zip` there. Authorise Drive mounting when prompted. Use Python 3, CPU runtime.
3. Install recorded versions using `requirements.txt` (upload it to Colab and run `%pip install -r /content/requirements.txt` in a separate cell). The implementation's original install cell is unpinned; skip that cell after installing the recorded versions. Restart runtime if required. If dependencies cannot resolve, document the issue; do not silently substitute versions.
4. For a quick check set `MODE='SMOKE'` in a working copy. For dissertation reproduction set `MODE='FULL'` and run all remaining cells in order. FULL uses seed 42, 5 outer folds, 3 inner folds, 2 repeats, 5 search iterations (or fewer if grid smaller), 200 trees. Outputs are written under `MSc_Project/runs/` in a timestamped folder and ZIP. Check `COMPLETED.txt` and `config.json`.
5. For additional testing of the original results, place the original, unfiltered `FULL_20261129_232322.zip` in `MSc_Project/runs/`. The public archive cannot substitute because row-level predictions are needed. Open the additional testing notebook and run in order. Its configuration cell checks the data hash and records the FULL hash. To test a newly generated FULL archive instead, change the `FULL` path in a working copy of the testing notebook to that archive; label this as a new run, not the original evidence.
6. The testing notebook writes a new timestamped ZIP under `MSc_Project/testing_runs/`. Review `test_log.csv`, `metric_verification.csv`, `baseline_replication.csv`, `reduced_profile_overlap.csv` and `COMPLETED.txt`. Do not change tolerance simply to hide failures.

## Local Jupyter
Create a virtual environment, install `requirements.txt`, start `jupyter notebook` from the repository root, and place the original `data.zip` there plus the original FULL ZIP under `runs/`. Both notebooks use `Path.cwd()` outside Colab; check the actual kernel working directory and adjust BASE in a working copy if needed. The notebooks use IPython magics and display, so run in Jupyter rather than as plain scripts.

## Evaluation without raw data
Extract the public archives and inspect aggregate CSVs and figures. Member hashes in `results/manifest.csv` verify retained evidence against the original members. Exact independent metric recalculation requires the withheld row-level predictions and original data. Original archive hashes are in VALIDATION.md. Dependency versions for scipy and matplotlib were not recorded; exact environment recreation is not guaranteed. No new training was performed when packaging.
