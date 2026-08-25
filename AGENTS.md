# AGENTS.md

## Cursor Cloud specific instructions

This repository (`AI_Study`) is a personal AI/ML study notebook workspace. It currently
contains only documentation; notebooks and Python scripts are expected to be added over time.
There is no long-running application service — the "app" is JupyterLab for authoring/running notebooks.

### Environment
- Python dependencies live in a virtualenv at `.venv/` (git-ignored). The update script creates
  it and installs `requirements.txt` (JupyterLab + the standard scientific stack:
  numpy, pandas, matplotlib, scikit-learn, scipy).
- Always use the venv interpreter/tools directly (e.g. `.venv/bin/python`, `.venv/bin/jupyter`,
  `.venv/bin/pip`) or activate it with `source .venv/bin/activate`. The system Python is
  externally managed (PEP 668), so install into the venv, not system-wide.

### Run JupyterLab (the dev "application")
- Start it in a tmux terminal (long-running foreground process), not as a one-shot:
  `.venv/bin/jupyter lab --no-browser --ip=127.0.0.1 --port=8888`
- For non-interactive/browser access without a login prompt you can pass
  `--ServerApp.token=devtoken --ServerApp.password=""` and open
  `http://127.0.0.1:8888/lab?token=devtoken`.
- Health check: `curl http://127.0.0.1:8888/api/status?token=devtoken` should return HTTP 200.

### Run / test a notebook headlessly (no browser)
- Execute a notebook end-to-end from the CLI:
  `.venv/bin/jupyter nbconvert --to notebook --execute path/to/nb.ipynb --output /tmp/out.ipynb`

### Notes
- There is no formal test suite, linter config, or build step committed in this repo yet. If you
  add notebooks/Python code, add matching tooling as appropriate.
- New third-party packages should be added to `requirements.txt` (pinned) so the update script
  reinstalls them on future boots. Heavy DL frameworks (PyTorch/TensorFlow) are intentionally
  NOT preinstalled; add them to `requirements.txt` only when a notebook needs them.
