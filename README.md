# AI 100 — Homework 8

Penn State, AI 100 Section 001, Dr. Siyu Wu. Two synthetic-data laboratories explore preprocessing, regression, classification and decision trees.

- [Student Score Lab](student_score_lab/): three notebooks covering nine preprocessing patches, linear regression and logistic regression. The original source and instructions are preserved.
- [Fraud Tree Lab](fraud_tree_lab/): Gini versus entropy decision trees with the original chronological split and dataset. The canonical notebook uses Gini, depth 6, leaf minimum 20 and random seed 42.

## Status

All four canonical notebooks execute successfully in fresh kernels with saved outputs. All nine original preprocessing patches, nine prospective student predictions, ten genuine scoreboard stages and 25 student-approved checkpoint responses are present. All twelve student-approved Lab A discussion responses, including the separately approved learning-rate clarification, are included. Fraud Tree materials disagree about Q2 and omit the final HW8 discussion questions; authoritative clarification is pending. Successful runtime execution alone does not establish academic completion.

## Setup

Use an existing compatible Python (validated with Python 3.12.1). Keep the repository and its parent workspace on the external drive. From the repository directory:

```bash
export HW8_WORKSPACE="$(cd .. && pwd)"
export PIP_CACHE_DIR="$HW8_WORKSPACE/.cache/pip"
export PYTHONPYCACHEPREFIX="$HW8_WORKSPACE/.cache/pycache"
export MPLCONFIGDIR="$HW8_WORKSPACE/.cache/matplotlib"
export JUPYTER_CONFIG_DIR="$HW8_WORKSPACE/.jupyter/config"
export JUPYTER_DATA_DIR="$HW8_WORKSPACE/.jupyter/data"
export JUPYTER_RUNTIME_DIR="$HW8_WORKSPACE/.jupyter/runtime"
export IPYTHONDIR="$HW8_WORKSPACE/.jupyter/ipython"
export TMPDIR="$HW8_WORKSPACE/.tmp"
export XDG_CACHE_HOME="$HW8_WORKSPACE/.cache"
mkdir -p "$PIP_CACHE_DIR" "$PYTHONPYCACHEPREFIX" "$MPLCONFIGDIR" "$JUPYTER_CONFIG_DIR" "$JUPYTER_DATA_DIR" "$JUPYTER_RUNTIME_DIR" "$IPYTHONDIR" "$TMPDIR"
python3.12 -m venv "$HW8_WORKSPACE/.venv"
. "$HW8_WORKSPACE/.venv/bin/activate"
python -m pip install -r requirements-lock.txt
python -m ipykernel install --user --name hw8-external --display-name "AI100 HW8"
```

The lock records the tested environment. The original requirements in each lab remain unchanged; they require NumPy, pandas, scikit-learn, matplotlib, Jupyter and (Lab A) joblib. nbclient, nbformat and ipykernel support reproducible execution. No global Anaconda changes are needed.

## Execution order

Use a fresh kernel for every notebook, with its `notebooks/` directory as the working directory:

1. `student_score_lab/notebooks/01_fix_the_pipeline.ipynb`
2. `student_score_lab/notebooks/02_linear_regression.ipynb`
3. `student_score_lab/notebooks/03_logistic_regression.ipynb`
4. `fraud_tree_lab/notebooks/fraud_tree_gini_vs_entropy.ipynb`

For interactive use, launch Jupyter from the appropriate notebooks directory and select the AI100 HW8 kernel. In Notebook 01, record a genuine prediction before applying each original patch and restart/run all after each stage. The current canonical notebooks already include all nine patches. When repeating the instructional sequence from original materials, complete all nine patches before canonical runs of 02 and 03. Preserve the original checkpoint validators and write your own discussion responses.

`student_score_lab/outputs/scoreboard.csv` records measured runs. Keep `RESET_SCOREBOARD = False`: rerunning a stage replaces that stage's row while preserving other labels. Back up the scoreboard before experiments. Keep leakage and changed-passing-mark experiments outside the repository. Final Lab A passing mark is 70.

For Lab B, change only `CRITERION` for the entropy experiment, then restore `CRITERION = "gini"`, `MAX_DEPTH = 6` and run all again. The lab's “PR-AUC” is computed using `average_precision_score` (average precision).

Required datasets, generated artifacts, charts and notebook outputs belong in the repository. Virtual environments, caches, original recovery backups and experiments belong outside it. Do not publish until the student has reviewed the result and authorized publication.


## Reproduce saved outputs from the command line

Back up edited notebooks and the scoreboard outside this repository before rerunning. With the environment above active, execute in order:

```bash
cd student_score_lab/notebooks
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=hw8-external --ExecutePreprocessor.timeout=600 01_fix_the_pipeline.ipynb 02_linear_regression.ipynb 03_logistic_regression.ipynb
cd ../../fraud_tree_lab/notebooks
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=hw8-external --ExecutePreprocessor.timeout=600 fraud_tree_gini_vs_entropy.ipynb
```

Each notebook gets a fresh kernel. The final technical audit passed 91 executable code cells, 25 approved checkpoint responses, and notebook JSON validation; the four notebooks contain 20 charts and 18 output tables. Final linear regression: R² 0.873094, MAE 4.542135, RMSE 5.395585. Final logistic regression: accuracy 0.8625, AUC 0.972222. The missing Fraud Q2 clarification and exact final HW8 discussion questions remain unresolved; runtime success does not establish full submission readiness.
