## The X axis should be "1-Specificity" instead of "Specificity"!

This is not a bug! 

Most statistical tools cannot plot specificity from 1 to 0, so instead they plot 1-specificity from 0 to 1. This results in exactly the same plot, just with a different labelling of the axis.

R doesn't have this limitation, and `pROC` plots specificity from 1 to 0, saving you from doing a few subtractions when you look at the plot. If you are using pROC in S+, you only have the choice to plot 1-specificity. 

If you are concerned that your reviewers will be confused and really wish to have the "old-style" 1-Specificity from 0 to 1, or if you plan to change the axis label to "False Positive Rate" (which is really 1-specificity), you can use the `legacy.axis` argument to the plot function. See `?plot.roc` for more details.

## I have a GLM/SVM/PLS/<INSERT YOUR FAVORITE MODEL HERE> model, how can I analyze it with pROC?

You need to use the `predict()` function to get predictions that can be passed to pROC (as the `predictor` argument).

Specifically you need to get a single vector of numeric predictions. In some cases you may have to add pass ` type="probabilities"` or something similar to the `predict` function (to get probabilities instead of the binary response), sometimes you may to have select one of the column of the returned matrix (if `predict` returns a matrix of class probabilities). Read the documentation of the package you're using and look at your results to find out what to do exactly.

## Can I create a ROC curve with two predictors? Can I adjust fixed / random effects in pROC?

