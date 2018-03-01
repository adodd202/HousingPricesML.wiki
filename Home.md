# Welcome to the HousingPricesML wiki!

## 2/20/18 Meeting Notes:

### Approaches:

1. Cleaning
   * Value imputation
   * Deleting missing row/columns
   * Modeling variable interactions
   * Visualization (plots of independent variables versus prices, boxplots, scatterplots)
   * PCA
   * tSNE
   * Boxplots
   * Scatterplots
   * Fixing abnormal data/outliers
2. Research
   * How do housing prices get decided on in industry?
   * Have similar projects been done before?
   * Do any of the kernels have information (feature engineering, value imputation) that we missed
3. Modeling (in order of my best guess at RMSE, worst to best)
   * Multivariable (.18?)
   * One tree with pruning (for comparison perhaps) (.17?)
   * Random Forests (.14?)
   * Boosting (.08?)
   * Stacking - stacking models is similar to random forest, it’s combining and getting improvement via voting.
4. Presentation
   * What do we want to talk about?
All the models?
Pros and cons of each model (interpretability, accuracy on test set)

## 2/20/18 Evening Meeting Notes:
   * Goal is to clean data by Thursday evening.


## 2/23/18 Meeting Notes:
   * Keep cleaning for all if not done completely (get to the point of matching R class code)
   * Roger - PCA, RF, choose important features, and have explanations
   * Peter - time series analysis, look at mean, median, range (boxplot?). Look at time-series correlation between FRED and df prices.
   * Michael - time series (w/ Peter), look at median mean, boxplot, etc. Look at correlation between FRED and df prices.
   * Andrew - work with Roger, choose important features, make a model

## 2/24/18 Meeting with Peter and Andrew:
   * Andrew will make list of features (ones that are dealt with, and ones with are not)

## 2/26/18 Meeting Notes
Dimensionality reduction:
    * PCA
    * Random forest 
Which cleaned dataset do we want to use
    * Choose which models we want to use
    * How to stack them (wait until Friday/the end)
* If we are developing a model, use Andrew’s data.
    * If new dataset comes in, we can just replace it
We do have 4 models, but not optimized. Stack the few best or all of them?
    * Combining multiple models that have different approaches. What is the point of stacking models with 70-90 instead of 
      just the 90s? 
          * Combination of model optimization and stacking. Have a framework by Friday or so to put our models 
            through.
     * Cross validation after stacking?	
         * Unclear. If we do stacking everything, or permutation of the ways to stack, we should do cross validation. Want 
           to develop a pipeline to stack. 
     * Create a function. Def stack(model1 model2 ,etc). then outputs the answers. For each model, we cross validate to 
       optimize the model. After we stack, we then do 20 different ways to stack, then we cross validate.
Clustering 
    *  If we can cluster, then can apply n different models. Make a table to graph 

TO DO:
1. Dropping variables that have zero or near zero correlation to SalePrice

1.5. Dropping redundant columns and/or columns that features have already been made of.    Dropping original columns if they have been made into dummy columns/one hot encoded

2. A) Using the scree plot (made by the lovely Andrew Dodd), we shall do a grid search on random forest for 127-150 features.
* We are using 127-150 features because the scree plot states that 127-150 PC explains 90-95% of the variance. This task might be pretty huge, so we might divide it among our computers. Help speed up the computation time.

2. B) Using Roger's clustering SLC/CLC analysis, we will see which clusters are most closely linked and merge them together.
3. With the most important features selected, we can run our linear models. Need to do this because linear regs suffer from multi-colinearity, which could explain why we are getting bad/negative results. 

Stretch Goals:
* Clustering the variables
* Develop model optimization pipeline
* Develop meta optimization pipeline for stacking 

Peter – random forest and xgboost. KFold to ensure

Goldman – Lasso and xgboost. KFold to ensure

Andrew – stacking and stacking and combining

Roger – Feature reduction and cluster(Expectation Maximum)
