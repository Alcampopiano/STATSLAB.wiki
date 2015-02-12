**1. Extraction ExtractData.m**

The function ExtractData.m extracts EEG data in various forms from your
segmented files (e.g., channel data, GFA, data from independent components).

Usage:

`[STATS]=ExtractData(condnames,condfiles,levels,design,savestring,varargin)`

_**condnames**_ - a cell array of condition labels. For example,

`{'AE' 'AH' 'SE' 'SH'}`

These labels correspond to the condition names I’ve decided to give in the SD study
￼(awake easy, awake hard, etc). You can name your conditions anything you wish. For example, a study with only three conditions might look like this:

`{'Face' 'House' 'Butterfly'}`

**_condfiles_** - a cell array of filenames for each subject and condition. Leave empty (ie., `[ ]`) and MATLAB will bring up an interface for you to load the appropriate subject condition files. After this is done, the file is saved with savestring appended to it (described below). For subsequent calls, just type the filename that was saved instead of using `[ ]` and you won’t have to manually load each file again.
levels - the J and K levels of factor A and B respectively. For example, 

`[2 2]`

indicates a 2x2 design such as in the sleep deprivation study. If you have only one factor, just enter the number of levels for that factor. For example,

`3`

would indicate a one-factor design with three levels.

_**design**_ - a string indicating the design type. For example, 

`'ww'`

indicates that this is a two-factor experiment that is fully within subjects as in the SD study. If you had done a mixed design (i.e., between-within), you would enter

`'bw'`

Keep in mind that if you are using a between-within design, the between subjects factor is always considered factor A as is traditionally done in factorial designs. So,

`'wb'`

is not a usable option and will result in an error. If you had a one-factor design that was fully between subjects, you would simply enter,

`￼'b'`

_**savestring**_ - a string that you make up that will be appended to important output files, (most importantly the STATS structure) as you work through the STATSLAB stream. This should have some identifying information in it that will help you remember what type of analysis you ran. For example,

`'GFA_analysis'`

Thus, the STATS structure filename will be STATS_GFA_analysis.mat. That file will be loaded automatically in all subsequent stages in the pipeline.

_**varargin**_ - this holds the optional inputs that tell STATSLAB what kind of information you wish to extract from the .set files. For example,

`'scalpgfa'`

extracts the full scalp data array for later GFA calculations. This particular option does not require any following input arguments. However for scalp channel data, 

`'scalpchan' , {'FCz','Cz'}`

would extract the specified scalp channels and so two inputs are needed as you can see (one for the measure of interest and one giving the channel labels). If asking for more than one channel, the channel group will be averaged together during the resampling stages (ResampleData.m) giving you a channel cluster. This function does not handle doing stats on multiple channels independently in the same call. Keep in mind that the labels you choose to ask for must correspond to the labels in your EEGLAB channel structure. Furthermore, every subject must share these labels/have these channels. If one subject’s Cz was removed during preprocessing, an error will occur because this subject does not have a Cz to extract. If you only wish to extract one channel you could enter,

`￼'scalpchan' , {'FCz'}`

There are two options that involve extracting independent components (ICs). These options also require two inputs, one is the IC measure of interest and the other is a text file which tells STATSLAB which ICs to extract for each subject. You will have to construct such a file, but it is straightforward. Click on the wwICfile.txt in your demo folder. You will see that there is one column of numbers. Each number refers to an IC that I want to extract for each subject. There are 18 subjects, so there are 18 rows with numbers arranged into one column. For example,

`'icagfa', 'wwICfile.txt'`

would reduce the data for each subject down to the IC listed in the text file and extract the resulting data for later GFA calculations. For a within-subjects design, there is only ever one column of numbers. However for a fully between subjects design there would be one column of numbers for every condition in your study. Click on bbICfile.txt in the demo folder to see an example. Here you will see four columns, one for each condition. It is important that the order of the columns corresponds to your condition labels. For example, if you have a 2x2 between subjects design, with condnames, {‘old’ ‘young’ ‘healthy’ ‘sick’}, then ‘old’ is condition 1, ‘young’ is condition 2, and so on. The columns in your IC text file should correspond to this arrangement as well. If you have an unequal number of participants in your between subjects design, just delimit empty rows with commas. For example, in bbICfile.txt you will see that condition 1 only has 3 subjects. A comma delimited space in row 4 column 1 is needed so STATSLAB knows which subjects are in which condition. For between-within (mixed) designs, the same construction applies, except that you only need a column for each level of factor A (the
￼between subjects factor). For example, if you have a 2x2 between-within subjects
design, with condnames, {‘old_face’ ‘old_house‘ ‘young_face’ ‘young_house}, then the
IC text file needs only 2 columns of numbers indicating which IC to choose. This is
because there are 2 levels for factor A (the between subjects factor of age in this case).
This difference in construction is simply due to the fact that if I choose IC #5 to extract
for a subject in the ‘old_face’ condition, I would also want to extract that same
component for that subject in the ‘old_house’ condition, as ‘face’ and ‘house’ are within
subjects conditions and share identical ICA decompositions. Of course it would not
make sense to compare different components for the same person across two
conditions (there would surely be a significant difference, but a meaningless one).
Another IC extraction option is,

`'icamax' , 'wwICfile.txt'`

This would reduce the data for each subject down to the IC listed in the text file. Once the data has been projected back to the scalp, STATSLAB finds whichever site has the maximum weight for that IC, according to the ICA weight matrix, and extracts its data. For example, if you chose a medial-frontal IC for a particular subject, that component would be projected back to the scalp, and some site at or around FCz would probably have the maximum weight and its data would be extracted.
Finally, here are some examples of ExtractData.m as it would look in the MATLAB
command line.

    [STATS]=ExtractData({'AE' 'AH' 'SE' 'SH'}, [], [2 2],'ww','Occipital_Analysis','scalpchan',{'A23', 'A24' })


This would extract data from the listed scalp sites, and save the STATS structure with
the filename STATS_Occipital_Analysis.mat. If I wanted IC data I could enter,

    [STATS]=ExtractData({'AE' 'AH' 'SE' 'SH'}, 'condfiles_icamax_analysis.mat', [2 2],'ww','icamax_analysis','icamax', 'wwICfile.txt')


This would load the file condfiles_icamax_analysis.mat instead of displaying a browser
for you to choose the files (if you had manually loaded the files once before). The data would be reduced to the ICs in wwICfile.txt and data at the site with the max weight for those components would be extracted. The STATS structure would be saved as STATS_icamax_analysis.mat. After successfully running ExtractData.m, you will have one file for each subject that holds the extracted data. These files are in the native MATLAB format (.mat). Original filenames are preserved but with the word “extracted” appended to them.