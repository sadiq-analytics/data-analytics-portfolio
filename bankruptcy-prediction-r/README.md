# Predicting bankruptcy in R

**The question:** can a simple, explainable model flag firms at risk of bankruptcy from their financial ratios?

## Approach

1. Used the [Taiwanese bankruptcy dataset](https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction) (UCI): 6,819 firms.
2. Kept the 10 ratios most correlated with bankruptcy and scaled them to 0-1.
3. Sampled 1,500 firms for training and 500 for testing.
4. Compared weighted mean, power mean and ordered weighted averaging (OWA) models.

## Results

| Model | Training RMSE | Training mean abs. error | Pearson |
|---|---|---|---|
| Weighted mean | 0.1734 | 0.0733 | 0.2061 |
| Power mean (all five settings) | 0.1734 | 0.0733 | 0.2061 |
| **OWA (chosen)** | **0.1716** | **0.0719** | **0.2460** |

**On the 500 test firms, OWA scored an RMSE of 0.577 and a mean absolute error of 0.560.**

## What I take from it now

- Test error was more than three times the training error, so I would not use this model.
- The weighted and power means gave identical results because all the weight went to one ratio.
- Few firms in the data went bankrupt, so RMSE can look good while the model misses them.

**Next time:** balance the classes, compare against logistic regression, and report recall and precision instead of RMSE alone.

Models were fitted with the AggWaFit R functions supplied by Deakin University, which are not included here.
