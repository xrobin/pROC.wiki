Assessment of the usage of `coords` in reverse dependencies. In the context of [issue 54](https://github.com/xrobin/pROC/issues/54) that aims at transposing the result these packages could get broken.

	pROC/revdep/checks $ zgrep coords */*.tar.gz
	bimixt/bimixt_1.0.tar.gz:Binary file (standard input) matches
	biomod2/biomod2_3.3-7.1.tar.gz:Binary file (standard input) matches
	doppelgangR/doppelgangR_1.10.1.tar.gz:Binary file (standard input) matches
	glmSparseNet/glmSparseNet_1.0.0.tar.gz:Binary file (standard input) matches
	LEGIT/LEGIT_1.2.3.tar.gz:Binary file (standard input) matches
	netprioR/netprioR_1.8.1.tar.gz:Binary file (standard input) matches
	r4lineups/r4lineups_0.1.1.tar.gz:Binary file (standard input) matches
	RcmdrPlugin.EZR/RcmdrPlugin.EZR_1.40.tar.gz:Binary file (standard input) matches
	RcmdrPlugin.ROC/RcmdrPlugin.ROC_1.0-18.tar.gz:Binary file (standard input) matches
	riskRegression/riskRegression_2019.01.29.tar.gz:Binary file (standard input) matches
	RIVER/RIVER_1.6.0.tar.gz:Binary file (standard input) matches
	SIAMCAT/SIAMCAT_1.2.1.tar.gz:Binary file (standard input) matches
	yardstick/yardstick_0.0.3.tar.gz:Binary file (standard input) matches


### [bimixt](https://cran.r-project.org/web/packages/bimixt/index.html)

- [x] False positive match, doesn't use pROC's coords.

### [biomod2](https://cran.r-project.org/web/packages/biomod2/index.html) 3.3-7.1

    roc1.out <- pROC::coords(roc1, "best", ret=c("threshold", "sens", "spec"))

- [ ] Author contacted with patch on 2019-06-09.

### [doppelgangR](https://bioconductor.org/packages/release/bioc/html/doppelgangR.html) 1.12.0 (bioconductor)

Uses coords in a "private" vignette `vignettes/manuscript/doppelgangR.Rmd` and a script in `inst/`. Apparently only prints but should be double-checked

- [x] pull request: ~~[PR 19](https://github.com/lwaldron/doppelgangR/pull/19)~~ (merged)

### [glmSparseNet](https://cran.r-project.org/web/packages/glmSparseNet/index.html)

- [x] No obvious use, random match in html / javascript.

### [LEGIT](https://cran.r-project.org/web/packages/LEGIT/index.html) 1.2.3

    best_threshold <- c()
    best_threshold =  rbind(pROC::coords(roc_curve_n, "best"),best_threshold)

Adds one or more rows. 

- [x] Author contacted with patch on 2019-06-02.

### [netprioR](https://cran.r-project.org/web/packages/netprioR/index.html)

- [x] No obvious use, random match in html / javascript.

### [r4lineups](https://cran.r-project.org/web/packages/r4lineups/index.html) 0.1.1

    hits <-
        as.numeric(coords(rocobj, "all", ret = c("tp")) / nrow(df_confacc))
    fp <-
        as.numeric(coords(rocobj, "all", ret = "fp") / nrow(df_confacc))

With drop=TRUE, no problem except new warning.

- [ ] Author contacted with patch on 2019-06-09.

- [x] No answer from author but added hack to make tests pass and allow to proceed with CRAN submission.

### [RcmdrPlugin.EZR](https://cran.r-project.org/web/packages/RcmdrPlugin.EZR/index.html)

Does weird things with results, including resetting thresholds by row (comment says: Change to exact values). Author should be contacted.

- [x] Author contacted with patch on 2019-06-10.

### [RcmdrPlugin.ROC](https://cran.r-project.org/web/packages/RcmdrPlugin.ROC/index.html)

- [x] Imports coords but doesn't ~~seem to~~ use it.

### [riskRegression](https://cran.r-project.org/web/packages/riskRegression/index.html)

- [x] False positive match, doesn't use pROC's coords.

### [RIVER](https://cran.r-project.org/web/packages/RIVER/index.html)

- [x] No obvious use, random match in html / javascript.

### [SIAMCAT](https://cran.r-project.org/web/packages/SIAMCAT/index.html)

- [x] No obvious use, random match in html / javascript.

### [yardstick](https://cran.r-project.org/web/packages/yardstick/index.html) 0.0.3

Use in tests and package, passes result through `t()`.

- [x] pull request: [PR 110](https://github.com/tidymodels/yardstick/pull/110)
