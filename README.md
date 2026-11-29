# Credit Risk Prediction

This project explores the use of machine learning techniques for credit default prediction using a dataset of 30,000 credit card customers.

The objective is to compare a traditional statistical model, Logistic Regression, with a tree-based machine learning model, Random Forest.

## Dataset

The project uses the UCI Credit Card Default dataset, which contains demographic information, credit limits, repayment history, bill statements and payment amounts for 30,000 customers.

The target variable indicates whether a customer defaulted on payment.

## Project Workflow

The analysis includes:

- Dataset overview
- Data cleaning
- Exploratory data analysis
- Feature engineering
- Train-test split
- Feature scaling
- Logistic Regression
- Random Forest
- Model evaluation
- Model comparison
- Feature importance analysis
## Models

Two classification models were implemented:

-Logistic Regression

-Random Forest

## Results

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 80.65% | 81.13% |
| Precision | 68.36% | 62.81% |
| Recall | 23.29% | 36.02% |
| F1-Score | 34.74% | 45.79% |
| ROC-AUC | 0.7241 | 0.7537 |

Random Forest achieved better overall predictive performance and a substantially higher recall, allowing it to identify a larger proportion of customers who actually defaulted.

## Key Findings

Recent repayment behaviour was among the most influential predictors of default.

The Random Forest model also identified variables such as age, average payment amount, credit limit and average bill amount as relevant features.

The analysis also highlights the limitations of relying only on accuracy when working with imbalanced credit-risk datasets.

## Limitations

The project has several limitations:

- The dataset is imbalanced.
- Recall remains relatively low for both models.
- Hyperparameters were not extensively optimised.
- The models were not validated on an external dataset.
- Feature importance does not imply causality.
- Demographic variables would require further fairness analysis before real-world use.

## Future Improvements

Possible extensions include:

- Hyperparameter tuning
- Threshold optimisation
- Class balancing techniques
- Cross-validation
- External validation
- Additional machine learning models
## Tools

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## Author

Gabriele Bosco

