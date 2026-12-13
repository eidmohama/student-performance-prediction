# Predicting Student Academic Performance Using Educational Data Mining

## 1. Project Overview

This MSc dissertation investigates the prediction of students' final mathematics grades (G3) using educational, demographic, family and behavioural characteristics.

The main experiment excludes previous-period grades (G1 and G2). Additional benchmark experiments evaluate the predictive contribution of previous academic grades.

## 2. Dataset

The study uses the Student Performance dataset introduced by Cortez and Silva (2008).

- Dataset: student-mat.xlsx
- Observations: 395
- Original variables: 33
- Target variable: G3
- Training observations: 316
- Testing observations: 79

Original dataset source:
https://archive.ics.uci.edu/dataset/320/student+performance

## 3. Repository Files

- `student_performance_final.ipynb` — Complete experimental notebook.
- `student-mat.xlsx` — Mathematics dataset.
- `requirements.txt` — Required Python packages and versions.
- `README.md` — Project documentation and reproducibility instructions.

## 4. Software Environment

Python version: 3.14.0

The required Python libraries and their versions are specified in `requirements.txt`.

## 5. Installation and Execution

Download the repository files and open the project directory in a terminal.

Create a virtual environment:

```powershell
python -m venv .venv
```

Install the required dependencies on Windows:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Register the virtual environment as a Jupyter kernel:

```powershell
.\.venv\Scripts\python.exe -m ipykernel install --user --name dissertation-clean --display-name "Python (Dissertation Clean)"
```

Execute the complete notebook:

```powershell
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute "student_performance_final.ipynb" --output "reproducibility_test.ipynb" --ExecutePreprocessor.timeout=3600 --ExecutePreprocessor.kernel_name=dissertation-clean
```

The executed notebook will be saved separately, preserving the original notebook.

Alternatively, open the notebook in Visual Studio Code, select the newly created Python environment, and run all cells sequentially.

## 6. Models Evaluated

- Linear Regression
- Ridge Regression
- Lasso Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- XGBoost
- Dummy Baseline

## 7. Experimental Methodology

The experimental framework includes:

- An 80/20 training and testing split.
- A fixed random seed of 42 for the data split.
- Pipeline-based preprocessing.
- One-hot encoding and numerical standardisation.
- Hyperparameter optimisation using GridSearchCV for selected models.
- Five-fold cross-validation on the training dataset.
- Evaluation using MAE, RMSE and R².
- Bootstrap confidence intervals using 2,000 resamples.
- Feature importance and permutation importance analysis.
- G1/G2 and G2-only benchmark experiments.
- Zero-grade and absences sensitivity analyses.

## 8. Expected Main Experimental Results

| Model | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|
| XGBoost | 3.0821 | 3.8084 | 0.2927 |
| Random Forest | 3.0712 | 3.8356 | 0.2825 |
| Gradient Boosting | 3.2869 | 4.0254 | 0.2098 |
| Linear Regression | 3.3953 | 4.1957 | 0.1415 |
| Ridge Regression | 3.3722 | 4.2032 | 0.1384 |
| Decision Tree | 3.4763 | 4.2851 | 0.1045 |
| Lasso Regression | 3.4751 | 4.3760 | 0.0661 |
| Dummy Baseline | 3.6459 | 4.5502 | -0.0097 |

Random Forest achieved the lowest mean cross-validation RMSE of 3.8911, while XGBoost achieved the lowest held-out test RMSE of 3.8084.

## 9. Reproducibility and Limitations

The final revised notebook was successfully re-executed in a newly created Python virtual environment using Python 3.14.0 and Jupyter nbconvert.

All 11 required libraries were installed using requirements.txt, and dependency compatibility was verified using pip check.

### Final Clean-Environment Reproducibility Test Results

| Verification | Result |
|---|---:|
| Clean virtual environment | Verified |
| Required package versions matched | 11/11 |
| Broken dependencies | 0 |
| Total non-empty code cells | 189 |
| Successfully executed cells | 189 |
| Unexecuted cells | 0 |
| Cell execution errors | 0 |
| Models evaluated | 8 |
| Matching evaluation metrics | 24/24 |

All MAE, RMSE and R² values for the eight models matched the previously verified experimental results to four decimal places.

Windows ZMQ warnings and Joblib resource-tracking errors were observed during execution. These did not prevent successful notebook execution or affect the verified main experimental results.

Minor numerical differences may occur across operating systems, hardware configurations and dependency versions.

The inclusion of total annual absences limits conclusions regarding the feasibility of early academic performance prediction.

## 10. Reference

Cortez, P. and Silva, A. (2008). Using Data Mining to Predict Secondary School Student Performance.
