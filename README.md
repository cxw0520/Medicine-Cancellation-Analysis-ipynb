# Medicine Cancellation Analysis

This project focuses on predicting drug cancellations using machine learning techniques. It analyzes historical dispense and order data to identify factors contributing to cancellations and builds classification models to predict future occurrences.

## Project Overview

- **Core Goal**: Predict whether a drug order will be cancelled.
- **Primary Data**: Historical drug dispense records for 2024 and 2025 (`final_24.csv`, `final_25.csv`).
- **Key Features**: Order details, dispense types, timestamps (Order, Verify, Hx), and provider information.
- **Methodology**: 
  - Data cleaning and preprocessing (handling missing values, encoding categorical variables).
  - Feature engineering and selection.
  - Addressing class imbalance using techniques like SMOTE.
  - Model training using Scikit-learn (Random Forest, Logistic Regression) and XGBoost.
  - Ensemble modeling via Soft Voting Classifiers.
  - Evaluation using ROC-AUC, Confusion Matrix, and Accuracy.

## Technology Stack

- **Language**: Python
- **Environment**: Jupyter Notebooks, Anaconda
- **Data Manipulation**: `pandas`, `numpy`
- **Visualization**: `matplotlib`, `seaborn`
- **Machine Learning**: 
  - `scikit-learn` (Classification, Preprocessing, Model Selection)
  - `xgboost` (Gradient Boosting)
  - `imbalanced-learn` (SMOTE)

## Project Structure

- `code/`: Contains Jupyter notebooks, Python scripts, and data processing logic.
  - `clean.ipynb`: Initial data cleaning and preparation.
  - `drug_cancellation_analysis_v3.ipynb`: The latest iteration of model development and analysis.
- `original data/`: Raw datasets before initial processing.
- `code/data/`: Intermediate and processed datasets.
- `code/prediction_analysis/` & `code/prediction_analysis_real/`: Model predictions and downstream evaluations.

## Usage

### Prerequisites

It is recommended to use an Anaconda environment with the following dependencies:
- pandas
- scikit-learn
- xgboost
- imbalanced-learn
- matplotlib
- seaborn

### Setup & Execution

1. **Install dependencies**:
   ```bash
   pip install pandas numpy scikit-learn xgboost imbalanced-learn matplotlib seaborn
   ```
2. **Data Preparation**: Ensure the processed datasets (`final_24.csv`, `final_25.csv`) are available in the `code/` directory or `code/data/` folder as specified by the Jupyter notebooks.
3. **Run Analysis**:
   - Open Jupyter Lab or Notebook.
   - For data cleaning: Run `code/clean.ipynb`.
   - For model training and evaluation: Run `code/drug_cancellation_analysis_v3.ipynb`.
4. Execute the cells sequentially to perform the respective analyses.
