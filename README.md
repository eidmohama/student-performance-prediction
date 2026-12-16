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

The final revised notebook was executed in a clean Python
virtual environment with the required dependencies installed.

The reproducibility test confirmed:

- Total code cells: 185
- Successfully executed code cells: 185
- Unexecuted code cells: 0
- Cell execution errors: 0
- All 24 main evaluation metrics matched the previously
  reported results to four decimal places.
- All six evaluation metrics from the additional zero-grade
  sensitivity analysis matched the previously reported results.

### Additional Zero-Grade Sensitivity Analysis

All 38 students with zero final mathematics grades had zero
recorded absences. After excluding these observations, the
remaining 357 student records were divided into training
(285) and testing (72) subsets.

Both Random Forest models were independently tuned using
five-fold cross-validation on their respective training data.

| Model | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|
| Random Forest with absences | 2.1920 | 2.7129 | 0.2361 |
| Random Forest without absences | 2.1191 | 2.7151 | 0.2348 |

The results indicate that absences provided minimal additional
predictive value after excluding students with zero final grades.

During execution on Windows, ZMQ runtime warnings and Joblib
resource-tracking errors were observed. These did not prevent
the notebook from completing successfully.

Minor numerical differences may occur across operating systems,
hardware configurations and dependency versions.

The inclusion of total annual absences limits conclusions
regarding the feasibility of early academic performance prediction.

The findings represent predictive associations rather than
causal relationships.

## 10. Reference

Cortez, P. and Silva, A. (2008). Using Data Mining to Predict Secondary School Student Performance.