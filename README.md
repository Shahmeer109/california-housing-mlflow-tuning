# **California House Price Prediction \& Tuning**



### **Overview**



This repository features a regression project using the California Housing dataset to demonstrate advanced MLflow capabilities, specifically focusing on automated hyperparameter tuning and run comparison.



### **Key Features**



#### Hyperparameter Tuning: 



Utilizes GridSearchCV to optimize a RandomForestRegressor across parameters like n\_estimators, max\_depth, and min\_samples\_split.



#### Metric Tracking: 



Automatically logs the Mean Squared Error (MSE) and the specific "best" parameters identified during the grid search.



#### Conditional Registration: 



Includes logic to register the model to the MLflow Model Registry only when using a non-file tracking URI (e.g., a remote server).



#### Artifact Storage: 



Saves the trained Scikit-Learn model as an MLflow artifact with a defined input signature for reproducibility.



### **Technical Workflow**



#### Exploratory Data Analysis: 



Loads the California Housing data and organizes it into a Pandas DataFrame for regression analysis.



#### Grid Search Integration: 



Executes a multi-run tuning process where every candidate combination is evaluated via 3-fold cross-validation.



#### Optimal Model Logging: 



Identifies the best-performing estimator and logs it to the MLflow server at http://localhost:5000.Results 



### Summary: 



Outputs the final $MSE$ and best hyperparameter configuration to the console for immediate verification.

