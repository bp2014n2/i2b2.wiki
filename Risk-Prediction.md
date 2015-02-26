## Roadmap

1. ✓ Develop (and validate) formula to predict values for fixed data set and model using glmnet
2. ✓ Develop API to access all patients in R and build model with fixed features
3. ✓ Let the user configure target used by dropping concepts
4. Let the user drop patient sets (more than one?) for which target should be predicted (fixed features)
5. Transform formula using [[speedglm]]
6. Provide more inputs (Dates, custom Patient sets, ...)
7. Transform API to using CRC-Cell in Java (or at least REST-CRC-API in R)
8. Let the user configure the features used by dropping concepts
9. Let the user drop a patient set acting as our model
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

With the technique of logistic regression we now try to predict the target vector for another set of observations

## Implementation in R

### Using our i2b2 data and speedglm

~~~ R

setwd('/home/ubuntu/i2b2/reportScripts/Logistic Regression/')
source("utils.r")
source("i2b2.r")      # i2b2-API implemented in R with direct database connection (Later in Java using CRC-Cell)
source("report.r")    # Utility methods to simulate Report-API

require(Matrix)

predictRisk <- function(model, target, newdata) {
  
  # required packages needed, must be installed first
  require(speedglm)
  
  # compute the fit model using multiple cores
  # this is the actual logistic regression process
  
  fit <- speedglm.wfit(y=target, X=model, family=binomial(), sparse=TRUE);
  
  # compute probabilities, needs validation because new implementation using speedglm

  b  <- coef(fit)
  pb <- exp(newdata%*%b)
  pb <- as.vector(pb/(1+pb))
  pb[is.na(pb)] <- 0
  pb <- data.frame(rownames(newdata), pb)
  colnames(pb) <- c('patient_num', 'probability')
  return(pb)
  
}

generateFeatureMatrix <- function(observations, features, patients) {
  model <- with(observations, sparseMatrix(i=as.numeric(match(patient_num, patients)), j=as.numeric(match(concept_cd, features)), x=as.numeric(count), dims=c(length(patients), length(features)), dimnames=list(levels(patient_num), levels(concept_cd))))
  
  rownames(model) <- patients
  colnames(model) <- features
  
  return(model)
}

generateModel <- function(dates, patient_set=-1) {
  feature_filter_vector <- c("ATC", "ICD")
  
  # observations is a list of all observations matching our criteria, here 3-digit ICD- & ATC-Codes

  observations <- getObservations(types=feature_filter_vector, dates=dates, patient_set=patient_set)
  features <- getConcepts(types=feature_filter_vector)
  patients <- getPatients(patient_set=patient_set)
  
  return(generateFeatureMatrix(observations, features, patients))
}

generateTargetModel <- function(concept, dates, patient_set=-1) {
  feature_filter_vector <- c("ATC", "ICD")
  
  concept_cd <- getConceptCd(concept)
  observations <- getObservationsForConcept(concept=concept_cd, types=feature_filter_vector, dates=dates, patient_set=patient_set)
  patients <- getPatients(patient_set=patient_set)
  
  model <- generateFeatureMatrix(observations, c(concept_cd), patients)
  return(sign(model[,1]))
}

model_year.start <- i2b2DateToPOSIXlt(report.input['Model year'])
model_year.end <- model_year.start
model_year.end$year <- model_year.end$year + 1

prediction_year.start <- i2b2DateToPOSIXlt(report.input['Prediction year'])
prediction_year.end <- prediction_year.start
prediction_year.end$year <- prediction_year.end$year + 1

target_year.start <- i2b2DateToPOSIXlt(report.input['Target year'])
target_year.end <- target_year.start
target_year.end$year <- target_year.end$year + 1

target_concept <- report.input['Target concept']
patient_set <- -1
if(nchar(report.input['Patient set']) != 0) {
  patient_set <- strtoi(report.input['Patient set'])
}

max_elem <- 100

model <- generateModel(dates=list(model_year.start, model_year.end))
new_model <- generateModel(dates=list(prediction_year.start, prediction_year.end), patient_set=patient_set)
target <- generateTargetModel(concept=target_concept, dates=list(target_year.start, target_year.end))

# print result

prediction <- predictRisk(model, target, new_model)
sorted_prediction <- prediction[order(-prediction$probability),]
rownames(sorted_prediction) <- NULL

report.output[['Information']] <- sprintf('Model: %s, Target: %s, New: %s, Target Concept: %s, Patient Set: %d', report.input['Model year'], report.input['Target year'], report.input['Prediction year'], target_concept, patient_set)
report.output[['Prediction']] <- head(sorted_prediction, max_elem)

~~~

### Old implementation using glmnet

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
# | # |    f1 | f2 | f3 | t |
# |---|-------|----|----|---|
# | 1 |  0.75 |  0 |  0 | 1 |
# | 2 |  1.00 |  0 |  0 | 1 |
# | 3 |  0.00 |  1 |  0 | 0 |
# | 4 |  0.00 |  0 |  0 | 0 |
# | 5 |  0.00 |  1 |  0 | 0 |
# | 6 |  0.40 |  0 |  0 | 0 |
#
# observations to be predicted:
# | # |    f1 | f2 | f3 |
# |---|-------|----|----|
# | 1 |  0.60 |  1 |  1 |
# | 2 |  0.30 |  1 |  0 |
# | 3 |  0.80 |  1 |  0 |
# | 4 |  0.00 |  0 |  0 |

model.observations.data=c(0.75,1.0,0,0,0,0.4,0,0,1,0,1,0,0,0,0,0,0,0)
model.target.data=c(1,1,0,0,0,0)
newdata.observations.data=c(0.6,0.3,0.8,0,1,1,1,0,1,0,0,0)

# sparse matrices only store values different from a default value (usually 0)
# we can assume that most of our values are 0 (FALSE)
model.observations=Matrix(model.observations.data,model.observations.total,feature.total,sparse=TRUE)
model.target=Matrix(model.target.data,model.observations.total,1,sparse=TRUE)
newdata.observations=Matrix(newdata.observations.data,newdata.observations.total,feature.total,sparse=TRUE)

# compute the fit model using multiple cores
# this is the actual logistic regression process

fit=cv.glmnet(model.observations,model.target,parallel=TRUE, family = "binomial", type.measure = "class")

# predict probabilities for target vector
prediction=predict(fit,newx=newdata.observations, type = "response")

# print result
print(prediction)

~~~

This outputs

| # | target_prob |
|---|-------------|
| 1 |  0.52266558 |
| 2 |  0.16759139 |
| 3 |  0.77201731 |
| 4 |  0.03569787 |

This means that it's 52.3% likely the target is TRUE for patient 1 and so on. This seems very likely because there is a certain correlation between feature1 and the target in our model. Anyway, for more accurate and relevant results we should consider using larger data sets for our model computation.