# Can an ensemble improve market timing?

A university competition project by Georgio El Asmar and Georgio Yammine, based on the Hull Tactical market prediction task. Georgio El Asmar led the modeling and implementation.

## What we learned

The weighted ensemble underperformed the benchmark in the original validation experiment. The gap between cross-validation and later performance makes model stability the central question. All results are local.

## Method

The [notebook](study.ipynb) compares LightGBM, CatBoost and Ridge using rolling features, chronological splits and five time-series folds. It examines ensemble weighting and uses SHAP to explore feature contributions.

The revised simulation converts predictions into market exposure between zero and one. It estimates scale from past predictions, holds cash during warm-up and compares turnover costs of 0, 5 and 10 basis points. Wealth uses raw forward returns. Earlier wealth figures used the modeling target and have been retired.

Place the competition train.csv and test.csv beside the notebook. Rerun before quoting revised results. Audit lagged target availability and reserve a fresh evaluation period before drawing investment conclusions.

## Run

From this directory in a Python virtual environment, run `python -m pip install -r requirements.txt` and `jupyter lab study.ipynb`. Execute cells in order. Supply the data locally.
