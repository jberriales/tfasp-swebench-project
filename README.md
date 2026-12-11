# What makes an AI coding agent succeed? — SWE-bench Lite analysis

Project for *Tools for AI Signal Processing* (MSc, Universidad de Alcalá).
Authors: Jaime Guijarro Benito and José Berriales Mateos.

We analyse runs of **mini-swe-agent with Claude Haiku 4.5** on the 300 issues of
**SWE-bench Lite** in three modes (`offline`, `online`, `online_as_offline`) to study
what is associated with resolving an issue, whether it can be predicted, and whether
web access really matters.

## Repository structure

| Path | Content |
|---|---|
| `student_template.ipynb` | Main notebook: audit, EDA, classification, feature selection, clustering |
| `metrics.md` | Description of the variables in the dataset |
| `pyproject.toml`, `uv.lock` | Environment definition (uv, Python 3.12) |
| `requirements.txt` | Pinned dependencies (for pip users) |
| `data/` | Input data — **not committed** (see below) |

## Data

The data files are not included in the repository. Place them in a folder called `data/`
next to the notebook:

```
data/
├── swebench_lite_runs_I.csv
└── swebench_lite_runs_II.csv
```

## How to reproduce

With [uv](https://docs.astral.sh/uv/) (recommended):

```bash
git clone <repo-url>
cd <repo-folder>
uv sync                      # creates .venv with the exact versions in uv.lock
uv run jupyter lab           # open student_template.ipynb and run all cells
```

Or with pip:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Run the notebook from top to bottom with a fresh kernel. All random processes use
`RANDOM_STATE = 42`.
