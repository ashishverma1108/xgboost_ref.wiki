Welcome to the xgboost_ref wiki!


1. XGBoost doesn't work with categorical variables in their nascent form. You will have to come up with a scheme to convert each categorical variable into numerical. This could be on hot coding or something like it.
2. Ensure you take into account treating NAs. This might not be required in all cases because XGBoost is capable of handling these cases internally 
3. 