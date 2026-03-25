# 🏔️ Ski Jumping Top-5 Prediction — Engelberg 2025

A time-aware machine learning pipeline to predict Top-5 finishers
in the Men's Ski Jumping competition at Engelberg (December 21, 2025).

## 🎯 Objective
Predict Top-5 ranked athletes using only data available before the event
— no data leakage, real-world valid predictions.

## 🔧 Tech Stack
Python · Pandas · NumPy · scikit-learn (Random Forest, GroupKFold, Pipeline)

## 📊 Methodology
- Merged 2 datasets: 2025 season results + Engelberg history (2022–2024)
- Engineered time-aware features: rolling form, cumulative stats, hill performance
- Strict temporal train/test split to prevent data leakage
- GroupKFold cross-validation (5 folds) grouped by athlete
- Evaluated with Mean Absolute Error (MAE)

## ✅ Result
Successfully identified **3 out of 5** Top-ranked athletes in real results.
