# Exoplanet Candidate Classification using Machine Learning

## Overview

This project applies supervised machine learning methods to classify exoplanet candidates from the Kepler Object of Interest (KOI) dataset into three categories: **CANDIDATE**, **CONFIRMED**, and **FALSE POSITIVE**.

The focus of the project is not only predictive performance, but also model comparison, robustness analysis, and interpretability through feature attribution methods and ablation studies.


## Objectives

- Build and compare multiple supervised classification models on structured astrophysical data
- Evaluate models using cross-validation and multiple performance metrics
- Investigate feature importance using model-agnostic methods
- Assess robustness through feature ablation
- Interpret model behaviour using SHAP-based explanations


## Dataset

The dataset is derived from NASA’s Kepler Object of Interest (KOI) catalog.

It contains features describing:

- Orbital characteristics (e.g. period, duration, impact parameter)
- Planetary properties (e.g. radius, equilibrium temperature, insolation flux)
- Stellar parameters (e.g. temperature, surface gravity, radius, magnitude)
- Signal quality metrics (e.g. model signal-to-noise ratio)

The target variable is:
- `koi_disposition`: categorical label indicating candidate status


## Methodology

### Preprocessing
- Missing values handled using median imputation
- Standard scaling applied where appropriate (linear models)
- Label encoding applied to target classes


### Models

The following models were evaluated:

- Logistic Regression (with class weighting)
- Decision Tree
- Random Forest
- XGBoost
- Majority class baseline (Dummy Classifier)


### Evaluation Strategy

- Stratified 5-fold cross-validation
- Metrics used:
  - Accuracy
  - Macro F1-score (primary metric)
  - Weighted F1-score
  - Cohen’s Kappa

Macro F1-score is used as the primary ranking metric due to class imbalance.


## Interpretability & Robustness

To go beyond predictive performance, the project includes:

### 1. Permutation Feature Importance
Measures the decrease in model performance when each feature is randomly shuffled.

This provides a model-agnostic estimate of feature relevance.


### 2. SHAP Analysis
SHAP (SHapley Additive exPlanations) is used to:

- Quantify the contribution of each feature to individual predictions
- Provide global feature importance rankings
- Visualise how feature values influence class predictions

A single SHAP summary plot is included to show global interpretability structure.


### 3. Ablation Study
Ablation experiments are performed by removing the most important features and re-evaluating model performance.

This measures how dependent the model is on dominant predictive signals versus distributed feature information.


## Key Results

- Best model: **XGBoost**
- Accuracy: ~0.77
- Macro F1-score: ~0.74
- Cohen’s Kappa: ~0.63

Performance indicates that:
- The dataset contains meaningful predictive structure
- Classes are moderately separable but not trivially distinguishable
- Ensemble methods outperform linear and single-tree models


## Key Insights

- Signal-to-noise ratio (`koi_model_snr`) is the most influential feature overall
- Planetary radius and orbital characteristics also contribute strongly
- Predictive power is distributed across multiple moderate-strength signals rather than dominated by a single variable
- Class imbalance affects performance on the CANDIDATE class, which is consistently harder to classify


## Visualisation

The project includes:

- SHAP summary plot (global feature influence)
- Feature importance ranking (permutation-based)
- Classification reports per model



