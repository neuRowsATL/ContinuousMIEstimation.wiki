## Joint Distribution to Verify Segmentation
> Use the Joint Distribution view to confirm that data have been segmented correctly. KSG requires that data data have consistent dimensions, which means that datasets with varying numbers of spikes or other features will need to be segmented into groups that share the same dimension. For example, a dataset with trials/cycles in which there are 0, 2, 3, or 4 spikes will be segmented into 4 groups: Subgroup 0 (no spikes), Subgroup 2 (2 spikes), Subgroup 3 (3 spikes), and Subgroup 4 (4 spikes). Using joint distribution plots will help you confirm that these groups were generated correctly and they provide visual support for the final estimates of mutual information.

## Screenshot of Joint Distribution View

![](https://github.com/neuRowsATL/ContinuousMIEstimation/blob/f95d9c1fd0852df6937c6c61d67eaa75ae699d7f/ContinuousMIEstimation%20GUI%20Joint%20Distro.png)

## Workflow for Joint Distributions
1. Build analysis objects using instructions in Section 1. Analysis Build & Raster

2. Select **"Joint Distribution"** from the "Choose View" dropdown menu in the middle panel

3. Select the **analysis object of interest** from the "Analysis Object" dropdown menu under the "Data Frac" tab in the right panel. Each analysis comparison that was selected for the build will be "explorable" with the Joint Distribution and Data Fraction views.

4. Select the **subgroup of interest** from the "Subgroup" dropdown menu under the "Data Frac" tab in the right panel. Each subgroup corresponds to a segment of the dataset with n spikes where n is the number of spikes in a trial/cycle. Data is segmented so that the dimensions of arrays are consistent for analysis. See Holmes and Nemenman 2019 and Srivastava et al. 2017 for more detail.

5. Select the **variables/features to be visualized**. Note that each subgroup will only have two variables each of which may have multiple dimensions for plotting. Only ONE VARIABLE can have multiple features to plot.

6. Turn on the **marginal histograms** to visualize the distribution of each variable as a histogram.

7. Click **"Update Plot"** to force the plot to update if it does not do so automagically.

8. After confirming joint distributions of analysis objects and subgroups are consistent with the expected formatting. Click **"Calc Only"** in the "Run Analysis" pane of the left panel to run the KSG estimator algorithm for the selected analyses.
> A prompt may ask where the KraskovStoegbauerGrassberger folder is located in order to run MIxnyn.exe. A parallel pool will automatically be generated to quickly run all required estimations of mutual information across all data fractions for each analysis object -- a single analysis object can require nearly 500 KSG estimations in order to achieve a stable result with error bars.