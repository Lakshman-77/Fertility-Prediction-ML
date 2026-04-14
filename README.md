# Fertility Prediction using Machine Learning

## 📌 Overview
This project focuses on predicting fertility outcomes using machine learning techniques based on clinical semen analysis data. The goal is to analyze biological features such as sperm count, motility, and morphology to classify fertility levels accurately.

---

## 📂 Project Structure

fertility-prediction/
│
├── data/
│ ├── raw/
│ ├── processed/
│ ├── scaled/
│ ├── pca/
│ ├── pca99/
│
├── notebooks/
│ ├── logistic_regression.ipynb
│ ├── svm.ipynb
│ ├── random_forest.ipynb
│ ├── xgboost.ipynb
│
├── report/
│ ├── Fertility_Prediction_ML_Report.pdf
│ ├── Fertility_Prediction_ML_Report.zip
│
├── README.md


---

## ⚙️ Models Used

- Logistic Regression  
- Support Vector Machine (SVM)  
- Random Forest  
- XGBoost  

---

## 🧪 Methodology

- Data preprocessing (cleaning, handling missing values, scaling)
- Feature engineering and selection
- Train-validation-test split
- Hyperparameter tuning using validation set
- Model evaluation using:
  - Accuracy
  - Confusion Matrix
  - Classification Report
  - Feature Importance

---

## 📊 Results

| Model | Accuracy |
|------|--------|
| Logistic Regression | ~91% |
| SVM | ~96–98% |
| Random Forest | 98.66% |
| XGBoost | 98.66% |

👉 Ensemble models (Random Forest, XGBoost) achieved the best performance.

---

## 🔍 Key Insights

- Sperm count, motility, and morphology are the most important features.
- Tree-based models performed better on structured clinical data.
- Models showed strong generalization with minimal misclassification.

---

## 🚀 How to Run

1. Clone the repository:
```
git clone https://github.com/yourusername/Fertility-Prediction-ML.git
```

2.Install dependencies:
```
pip install -r requirements.txt
```

3.Run notebooks:
```bash
jupyter notebook
```
