## Visualizing Linear and Nonlinear Relationships - SlopeCI.m & LowessCI.m
Pearson’s r is impossible to interpret without seeing a scatterplot of the data. SlopeCI.m produces a scatterplot at any latency you wish and overlays a parametric slope with its CI and prediction band. LowessCI.m uses LOWESS (Cleveland, 1979) to trace a path through the data which does not need to be linear or constrained by any mathematical function. Basically, a window slides across the scatterplot and the data contained in each window is fit with a line. The resulting trace can highlight complex relationships in the data that a typical mathematical function (linear, curvilinear etc) may miss. LowessCI.m uses bootstrapping to produce many LOWESS curves. The resulting sampling distribution of LOWESS curves is used to calculate the kernel density (i.e., transforming a discrete distribution into a continuous one) within vertical bins that divide the width of the scatterplot. Each bin is colored based on its kernel density, giving a nice
￼visualization of the likelihood of a LOWESS curve passing through any given point in
the scatterplot. Let’s look at how to use SlopeCI.m and LowessCI.m.

Usage:

`[STATS]=SlopeCI(STATS,infodisplay,Xlabel,Ylabel,msplot,CI_color,colorlimit)`

**STATS** - The filename of the STATS structure.

**Infodisplay** - A numerical flag (0 or 1). Set to 1 if you would like to see your contrasts,
condition names, Xlabels, and Ylabels.

**Xlabel** - String that indicates the X variable (EEG data). Must be the same Xlabel used
when running WinBootCor.m. For example if condition 1 for the SD study was used in a
correlation when you ran WinBootCor.m you could enter,

`'AE'`

Or if a contrast was used, use the label that you gave it when you ran WinBootCor.m. For example,

`'interaction'`

**Ylabel** - A string indicating your Y variable(s) (correlates) Must be the same Ylabel used when running WinBootCor.m. For example,

`'RTs'`

**msplot** - a number indicating the millisecond latency at which to make the scatterplot CI_color - the color of the CI and prediction band. This is in the form of an RGB triplet. For a gray CI enter,

`[.5 .5. 5]`

**￼colorlimit** - the color that the CI will fade to as it increases in width. I like when the CI fades into the background of the figure, when the relationship is most uncertain (i.e., when the CI is widest). So, for most cases you can make it fade to white by entering, 

`[1 1 1]`

SlopeCI.m would look like this in the command line,

`[STATS]=SlopeCI('STATS_Analysis.mat',1,'AE','RTs',170,[.4 .4 .4],[1 1 1])`

This command would produce a scatterplot at 170ms, with the amplitudes from the “AE” condition on the X axis, and the RTs on the Y axis. As you can see below, the CI would be grayish, and would fade to white as the CI became wider.

***

![](https://github.com/Alcampopiano/STATSLAB/blob/master/MAIN/Scatterplots/SlopeCI_example.png)

***

The inputs to LowessCI.m are similar to SlopeCI.m, with a few differences that have to do with the bootstrapping and kernel density estimates.

Usage:

`[STATS]=LowessCI(STATS,infodisplay,Xlabel,Ylabel,msplot,nboot,span,nbins)`

**STATS** - The filename of the STATS structure.

**Infodisplay** - A numerical flag (0 or 1). Set to 1 if you would like to see your contrasts,
condition names, Xlabels, and Ylabels.

**Xlabel** - String that indicates the X variable (EEG data). Must be the same Xlabel used
when running WinBootCor.m. For example if condition 1 for the SD study was used in a
correlation when you ran WinBootCor.m you could enter,

`'AE'`

Or if a contrast was used, use the label that you gave it when you ran WinBootCor.m. For example,

`'interaction'`

**Ylabel** - A string indicating your Y variable(s) (correlates) Must be the same Ylabel used when running WinBootCor.m. For example,

`'RTs'`

**msplot** - a number indicating the millisecond latency at which to make the scatterplot 

**nboot** - number of bootstrap LOWESS samples

**span** - number in range 0 to 1. The size of the neighbourhood of points which are allowed to influence the smoothed data in each window. Increasing span increases the smoothness of the smoother. Decreasing span makes the smoother more jagged. Cleveland (1979) recommends to use a span that is as high as possible (smooth) without distorting the pattern in the data. Start with .5 and adjust as needed.

**nbins** - number of vertical bins in which to calculate kernel density.

Altogether, LowessCI would look like this in the command line, 

`[STATS]=LowessCI('STATS_Analysis.mat',1,'AE','RTs',170,1000,.4,1000)`

Keep in mind that when using LowessCI.m the larger the number of bootstrap samples (nboot) and number of bins (nbins) the longer it will take to produce the figure. Play around with the different input arguments to see how they affect the visualization. Here is an example of what is possible,

***

![](https://github.com/Alcampopiano/STATSLAB/blob/master/MAIN/Scatterplots/LowessCI_example.png)