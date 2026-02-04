# Deep Learning / ML Assignments

This repository contains a set of practical machine learning notebooks focused on classification workflows, model tuning, and interpretability.

## Project Structure

- `source/DT_Assignement.ipynb` — Decision Tree workflow on Palmer Penguins (EDA, preprocessing, training, evaluation).
- `source/SVM_Assignement.ipynb` — SVM classification pipeline on penguin data, including visualization and tuning.
- `source/Hyperparameter_Tuning_Assigment.ipynb` — Hyperparameter optimization with GridSearchCV, RandomizedSearchCV, and Optuna.
- `source/SHAP_Assignement.ipynb` — SHAP-based model explainability (Random Forest and Logistic Regression).
- `pyproject.toml` — Project metadata and Python dependencies.
- `uv.lock` — Locked dependency versions for reproducible environments.

## Requirements

- Python `3.10` to `<3.13` (recommended: `3.12`, matching `.python-version`)
- [`uv`](https://docs.astral.sh/uv/) for environment and dependency management

## Setup

```bash
# From the repository root
uv sync
```

## Run the Notebooks

```bash
uv run jupyter notebook
```

Then open the notebooks in `source/` and run cells in order.

## Installed Dependencies

Main libraries used in this project:

- `numpy`, `pandas`, `matplotlib`
- `scikit-learn`
- `shap`
- `jupyter`, `ipykernel`
- `numba`

## Notes

- Notebook filenames intentionally follow the current repository naming.
- Some notebooks may include one-time install cells (for example Optuna); prefer adding packages to the project environment with `uv add <package>` when needed.
