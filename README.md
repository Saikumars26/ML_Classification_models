# ❤️ Heart Disease Classification using Machine Learning

## 📌 Project Overview

This project builds and compares multiple machine learning classification models to predict the presence of heart disease. The goal is to identify the best-performing model using standard evaluation metrics such as Accuracy, Precision, Recall, F1-Score, ROC-AUC, and a Confusion Matrix.

---

## 🎯 Problem Statement

Build at least three classification models to predict the target class (Heart Disease).

Compare the models using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

Finally, select the best-performing model and justify the selection.

---

## 📂 Dataset

- **Dataset:** Heart Disease Dataset
- **Target Variable:** `target`
  - `1` = Heart Disease
  - `0` = No Heart Disease

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook

---

## 📊 Machine Learning Models

The following classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

---

## 📈 Model Performance

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|--------|---------:|----------:|--------:|---------:|---------:|
| Logistic Regression | **80.33%** | 80.00% | **84.85%** | **82.35%** | **86.69%** |
| Decision Tree | 80.33% | **81.82%** | 81.82% | 81.82% | 80.19% |
| Random Forest | 75.41% | 76.47% | 78.79% | 77.61% | 86.15% |

---

## 🏆 Best Model

**Logistic Regression** was selected as the best-performing model.

### Why?

- Achieved the highest **Recall (84.85%)**
- Highest **F1-Score (82.35%)**
- Highest **ROC-AUC (86.69%)**
- Tied for the highest **Accuracy (80.33%)**

Its strong balance between Precision and Recall makes it the most reliable model for predicting heart disease.

---

## 📉 Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix
- Classification Report

---

---

## ▶️ How to Run

1. Clone this repository

```bash
git clone https://github.com/yourusername/Heart-Disease-Classification.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open the notebook

```bash
jupyter notebook ClassificationModels.ipynb
```

or upload it to **Google Colab**.

---

## 📌 Results

- Successfully trained three classification models.
- Compared model performance using multiple evaluation metrics.
- Selected Logistic Regression as the best model based on overall performance.
- Visualized the model performance using a Confusion Matrix.

---

## 🚀 Future Improvements

- Hyperparameter tuning using GridSearchCV.
- Cross-validation for improved model robustness.
- Feature selection and engineering.
- Try additional models such as XGBoost, SVM, and KNN.

---

## 👨‍💻 Author

**Sai Kumar**
