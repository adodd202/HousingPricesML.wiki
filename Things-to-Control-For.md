## Drawback on models:
Linear Regressions (OLS, Lasso, Ridge, Elasticnet)
- Normality 
- Fixed by: Box-Cox and log non-normal 

Random Forest
- Impurity reduction is biased to columns with more categories
- Faces problems of multicolinearity when it comes to impact on SalesPrice
-- This is not a problem for feature selection, since our purpose is to drop similar columns. Can pose a problem if we use RF to assess impact.


## To Do:
- Inflation 
- Sale Condition (Family, Abnormal, Foreclosure, etc.)
- Understand Relationship (if any) between outliers
- Lat and Long (?)
- Gated communities
- Taxes for communities
- Education quality of nearby schools

Already Done (and notes):
- Housing market crash/FRED data on median house sales (very low correlation - not used)