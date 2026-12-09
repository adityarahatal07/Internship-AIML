# AI/ML Internship Notebooks

This repository contains data cleaning and preprocessing notebooks completed as part of an AI/ML internship.

## Project Structure

- `Assignment/` — Video game sales preprocessing assignment (`vgsales_assignment.ipynb`) using `vgsales.csv`.
- `Mini_Project_1/` — Titanic survival data cleaning mini project (`titanic_data_cleaning.ipynb`) using `Titanic-Dataset.csv`, producing `titanic_cleaned.csv` and `titanic_model_ready.csv`.
- `vgsales.csv` — Raw Video Game Sales dataset.
- `Titanic-Dataset.csv` — Raw Titanic passenger dataset.
- `requirements.txt` — Python dependencies required to run the notebooks.

## How to Run the Notebooks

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
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook / JupyterLab:**
   ```bash
   jupyter notebook
   ```

4. Open `Assignment/vgsales_assignment.ipynb` or `Mini_Project_1/titanic_data_cleaning.ipynb` and run all cells from top to bottom (**Kernel → Restart & Run All**).
