# House Price Prediction: Data Report

Tobenna Okeke

## Summary

A random forest predicts sale price well, but the random validation split overstates it. When identical listings are kept on one side of the split, mean absolute error (MAE) is **$22,392** (R² 0.89), not $7,640 (R² 0.93). The result also depends heavily on `Price_USD`.

## The problem

Predict a home’s sale price (Amount_USD) from listing details.

- 19,029 training listings and 6,344 test listings
- Six locations: Ahmedabad, Bangalore, Mumbai, Thane, Navi Mumbai, Nagpur
- Metrics: mean absolute error (MAE) and R²

## Data quality

Many fields are sparse, and many rows repeat.

- Society 65% missing, Car Parking 62%, Carpet Area 54%
- Super Area 47% missing; Dimensions and Plot Area entirely empty
- 12,519 training rows are exact duplicates of an earlier row
- Area values mix sqft, sqyrd and sqm

## Where the listings are

Training rows by city (duplicates included).

| Item | Value |
|---|---:|
| Ahmedabad | 9,513 |
| Bangalore | 7,526 |
| Thane | 736 |
| Mumbai | 706 |
| Navi Mumbai | 276 |
| Nagpur | 272 |

## Price differs sharply by city

Median price, USD.

| Item | Value |
|---|---:|
| Mumbai | $240,964 |
| Navi Mumbai | $105,603 |
| Bangalore | $102,410 |
| Thane | $86,747 |
| Ahmedabad | $84,337 |
| Nagpur | $61,446 |

## Preparation

What the notebook does.

- Converts text to numbers and areas to square feet
- Extracts floor number and total floors
- Drops sparse and text columns, including Carpet Area
- Fills gaps (median or mode), trims the top 1% of prices, one-hot encodes

## Modelling: notebook results

Random forest looks far stronger than linear regression.

- Linear regression: MAE $32,250, R² 0.72 (on training data)
- Random forest: MAE $2,812, R² 0.99 (on training data)
- Random forest on a random 20% hold-out: MAE $7,640, R² 0.93
- The notebook rightly flags the training score as overfitting

## A hidden problem: duplicates

67% of random validation rows had identical inputs in training.

- The model can recall these listings instead of predicting them
- Fix: keep identical listings on the same side of the split
- Hold-out error then rises from about $7,700 to $22,400

## Honest random forest error

MAE on hold-out, USD (lower is better).

| Item | Value |
|---|---:|
| Predict the average | $75,775 |
| Without Price_USD | $58,205 |
| Notebook features | $22,392 |
| Adds price x area | $16,067 |

## What drives the model

Feature importance, grouped split.

| Item | Value |
|---|---:|
| Price_USD | 42.6% |
| Bathroom | 40.9% |
| Floor number | 5.9% |
| Super area | 4.8% |
| Total floors | 2.3% |

## The Price_USD question

It appears to be price per unit area.

- Price_USD x area is often very close to the sale price (median ratio 1.01)
- Without it, R² falls from 0.89 to 0.45
- Use it only if it is known before the sale price is

## Next steps

In order of priority.

- Use grouped cross-validation as the headline score
- Decide whether Price_USD is allowed
- Fill missing Super Area from Carpet Area, then add price x area
- Fit imputation and outlier limits on the training fold only
- Predict test_inputs.csv and save the submission

## Model comparison

| Test | Random split MAE | Grouped split MAE | Grouped R² |
|---|---:|---:|---:|
| Average price baseline | $63,363 | $75,775 | n/a |
| Linear regression | $31,973 | $42,827 | 0.69 |
| Random forest | $7,695 | $22,392 | 0.89 |
| Random forest without Price_USD | $16,112 | $58,205 | 0.45 |
| Random forest with price x area | $6,334 | $16,067 | 0.94 |

## Method and limits

- Extra tests recreate the notebook's preparation, with medians taken from the training fold, so figures differ slightly from the notebook's.
- The 99th percentile trim is applied before splitting, so the scores exclude the most expensive homes.
- Grouped results come from one 80/20 split with one random seed. Cross-validation is needed before quoting them as final.
- Near-duplicate listings may remain, so even the grouped score could be optimistic.
- The notebook does not yet produce predictions for the test file.
