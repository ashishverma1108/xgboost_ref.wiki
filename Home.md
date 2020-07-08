Welcome to the xgboost_ref wiki!


1. XGBoost doesn't work with categorical variables in their nascent form. You will have to come up with a scheme to convert each categorical variable into numerical. This could be on hot coding or something like it.
2. Ensure you take into account treating NAs. This might not be required in all cases because XGBoost is capable of handling these cases internally 
3. Default base learners of xgboost are tree ensembles. The Tree ensemble model is a set of Classification and Regression Trees(CART). Trees are grown one after another, attempts are made to reduce mis-classification rate in each subsequent iteration.


4. XGBoost also supports regularization parameters to penalize models as they become more complex and reduce them to simple (parsimonious) models.
* gamma: controls whether a given node will split based on the expected reduction in loss after the split. A higher value leads to fewer splits. Supported only for tree-based learners.
* alpha: L1 regularization on leaf weights. A large value leads to more regularization.
* lambda: L2 regularization on leaf weights and is smoother than L1 regularization.

5. Set base learners, set the booster parameter to either gbtree (default),gblinear or dart.