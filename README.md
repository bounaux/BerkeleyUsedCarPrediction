# Berkeley Used Car Price Prediction

A machine learning exercise that predicts used car prices from a dealership's historical inventory data, built on the Berkeley used car dataset.

## Overview

This project walks through the **CRISP-DM** (Cross-Industry Standard Process for Data Mining) framework end to end. Using a used car dealer's historical vehicle data, we train and evaluate several regression models to predict vehicle prices.

## Getting Started

1. **Unzip the data.** The raw CSV exceeds GitHub's file size limit, so it is stored as a zip file in this repo. Unzip it before running the notebook.
2. **Install dependencies.**
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the notebook.** Open the Jupyter notebook and run the cells in order.

## 1. Business Understanding

The dealer needs to price vehicles accurately: a predicted price should be as close as possible to what the vehicle is actually worth. The dealer has historical records of vehicle attributes and sale prices, which we use to train and evaluate our models.

## 2. Data Understanding

Exploring the data revealed several quality issues, documented in the notebook's code and comments:

- **Price outliers.** Some prices are $0; others are far above typical used car prices.
- **Skewed numeric features.** Price, year, and odometer readings are all skewed.
- **Missing values.** Year, odometer, and many categorical fields have gaps.

## 3. Data Preparation

**Price outliers and skew**
- Kept only vehicles priced between **$500 and $65,000**. As the price-distribution plot shows, most of this dealer's past inventory sold for under $30,000.
- Because price is right-skewed, models are trained on **log(price)** to reduce the influence of very high values. Predictions are converted back to dollars before evaluation.

**Missing numeric values (year, odometer)**
- Both features are skewed, so missing values are filled with the **median**.

**Missing categorical values**
- Where one category clearly dominates, missing values are filled with it:
  - `condition` → `fair`
  - `size` → `full-size`
- Where no category dominates, missing values are labeled `unknown`.

## 4. Modeling

Three regression models were built and trained on identical training data:

| Model | Hyperparameter tuning |
|---|---|
| Linear Regression | None |
| Lasso | Grid search with cross-validation over `alpha` |
| Ridge | Grid search with cross-validation over `alpha` |

Each model is wrapped in a pipeline with two preprocessing branches:
- **Numeric features:** median imputation for missing values
- **Categorical features:** missing values handled as `unknown`, then one hot encoded

## 5. Evaluation

All three models were evaluated on the same held-out test set.

- **Ridge — best overall.** Predictions track actual prices closely, and the model is the most resistant to large swings caused by high-priced vehicles.
- **Linear Regression — mixed.** It had the best **median absolute error**, so its typical prediction is very close to the true price. However, its **RMSE** and **MAE** were high, meaning a few expensive vehicles pull its errors up significantly. Since most of the dealer's inventory is under $30,000, this sensitivity makes it less reliable in practice.
- **Lasso — worst performer** of the three.

## Conclusion

**Ridge regression is the recommended model** for this dealer: it balances accuracy on typical vehicles with stability against price outliers.

New findings: never assume data is properly organized by the customer! During evaluation stage, we checked for factors driving price predictions and realized the vehicle model column has many vehicle financing options. In fact, many financing options directly impacting vehicle price prediction in a very strong negative way. This is reasonable, because when a dealer runs low down payment on selected vehicles, it typically indicating 2 things: first, that vehicle is being pushed off the lot, so there is likely heavy negotiation on the price. Second, these vehicles typically attract customers with low credit or less money to spend on a vehicle. 

As a suggestion to the next step, the dealer should revise his dataset and break out financing options into a separate column, so we can redesign the model to properly consider vehicle attributes and customer attributes, as both could have big impact on a vehicle's price. 




