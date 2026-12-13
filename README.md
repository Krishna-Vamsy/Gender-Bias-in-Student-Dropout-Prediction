# Detecting and Mitigating Gender Bias in Student Dropout Prediction Using Machine Learning

## Project Overview

This project investigates gender-based bias in machine learning models used for predicting student dropout in higher education. It evaluates the fairness of a baseline Logistic Regression model and implements three bias mitigation techniques to reduce disparities in classification outcomes.

The objective is to develop an equitable early-warning system that helps educational institutions identify students requiring academic support while minimising algorithmic discrimination.

## Academic Information

- **Module:** M515 – Ethical Issues for AI
- **University:** GISMA University of Applied Sciences
- **Author:** Krishna Vamsy Gaddam
- **Project Type:** Individual Assessment

## Objectives

- Develop a machine learning model for student dropout prediction.
- Identify gender-based disparities in model predictions.
- Evaluate algorithmic fairness using multiple fairness metrics.
- Implement and compare three bias mitigation techniques.
- Investigate the trade-off between predictive performance and fairness.
- Provide recommendations for responsible educational decision-making.

## Dataset

The project uses the **Predict Students' Dropout and Academic Success** dataset from the UCI Machine Learning Repository.

**Dataset Link:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success)

| Attribute | Details |
|---|---|
| Total Records | 4,424 |
| Original Features | 36 |
| Target Variable | Academic Outcome |
| Sensitive Attribute | Gender |
| Records After Filtering | 3,630 |
| Training Samples | 2,904 |
| Testing Samples | 726 |

The dataset contains demographic, academic, socioeconomic and macroeconomic information.

Students with unresolved enrolment outcomes are excluded to formulate a binary classification problem. Second-semester features are excluded to support early dropout prediction.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- SciPy
- Matplotlib
- Seaborn

## Project Workflow

1. Data collection and inspection
2. Exploratory data analysis
3. Data preprocessing and feature engineering
4. Baseline Logistic Regression development
5. Predictive performance evaluation
6. Gender-based bias detection
7. Fairness constraint optimisation
8. Five-fold stratified cross-validation
9. Comparison of bias mitigation techniques
10. Critical evaluation and business recommendations

## Fairness Metrics

| Metric | Purpose |
|---|---|
| True Positive Rate | Measures correctly identified dropouts |
| False Positive Rate | Measures graduates incorrectly classified as dropouts |
| False Negative Rate | Measures unidentified dropouts |
| Equal Opportunity Difference | Measures disparities in true positive rates |
| Demographic Parity Difference | Measures disparities in selection rates |
| Equalized Odds Difference | Measures disparities in true positive and false positive rates |
| Accuracy Difference | Measures disparities in classification accuracy |

## Bias Mitigation Techniques

Three approaches are implemented and experimentally compared.

| Approach | Technique |
|---|---|
| Pre-processing | Reweighing |
| In-processing | Fairness-Constrained Logistic Regression |
| Post-processing | Shared Threshold Adjustment |

The primary mitigation approach incorporates covariance-based fairness constraints into Logistic Regression. Five-fold stratified cross-validation is used to evaluate different parameter settings and balance predictive performance against fairness.

## Experimental Results

### Model Comparison

| Model | Accuracy | Recall | TPR Gap | FPR Gap | Equalized Odds Gap |
|---|---:|---:|---:|---:|---:|
| Baseline Logistic Regression | 89.39% | 81.69% | 2.30 | 4.57 | 4.57 |
| Shared Threshold Adjustment | 89.12% | 80.63% | 2.98 | 4.87 | 4.87 |
| Reweighing | 89.12% | 82.04% | 1.61 | 4.88 | 4.88 |
| Constrained Logistic Regression | 88.29% | 80.99% | **0.54** | **3.98** | **3.98** |

Fairness gaps are expressed in percentage points.

### Before and After Mitigation

| Metric | Baseline | Mitigated |
|---|---:|---:|
| Accuracy | 89.39% | 88.29% |
| Precision | 90.27% | 88.12% |
| Recall | 81.69% | 80.99% |
| F1-Score | 85.77% | 84.40% |
| Equal Opportunity Gap | 2.30 pp | 0.54 pp |
| Demographic Parity Gap | 22.88 pp | 20.82 pp |
| Equalized Odds Gap | 4.57 pp | 3.98 pp |
| Accuracy Gap | 4.57 pp | 5.33 pp |

## Key Findings

- **77% relative reduction** in the Equal Opportunity gap.
- **13% relative reduction** in the Equalized Odds gap.
- **9% relative reduction** in the Demographic Parity gap.
- Overall predictive accuracy remained above 88%.
- The gender accuracy gap increased by 0.76 percentage points.
- Fairness improvements were accompanied by additional classification errors.

These findings highlight the importance of evaluating algorithmic fairness alongside conventional predictive performance metrics.

## Ethical Considerations

The proposed system is intended to support academic decision-making and early intervention.

Predictions should be reviewed by academic professionals before initiating interventions. Sensitive demographic information should be protected, and students should retain access to academic support regardless of their predicted dropout risk.

Continuous fairness monitoring is essential to identify emerging disparities and unintended consequences.

## Future Improvements

- Validate the model using independent student cohorts.
- Investigate intersectional fairness across multiple demographic attributes.
- Evaluate statistical uncertainty in fairness metrics.
- Explore additional fairness-aware classification algorithms.
- Monitor long-term student retention and intervention effectiveness.

---

Developed as part of the M515 – Ethical Issues for AI module at GISMA University of Applied Sciences.
