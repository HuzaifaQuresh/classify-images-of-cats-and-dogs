# Cat vs Dog Image Classification

Image classification of cats vs dogs in a Jupyter notebook.

## Contents

- `classify-images-of-cats-and-dogs/main.ipynb` — the notebook (5 cells)
- `classify-images-of-cats-and-dogs/data1.pickle` — pickled data used by the notebook
- `classify-images-of-cats-and-dogs/model.sav` — a saved model file

## Method

As seen in the notebook, it uses OpenCV, numpy, scikit-learn and matplotlib. The pickled data file is used as the notebook input; what it contains and how to regenerate it is not documented in the repo.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook "classify-images-of-cats-and-dogs/main.ipynb"
```

No accuracy figure is quoted here — the notebook was documented, not re-run.
