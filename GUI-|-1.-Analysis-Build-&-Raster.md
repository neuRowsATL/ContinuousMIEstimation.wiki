## Raster View to Verify Import
> The raster and timeline views should be used to verify that the data objects were created correctly and to ensure that the data is formatted consistently between data objects. Look for "systemic" drifts or unexpected data points or data point patterns.

## Screenshot of Build & Raster View
![](https://github.com/neuRowsATL/ContinuousMIEstimation/blob/f95d9c1fd0852df6937c6c61d67eaa75ae699d7f/ContinuousMIEstimation%20GUI%20Build.png)

## Pipeline for Build & Raster Visualization
1. Provide an `Analysis ID Tag` to track the set of analyses. This parameter helps to keep data files, analysis objects, and summaries organized.

2. Select a `Working Directory`.

3. Select the `Neural Data Object` -- neural data needs to be formatted as an mi_data_neural object prior to import. See ExampleFilesandScripts/Example Files and Scripts/Construct_dataObjs.mat for an example of how to format and generate neural data object.

4. Select the `Behavior Data Object` -- the object can contain ONLY cycle times for a neuron-neuron comparison or it will need to include behavior cycle data for neuron-behavior analyses. See ExampleFilesandScripts/Example Files and Scripts/Construct_dataObjs.mat for creating a behavior object with cycle times ONLY. See ExampleFilesandScripts/Example Files and Scripts/run_behav_neur_analysis.m for creating a behavior object from raw behavior data.

5. Select the variables for analysis in the **"Variables"** listbox under the "Analysis" tab

6. Select **"Raster"** from "Choose View" dropdown in the middle panel

7. Select variables from the **"Plot Variables"** listbox.

8. Specify whether variables should be plotted as a **raster or timeline**. A raster plot will use trial/cycle data from the behavior object to plot the trial/cycle # on the y-axis with data points within each trial/cycle scaled by phase. A timeline plot will organize data with the variable ID on the y-axis and the continuous time of the experiment on the x-axis.

9. Select the analysis comparisons from the **"Comparisons"** listbox under the "Analysis" tab

10. Specify any **data formatting parameters** including phase or feature for neural data and behavior data in the "Analysis" tab

11. Specify any **KSG algorithm parameters** under the "KSG" tab, including: cycles to analyze, k-nearest neighbors to calculate, and data fractions.

12. Specify any other parameters for analyses of interest including **inter-spike interval and jitter parameters**.

13. Once analysis parameters have been set, click **"Build ONLY"** in the "Run Analysis" panel.

