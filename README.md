# TelcoVision — Churn Prediction (MLOps)

Pipeline reproducible con DVC para predecir churn en TelcoVision.

## Reproducir
\\\ash
git clone <URL_DEL_REPO>
cd telco-churn-mlops
conda env create -f environment.yml
conda activate telco-churn
dvc pull
dvc repro
\\\

## Estructura
- \src/\ código del pipeline
- \data/\ datos versionados con DVC
- \models/\ artefactos del modelo
- \params.yaml\ hiperparámetros
- \dvc.yaml\ stages
- \.github/workflows/ci.yaml\ CI/CD
