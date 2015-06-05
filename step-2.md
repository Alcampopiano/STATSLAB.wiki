## Resampling - ResampleData.m
The function ResampleData.m resamples with replacement from the EEG trials in order to build sampling distributions of ERPs (or GFA waveforms if you selected that measure when you ran ExtractData.m). The process of continuously resampling with replacement from the data at hand referred to as bootstrapping. In essence, we are pulling ourselves up by our own bootstraps. From these empirical sampling distributions we can calculate statistics (CIs, p values etc). Note that the 20% trimmed ERP (mean) is taken across trials at each timepoint to give us a robust measure of central tendency. When you run ResampleData.m you will be prompted to load the output files from ExtractData.m (the ones with “extracted” appended to the filename). Once a file has been resampled it is saved with the original filename with the word “bootstrapped” appended to it. This function can take some time to run depending on the number of bootstrap samples you choose to take as well as the size and number of files. However,
￼your computer will not be rendered useless while it runs as not much RAM is required, just time. Grab a coffee, or run ResampleData.m over night. Let me explain the inputs to ResampleData.m.

Usage:

`[STATS]=ResampleData(STATS,condfiles,nboot,varargin)`

**STATS** - this is the STATS structure that was saved when you ran ExtractData.m.
Simply type the filename as it appears in your directory. It will begin with “STATS” and
have savestring appended to it as explained above. For example,

`'STATS_GFA_Analysis.mat'`

**nboot** - The number of bootstrap samples you wish to take. Usually this is a large
number (e.g., 599, 1000, or 50000). The larger the number, the more time it will take to
run. It is still unclear in the literature how many bootstrap samples is enough to build a
good estimate of the population distribution. Most EEG studies are using 1000. When
resampling the mean, as we are doing, the larger the number of resamples, the closer
the bootstrapped distribution will be to normal. So for 1000 resamples simply enter,

`1000`

**varargin** - ResampleData.m can allow an optional trial cap. This would cap the number of total trials that are used in the resampling procedure. By default STATSLAB resamples from the total number of trials you have for a given condition. For example, if condition 1 has 200 trials to choose from, each resample will consist of a new 200 trials (because we sample with replacement). There are times however when you may want to sample from a smaller of trials in order to equate noise across conditions. For example, if condition 1 has 100 trials and condition 2 has 25 trials, condition 2 will have more noise. This can offset the waveforms in measures of GFA and result in artifactual significant differences, even in the baseline. This is bad.
The trial cap in this case should be set to 50 to equate noise. For scalp data or ICs that are projected to the scalp, this is not really a problem as noise oscillates around zero. I recommend setting a trial cap when using GFA measures, especially when there are large differences in the number of trials across conditions. To do this simply enter the string 'trialcap' followed by the number you wish to the cap to be, for example,

`'trialcap', 50`

Here are some examples of ResampleData.m as it would look in the MATLAB command line.

`[STATS]=ResampleData('STATS_GFA_Analysis.mat', [], 'trialcap', 'none')`

Or with the trial cap option,

`[STATS]=ResampleData('STATS_GFA_Analysis.mat', 1000, 'trialcap', 50)`