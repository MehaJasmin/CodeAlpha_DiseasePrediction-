# Disease Prediction from Medical Data (Heart Disease)
CodeAlpha Machine Learning Internship

## Objective
Predict whether a patient has heart disease from medical data.

## Dataset
UCI Heart Disease (Cleveland): 303 patients, 13 features,
139 with disease and 164 without. 6 missing values.

## Method
- 80/20 stratified split (242 train, 61 test)
- Missing values filled and features scaled inside a pipeline
- Logistic Regression, SVM, Random Forest and XGBoost
- 5-fold cross-validation and grid search tuning (ROC-AUC)

## Cross-validation ROC-AUC (tuned)
Logistic Regression 0.900, SVM 0.898,
Random Forest 0.891, XGBoost 0.885

## Test results
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.852 | 0.806 | 0.893 | 0.847 | 0.958 |
| SVM | 0.885 | 0.862 | 0.893 | 0.877 | 0.947 |
| Random Forest | 0.918 | 0.897 | 0.929 | 0.912 | 0.969 |
| XGBoost | 0.869 | 0.833 | 0.893 | 0.862 | 0.946 |

## Chosen model
Logistic Regression, selected by cross-validation before testing.
It found 25 of 28 disease cases in the test set. Random Forest
scored higher on the test set, but the set is too small to
switch models based on it.

## Observations
- Patients in the "no symptoms" chest pain group had the most disease cases.
- Patients with disease tended to reach a lower maximum heart rate.
- Cholesterol alone did not separate the groups well.
- Major vessels, thal, sex and chest pain mattered most to the model.

## Limitations
The dataset is small, comes from one study and has more men than
women. This is a learning project, not a medical diagnosis tool.

## How to run
Open the notebook in Google Colab and run all cells in order.