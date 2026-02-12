---
title: CrabAgePrediction
emoji: 🦀
colorFrom: red
colorTo: red
sdk: docker
app_port: 8501
tags:
- streamlit
pinned: false
short_description: Streamlit app that predicts crab age
license: mit
---

# 🦀 Crab Age Predictor (Gradient Boosting)

This Streamlit app predicts **crab age (Age)** from physical measurements using a trained **Gradient Boosting Regressor**.

## ✅ What the app does
- Applies the **same feature engineering** used in training:
  - `Volume`, `Density`
  - weight ratios (`Shucked_Ratio`, `Viscera_Ratio`, `Shell_Ratio`)
  - shape ratios (`Length_Diameter_Ratio`, `Height_Ratio`)
- Encodes **Sex** with one-hot encoding (3 classes)
- Aligns the final input features using the saved `feature_names.pkl`
- Produces age predictions (float values are allowed)

## 📦 Required files (repo root)
Place these files in the **same folder as `app.py`**:
- `gradient_boosting_model.pkl`
- `feature_names.pkl`

## 🧪 How to use
### 1) Single prediction
Enter measurements manually and get the predicted `Age`.

### 2) Batch prediction (CSV)
Upload a CSV (e.g., Kaggle `test.csv`) and download a new CSV with an added `Age` column.

## 🗂️ Recommended repo structure
```text
.
├─ app.py
├─ requirements.txt
├─ gradient_boosting_model.pkl
├─ feature_names.pkl
└─ README.md