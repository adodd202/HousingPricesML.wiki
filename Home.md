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
   * Keep cleaning for all
   * Roger - PCA, RF, choose important features, and have explanations
   * Peter - time series analysis, look at mean, median, range, blah
   * Michael - time series (w/ Peter)
   * Andrew - clean, work with Roger, choose important features, make a model
