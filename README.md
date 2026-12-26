# Energy app analytics: EV registration and customer churn

Charles Plumridge

**Product Analytics | Statistical Inference | Applied Machine Learning**

[EV Registration Clicks](notebooks/1_product_analytics.ipynb) • [Monthly Churn Prediction](notebooks/2_predictive_modeling.ipynb)

Did moving the **Register your EV** button make customers less likely to click it? Can recent app activity help a retention team decide which accounts to review? These two case studies use synthetic data from an energy app to investigate both questions.

## What the data show

- **A smaller share of new users explains most of the fall in the EV click rate.** The rate fell from **18.1% in April-June to 3.4% in October-December 2022**. Adjusting for app tenure (time since first download) reduces the estimated decline from **14.6 to 2.2 percentage points**, leaving the effect of button placement uncertain.

- **Adding recent app activity did not improve churn prediction.** In the January-March 2023 test, the tenure-only and tenure-and-activity models each flagged **7 of 18 eligible closures** by selecting the highest-risk 10% of eligible customers each month, a **3.9-fold lift** over random selection. Tenure alone performed better across the full risk ranking.

- **Earlier scoring flagged more closures at the same workload.** During validation, reducing minimum app tenure from 90 to 30 days increased closures flagged by **31%** for tenure alone and **50%** for tenure and activity. These findings require confirmation on unseen data.

- **Two experiments could inform business decisions.** Randomised tests could establish whether button placement affects completed EV registrations and whether targeted retention offers prevent enough closures to justify their cost.

## Techniques demonstrated

- **Cohort analysis and direct standardisation** - Compare 30-day EV click rates by download month and adjust monthly click rates for differences in app tenure.
- **Hypothesis testing and confidence intervals** - Test whether EV click rates differed before and after the update and estimate the range of plausible changes.
- **Logistic regression and cubic splines** - Compare EV click odds across app versions and check how the result changes when tenure is modelled more flexibly.
- **Time-based feature engineering and leakage prevention** - Build features from past app activity and verify that changing future records leaves them unchanged.
- **Regularised logistic regression and gradient boosting** - Compare how well the models rank customers by churn risk using expanding-window validation.
- **Model evaluation and calibration** - Measure how many closures the team could flag at a fixed review capacity and compare predicted risks with observed closure rates.
- **Bootstrapping and grouped permutation importance** - Estimate uncertainty in model performance and measure how shuffling related features affects the churn risk ranking.

**Tools** - Python, pandas, NumPy, scikit-learn, statsmodels, SciPy, Matplotlib and Seaborn.

## Explore the analysis

| Notebook | Focus |
|---|---|
| [Product Analytics: EV Registration Clicks](notebooks/1_product_analytics.ipynb) | Compare users at similar stages of app use, follow new downloaders for 30 days and compare app versions during rollout. |
| [Applied Machine Learning: Monthly Churn Prediction](notebooks/2_predictive_modeling.ipynb) | Compare logistic regression and gradient boosting with simple baselines, then use three months of unseen data to evaluate the retention team's monthly review list. |

Both notebooks run independently and include executive summaries, saved results and recommendations.

## Data

Four CSV files describe 3,000 customers.

| File | Contents |
|---|---|
| `data/app-download.csv` | 3,001 downloads across 3,000 customers |
| `data/app-events.csv` | 10,366 recorded app interactions |
| `data/acct-close.csv` | 366 account closure dates |
| `data/customer-profile.csv` | Tariff, payment method and estimated usage, without historical timestamps |

The data are used with permission and run from January 2022 into April 2023. Both analyses end on **31 March 2023** because April may be incomplete. App tenure starts at the first download. The supplier’s account opening dates are unavailable.

Both notebooks check how records link across files and flag app events before first download or from the account closure date onwards. The churn notebook tests for leakage by changing future records and checking that earlier predictors stay the same. Undated profile details appear only in a separate development comparison.

## Running the notebooks

Use **Python 3.12** (tested with 3.12.4). Install the dependencies from the repository root.

```bash
python -m pip install -r requirements.txt
```

Open either notebook in Jupyter or VS Code, select that Python environment and run all cells in order. The notebooks read the included CSV files from `../data`, relative to the `notebooks` directory.
