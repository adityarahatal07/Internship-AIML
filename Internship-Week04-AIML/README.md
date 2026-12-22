# AI/ML Internship Notebooks — Week 4

This repository contains the Week 4 Major Project (Capstone) notebook completed as part of an AI/ML internship.

## Project Structure

- `Mini_Project_4/` — Bank Loan Approval Prediction capstone notebook (`loan_approval_prediction.ipynb`) using `loan_train.csv`:
  - Data exploration and leak-free train/test split before imputation.
  - Cleaning and encoding of categorical and numeric features (`Gender`, `Married`, `Dependents`, `Education`, `Self_Employed`, `Income`, `LoanAmount`, `Credit_History`, `Property_Area`).
  - `RandomForestClassifier` training, Confusion Matrix heatmap, Feature Importance chart, ROC Curve & Test AUC (`0.8399`), and leak-free 5-fold cross-validation (`Pipeline` + `ColumnTransformer`) comparing default vs. `class_weight="balanced"`.
  - Sample loan approval predictor (`predict_loan_approval`).
- `loan_train.csv` — Kaggle Loan Prediction dataset (`614` rows, `13` columns).

## How It Works

1. **Load & Explore:** Reads `loan_train.csv` (`614` loan applications) and checks column types, missing values, and class balance (`422` approved, `192` rejected).
2. **Split & Clean (Leak-Free):** Drops `Loan_ID` and performs a stratified `80/20` train/test split (`491` train / `123` test) *before* filling missing values using training-set modes and median only.
3. **Encode & Engineer Features:** Converts categorical fields (`Gender`, `Married`, `Education`, `Self_Employed`, `Dependents`, `Property_Area`) into numbers and adds `TotalIncome = ApplicantIncome + CoapplicantIncome`.
4. **Train Model:** Fits a `RandomForestClassifier` (`n_estimators=200`, `max_depth=6`) to predict `Loan_Status` (`1` = Approved, `0` = Not Approved).
5. **Evaluate:** Checks the Confusion Matrix, Accuracy (`86.18%` on the test set vs. `69.11%` always-approve baseline), Test ROC-AUC (`0.8399`), Feature Importances (led by `Credit_History`), and leak-free 5-fold cross-validation comparing default vs. `class_weight="balanced"` (noting the rejection-recall trade-off: `40.92%` → `46.13%`).
6. **Predict New Applications:** Uses `predict_loan_approval(...)` to classify new applicants and output their approval probability.

## Skills & Technologies Used

- **Languages & Tools:** Python, Jupyter Notebook
- **Libraries:** `pandas`, `scikit-learn`, `matplotlib`
- **ML & Data Skills:**
  - Exploratory Data Analysis (EDA) & missing-value handling
  - Leak-free preprocessing (`train_test_split` before imputation, `Pipeline`, `ColumnTransformer`, `SimpleImputer`, `OneHotEncoder`)
  - Feature engineering (`TotalIncome`, binary & categorical encoding)
  - Supervised classification (`RandomForestClassifier`, class weighting with `class_weight="balanced"`)
  - Model evaluation (Confusion Matrix, Accuracy, Precision, Recall, F1 Score, ROC Curve & AUC, 5-fold Cross-Validation, Feature Importance)

## How to Run the Notebook

1. **Create and activate a virtual environment** (or use the existing `.venv`):
   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .\.venv\Scripts\Activate.ps1
   # macOS/Linux:
   source .venv/bin/activate
   ```

2. **Install dependencies:**
   ```bash
   pip install pandas scikit-learn matplotlib jupyter
   ```

3. **Launch Jupyter Notebook / JupyterLab:**
   ```bash
   jupyter notebook
   ```

4. Open `Mini_Project_4/loan_approval_prediction.ipynb` and run all cells from top to bottom (**Kernel → Restart & Run All**).
