# Predicting Customer Churn

Keeping an existing customer is often much cheaper than acquiring a new one. This notebook predicts which telecommunications customers are likely to cancel their service, then uses those predictions to decide who should receive a retention discount.

## Key results

Three models were compared. AUC measures how well a model ranks churners above non-churners: 0.5 is random and 1.0 is perfect.

| Model | Features | Training AUC | Test AUC |
|---|---|---|---|
| Model 1 | All six features | 0.842 | 0.824 |
| Model 2 | Without monthly charges | 0.842 | 0.824 |
| Model 3 | Model 2, with payment method reduced to electronic check (yes/no) | 0.842 | 0.825 |

The simplest version, Model 3, predicts as well as the others and is used for the rest of the analysis.

Profit on the 2,110 test customers depends on who receives a discount:

| Rule | Threshold | Test profit | Gain vs. no discount |
|---|---|---|---|
| Discount nobody | 1.000 | $1,549,000 | 0.0% |
| Discount everybody | 0.000 | $1,463,600 | -5.5% |
| Conventional threshold | 0.500 | $1,625,200 | 4.9% |
| Implied by the payoffs | 0.333 | $1,638,600 | 5.8% |
| Tuned on the training set | 0.330 | $1,638,400 | 5.8% |

- **Targeting pays; blanket discounts don't.** Discounting everybody earns less than discounting nobody.
- **The usual 0.5 threshold isn't the best one here.** The payoffs favor offering a discount once the predicted churn probability exceeds 1/3.

## Files

| File | Description |
|---|---|
| `Logistics Regression_PredictCustomer Churns.ipynb` | The notebook this README describes |
| `15.071_Lecture3.ipynb` | Lecture 3 notebook |
| `customerchurn.csv` | Customer dataset (7,032 rows) |
| `requirements.txt` | Python dependencies |

## Setup

The notebook was last saved with Python 3.13. From this folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Open the notebook in VS Code or Jupyter, and select the `.venv` environment as the kernel. JupyterLab is not in `requirements.txt`, so install it separately if you need it.

### Set the working directory first

The first code cell looks for a parent folder containing both `HW/` and `Lectures/`, and raises `Course folder not found` if there isn't one. If your folders are arranged differently, replace that cell with:

```python
import os
print("Working directory:", os.getcwd())
```

This works when the notebook runs from the folder that holds `customerchurn.csv`, which is the usual default. If the printed path is different, call `os.chdir()` with the correct folder. Then run the remaining cells in order.

## Data

Each row is one customer. There are no missing values.

| Column | Description | Values |
|---|---|---|
| `Churn` | Whether the customer canceled (**target**) | 1 = yes, 0 = no |
| `MonthlyCharges` | Monthly bill | $ |
| `SeniorCitizen` | Whether the customer is a senior citizen | 1 = yes, 0 = no |
| `PaymentMethod` | How the customer pays | Electronic check, Mailed check, Bank transfer, Credit card |
| `InternetService` | Type of internet service | DSL, Fiber optic, No |
| `tenure` | Time as a customer | Months |
| `Contract` | Contract type | Month-to-month, One year, Two year |

About 73.4% of customers did not churn, so a model that always predicts "no churn" would be 73.4% accurate without finding a single churner. This is why the notebook looks beyond accuracy.

## Notebook walkthrough

1. **Explore the data:** plot the share of churners against each feature.
2. **Split the data:** 70% training (4,922 customers) and 30% test (2,110), with the same churn rate in both and a fixed random seed.
3. **Build the models:** fit three logistic regressions, simplifying at each step.
4. **Evaluate the predictions:** compare thresholds using confusion matrices, then plot the ROC curve and compute AUC.
5. **Estimate the financial impact:** calculate campaign profit at each threshold and compare targeting rules.

### What drives churn

Odds ratios below are calculated from the Model 3 coefficients. Above 1 means higher odds of churn, with the other features held fixed.

| Feature | Compared with | Odds ratio |
|---|---|---|
| Fiber optic internet | DSL | 2.98 |
| Pays by electronic check | Other payment methods | 1.61 |
| Senior citizen | Not a senior citizen | 1.40 |
| Each extra month of tenure | | 0.97 |
| One-year contract | Month-to-month | 0.41 |
| No internet service | DSL | 0.41 |
| Two-year contract | Month-to-month | 0.22 |

All of these are statistically significant at the 0.1% level.

### Choosing a threshold

Customers at or above the threshold are flagged as likely to churn. Lowering it catches more churners but flags more customers who would have stayed. Test-set results for Model 3:

| Threshold | Accuracy | Churners caught (TPR) | Non-churners flagged (FPR) |
|---|---|---|---|
| 0.1 | 61.2% | 93.8% | 50.5% |
| 0.3 | 75.1% | 73.8% | 24.5% |
| 0.5 | 78.9% | 47.4% | 9.7% |
| 0.7 | 77.1% | 18.5% | 1.7% |

### Profit assumptions

A 20% discount is assumed to halve a customer's probability of churning.

| Outcome | Profit per customer |
|---|---|
| No discount, customer stays | $1,000 |
| Discount offered to a customer who would have stayed | $800 |
| No discount, customer churns | $0 |
| Discount offered to a customer who would have churned | $400 (expected) |

For a customer with churn probability `p`, a discount is worth `800 - 400p` and no discount is worth `1000(1 - p)`. The discount is better when `p > 1/3`.

## Limitations

- **Assumed payoffs:** the profit results depend on the discount halving churn and on fixed profits per customer. Neither is estimated from the data.
- **Association, not causation:** the coefficients show which customers tend to churn, not what would happen if, for example, a customer changed contract.
- **Ad hoc feature selection:** features were removed based on their significance, which makes the final model's significance levels less reliable.
