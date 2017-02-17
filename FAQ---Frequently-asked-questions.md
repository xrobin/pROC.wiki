## The X axis should be "1-Specificity" instead of "Specificity"!

This is not a bug! 

Most statistical tools cannot plot specificity from 1 to 0, so instead they plot 1-specificity from 0 to 1. This results in exactly the same plot, just with a different labelling of the axis.

R doesn't have this limitation, and `pROC` plots specificity from 1 to 0, saving you from doing a few subtractions when you look at the plot. If you are using pROC in S+, you only have the choice to plot 1-specificity. 

If you are concerned that your reviewers will be confused and really wish to have the "old-style" 1-Specificity from 0 to 1, or if you plan to change the axis label to "False Positive Rate" (which is really 1-specificity), you can use the `legacy.axis` argument to the plot function. See `?plot.roc` for more details.

## I have a GLM/SVM/PLS/Whatever model, how can I analyze it with pROC?

You need to use the `predict()` function to get predictions that can be passed to pROC (as the `predictor` argument).

## Can I create a ROC curve with two predictors? Can I adjust fixed / random effects in pROC?

Not directly, but you can! You need to use a modeling function (such as `glm()`) or package (such as [lme4](http://cran.r-project.org/web/packages/lme4/)); fit and check the model, then use the `predict()` function to get predictions that can be passed to pROC (as the `predictor` argument).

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

Here is a list of packages providing `roc` and `auc` functions, possibly conflicting with pROC:

    library(sos)
    auc.search = findFn("auc") 
    auc.search[auc.search$Function == "auc", c("Package", "Function", "Description", "Link")]

<table class='sortable'>
	<thead>
		<tr>
		  <th style='width:40px'>Id</th>
		  <th>Count</th>
		  <th>MaxScore</th>
		  <th>TotalScore</th>
		  <th>Package</th>
		  <th>Function</th>
		  <th>Date</th>
		  <th>Score</th>
		  <th>Description and Link</th>
		</tr>
	</thead>
	<tbody>
				<tr>
				  <td>31</td>
				  <td>11</td>
				  <td>44</td>
				  <td>177</td>
				  <td>PresenceAbsence</td>
				  <td>auc</td>
				  <td>2016-12-20 14:11:58</td>
				  <td>31</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/PresenceAbsence/html/auc.html" target="_blank">
						Area Under the Curve
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>71</td>
				  <td>9</td>
				  <td>24</td>
				  <td>129</td>
				  <td>AUC</td>
				  <td>auc</td>
				  <td>2016-12-20 13:27:34</td>
				  <td>18</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/AUC/html/auc.html" target="_blank">
						Compute the area under the curve of a given performance...
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>103</td>
				  <td>8</td>
				  <td>25</td>
				  <td>87</td>
				  <td>spatstat</td>
				  <td>auc</td>
				  <td>2017-02-14 21:56:08</td>
				  <td>25</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/spatstat/html/auc.html" target="_blank">
						Area Under ROC Curve
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>110</td>
				  <td>7</td>
				  <td>61</td>
				  <td>148</td>
				  <td>PK</td>
				  <td>auc</td>
				  <td>2016-12-20 14:09:42</td>
				  <td>61</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/PK/html/auc.html" target="_blank">
						Estimation of confidence intervals for the area under the...
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>147</td>
				  <td>6</td>
				  <td>90</td>
				  <td>244</td>
				  <td>aucm</td>
				  <td>auc</td>
				  <td>2016-12-20 14:49:43</td>
				  <td>38</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/aucm/html/auc.html" target="_blank">
						AUC
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>163</td>
				  <td>6</td>
				  <td>13</td>
				  <td>47</td>
				  <td>SDMTools</td>
				  <td>auc</td>
				  <td>2016-12-20 14:27:56</td>
				  <td>13</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/SDMTools/html/auc.html" target="_blank">
						Area Under the Curve of the Reciever Operating Curve
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>169</td>
				  <td>6</td>
				  <td>11</td>
				  <td>41</td>
				  <td>StatMeasures</td>
				  <td>auc</td>
				  <td>2016-12-20 15:55:01</td>
				  <td>11</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/StatMeasures/html/auc.html" target="_blank">
						Area under curve of predicted binary response
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>215</td>
				  <td>4</td>
				  <td>41</td>
				  <td>78</td>
				  <td>precrec</td>
				  <td>auc</td>
				  <td>2017-01-29 16:01:52</td>
				  <td>41</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/precrec/html/auc.html" target="_blank">
						Retrieve a data frame of AUC scores
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>246</td>
				  <td>3</td>
				  <td>37</td>
				  <td>57</td>
				  <td>flux</td>
				  <td>auc</td>
				  <td>2016-12-20 13:42:23</td>
				  <td>37</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/flux/html/auc.html" target="_blank">
						Calculate the area under a line&#40;curve&#41;.
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>296</td>
				  <td>2</td>
				  <td>37</td>
				  <td>48</td>
				  <td>grpreg</td>
				  <td>auc</td>
				  <td>2016-12-20 13:46:22</td>
				  <td>37</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/grpreg/html/auc.html" target="_blank">
						Calculates AUC for cv.grpsurv objects
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>298</td>
				  <td>2</td>
				  <td>37</td>
				  <td>48</td>
				  <td>ncvreg</td>
				  <td>auc</td>
				  <td>2017-01-29 15:59:26</td>
				  <td>37</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/ncvreg/html/auc.html" target="_blank">
						Calculates AUC for cv.ncvsurv objects
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>302</td>
				  <td>2</td>
				  <td>34</td>
				  <td>40</td>
				  <td>enrichvs</td>
				  <td>auc</td>
				  <td>2016-12-20 13:39:03</td>
				  <td>34</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/enrichvs/html/auc.html" target="_blank">
						Function to calculate the Area Under the ROC Curve &#40;AUC&#41;
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>304</td>
				  <td>2</td>
				  <td>31</td>
				  <td>37</td>
				  <td>FFTrees</td>
				  <td>auc</td>
				  <td>2016-12-20 16:22:19</td>
				  <td>31</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/FFTrees/html/auc.html" target="_blank">
						Calculates AUC &#40;Area under the Curve&#41; using trapezoidal...
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>306</td>
				  <td>2</td>
				  <td>31</td>
				  <td>37</td>
				  <td>radiant.model</td>
				  <td>auc</td>
				  <td>2016-12-20 20:32:37</td>
				  <td>31</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/radiant.model/html/auc.html" target="_blank">
						Area Under the Curve &#40;AUC&#41;
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>312</td>
				  <td>2</td>
				  <td>29</td>
				  <td>35</td>
				  <td>Metrics</td>
				  <td>auc</td>
				  <td>2016-12-20 13:58:49</td>
				  <td>29</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/Metrics/html/auc.html" target="_blank">
						Compute the area under the ROC &#40;AUC&#41;
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>325</td>
				  <td>2</td>
				  <td>9</td>
				  <td>15</td>
				  <td>MXM</td>
				  <td>auc</td>
				  <td>2017-01-06 11:17:58</td>
				  <td>6</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/MXM/html/auc.html" target="_blank">
						ROC and area under the curve
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>353</td>
				  <td>1</td>
				  <td>15</td>
				  <td>15</td>
				  <td>MESS</td>
				  <td>auc</td>
				  <td>2016-12-20 17:41:05</td>
				  <td>15</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/MESS/html/auc.html" target="_blank">
						Compute the area under the curve for two vectors.
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>360</td>
				  <td>1</td>
				  <td>11</td>
				  <td>11</td>
				  <td>kulife</td>
				  <td>auc</td>
				  <td>2016-12-20 13:53:02</td>
				  <td>11</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/kulife/html/auc.html" target="_blank">
						Compute the area under the curve for two vectors.
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>370</td>
				  <td>1</td>
				  <td>8</td>
				  <td>8</td>
				  <td>asbio</td>
				  <td>auc</td>
				  <td>2016-12-20 14:49:12</td>
				  <td>8</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/asbio/html/auc.html" target="_blank">
						Area under a reciever operating characterisitic &#40;ROC&#41; curve
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>390</td>
				  <td>1</td>
				  <td>6</td>
				  <td>6</td>
				  <td>ModelMetrics</td>
				  <td>auc</td>
				  <td>2016-12-20 14:00:35</td>
				  <td>6</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/ModelMetrics/html/auc.html" target="_blank">
						Area Under the Curve
					</a>
				  </td>
				</tr>
			
	</tbody>
</table>

    roc.search = findFn("roc") 
    roc.search[roc.search$Function == "roc", c("Package", "Function", "Description", "Link")]

<table class='sortable'>
	<thead>
		<tr>
		  <th style='width:40px'>Id</th>
		  <th>Count</th>
		  <th>MaxScore</th>
		  <th>TotalScore</th>
		  <th>Package</th>
		  <th>Function</th>
		  <th>Date</th>
		  <th>Score</th>
		  <th>Description and Link</th>
		</tr>
	</thead>
	<tbody>
		
				<tr>
				  <td>168</td>
				  <td>5</td>
				  <td>60</td>
				  <td>194</td>
				  <td>analogue</td>
				  <td>roc</td>
				  <td>2016-12-20 16:06:33</td>
				  <td>60</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/analogue/html/roc.html" target="_blank">
						ROC curve analysis
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>249</td>
				  <td>3</td>
				  <td>46</td>
				  <td>75</td>
				  <td>MAMSE</td>
				  <td>roc</td>
				  <td>2017-01-29 15:57:27</td>
				  <td>46</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/MAMSE/html/roc.html" target="_blank">
						Receiver Operating Characteristic &#40;ROC&#41; Curves
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>260</td>
				  <td>3</td>
				  <td>36</td>
				  <td>86</td>
				  <td>spatstat</td>
				  <td>roc</td>
				  <td>2017-02-14 21:56:26</td>
				  <td>19</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/spatstat/html/roc.html" target="_blank">
						Receiver Operating Characteristic
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>264</td>
				  <td>3</td>
				  <td>35</td>
				  <td>78</td>
				  <td>AUC</td>
				  <td>roc</td>
				  <td>2016-12-20 13:27:34</td>
				  <td>35</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/AUC/html/roc.html" target="_blank">
						Compute the receiver operating characteristic &#40;ROC&#41; curve.
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>294</td>
				  <td>2</td>
				  <td>35</td>
				  <td>48</td>
				  <td>sdm</td>
				  <td>roc</td>
				  <td>2016-12-20 17:00:49</td>
				  <td>35</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/sdm/html/roc.html" target="_blank">
						plot ROC curves
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>296</td>
				  <td>2</td>
				  <td>34</td>
				  <td>65</td>
				  <td>NEArender</td>
				  <td>roc</td>
				  <td>2016-12-20 15:25:38</td>
				  <td>34</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/NEArender/html/roc.html" target="_blank">
						ROC for NEA benchmarks
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>300</td>
				  <td>2</td>
				  <td>34</td>
				  <td>50</td>
				  <td>fmsb</td>
				  <td>roc</td>
				  <td>2016-12-20 13:42:28</td>
				  <td>34</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/fmsb/html/roc.html" target="_blank">
						Calculate Receiver Operating Characteristic &#40;ROC&#41; curve
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>340</td>
				  <td>1</td>
				  <td>38</td>
				  <td>38</td>
				  <td>epiDisplay</td>
				  <td>roc</td>
				  <td>2016-12-20 13:39:43</td>
				  <td>38</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/epiDisplay/html/roc.html" target="_blank">
						ROC curve
					</a>
				  </td>
				</tr>
			
				<tr>
				  <td>347</td>
				  <td>1</td>
				  <td>32</td>
				  <td>32</td>
				  <td>aucm</td>
				  <td>roc</td>
				  <td>2016-12-20 14:49:45</td>
				  <td>32</td>
				  <td class="link">
				  	<a href="http://finzi.psych.upenn.edu/R/library/aucm/html/roc.html" target="_blank">
						ROC and AUC
					</a>
				  </td>
				</tr>
			
	</tbody>
</table>