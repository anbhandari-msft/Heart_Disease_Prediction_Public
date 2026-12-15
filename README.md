# Heart Disease Prediction and Explainable AI

Anand Bhandari's December 2025 master's dissertation project explores machine
learning on a cardiovascular disease dataset. This public version contains a
curated selection of the original research notebooks.

**Research only.** This project is not a medical device and is not intended for
diagnosis, treatment, clinical decisions, or deployment.

**Knowledge-share page:** [anbhandari-msft.github.io/Heart_Disease_Prediction_Public](https://anbhandari-msft.github.io/Heart_Disease_Prediction_Public/)
(`index.html`, deployed by `.github/workflows/pages.yml`).

## What is included

1. `notebooks/01_Data_Prep_and_Exploration.ipynb` cleans and explores the data,
   converts age to years, and derives BMI.
2. `notebooks/02_Model_Training_Comparison.ipynb` compares an XGBoost classifier
   with a custom transformer-inspired neural network on a held-out test split.
3. `notebooks/03_XAI_Interpretability.ipynb` explores SHAP feature attributions
   and descriptive accuracy across age and dataset-encoded gender groups for
   both models.

The transformer uses a shared feature tokenizer and is not a faithful
implementation of the published FT-Transformer. Its results should not be
interpreted as a benchmark of that architecture. SHAP describes model
attributions, not causation or clinical validity. Subgroup accuracy alone
cannot establish fairness.

The original demonstration-based statistical and external-validation notebook
and its resulting claims are excluded from this curated selection. Datasets
and trained models are not distributed. This selection does not establish
external generalization, statistical significance, regulatory compliance, or
clinical readiness.

## Dissertation materials

The following links refer to the dissertation materials. The curated notebooks
in this repository were revised later, so their methods and results may differ.
Access depends on the files' Google Drive sharing settings.

- [Presentation video](https://drive.google.com/file/d/1pvfbfqdr7yc80NSOk_OgqbYjsWxzv889/view?usp=drive_link)
- [Thesis presentation](https://drive.google.com/file/d/13H6XQItVvHjjBZfrkr2LcM_rmYxmqOHg/view?usp=drive_link)
- [Thesis report](https://drive.google.com/file/d/1v2krx9e_FzLweG7N3xJ1sBwXdysbEORg/view?usp=drive_link)

## Run locally

Python 3.12 is the environment used to check this curated version, with the
dependency versions pinned in `requirements.txt`. Create a virtual environment,
activate it, and install the dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Obtain `cardio_train.csv` from the
[Kaggle Cardiovascular Disease Dataset](https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset)
and place it at `data/cardio_train.csv`. Review the dataset's terms before use
or redistribution. The file is semicolon-delimited and is not included here.

Start Jupyter from this repository and run the notebooks in numerical order:

```powershell
jupyter notebook
```

Notebook 01 produces `data/train_clean.csv`; notebook 02 trains and saves models
in `models/`; notebook 03 loads those models. Plots are written to `report/`.
These directories are ignored by Git.

The SHAP analysis, particularly the transformer explanation, can be slow on a
CPU. It uses a small background and sample for practicality, so its approximate
feature rankings may be unstable.

Notebook 01 keeps systolic blood pressure between 60 and 250 mmHg and diastolic
between 40 and 150 mmHg, inclusive, in addition to the existing ordering check.
These are research screening choices, not clinical validity thresholds; extreme
but genuine readings may be excluded. Examine how these exclusions affect
results before drawing conclusions.

If the cleaning rules or input data change, rerun notebooks 01, 02, and 03 in
order and update their interpretations. The ignored cleaned dataset, models, and
plots are not automatically refreshed by changing notebook code.

Notebook results may vary across runs and dependency versions. The scaler is fit
on the full training split before the validation subset is separated; this
allows validation data to influence preprocessing. The models are not
externally validated, and the limited comparison is not a comprehensive
hyperparameter search. Treat any metrics as exploratory, not clinical evidence.

Notebook execution can embed dataset-derived output in `.ipynb` files. Clear
outputs and inspect changes before committing; do not commit patient-level
data, model artifacts, or generated figures without checking permissions and
disclosure risks.

## Acknowledgments

- Dataset: [Cardiovascular Disease Dataset](https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset), Svetlana Ulianova.
- Transformer inspiration: Gorishniy et al., [Revisiting Deep Learning Models for Tabular Data](https://arxiv.org/abs/2106.11959).
- Libraries: [XGBoost](https://xgboost.readthedocs.io/) and [SHAP](https://shap.readthedocs.io/).
