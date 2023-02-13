## Screenshot of Build & Raster View
![](https://github.com/neuRowsATL/ContinuousMIEstimation/blob/f95d9c1fd0852df6937c6c61d67eaa75ae699d7f/ContinuousMIEstimation%20GUI%20Build.png)

## Pipeline for Build & Raster Visualization
1. Provide an Analysis ID Tag to track the set of analyses. This parameter helps to keep data files, analysis objects, and summaries organized.

2. Select a working directory.

3. Select the neural data object -- neural data needs to be formatted as an mi_data_neural object prior to import. See ExampleFilesandScripts/Example Files and Scripts/Construct_dataObjs.mat for an example of how to format and generate neural data object.

4. Select the behavior data object -- the object can contain ONLY cycle times for a neuron-neuron comparison or it will need to include behavior cycle data for neuron-behavior analyses. See ExampleFilesandScripts/Example Files and Scripts/Construct_dataObjs.mat for creating a behavior object with cycle times ONLY. See ExampleFilesandScripts/Example Files and Scripts/run_behav_neur_analysis.m for creating a behavior object from raw behavior data.

5. Select the variables for analysis in the "Variables" listbox under the "Analysis" tab

6. Select the analysis comparisons from the "Comparisons" listbox under the "Analysis" tab

7. Specify any data formatting parameters including phase or feature for neural data and behavior data in the "Analysis" tab

8. Specify any KSG algorithm parameters under the "KSG" tab, including: cycles to analyze, k-nearest neighbors to calculate, and data fractions.

9. Specify any other parameters for analyses of interest including inter-spike interval and jitter parameters.

10. Once analysis parameters have been set, click "Build ONLY" in the "Run Analysis" panel.

