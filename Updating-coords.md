Assessment of the usage of `coords` in reverse dependencies. In the context of [issue 54](https://github.com/xrobin/pROC/issues/54) that aims at transposing the result these packages could get broken.

	pROC/revdep/checks $ zgrep coords */*.tar.gz
	bimixt/bimixt_1.0.tar.gz:Binary file (standard input) matches
	doppelgangR/doppelgangR_1.10.1.tar.gz:Binary file (standard input) matches
	LEGIT/LEGIT_1.2.3.tar.gz:Binary file (standard input) matches
	netprioR/netprioR_1.8.1.tar.gz:Binary file (standard input) matches
	r4lineups/r4lineups_0.1.1.tar.gz:Binary file (standard input) matches
	RcmdrPlugin.EZR/RcmdrPlugin.EZR_1.40.tar.gz:Binary file (standard input) matches
	RcmdrPlugin.ROC/RcmdrPlugin.ROC_1.0-18.tar.gz:Binary file (standard input) matches
	riskRegression/riskRegression_2019.01.29.tar.gz:Binary file (standard input) matches
	RIVER/RIVER_1.6.0.tar.gz:Binary file (standard input) matches
	SIAMCAT/SIAMCAT_1.2.1.tar.gz:Binary file (standard input) matches
	yardstick/yardstick_0.0.3.tar.gz:Binary file (standard input) matches

### bimixt

False positive match, doesn't use pROC's coords.

### doppelgangR

Uses coords in a "private" vignette `vignettes/manuscript/doppelgangR.Rmd` and a script in `inst/`. Apparently only prints but should be double-checked

### LEGIT

    best_threshold <- c()
    best_threshold =  rbind(pROC::coords(roc_curve_n, "best"),best_threshold)

Adds one or more rows. Author should be contacted.

### netprioR

No obvious use, random match in html / javascript.

### r4lineups

    hits <-
        as.numeric(coords(rocobj, "all", ret = c("tp")) / nrow(df_confacc))
    fp <-
        as.numeric(coords(rocobj, "all", ret = "fp") / nrow(df_confacc))

With drop=TRUE, no problem.

### RcmdrPlugin.EZR

Does weird things with results, including resetting thresholds by row (comment says: Change to exact values). Author should be contacted.

### RcmdrPlugin.ROC

Imports coords but doesn't seem to use it.

### riskRegression

False positive match, doesn't use pROC's coords.

### RIVER

No obvious use, random match in html / javascript.

### SIAMCAT

No obvious use, random match in html / javascript.

### yardstick

Use in tests and package, passes result through `t()`.