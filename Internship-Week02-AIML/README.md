
README · MD
# AI/ML Internship Notebooks — Week 2
 
This folder contains the Week 2 notebooks (Supervised Learning: Regression & Classification) completed as part of an AI/ML internship.
 
## Project Structure
 
```
Internship-Week02-AIML/
├── README.md
├── Housing.csv
├── Titanic-Dataset.csv
├── Assignment/
│   ├── week2_assignments.ipynb
│   ├── titanic_confusion_matrix.png
│   └── titanic_model_comparison.png
└── Mini_Project_2/
    ├── house_price_prediction.ipynb
    └── house_pred_vs_actual.png
```
 
- `Assignment/` — Week 2 assignments notebook (`week2_assignments.ipynb`) covering:
  - **Assignment 1:** Linear Regression on `Housing.csv` to predict house prices.
  - **Assignment 2:** Logistic Regression on `Titanic-Dataset.csv` for survival prediction, plus a comparison against Decision Tree and Random Forest classifiers. Produces `titanic_confusion_matrix.png` and `titanic_model_comparison.png`.
- `Mini_Project_2/` — House Price Prediction mini project (`house_price_prediction.ipynb`) using `Housing.csv`. Produces `house_pred_vs_actual.png`.
- `Housing.csv` — Housing prices dataset (Kaggle).
- `Titanic-Dataset.csv` — Raw Titanic passenger dataset (Kaggle).
 
## Results
 
| Task | Model | Key result |
|------|-------|-----------|
| House price prediction | Linear Regression | R² = 0.6529, RMSE ≈ 1.32 million |
| Titanic survival | Logistic Regression | Accuracy 81.01%, Precision 0.7857, Recall 0.7432, F1 0.7639 |
| Titanic survival | Decision Tree (max_depth=5) | Accuracy 79.89%, Precision 0.8276, Recall 0.6486, F1 0.7273 |
| Titanic survival | Random Forest (100 trees, max_depth=7) | Accuracy 82.12%, Precision 0.8621, Recall 0.6757, F1 0.7576 |
 
**Key takeaways**
 
- **House prices:** The linear model explains about 65% of the variance in price. It predicts mid-range houses well but under-predicts the most expensive ones.
- **Titanic:** The three classifiers perform similarly (within about 1 to 2 percentage points of accuracy on 179 test passengers). Random Forest is highest on accuracy and precision, while Logistic Regression is highest on recall and F1.
- **Data leakage prevention:** In the Titanic notebook, the data is split into train and test sets *before* missing values are filled, and the `Age` median and `Embarked` mode are calculated from the training set only.
 
## How to Run the Notebooks
 
1. **Create and activate a virtual environment:**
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
 
4. Open `Assignment/week2_assignments.ipynb` or `Mini_Project_2/house_price_prediction.ipynb` and run all cells from top to bottom (**Kernel → Restart & Run All**).
 
> **Note:** Keep the folder structure as-is. The notebooks load the datasets using relative paths (`../Housing.csv` and `../Titanic-Dataset.csv`), so each notebook must stay inside its subfolder.