## Plotting results - GroupFigure.m & SubjectFigure.m
If you have made it this far you must be looking forward to visualizing the results. STATSLAB makes this easy. With GroupFigure.m and SubjectFigure.m, STATSLAB will generate figures for any of the contrasts you wish as well as add the appropriate titles
￼and legends automatically. The figure plotting functions in STATSLAB are intended to get you exploring the results ASAP. They are not intended to be infinitely flexible in terms of aesthetics (although some options are available). Note that in all MATLAB figures you can adjust colors, axes, labels, titles, etc, manually in the figure editor window (Edit -> Figure or Axes properties). Otherwise, if you are comfortable using the command line, the STATS structure holds all of the numbers and other information for you to build the figures however you wish. We’ll begin with GroupFigure.m.

Usage:

`[STATS]=GroupFigure(STATS,infodisplay,varargin)`

**STATS** - The filename of the STATS structure.

**infodisplay** - a numerical flag (1 or 0). If set to 1, STATSLAB will show you your
condition labels and contrast matrices. It is sometimes nice to have this information
handy when looking at the figures. Especially as a check to see that the correct titles
and legends are being displayed on the figures. Set to zero if you trust my programming
(not recommended).

**varargin** - The optional inputs for GroupFigure.m are straightforward. For example,

`'all'`

This will generate all comparisons according to the specified linear contrasts. I suspect
that most times, or least the first time plotting, you will want to use this option. If
however you wish to only plot a subset of comparisons, you may enter this instead,

`'FactorA', [1 2], 'FactorB', 2, 'FactorAB', 1`

Let me translate. These options first indicate a factor (A, B, or the interaction), and then are followed by numbers indicating which contrast(s) you which to plot. In the previous
￼example I have chosen to plot the 1st and 2nd contrasts for factor A. For factor B, I only chose to plot the 2nd contrast. For the interaction, I have chosen to plot the 1st contrast. If you do not wish to see any figures at all for a given factor, simply leave it out like this,

`'FactorA', [1 2], 'FactorAB', 1`

So in this case no interaction plot would be generated. Altogether, GroupFigure.m looks
like this in the command line,

    [STATS]=GroupFigure('STATS_GFA_Analysis.mat',1,'FactorA', [1 2], 'FactorAB', 1, 'FactorB', [1 2]);

Notice that the order in which you enter the factors does not matter. For the SD study,
the above example is equivalent to using the ‘all’ option (as all 5 contrasts were specified). If you wish to see what the group results would look like if you had not resampled from the subjects (only the trials), simply use the function GroupFigure_sample.m, which has identical inputs to GroupFigure.m. For example,

`[STATS]=GroupFigure_sample('STATS_GFA_Analysis.mat', 'all');`

These are the group-level figures produced by the last example, 


***

