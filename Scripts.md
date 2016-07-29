## Logistic Regression  

digits_logistic_regression_final.py  
Creates a submission file using standardization and kernel principal component analysis preprocessing and a logistic regression model.  
digits_pipelines_searchcv_lr.py  
Uses a randomized search to find optimal parameters for the kernel principal component analysis and logistic regression used in digits_logistic_regression_final.py .  
  
## Xgboost  
  
digits_xgb_gridsearch.py
Does a grid search to find optimal parameters for xgboost.  
digits_xgb_final.py  
Creates a submission file using xgboost with parameters found by digits_xgb_gridsearch.py.  

## Voting Ensemble  

digits_voting_ensemble_explore.py  
Outputs the accuracy of different estimators and their combined voting ensemble accuracy. This script can be used to see if an estimator increases or decreases the accuracy of the ensemble.  
digits_voting_ensemble_final.py  
Creates a submission file using various estimators combined using voting ensemble.  

