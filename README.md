# ❤️ Heart Disease Prediction — Logistic Regression

> A machine learning project that predicts the presence of heart disease in patients using **Logistic Regression**, built on the classic UCI Heart Disease dataset with full data preprocessing, outlier handling, and model evaluation.

This project walks through a complete ML pipeline — from raw clinical data to a trained and evaluated classifier. It uses 13 medical features (age, cholesterol, blood pressure, etc.) to predict whether a patient has heart disease, making it a practical example of **binary classification in healthcare AI**.

### 🏥 Why It Matters
Heart disease is the leading cause of death globally. Early detection through patient data analysis can save lives. This model helps identify high-risk patients based on routine clinical measurements — enabling faster, data-driven medical decisions.

---

## 📊 Dataset

- **Source:** UCI Machine Learning Repository
- **Instances:** 303 patients
- **Features:** 13 medical attributes + 1 target
- **Target:** `0` = No Heart Disease, `1` = Heart Disease Present

| Feature | Description |
|---------|-------------|
| `age` | Age of the patient |
| `sex` | Gender (1 = male, 0 = female) |
| `cp` | Chest pain type |
| `trestbps` | Resting blood pressure (mm Hg) |
| `chol` | Serum cholesterol (mg/dl) |
| `fbs` | Fasting blood sugar > 120 mg/dl |
| `thalach` | Maximum heart rate achieved |
| `exang` | Exercise induced angina |
| `oldpeak` | ST depression induced by exercise |
| `slope` | Slope of peak exercise ST segment |
| `ca` | Number of major vessels (fluoroscopy) |
| `thal` | Thalassemia type |

---

## 🔬 Project Pipeline

1. **Data Loading** — Fetched directly from UCI repository
2. **Initial Exploration** — `head()`, `info()`, `describe()`
3. **Data Cleaning** — Handle missing values (`?` → NaN → drop)
4. **Type Conversion** — `ca` and `thal` to numeric
5. **Binary Target Encoding** — Values > 0 → 1 (disease present)
6. **One-Hot Encoding** — Categorical features: `cp`, `restecg`, `slope`, `thal`
7. **Outlier Detection & Fixing** — IQR method on `chol`, clipping applied
8. **Feature Scaling** — StandardScaler on all features
9. **Train-Test Split** — 70% train / 30% test
10. **Model Training** — Logistic Regression (`max_iter=1000`)
11. **Hyperparameter Tuning** — GridSearchCV over `C` and `solver`
12. **Evaluation** — Confusion matrix, classification report, ROC curve, AUC score
13. **Visualization** — Cholesterol distribution, pairplot, correlation heatmap

---

## 📈 Evaluation Metrics

- ✅ Confusion Matrix
- ✅ Classification Report (Precision, Recall, F1)
- ✅ ROC Curve
- ✅ AUC Score

---

## ⚙️ Installation

```bash
git clone https://github.com/YOUR_USERNAME/heart-disease-logistic-regression.git
cd heart-disease-logistic-regression
pip install -r requirements.txt
```

Then open `heart_disease_logistic_regression.ipynb` in Jupyter or VS Code and run all cells.

---

## 📦 Requirements

- Python 3.8+
- pandas
- scikit-learn
- matplotlib
- seaborn

---

## 🗂️ Project Structure

```
heart-disease-logistic-regression/
│
├── heart_disease_logistic_regression.ipynb  ← Full notebook
├── requirements.txt
└── README.md
```
