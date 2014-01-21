## The X axis should be "1-Specificity" instead of "Specificity"

This is not a bug! Instead, it stems from a limitation in most statistical tools that prevent plotting specificity from 1 to 0. So instead, they plot 1-specificity from 0 to 1. Which is exactly the same thing. It is just about the labeling of the axis.

R doesn't have this limitation, so it is more logical to use the first version: decreasing specificity. It saves you a few subtractions. If you were using pROC in S+, you would have the other version. 

If you really wish to have the "old-style" 1-Specificity from 0 to 1 you can use the `legacy.axis` argument to the plot function. See `?plot.roc` for more details.

## I have a GLM/SVM/PLS/Whatever model, how can I analyze it with pROC?

You need to use the `predict()` function to get predictions that can be passed to pROC (as the `predictor` argument).

## Can I create a ROC curve with two predictors? Can I adjust fixed / random effects in pROC?

Not directly, but you can! You need to use a modeling function (such as `glm()`) or package (such as [lme4](http://cran.r-project.org/web/packages/lme4/)); fit and check the model, then use the `predict()` function to get predictions that can be passed to pROC (as the `predictor` argument).

## My dataset is huge. Can I use pROC?

It depends. The initial call to the `roc()` function has a complexity of O(n²). More precisely of O(n**t*), where *t* is the number of thresholds that can be measured in your data. So if your predictor can take only a few possible values, you should be able to build ROC curves with n > 1,000,000 observations in a few seconds. If your data is continuous or nearly continuous, however, as little as n = 10,000 will already take a few seconds to compute.

A new version is currently being tested (and available from GitHub) that has a complexity of O(n). It is able to handle much bigger datasets (n > 100,000 in a few seconds). There is no time gain anymore for dataset with a small *t*.

DeLong's implementation in pROC (in `ci.auc()`, `roc.test()`, `cov()` and `var()`) has a large memory footprint and O(#controls * #cases). If you want to run one of these functions with 10,000 observations or more, consider the use of bootstrap instead.

## Can I compute the confidence interval of the best threshold of the curve (not its SE/SP)?

Yes you can since pROC 1.6 and its `ci.coords` function. For instance:

    > ci.coords(aSAH$outcome, aSAH$s100b, x="best", input = "threshold", ret="threshold")
    95% CI (2000 stratified bootstrap replicates):
               2.5%   50%  97.5%
    threshold 0.115 0.205 0.4854

There is 95% chance that the optimal threshold lies between 0.115 and 0.4854.