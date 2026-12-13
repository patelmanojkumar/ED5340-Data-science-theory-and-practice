# ED5340: Data Science — Theory and Practice

A collection of Python notebooks covering the programming, numerical optimization, machine learning, and evaluation concepts developed for ED5340.

## Lab guide

| Topic | Notebooks |
| --- | --- |
| Python foundations | [`labs/01-python-foundations`](labs/01-python-foundations/) |
| Control flow | [`labs/02-control-flow`](labs/02-control-flow/) |
| Collections | [`labs/03-collections`](labs/03-collections/) |
| Dictionaries and functions | [`labs/04-dictionaries-functions`](labs/04-dictionaries-functions/) |
| Object-oriented programming | [`labs/05-object-oriented-programming`](labs/05-object-oriented-programming/) |
| NumPy, pandas, plots, and file I/O | [`labs/06-numpy-pandas-matplotlib`](labs/06-numpy-pandas-matplotlib/) |
| One-dimensional optimization | [`labs/07-optimization`](labs/07-optimization/) |
| Gradient descent | [`labs/08-gradient-descent`](labs/08-gradient-descent/) |
| Linear regression | [`labs/09-linear-regression`](labs/09-linear-regression/) |
| Classification and regularization | [`labs/10-classification-regression`](labs/10-classification-regression/) |
| NLP example | [`examples/nlp/character-level-seq2seq.ipynb`](examples/nlp/character-level-seq2seq.ipynb) |

## Setup

Use Python 3.9 or newer and create an isolated environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab
```

Open a notebook from its folder in Jupyter Lab. Run the cells from top to bottom unless the notebook states otherwise.

## Data availability

Several exercises read datasets that are not currently included in this repository. Notebook paths such as `mobile_data (1).csv`, `Train_dataset.csv`, `Test_dataset.csv`, and `Logistic_regression_ls.csv` refer to course-provided or downloaded files.

Keep course datasets under `data/` and update notebook paths accordingly. See [`data/README.md`](data/README.md) for the expected conventions. Do not commit private or unnecessarily large datasets.

## Repository layout

- `labs/`: numbered coursework notebooks grouped by topic
- `examples/nlp/`: external or reference example notebooks
- `data/`: documentation and, when redistributable, datasets used by the labs

## Reproducibility notes

- The notebooks contain student implementations and may include absolute Windows file paths. Replace those paths with repository-relative paths before running.
- Randomized exercises may produce slightly different output without fixed seeds.
- The NLP reference notebook additionally downloads its text dataset during execution.