Not directly, but you can! You need to use a modeling function (such as `glm()`) or package (such as [lme4](http://cran.r-project.org/web/packages/lme4/)); fit and check the model, then use the `predict()` function to get predictions that can be passed to pROC (as the `predictor` argument).

## When I resample or randomize my dataset I get an biased AUC > 0.5. How come?

This is because pROC tries to auto-detect the direction of the decision due to the default value of `direction="auto"`. The decision is based on the median of the groups instead of the AUC directly, so you the effect may not be 1:1, but you should expect to obtain AUC > 0.5 on average.

Whenever you are resampling with pROC you need to explicitly pass an explicit value to `direction`, either `direction="<"` or `direction=">"`. I also recommend taking a minute to set the `levels` (value of the `response` for controls and cases, respectively) argument explicitly too.

A future version of pROC will be more verbose and print a message when auto-detecting the direction.

## My dataset is huge. Can I use pROC?

A large effort has been made to render pROC more efficient with large ROC curves. An algorithm with complexity of O(n) has been rolled out with pROC 1.6 and can be used with `algorithm=2` argument to `roc`

    system.time(roc(round(runif(1E6)), rnorm(1E6), algorithm=2))

This only takes about 20 seconds on my laptop machine. The DeLong test has also been made more efficient and the memory footprint was removed.

If your dataset is much larger, it might help to use the old algorithm that goes in O(n**t*), where *t* is the number of thresholds that can be measured in your data. You can reduce the number of thresholds by rounding your predictor so that if you keep about a 1000 unique predictor values you still get a good approximation of your ROC curve. Use `algorithm=3` for a faster C++ implementation with [Rcpp](`algorithm=3`).

    system.time(roc(round(runif(1E6)), round(rnorm(1E6), digits=1), algorithm=3))

You can play around with `algorithm=0` that runs a [microbenchmark](http://cran.r-project.org/web/packages/microbenchmark/) and chooses the fastest algorithm for your data.

## Can I compute the confidence interval of the best threshold of the curve (not its SE/SP)?

Yes you can since pROC 1.6 and its `ci.coords` function. For instance:

    > ci.coords(aSAH$outcome, aSAH$s100b, x="best", input = "threshold", ret="threshold")
    95% CI (2000 stratified bootstrap replicates):
               2.5%   50%  97.5%
    threshold 0.115 0.205 0.4854

There is 95% chance that the optimal threshold lies between 0.115 and 0.4854.

## The functions are giving me weird error messages I don't understand

Several packages on CRAN provide alternative `roc` or `auc` functions. These packages can interfere with pROC, especially if they are loaded later in the session (and hence appear earlier in the search path).

For instance, here are a few messages you may see if you have the `AUC` package loaded:
> Not enough distinct predictions to compute area under the ROC curve.
>
> Error in roc(outcome ~ ndka, data = aSAH) : unused argument (data = aSAH)

If that happens, you should unload the package by typing `detach("package:AUC")`. Alternatively you can refer to the pROC version of the function specifically through their namespace:

    pROC::auc(pROC::roc(aSAH$outcome, aSAH$ndka))

Here is a list of packages providing `roc`, `auc` and `ci` functions which will hide pROC's functions if the package is loaded after pROC:

<table class='sortable' style='border-collapse: collapse; margin-top: 1em; margin-bottom: 1em;' >
<thead>
<tr>
<th style='border-bottom: 1px solid grey; border-top: 2px solid grey; text-align: center;'>Package</th>
<th style='border-bottom: 1px solid grey; border-top: 2px solid grey; text-align: center;'>roc</th>
<th style='border-bottom: 1px solid grey; border-top: 2px solid grey; text-align: center;'>auc</th>
<th style='border-bottom: 1px solid grey; border-top: 2px solid grey; text-align: center;'>ci</th>
</tr>
</thead>
<tbody>
<tr>
<td style='text-align: center;'>analogue</td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/analogue/html/roc.html">Generic</a></td>
<td style='text-align: center;'></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>asbio</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/asbio/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>AUC</td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/AUC/html/roc.html">Not Generic</a></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/AUC/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>aucm</td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/aucm/html/roc.html">NA</a></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/aucm/html/auc.html">NA</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>cutpointr</td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/cutpointr/html/roc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>distillery</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/distillery/html/ci.html">Generic</a></td>
</tr>
<tr>
<td style='text-align: center;'>enrichvs</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/enrichvs/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>epiDisplay</td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/epiDisplay/html/roc.html">NA</a></td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/epiDisplay/html/ci.html">Generic</a></td>
</tr>
<tr>
<td style='text-align: center;'>esvis</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/esvis/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>FFTrees</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/FFTrees/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>flux</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/flux/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>fmsb</td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/fmsb/html/roc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>gmodels</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/gmodels/html/ci.html">Generic</a></td>
</tr>
<tr>
<td style='text-align: center;'>grpreg</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/grpreg/html/auc.html">NA</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>hutils</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/hutils/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>kulife</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/kulife/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>longROC</td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/longROC/html/roc.html">Not Generic</a></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/longROC/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>MAMSE</td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/MAMSE/html/roc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>MESS</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/MESS/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>Metrics</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/Metrics/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>MXM</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/MXM/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>ncvreg</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/ncvreg/html/auc.html">NA</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>NEArender</td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/NEArender/html/roc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>PK</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/PK/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>precrec</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/precrec/html/auc.html">Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>PresenceAbsence</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/PresenceAbsence/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>radiant.model</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/radiant.model/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>RMediation</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/RMediation/html/ci.html">Not Generic</a></td>
</tr>
<tr>
<td style='text-align: center;'>sdm</td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/sdm/html/roc.html">Generic</a></td>
<td style='text-align: center;'></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>SDMTools</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/SDMTools/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>spatstat</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/spatstat/html/auc.html">Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='text-align: center;'>StatMeasures</td>
<td style='text-align: center;'></td>
<td style='text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/StatMeasures/html/auc.html">Not Generic</a></td>
<td style='text-align: center;'></td>
</tr>
<tr>
<td style='border-bottom: 2px solid grey; text-align: center;'>survMisc</td>
<td style='border-bottom: 2px solid grey; text-align: center;'></td>
<td style='border-bottom: 2px solid grey; text-align: center;'></td>
<td style='border-bottom: 2px solid grey; text-align: center;'><a href="http://finzi.psych.upenn.edu/R/library/survMisc/html/ci.html">Generic</a></td>
</tr>
</tbody>
</table>

To get an updated list, run `inst/extra/sos_clashes.R`. It may be needed to start R with `export R_MAX_NUM_DLLS=1000` to be able to run the script.