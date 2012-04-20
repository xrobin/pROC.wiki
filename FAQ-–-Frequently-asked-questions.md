## The X axis should be "1-Specificity" instead of "Specificity"

This is not a bug! Instead, it stems from a limitation in most statistical tools that prevent plotting specificity from 1 to 0. So instead, they plot 1-specificity from 0 to 1. Which is exactly the same thing. It is just about the labeling of the axis.

R doesn't have this limitation, so it is more logical to use the first version: decreasing specificity. It saves you a few subtractions. If you were using pROC in S+, you would have the other version. 

If you really wish to have the "old-style" 1-Specificity from 0 to 1 you can use the 'legacy.axis' argument to the plot function. See ?plot.roc for more details.

## Can I create a ROC curve with two predictors? Can I adjust fixed / random effects in pROC?

No you can't. You need to use a modeling function (such as 'glm') or package (such as [lme4](http://cran.r-project.org/web/packages/lme4/)), fit and check the model, and then use the 'predict' function to get predictions that can be passed to pROC (as the 'predictor' argument).