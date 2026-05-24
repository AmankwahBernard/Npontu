# Customer Churn Analysis Project

A small data analysis and synthetic customer dataset generation project using Python.

## Project Structure

- `npontu.ipynb` - Jupyter notebook containing data generation, exploration, visualization, and feature engineering.
- `ecommerce_customers.csv` - Generated synthetic customer dataset exported from the notebook.
- `requirements.txt` - Python dependencies required to run the notebook.

## Description

This project generates a synthetic dataset of ecommerce customers and performs exploratory data analysis, visualization, and basic feature engineering. The notebook uses Faker to create realistic sample records and includes churn logic based on purchase behavior and satisfaction.

## Dependencies

The project depends on the following Python packages:

- `pandas`
- `numpy`
- `faker`
- `matplotlib`
- `seaborn`
- `scikit-learn`

All dependencies are listed in `requirements.txt`.

## Setup

1. Create and activate a virtual environment.

   PowerShell:
   ```powershell
   python -m venv .venv
   & .\.venv\Scripts\Activate.ps1
   ```

2. Install dependencies:
   ```powershell
   python -m pip install -r requirements.txt
   ```

## Usage

1. Open `npontu.ipynb` in Jupyter Notebook or VS Code.
2. Run the notebook cells to generate the dataset and view visualizations.
3. The synthetic dataset is saved as `ecommerce_customers.csv`.

## Notes

- `random` is a standard Python library and does not need to be installed.
- If `requirements.txt` is encoded in UTF-16, save it as UTF-8 before installation if pip has issues reading it.
