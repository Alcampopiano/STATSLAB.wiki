## Measures of Association
In addition to categorical comparisons, STATSLAB can perform robust measures of association between subject waveforms and other continuous variables (e.g., RTs, accuracy, personality measures). STATSLAB tests for significant correlations with winsorized and bootstrapped Pearson’s r, at all EEG time points (Wilcox, 2012). To visualize linear and nonlinear associations at any latency, STATSLAB has easy-to-use scatterplot functions. For linear relationships, CIs and prediction bands around the slope may be plotted. For nonlinear relationships, bootstrapped locally-weighted scatterplot smoothers (LOWESS), which are visually weighted by kernel density, may also be plotted. First, let’s look at how to correlate ERPs from any condition or contrast, with an external continuous variable, at all EEG time points using WinBootCor.m.

### robust correlations - WinBootCor.m

One can use bootstrapping to build an empirical sampling distribution of any statistic. WinBootCor.m resamples from the X and Y values (keeping appropriate values paired) in order to build the sampling distribution of Pearson’s r. Using this sampling distribution we can calculate p values and CIs. In addition, outliers are controlled for by winsorizing the values in the both X and Y variables separately for every bootstrap sample (Wilcox, 2012).
WinBootCor.m requires a .mat file as your Y data (e.g., columns of behavioral measures to be correlated with EEG waveforms). The dimensions of this file are as follows: One column of data for every EEG correlate you wish to test, with as many
￼rows as you have subjects. For example, if you have 20 subjects in your dataset and
you want to correlate RTs, accuracy scores, and scores on an anxiety scale, with some
ERPs, your .mat file would be 20 rows X 3 columns. You may have such a file on hand
from a spreadsheet or in a text file. Simply copy and paste the data (just the numbers)
into a MATLAB variable and save it (right click and you will see familiar options).

Usage:

`[STATS]=WinBootCor(STATS,infodisplay,nboot,tr,Ylabel,varargin)`

**STATS** - The filename of the STATS structure.

**Infodisplay** - A numerical flag (0 or 1). Set to 1 if you would like to see your contrasts,
condition names, Xlabels, and Ylabels.

**nboot** - Number of bootstrap resamples

**tr** - percentage to winsorize from the X and Y data. Keep as decimal place (e.g., .2 for
20%, .5 for 50% etc). Wilcox recommends .2.

**Ylable** - A string, or cell array of strings, indicating your Y variable(s) (correlates) that
will each be correlated, one by one, with your EEG waveforms (X variable). For
example,

`{'RTs','accuracy', 'perfectionism_scores'}`

The order here must correspond to the columns in your Y data file described above.
That is, RTs are in the first column, accuracy scores are in the 2nd column, etc.

**varargin** - String and numerical pair indicating the EEG data you would like to use in
the correlation. For example,

`'Condition', 3`

would correlate data from condition 3 with each Y variable. Using condition waveforms in the correlation does not require any more commands and can be used for any
￼design. Note that later on when plotting scatterplots, the corresponding condition label will automatically be added to the X axis and the Y label will be added to the Y axis.
To use difference waves as the X variable there are always three varargin input arguments, and some subtle differences depending on the design. Furthermore, in order to use difference waves for correlations, you must have previously calculated single-subject statistics (which produces the difference waves). For ‘ww’ designs the first argument in varargin can be 'FactorA', or 'FactorB', or 'FactorAB'. Follow that with a number indicating the contrast (difference wave) you wish to use in the correlation. Then simply make up a label to identify/name your contrasts. Note that this label is automatically added to your scatterplots in subsequent steps. For example,

`'FactorAB', 1, 'Interaction_comparison'`

would use the first interaction waveform as the X variable in the correlation and name this comparison, 'Interaction_comparison’. For 'bw' designs, you must indicate ‘FactorA1’, FactorA2, etc, as the strings, as contrasts were taken separately for each level of factor A, as previously noted. For example,

`'FactorA2', 3, 'my_main_comparison'`

would use the 3rd difference wave (contrast) that was calculated at the 2nd level of FactorA. And this comparison would be named, ‘my_main_comparison’. For a ‘w’ (one- way repeated measures) design, you could type this,

`'FactorA', 2, 'my_main_comparison'`

There is only one factor in a ‘w’ design, and so we always call this FactorA. There is no other possible option. The 2nd contrast would be taken and used in the correlation, and this test would be given the name ‘my_main_comparison’. For a ‘b’ (one-way between subjects) design you cannot use difference waves in the correlation, only condition
￼waveforms. This is because single-subject statistics cannot be calculated in this type of design. 
Here are some examples of WinCorBoot.m in the MATLAB command line. 

    [STATS]=WinBootCor('STATS_someanalysis.mat',1,1000,.2,'RT','Condition',3)

In this example, the Y data file (.mat) should only have one column of data for the RTs. Thus, RTs will be correlated with condition 3’s waveform. In the SD study, condition three has the label ‘SE’.

    [STATS]=WinBootCor('STATS_someanalysis.mat',1,1000,.2,{'RTs', 'accuracy'},'FactorAB',1, 'interaction')

Here there are 2 Y variables entered, so the Y data file must have 2 columns. In this
case the first interaction contrast is being correlated with the both Y variables, and this
test is called “interaction”.

    [STATS]=WinBootCor('STATS_someanalysis.mat',1,1000,.2,'RTs','FactorA2', 2,'Easy_vs_hard_SLEEPY')

As you can see, this set of commands is for a ‘bw’ design as the ‘FactorA2’ argument
points out. Altogether, we would be correlating RTs with the 2nd contrast at the 2nd level of factor A.
To plot winsorized and bootsrapped Pearson’s r, CIs, and p values, simply modify the following command to include the condition labels/contrast labels and the Y labels you used when you ran the correlation. For example, if condition 1 has the label ‘AE’, change “Condition_label” to AE. If your Y label was ‘RTs’. Change “Y_label” to RTs. 

`figure; plot(STATS.xtimes,STATS.corr_results.Condition_label.Y_label.rw)`

This will give you r values, hence rw (winsorized Pearson’s r).

`figure; plot(STATS.xtimes,STATS.corr_results.Condition_label.Y_label.p)`

This will give you p values.

    ￼figure; plot(STATS.xtimes,STATS.corr_results.Condition_label.Y_label.CI(1,:))

`hold on`

`plot(STATS.xtimes,STATS.corr_results. Condition_label.Y_label.CI(2,:))`

These will give you the CI around the r value. If contrasts were used in the correlation,
instead of entering you condition label as is shown above, simply replace that with the label you gave to your contrast. For example, if I labelled my contrast “interaction”, I would enter the following commands to plot r values, p values, and CIs,

`figure; plot(STATS.xtimes,STATS.corr_results.interaction.RTs.rw)`

`figure; plot(STATS.xtimes,STATS.corr_results.interaction.RTs.p)`

`figure; plot(STATS.xtimes,STATS.corr_results.interaction.RTs.CI(1,:))`

`hold on`

`plot(STATS.xtimes,STATS.corr_results.interaction.RTs.CI(2,:))`