![](https://github.com/Alcampopiano/STATSLAB/blob/master/MAIN/GroupFigure/AE_SE.png)

***

![](https://github.com/Alcampopiano/STATSLAB/blob/master/MAIN/GroupFigure/AH_SH.png)

***

![](https://github.com/Alcampopiano/STATSLAB/blob/master/MAIN/GroupFigure/AE_AH.png)

***

![](https://github.com/Alcampopiano/STATSLAB/blob/master/MAIN/GroupFigure/SE_SH.png)

***

![](https://github.com/Alcampopiano/STATSLAB/blob/master/MAIN/GroupFigure/interaction.png)

***

Potting single-subject statistics presents a number of display challenges because
of limited screen space and differences in scale across participants. Fortunately,
STATSLAB includes a number of options for visualizing single-subject statistics. Each
type of visualization has pros and cons as will be described.

Usage:

`[STATS]=SubjectFigure(STATS,infodisplay,varargin)`

The first two input arguments in SubjectFigure.m are the same as in GroupFigure.m. However, there are additional optional arguments that can be specified for varargin.
￼Three different visualizations of single-subject statistics can be generated with SubjectFigure.m: (1) traditional difference waves with CIs, (2) difference waves represented as colorbars, and (3) difference waves represented as colorbars with margin of error statistics (MOE). MOE is simply one arm of the CI and therefore reflects the precision of your estimate (e.g., mean difference = 6mV, but can vary by +/- 10Mv). Describing the MOE is really another way of using CI information (Cumming, 2012). To plot a traditional waveform with a CI use these options,

`'plottype', 'wave', 'diffcol', [.8 0 0], 'CIcol', [0 .9 0], 'yaxis', [-4 4]`

This option is nice because it mirrors the group figure visually. However, with a large number of subjects the waves will get too squished due to a lack of vertical screen space. 'diffcol' and it’s value of [.8 0 0], specify the color of the difference wave as an RGB vector in the range of 0-1. The first number corresponds to red, the second to green, and the third to blue (hence RGB). Likewise, 'CIcol' and its value of [0 .9 0], specify the color of the CI. 'yaxis', and its value of [-4 4], specify the range of the y axis. If any of these options are omitted, defaults will be used. Sometimes I like to generate the figures with default Y axis limits just to get a sense of what scale range would be appropriate to apply to all subjects, then simply run the function again specifying the Y axis range. To save on vertical space we can convert the difference waves to colorbars using these options,

`'plottype', 'diff', 'caxis', [-4 4]`

The C axis specifies the color range, which for these types of plots is identical as the Y axis range in the previous example. If you do not specify a C axis range, every subject will be plotted on their own scale. However, unless you have a very homogenous group
￼in terms of amplitude range, this will make subjects very hard to compare to one
another because they are on different scales. As with the ‘wave’ option, you may want to
leave out the C axis option at first to see what kind of variability exists, and then choose
a fitting C axis range and plot again. These colorbar plots are nice, however, they do not
show the CIs, and it’s a sad day in statistics land when we omit CIs (Cumming, 2012).
The solution is to display MOE information to give a sense of the width of the CI and
thus the precision and accuracy of our estimate. This is accomplished like so,

`'plottype', 'CI_MOE', 'caxis', [-4 4], 'zaxis', [0 3]`

The Z axis option is the MOE range to plot. Leave it out and subjects will be scaled to
themselves as usual. Keep the first value of the Z axis as 0. Again, the C axis range
specifies the color range, as in the ‘diff’ option above. Note that in all single-subject
figures, black lines indicate when the CI does not include zero (significant differences).
The MOE plot is the default single-subject figure. So you can omit the 'plottype' and 'CI_MOE' arguments if you want. Here are some examples of what SubjectFigure.m looks like in the command line with
various visualization options. The last example produces the figures below.

    [STATS]=SubjectFigure('STATS_GFA_Analysis.mat',1,'FactorB', [1 2], 'plottype', 'wave','diffcol', [0 0 0], 'CIcol', [0 0 .9], 'yaxis', [-4 4]);

    [STATS]=SubjectFigure('STATS_GFA_Analysis.mat',1, 'FactorB', [1 2], 'plottype', 'diff');

    [STATS]=SubjectFigure('STATS_GFA_Analysis.mat',1, 'FactorB’, [1 2], 'plottype', 'diff', 'caxis', [-4 4]);

    [STATS]=SubjectFigure('STATS_GFA_Analysis.mat',1, 'all', 'plottype', 'CI_MOE', 'caxis', [-4 4], 'zaxis', [0 1.5]);


***

![](https://github.com/Alcampopiano/STATSLAB/blob/master/MAIN/SubjectFigure/AE_SE_sub.png)

***

![](https://github.com/Alcampopiano/STATSLAB/blob/master/MAIN/SubjectFigure/AH_SH_sub.png)


***

![](https://github.com/Alcampopiano/STATSLAB/blob/master/MAIN/SubjectFigure/AE_AH_sub.png)


***

![](https://github.com/Alcampopiano/STATSLAB/blob/master/MAIN/SubjectFigure/SE_SH_sub.png)


***

![](https://github.com/Alcampopiano/STATSLAB/blob/master/MAIN/SubjectFigure/interaction_sub.png)

***