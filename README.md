# Telecom Customer Churn Prediction

End-to-end machine learning project to predict which customers of a telecom operator (Interconnect) are about to cancel their contract, organized as a reproducible data science project.

## Results (test set)

| Model | ROC-AUC |
|---|---|
| **CatBoost (tuned)** | **0.869** |
| CatBoost | 0.868 |
| LightGBM | 0.862 |
| XGBoost | 0.857 |
| Logistic regression (baseline) | 0.854 |
| Random Forest | 0.839 |
| Decision tree | 0.665 |

Final model: tuned CatBoost (depth 4, 200 iterations, learning rate 0.1), accuracy 0.816, precision 0.70, recall 0.53, F1 0.61. Tenure, contract type and monthly charges are the strongest churn drivers: new customers on month-to-month contracts with higher charges are the highest-risk segment.

## Notebooks
- [`notebooks/interconnect_work_plan_Final.ipynb`](notebooks/interconnect_work_plan_Final.ipynb): exploratory analysis and work plan
- [`notebooks/ML_Solution_final_2.0.ipynb`](notebooks/ML_Solution_final_2.0.ipynb): full ML solution (data integration and audit, shared scikit-learn preprocessing pipeline, six-model comparison, hyperparameter search, final validation, feature importance)
- [`notebooks/Final_Conlution_Recomendations.ipynb`](notebooks/Final_Conlution_Recomendations.ipynb): executive report

## Project structure
Based on the [Cookiecutter Data Science](https://cookiecutter-data-science.drivendata.org/) layout:

```
├── data.dvc                  <- data tracked with DVC (not stored in Git)
├── notebooks/                <- analysis and modeling notebooks
├── telecom_churn_prediction/ <- Python package (scaffold for moving the notebook pipeline into scripts)
├── tests/                    <- tests
├── Makefile                  <- convenience commands
├── pyproject.toml / uv.lock  <- environment managed with uv
└── .pre-commit-config.yaml   <- code quality hooks
```

The analysis currently lives in the notebooks; the `telecom_churn_prediction/` modules are the next step (refactoring the pipeline into `dataset.py`, `features.py` and `modeling/train.py`).

## How to run
```bash
uv sync
uv run jupyter lab
```
The raw data is versioned with DVC and is not included in this repository.

## Related
A notebook-only version of the same project, with a short summary, is in [Interconnect-Customer-Churn-Prediction](https://github.com/ZarRomM/Interconnect-Customer-Churn-Prediction).

## Tech stack
Python · pandas · scikit-learn · CatBoost · LightGBM · XGBoost · DVC · uv · pre-commit

---
Author: **Mauricio Zárate Romero** · [LinkedIn](https://www.linkedin.com/in/mzarom) · [GitHub](https://github.com/ZarRomM)
