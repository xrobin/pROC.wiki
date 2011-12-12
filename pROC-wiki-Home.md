## TODO list
* Comparison of 1 ROC curve (against the diagonal)
* Power tests:
* * for 1 ROC curve with var() and cov() for the given ROC, instead of passing to power.roc.test.numeric.
* * for 2 unpaired ROC curves
* Confidence interval for all coords return values (especially ppv, npv)
* Implement mean function to average ROC curves (Fawcett, section 8, algos 3 & 4)
* pAUC with DeLong
* sd function
* ci.auc delong: with qgumbel to compute interval bounds rather than qnorm
* S+ GUI for best thresholds
* update.roc function to modify a parameter (response, predictor, formula, … ?) of a roc curve
* Multiclasse:
* * CI for Multi-class AUC
* * Multiclass ROC (VUS)
* X plot (sensitivity and specificity as a function of the threshold)

If you would like a new feature to be added to the list, please [open a new issue](https://github.com/xrobin/pROC/issues)