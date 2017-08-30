## STATSLAB: A MATLAB Toolbox for Performing the Percentile Bootstrap Test on Electroencephalographic Data

Video Tutorial:
https://www.youtube.com/watch?v=U0lukdtVDvY

Features:

* GUI with built-in documentation (no programming knowledge required)
* Percentile bootstrap test using trimmed means 
* Analyze scalp and independent components data (ICA)
* Measure microvolts, global-field power, and time-frequency measures (ERSP, ITC)
* Single-subject and group-level hypothesis tests
* Interactive figures allow you to visualize difference waves, topographies, CIs, and p values
* Correlate ERPs with external measures and create scatterplots and LOWESS curves
* All statistics are stored in an easy-to-navigate structure
* Family-Wise-Error correction across the entire timecourse/spectrum

How to: 

* The newest documentation is built into the STATSLAB GUI. Simply download STATSLAB, put it on your MATLAB path (along with EEGLAB), and type statslab into the command line to see the GUI and documentation.

***

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Traditional parametric methods for comparing groups and measuring associations are not robust to violations of assumptions (Wilcox, 2012). Over the last half century, statisticians have documented the many scenarios under which traditional methods fail miserably, calling into question many ongoing practices in psychology today (Tukey, 1960). Such non-robust methods include Student’s t-test, ANOVA, and Pearson’s r (Tukey, 1960; Huber, 1964; Hampel 1968; Wilcox, 1996a; Cressie & Whitford, 1986; Algina, Oshima, & Lin, 1994). Furthermore, there is no corrective technique (e.g., logarithmic or Box-Cox transformations) that is able to salvage these methods when faced with nonnormality and outliers (Docksum & Wong, 1983; Rasmussen, 1989; Thompson & Amman, 1990). Despite fifty years of evidence against traditional methods, and no evidence to the contrary, they are still routinely being used in psychology. As a result, avoidable Type I and type II errors continue to continue (Wilcox, 1998; Open Science Collaboration, 2015). The latest reproducibility project claims that only 39% of psychological science is replicable, a number that should get higher if modern methods are adopted. At the very least psychology could do better as a cumulative science. Classic hypothesis tests and measures of association can be used but only in the supernatural event of normal distributions and homogeneity of variance (i.e., when no assumptions have been violated) (Wilcox, 2012; Micceri, 1989). Fortunately alternatives do exist which are virtually assumption free, result in increased power, narrower confidence intervals, and reduced type I error rates compared to classic methods (Wilcox, 2012). One such robust test that is particularly useful for analyzing EEG data is the percentile bootstrap, especially when used in conjunction with trimmed means (Wilcox, 2012; Desjardins & Segalowitz, 2014; Rousselet et al., 2008; Oruc et al., 2011). 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The STATSLAB toolbox uses the percentile bootstrap test with trimmed means to analyse EEG data at the group and single-subject level. All commonly used categorical comparisons are possible with STATSLAB (i.e., single-factor, two-factor, within-subjects, between-subjects, and mixed designs). STATSLAB also includes tests for associations between continuous variables (i.e., robust correlations and locally-weighted scatterplot smoothing). STATSLAB works inside of MATLAB but you do not need to have extensive programming experience to use the toolbox. You should however understand some general statistical concepts (e.g., bootstrapping, linear contrasts, confidence intervals, and factorial design terminology). These topics are covered to some extent in most introductory and graduate level statistics textbooks <sup>1</sup>.



***


<sup>1</sup> A common complaint is that popular software packages only include functions for traditional hypothesis tests and so researches have no choice but to use them. This is no longer the case as several programs are now freely available (e.g., Wilcox’s robust statistics package for R (2010), ERP PCA toolkit (Dien, 2015), and LIMO EEG (Pernet et al., 2011).