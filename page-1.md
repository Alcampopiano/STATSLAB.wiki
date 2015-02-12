# **STATSLAB: A MATLAB Toolbox for Performing the Percentile Bootstrap Test on Electroencephalographic Data**

Traditional parametric methods for comparing groups and measuring associations are not robust to violations of assumptions (Wilcox, 2012). Statisticians have been telling us this for the last half century. Such non-robust methods include Student’s t-test, ANOVA, and Pearson’s r (Tukey, 1960; Huber, 1964; Hampel 1968; Wilcox, 1996a; Cressie & Whitford, 1986; Algina, Oshima, & Lin, 1994). Furthermore, there is no corrective technique (e.g., logarithmic or Box-Cox transformations) that is able to salvage these methods when faced with nonnormality and outliers (Docksum & Wong, 1983; Rasmussen, 1989; Thompson & Amman, 1990). Despite fifty years of evidence against the utility of traditional methods, and no evidence to the contrary, they are still routinely being used in psychology and other disciplines. As a result, avoidable Type I and type II errors continue to continue, and in many areas, psychology is failing as a cumulative science. Classic hypothesis tests and measures of association can be used but only in the supernatural event of normal distributions and homogeneity of variance (i.e., when no assumptions have been violated) (Wilcox, 2012). Fortunately, alternatives do exist which are virtually assumption free, result in increased power, narrower confidence intervals, and reduced type I error rates compared to classic methods (WIlcox, 2012).  

One such robust test that is particularly useful for analyzing EEG data is the percentile bootstrap, especially when used in conjunction with trimmed means (Wilcox,2012; Desjardins & Segalowitz, 2014; Rousselet et al., 2008; Oruc et al., 2011). In the following sections I will give a tutorial on STATSLAB: a software bundle for MATLAB (Mathworks) that uses the percentile bootstrap test to analyze EEG data at the group and single-subject level. All commonly used categorical comparisons are possible with STATSLAB (i.e., single-factor, two-factor, within-subjects, between-subjects, and mixed designs). STATSLAB also includes tests for associations between continuous variables (i.e., robust correlations and locally-weighted scatterplot smoothing). You do not need to have extensive programming experience to use STATSLAB. You should however understand some general statistical concepts (e.g., bootstrapping, linear contrasts, confidence intervals, and factorial design terminology). These topics are covered to some extent in most introductory and graduate level statistics textbooks.

## **The STATSLAB Pipeline**
There are four major stages in the STATSLAB pipeline: extraction, resampling, statistics, and figure plotting. Each of these steps can be executed by simply typing one line of code into the MATLAB command window. I will describe how to use the associated functions in detail and provide numerous examples of the various options that are possible along the way with STATSLAB. To begin it is assumed that you have segmented files produced by EEGLAB (Delorme & Makeig, 2004) with the
extension .set. You should have one .set file for each subject in each condition. Initially STATSLAB relies on EEGLAB to some extent so you will need to have both toolboxes in you MATLAB path (file -> set path -> add with subfolders). The STATSLAB software bundle came with a demonstration dataset for you to practice with and explore. The relevant details of the study are as follows: We conducted a sleep deprivation (SD)
study where electrocortical responses were measured during alert (2 hours awake) and sleep deprived (20 hours awake) sessions. Participants performed a gender discrimination task while viewing faces that were either clear or distorted with Gaussian noise (the noise, or lack of noise, made for easy or hard gender discriminations). This was a 2x2 within-within (repeated measures) design. The four conditions were (1) awake, easy decision, (2) awake, hard decision, (3) sleepy, easy decision, and (4) sleepy, hard decision. Many of the following examples and screenshots will refer to this dataset. One more thing before beginning the tutorial, STATSLAB accumulates important information about your study, and your decisions along the way, in a MATLAB structure called STATS. In the demo folder, double click the file STATS_GFA_Analysis to load it into MATLAB. From there you can explore the contents of the STATS structure (by clicking on it) to get a sense of the information it contains. The STATS structure is the key to everything working properly, so take a look at it as you work through the examples. Let’s begin looking at each stage in the pipeline.





**3. calculating statistics - GroupStatistics.m & SubjectStatistics.m**
Calculate statistics for any number of levels, up to two factors, for between
subjects, within subjects, or mixed designs. At this point you can choose to run statistics
at the group and/or single-subject level using GroupStatistics.m or SubjectStatistics.m,
respectively. Both functions have nearly the same input arguments. As usual, after
running one or both of these functions, the results are stored in the STATS structure.
Let’s begin with how to use GroupStatistics.m.

Usage:

`[STATS]=GroupStatistics(STATS,alpha,nsamp,varargin)`

_**STATS**_ - this is the STATS structure filename as described above.

