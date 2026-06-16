# Credit Risk — Probability of Default Model

**Author:** Neo Lesupi  
**Best AUC:** 0.8899 (Voting Ensemble)

## Overview
An end-to-end machine learning pipeline for predicting the probability of default (PD) 
for retail borrowers, with IFRS 9 ECL staging support.

## Models
| Model | AUC |
|-------|-----|
| Logistic Regression | 0.8475 |
| Decision Tree | 0.8717 |
| Voting Ensemble | 0.8899 |

## Pipeline
1. Exploratory Data Analysis
2. Preprocessing — imputation, encoding, SMOTE, scaling
3. Model training and evaluation
4. Streamlit deployment (coming soon)

## Tech Stack
Python | scikit-learn | imbalanced-learn | pandas | matplotlib | streamlit
