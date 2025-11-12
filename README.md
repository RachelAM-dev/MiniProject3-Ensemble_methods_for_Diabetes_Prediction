Data sources:
Original data source: https://wwwn.cdc.gov/Nchs/Nhanes/Search/DataPage.aspx?Component=Demographics&Cycle=2013-2014
Cited data for dataset: https://archive.ics.uci.edu/dataset/887/national+health+=and+nutrition+health+survey+2013-2014+(nhanes)+age+prediction+subset
Compiled data source: https://www.kaggle.com/datasets/pooriamst/age-prediction

Machine Learning models (x7)
Baseline: Logistic Regression (linear) 
Support Vector Machines (non-linear)
Bagging, Boosting: Random Forest, AdaBoost, & GradientBoost, XGBoost
Tree: Decision Tree

Results:
Logistic Regression (with hyper-parameter tuning and threshold tuning) performed best at predicting diabetes
Best tradeoff between catching true diabetics (recall) and overall reliability (F1 score)

XGBoost performed worst, showing consistent overfitting and collapsed test performance
This model was too sensitive to the class imbalance and continued to fail to identify diabetics

SVC, AdaBoost, Random Forest, and Gradient Boost: gave mixed results. AdaBoost had non-zero recall.

Overall: Threshold tuning and explicit imbalance handling were essential to achieve usable recall and F1 for detecting diabetics.
