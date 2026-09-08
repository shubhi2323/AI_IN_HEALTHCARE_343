# AI in Healthcare — Lab Assignment 4

## 📌 Title
**Breast Cancer Classification using Logistic Regression**

## 🎯 Objective
To implement Logistic Regression for binary classification using the **Breast Cancer Wisconsin (Diagnostic)** dataset. The assignment covers data exploration, preprocessing, model training, and evaluation.

## 📊 Dataset
**Breast Cancer Wisconsin (Diagnostic)** dataset loaded using `sklearn.datasets.load_breast_cancer()`.

- Features: Breast cancer diagnostic measurements
- Target: `Outcome`
- Classification: Binary

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## 🔄 Steps Performed

### 1. Data Acquisition & Exploration
- Loaded the Breast Cancer dataset.
- Converted it into a Pandas DataFrame.
- Generated summary statistics using `describe()`.
- Checked missing values and duplicate records.
- Used box plots to inspect possible outliers.
- Visualized class distribution.
- Created a correlation heatmap.

### 2. Data Preprocessing
- Separated features (`X`) and target (`y`).
- Split the dataset into **80% training and 20% testing** data.
- Used **stratified sampling** to maintain class distribution.
- Standardized features using `StandardScaler`.

### 3. Model Training
- Trained a **Logistic Regression** model.
- Used `max_iter=1000` for successful model convergence.

### 4. Model Evaluation
The model was evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC Curve
- AUC Score

## 📈 Results

The obtained test accuracy was:

**Accuracy: 98.25%**

Classification report:

| Class | Precision | Recall | F1-Score |
|------:|----------:|-------:|---------:|
| 0 | 0.98 | 0.98 | 0.98 |
| 1 | 0.99 | 0.99 | 0.99 |

The model shows strong performance on both classes.

## 🩺 Medical Interpretation
In a medical diagnosis problem, **recall is particularly important** because a false negative can mean that a patient with the disease is incorrectly classified as negative. Therefore, the high recall obtained by the model is a positive result.

## ✅ Conclusion
Logistic Regression was successfully implemented for breast cancer classification. The data was explored and preprocessed, features were standardized, and the model was evaluated using multiple classification metrics. The model achieved **98.25% accuracy** on the test set and demonstrated strong classification performance.

## 📁 Files
- `LAB_4_HEALTHCARE.ipynb` — Jupyter Notebook containing the complete implementation.
- `README.md` — Project/assignment documentation.
