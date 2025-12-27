# Suicide Attempt Prediction using Machine Learning (CSE422)

## Overview
This project was developed as part of **CSE422 – Artificial Intelligence**.  
The goal of the project is to predict the likelihood of suicide attempts using supervised machine learning techniques on demographic and mental-health related data.

The project explores how different classification models perform on an imbalanced real-world dataset and compares their effectiveness using standard evaluation metrics.

⚠️ **Disclaimer:**  
This project is strictly for academic and research purposes. It does not replace professional mental health diagnosis or intervention.

---

## Dataset
- **Source:** r/foreveralone dataset (Kaggle)  
- **Link:** https://www.kaggle.com/datasets/kingburrito666/the-demographic-rforeveralone-dataset  
- **Samples:** 496  
- **Target variable:** `attempt_suicide` (Yes / No)  
- Dataset is highly imbalanced.

---

## Preprocessing
- Dropped high-null and text-heavy features
- Encoded categorical variables using:
  - Binary encoding
  - One-hot encoding (where appropriate)
- Applied Min-Max scaling on numerical features
- Train–test split: 70% / 30%

---

## Models Implemented
- **K-Nearest Neighbors (KNN)**
- **Logistic Regression**
- **Decision Tree**

---

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## Results Summary
- Logistic Regression achieved the highest overall accuracy
- KNN performed competitively
- Decision Tree showed lower accuracy due to class imbalance
- Class imbalance significantly affected minority class performance

---

## How to Run
1. Open the notebook:
notebooks/CSE422_suicide_prediction.ipynb
2. Install required libraries if needed:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn

Notes
-Labels were used only for evaluation, not feature learning
-Ethical considerations were taken into account due to the sensitive nature of the topic