_**alpha**_ - arbitrary significance cutoff value. This will be corrected using Rom’s (1990) method for correcting for multiple comparisons.

_**￼nsamp**_ - the number of resamples from the group you wish to take (e.g., 599, 1000, 50000, etc...). In other words, we need to resample with replacement from the subjects themselves in order to build a sampling distribution with which to calculate statistics. This is an estimate of the sampling distribution we would have if we were to go out into the world and take nsamp random samples. If you do not believe that resampling from the group is important, STATSLAB also calculates the group statistics that you would get without resampling from the group, which are much less conservative, but perhaps not as generalizable. Resampling takes time. Grab a coffee or run overnight if you have a large sample.

_**varargin**_ - linear contrasts for Factor A, Factor B, and Factor AB (interaction). If you have a single factor experiment, then only enter contrasts for Factor A. Linear contrast coefficients take some getting used to if you are not familiar with them. Basically they tell STATSLAB which conditions to compare using 0’s, 1‘s, and -1’s. For example, in the SD demo study, I have a 2x2 within-within (repeated measures on both factors) design with four conditions: (1) Awake, Easy Decision, (2) Awake, Hard Decision, (3) Sleepy, Easy Decision, and (4) Sleepy, Hard Decision. With their labels, condition 1 is ‘AE’, condition 2 is ‘AH’, condition 3 is ‘SE’, and condition 4 is ‘SH’. Let me show you what linear contrasts for Factor A (level of Sleepiness) look like. For example, if we want to compare condition 1, ‘AE’, with condition 3, ‘SE’, the linear contrast would be,

`[1 0 -1 0]'`

This means to subtract condition 3 from condition 1 (‘AE’ minus ‘SE’) and ignore conditions 2 and 4. Let’s try the other Factor A comparison, ‘AH’ minus ‘SH’,

`[0 1 0 -1]'`

￼It is very likely that we will want to compare alert to sleepy for both levels of Factor B (easy and hard). No problem, just combine the last two examples,

`[1 0 -1 0; 0 1 0 -1]'`

You will notice the single quote at the end of these contrasts options. Do not forget it, it converts a row into a column, which is what STATSLAB requires. Don’t worry about why that is.
At this point there is nothing left to compare for Factor A unless we wanted to pool conditions together. You can do this like so,

`[1 1 -1 -1]'`

Here the two levels of Factor B at each level of Factor A have been pooled together. Thus we would be comparing the sum of conditions 1 and 2, minus the sum of conditions 3 and 4. I’m not really sure why you would want to use pooled contrasts, but perhaps there is a place for that in someone’s hypothesis.

Factor B contrasts are constructed in a similar way. To compare ‘AE’ to ‘AH’ and also ‘SE’ to ‘SH’, enter

`[1 -1 0 0; 0 0 1 -1]'`

Finally, because this is a factorial design, we can look at the interaction. Here is is the contrasts matrix for the interaction,

`[1 -1 -1 1]'`

