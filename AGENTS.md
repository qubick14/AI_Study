# AI Study agent notes

This repository is a personal Python / Jupyter notebook workspace for ML and DL study.

## Local setup

```bash
bash scripts/install.sh
```

Use the project virtualenv at `.venv` for all Python and Jupyter commands.

## Cursor Cloud specific instructions

- Dependencies are installed by `scripts/install.sh` during environment builds.
- After boot, `start` checks that numpy, pandas, scikit-learn, matplotlib, and seaborn import from `.venv`.
- JupyterLab is started from the `jupyter` terminal on port 8888.
- Do not put secrets or API keys in notebooks or `environment.json`.
