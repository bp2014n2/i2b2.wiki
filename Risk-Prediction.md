## Table of contents

- [Roadmap](#roadmap)
- [Theory](#theory)
- [Implementation in R](#implementation-in-r)
- [Model validation](#model-validation)
  - [ROC curve](#roc-curve)
    - [Area Under the Curve](#area-under-the-curve)
  - [Precision/Recall curve](#precisionrecall-curve)
  - [Positive Predict Value](#positive-predict-value)

## Roadmap

1. ✓ Develop (and validate) formula to predict values for fixed data set and model using glmnet
2. ✓ Develop API to access all patients in R and build model with fixed features
3. ✓ Let the user configure target used by dropping concepts
4. ✓ Let the user drop patient sets (more than one?) for which target should be predicted (fixed features)
5. ✓ Transform formula using [[speedglm]]
6. ✓ Provide more inputs (Dates, custom Patient sets, ...)
7. Transform API to using CRC-Cell in Java (or at least REST-CRC-API in R)
8. (✓) Let the user configure the features used by dropping concepts
9. ✓ Let the user drop a patient set acting as our model
10. (optional: Optimize)

## Theory

We can use our observations from the past and use the knowledge about certain consequences to predict occurrences of those consequences in the future.
Consider we're having a matrix with m columns for features we're dealing with and one column which defines our target (boolean value). There is one row for each patient we're investigating. This is supposed to be our model

| patient | feature1 | feature2 | ... | featureN | target |
| ------- | -------- | -------- | --- | -------- | ------ |
|       1 |    FALSE |       23 | ... |    FALSE |   TRUE |
|       2 |     TRUE |       47 | ... |    FALSE |  FALSE |
|     ... |      ... |      ... | ... |      ... |    ... |
|       n |     TRUE |       43 | ... |     TRUE |  FALSE |

With the technique of logistic regression we now try to predict the target vector for another set of observations.

If we have our feature matrix and target vector, we can fit the model and target to calculate coefficients for each of the features. For our new data, we want to predict the target for, we just need to multiply the matrix with the coefficients and apply the sigmoid function to get values between 0 and 1. These are our probabilities for occurence of our target for the new data.

![Sigmoid function](http://upload.wikimedia.org/wikipedia/commons/5/53/Sigmoid-function-2.svg)

## Implementation in R

For code look [here](https://github.com/bp2014n2/i2b2/tree/log_reg/reportScripts/Logistic%20Regression)

## Model validation

### ROC curve

A ROC curve plots the proportion between false positive rate & true positive rate.

#### Area Under the Curve

The Area Under the Curve (AUC) gives us the area under the ROC curve.

### Precision/Recall curve

A Precision/Recall curve plots the proportion between positive predict value & true positive rate.

### Positive Predict Value

The Positive Predict Value (PPV) gives us the rate of true positive in regard of all positive predictions. For our Use Case we measure PPV for the top 10% of our prediction.