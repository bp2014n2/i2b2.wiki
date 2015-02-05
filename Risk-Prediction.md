## Roadmap

1. Develop (and validate) formula to predict values for fixed data set and model
2. Develop API to access all patients in R and build model with fixed features
3. Let the user drop patient sets (more than one?) for which target should be predicted (fixed features)
4. Let the user configure the features and target used by dropping concepts
5. (optional: Optimize patient set loading (DB vs. R), optimize model and prediction computation)
6. (optional: Let the user drop a patient set acting as our model)

## Theory

We can use our observations from the past and use the knowledge about certain consequences to predict occurrences of those consequences in the future.
Consider we're having a matrix with m columns for features we're dealing with and one column which defines our target (boolean value). There is one row for each patient we're investigating. This is supposed to be our model

| patient | feature1 | feature2 | ... | featureN | target |
| ------- | -------- | -------- | --- | -------- | ------ |
|       1 |    FALSE |       23 | ... |    FALSE |   TRUE |
|       2 |     TRUE |       47 | ... |    FALSE |  FALSE |
|     ... |      ... |      ... | ... |      ... |    ... |
|       n |     TRUE |       43 | ... |     TRUE |  FALSE |

With the technique of logistic regression we now try to predict the target vector for another set of observations

## Implementation in R

[Paper from Stanford] (http://web.stanford.edu/~hastie/glmnet/glmnet_alpha.html)

Because the data we deal with will be rather large and computation an expensive but easy to parallelize process, we will use two packages: `doMC` for parallelization and `Matrix` for sparse matrices which save memory usage. A package providing logistic regression functionality is `gmlnet`.

This is a sample implementation with fixed data

~~~ R

# required packages needed, must be installed first
require(glmnet)
require(Matrix)
require(doMC)

# we want up to four cores to be used for parallel computation
registerDoMC(cores=4)

# define our matrix sizes
feature.total=3
model.observations.total=6
newdata.observations.total=4

# sample data used
#
# model:
# | # | f1 | f2 | f3 | t |
# |---|----|----|----|---|
# | 1 |  1 |  0 |  0 | 1 |
# | 2 |  1 |  0 |  0 | 1 |
# | 3 |  0 |  1 |  0 | 0 |
# | 4 |  0 |  0 |  0 | 0 |
# | 5 |  0 |  1 |  0 | 0 |
# | 6 |  1 |  0 |  0 | 1 |
#
# observations to be predicted:
# | # | f1 | f2 | f3 |
# |---|----|----|----|
# | 1 |  1 |  1 |  1 |
# | 2 |  0 |  1 |  0 |
# | 3 |  0 |  1 |  0 |
# | 4 |  0 |  0 |  0 |

model.observations.data=c(1,1,0,0,0,1,0,0,1,0,1,0,0,0,0,0,0,0)
model.target.data=c(1,1,0,0,0,1)
newdata.observations.data=c(1,0,0,0,1,1,1,0,1,0,0,0)

# sparse matrices only store values different from a default value (usually 0)
# we can assume that most of our values are 0 (FALSE)
model.observations=Matrix(model.observations.data,model.observations.total,feature.total,sparse=TRUE)
model.target=Matrix(model.target.data,model.observations.total,1,sparse=TRUE)
newdata.observations=Matrix(newdata.observations.data,newdata.observations.total,feature.total,sparse=TRUE)

# compute the fit model using multiple cores
# this is the actual logistic regression process

# fit=cv.glmnet(model.observations,model.target,parallel=TRUE, family="multinomial", type.multinomial = "grouped")
# gives error "Error in apply(nz, 1, median) : dim(X) must have a positive length"
fit=cv.glmnet(model.observations,model.target,parallel=TRUE, family = "binomial", type.measure = "class")

# predict probabilities for target vector
prediction=predict(fit,newx=newdata.observations, type = "response")

# print result
print(prediction)
~~~

This outputs

| # |    target |
|---|-----------|
| 1 | 0.6217683 |
| 2 | 0.3782317 |
| 3 | 0.3782317 |
| 4 | 0.3782317 |

This means that it's 62.2% likely the target occurs for patient 1. For the others there is only a small chance of 37.8%. This seems very likely because there is a certain relations between feature1 and the target in our model. Anyway, for more accurate and relevant results we should consider to use larger data sets for our model computation.