I know this seems strange, but this configuration denotes (AE-AH) - (SE-SH), in other words, the difference of the difference, which is by definition an interaction. Altogether, GroupStatistics.m in the command line would look like this if we specified all non-pooled linear contrasts for each factor and the interaction, and used alpha = .05.

    ￼[STATS]=GroupStatistics('STATS_GFA_Analysis.mat',.05, [1 0 -1 0; 0 1 0 -1]', [1 -1 0 0; 0 0 1 -1]', [1 -1 -1 1]')

Note that the contrast matrices go in a specific order. That is, Factor A contrasts,
followed by Factor B contrasts, and then followed by the interaction contrast. You must specify all three. If you are not interested in looking at, for example, any factor B comparisons at all, you must still type contrasts for that factor. Just don’t bother interpreting the results later on, if that is what you want. In most cases, you will want to look at at least one comparison for each factor and interaction. Let’s look at more examples. What if we only have one factor, as in a 1x3 design? All possible (non- pooled) linear contrasts would look like this,

`[1 -1 0; 1 0 -1; 0 1 -1]'`

Thus, for your 1X3 design, there are 3 contrasts: (1) condition 1 minus condition 2, (2) condition 1 minus condition 3, and (3) condition 2 minus condition 3. In the MATLAB command line it would appear like so,

    `[STATS]=GroupStatistics('STATS_GFA_Analysis.mat',.05, [1 -1 0; 1 0 -1; 0 1 -1]')`

Okay, now something trickier. Let us say we have a 2X4 design. Note that there are 8
conditions. Conditions 1:4 belong to the first level of factor A, and conditions 5:8 belong
to the second level of factor A. Here are the contrasts matrices for all possible
comparisons for factor A,

`[1 0 0 0 -1 0 0 0; 0 1 0 0 0 -1 0 0; 0 0 1 0 0 0 -1 0; 0 0 0 1 0 0 0 -1]'`

Notice that the semicolon separates each comparison that is being made across levels of factor A. For example the first contrast is comparing condition 1 with condition 5, the
￼second contrast is comparing condition 2 with condition 6, and so on. Here is an example of some factor B comparisons (I won’t do them all),

`[1 -1 0 0 0 0 0 0; 0 0 1 -1 0 0 0 0; 0 0 0 0 1 -1 0 0; 0 0 0 0 0 0 1 -1]'`

Here the first contrast compares condition 1 to 2, the second compares condition 3 to 4, and the very last contrast compares condition 7 to 8. Now for this design here are all possible interaction contrasts,

`[1 -1 0 0 -1 1 0 0; 0 1 -1 0 0 -1 1 0; 0 0 1 -1 0 0 -1 1]'`

Notice that is this design there are three possible interactions that we could test.
Remember that the interaction is simply the difference of the difference. For example
the first interaction contrast compares (condition 1 - condition 2) - (condition 5 -
condition 6).
I am not sure why I left the easiest example for last, but for the sake of completeness,
here is what a two group comparison would look like (as in a t-test design),

[1 -1]'

Lastly, if you want to see what all possible contrasts look like for your 1-way design, you can type this into the command line and enter the number of conditions as the input argument,

`[conA]=con1way(number_of_conditions)`

Or if you have a factorial design,

`[conA conB conAB]=con2way(number_of_FactorA_levels, number_of_FactorB_levels)`

This will generate all possibilities for you to look at. I suggest using con1way or con2way to better understand how linear contrasts work based on different types of designs. These functions by default will show you pooled comparisons, which you may or may not actually want to test statistically. So learn how things work using these
￼functions and these examples, and enter your own contrasts based on your research question. If you have a design with many levels and perhaps 2 factors, you will see that the number of possible comparisons is immense and this can increase type I error. To control for multiple comparisons STATSLAB uses the Rom (1990) method recommended by Wilcox (2012). As usual, the more contrasts you make for a given factor, the harder it will be to reject the null hypothesis. Keep your designs small, it will make life easier.

Conducting single-subject statistics is done in a very similar way to group statistics. Here we would use the function SubjectStatistics.m,

Usage:

`[STATS]=SubjectStatistics(STATS,alpha,varargin)`

All input arguments for SubjectStatistics.m are identical to those in GroupStatistics.m (although there is no nsamp argument in SingleSubject.m). There is one important exception: If you have a between-within (mixed) design, it is by definition only possible to calculate single-subject statistics for your within subjects conditions. For example, say we have a 2x2 between-within design comparing older and younger folks to happy and sad faces. Keep in mind that it is imperative in this type of design to consider factor A as the between subjects factor. Condition 1 is ‘Young_Happy’, condition 2 is ‘Young_Sad’, condition 3 is ‘Old_Happy’, and condition 4 is ‘Old_Sad’. Since age is our between-subjects variable, we may only compare calculate single-subject statistics across levels of factor B because that is our within-subjects variable (face type). In essence we would conduct two 1-way tests: condition 1 minus condition 2, and then condition 3 minus condition 4. No interaction is possible when doing single-subject
statistics for a between-within design. So in the case of a between-within design and single-subject statistics, STATSLAB requires some additional information in varargin beyond what is expected in GroupStatistics.m. Here is an example,

    [STATS]=SubjectStatistics('STATS_BWAnalysis.mat',0.05,[1 -1]’, {'Young','Old'},{'Happy','Sad'})

Here you can see that varargin now holds an appropriate one-way contrast (which is
used across all levels of factor A) as well as some new labels. These new labels are basically broad titles for each level, starting with factor A, then followed by factor B. STATSLAB now knows to do two separate single-subject analyses, one comparing ‘Happy’ and ‘Sad’ faces at the ‘Young’ level of factor A, and another analysis comparing ‘Happy’ and ‘Sad’ faces at the ‘Old’ level of factor A. If you had a 2x3 between-within analysis, and you wished to perform single-subject statistics, it would look like this,

    [STATS]=SubjectStatistics('STATS_BWAnalysis.mat',0.05,[1 -1 0; 1 0 -1; 0 1 -1]’,{'Young','Old'},{'Happy','Sad', 'Fearful'})

Notice that I have an appropriate contrast matrix (three comparisons being made which
will be applied to each level of factor A) and the labels correctly denote 2 levels for factor A and 3 levels for factor B. As stated, these changes to the contrasts matrix and the additional labels only apply when doing single-subject statistics for a between-within design. After running SubjectStatistics.m and GroupStatistics.m all of the results are, as usual, stored in the same STATS structure you have been using all along.