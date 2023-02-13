## Result Summaries with Error Bars
> Use the Summary view to visualize and organize results!

## Screenshot of Summary View
![](https://github.com/neuRowsATL/ContinuousMIEstimation/blob/f95d9c1fd0852df6937c6c61d67eaa75ae699d7f/ContinuousMIEstimation%20GUI%20Summary.png)

## Workflow to Visualize Results Summaries
1. After running the KSG estimator for the selected analyses, see Wiki page GUI | 3. Plotting Data Fractions, use the Summary view to visualize the mutual information estimates with error bars

2. Click "Check All" or "Uncheck All" to **specify which analysis objects will be plotted**.

3. Highlight an analysis object in the **"Select Analysis Objects"** listbox and then click "Move Up" or "Move Down" to set the order of results from left (top) to right (bottom) in the summary graph.

4. Create a **"stacked bar" group** by clicking "Create Stack" and providing a name for the stack. Select an analysis object and use the "Move Up" or "Move Down" buttons to position the analysis object immediately under the stack group. Click "Nest Above" to move the highlighted analysis object into the stack group. Stacks can be nested within groups. Remove an analysis object from the stack group by highlighting the nested analysis object and then clicking "Unnest". Removing a stack will move any nested analysis object to the bottom of the listbox.

5. Create a **"grouped bar" group** by clicking "Create Group" and providing a name for the group. Select an analysis object and use the "Move Up" or "Move Down" buttons to position the analysis object immediately under the group. Click "Nest Above" to move the highlighted analysis object into the group. Stacks can be nested within a group, but groups CANNOT be nested within stacks nor groups. Remove an analysis object from a group by highlighting the nested analysis object and then clicking "Unnest". Removing a group will move any nested analysis objects to the bottom of the listbox.

6. Specify any `criteria to omit subgroups` from the final estimate for mutual information using the "Select data to discard" listbox under the "Summary" tab in the right panel. Subgroups with no k-values selected and where a corresponding reason was specified will be omitted from the resulting measure of mutual information.

> Mutual information measures are calculated by taking the KSG estimate of mutual information for each subgroup and multiplying it by the corresponding fraction of trials/cycles that are in that subgroup where the total number of trials/cycles is determined by the subgroups with k-values or reasons that are selected to be INCLUDED in the final estimate. Selecting reasons to omit data will reduce the overall number of trials/cycles that are included in the final estimate, thus increasing the relative weighting of each subgroup's mutual information.
>
> **It is up to the user to justify inclusion/exclusion of data.**

7. Click **"Update Plot"** to force a re-plotting of the selected/formatted analysis objects.