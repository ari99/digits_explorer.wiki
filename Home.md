Welcome to the digits_explorer wiki!

The purpose of this project is to demonstrate various data science techniques using [pandas](http://pandas.pydata.org/), [scikit-learn](http://scikit-learn.org/stable/), and [xgboost](https://github.com/dmlc/xgboost) .
Some of the demonstrated techniques include:
* Using GridSearchCV to find optimal parameters for xgboost.
* Plotting log output from grid search to visualize how each parameter relates to accuracy.
* Using RandomizedSearchCV to find optimal parameters.
* Using VotingClassifier, a voting ensemble method, to combine the results from different models.

***

This project uses data from the Kaggle [Digit Recognizer](https://www.kaggle.com/c/digit-recognizer) competition.  
  
I demonstrate 3 techniques for actual submissions to the competition.   
Here I list the 3 techniques and the corresponding public leaderboard results:  
  

**Logistic regression after using StandardScaler and KernelPCA on the data.**  
Rank:803 Accuracy:0.95714 Percentile:72%

**Extreme gradient boost with parameters tuned via grid searching:**  
Rank:462 Accuracy:0.97271 Percentile:42%

**Voting ensemble:**  
Rank:396 Accuracy:0.97657 Percentile:36%


