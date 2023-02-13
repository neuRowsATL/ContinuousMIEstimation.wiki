## Data Fraction Selection to Estimate Mutual Information
> The Kraskov, Stoegbauer, Grassberger (KSG) estimator for mutual information is a powerful tool for continuous distributions that affords both an estimate of mutual information as well as an error of the estimate as presented by Holmes and Nemenman 2019. Use the Data Fraction view to review k-values that were automatically determined or to select your own k-values.


## Screenshot of Data Fraction View
![](https://github.com/neuRowsATL/ContinuousMIEstimation/blob/f95d9c1fd0852df6937c6c61d67eaa75ae699d7f/ContinuousMIEstimation%20GUI%20Data%20Fracs.png)

## Workflow for Data Fraction Selection
1. After running the KSG calculation for the selected analysis objects (see Wiki page GUI | 2. Plotting Joint Distributions), use the Data Fraction view to review and select k-values for final mutual information estimates.

2. Select **"Data Fraction"** from the "Choose View" dropdown menu in the middle panel.

3. Select the **analysis object of interest** from the "Analysis Object" dropdown menu under the "Data Frac" tab in the right panel.

4. Select the **subgroup of interest** from the "Subgroup" dropdown menu under the "Data Frac" tab in the right panel.

5. Specify which `k-values` and `data fractions` to plot. By default, k-values 1-9 are shown with data fractions 1-10.

6. Click **"Update Plot"** to force re-plotting if necessary.

7. Follow the procedure laid out in Holmes and Nemenman 2019 to select a `stable k-value` for the mutual information estimate of the selected subgroup.

> If a k-value was selected automatically by the internal selection algorithm, the k-value plot will be selected. If there was insufficient data to estimate, the algorithm may automatically indicate this in the "Subgroup k Selection" dropdown in the "K Selection Auditing" pane in the right panel. If no k-value or reason was determined for the subgroup, the "Subgroup k Selection" dropdown will be set to "NEEDS AUDIT" and the user will need to specify a k-value or a reason for no k-value.

8. **Select a k-value** by clicking on the respective data fraction plot (or specify a reason for no good k-values).

> Roll the mouse over a plot to highlight the k-value in the k-stability plot at the top of the data fraction view. Hotkeys can also be used to select a k-value (simply hit the number of the k-value to use; may not work for double-digit k-values) or use the alpha-hotkey from the dropdown menu as indicted within the square brackets ([alpha]).

9. Once a k-value or reason for no k-value is selected, click the **"Set Subgroup"** button. To skip setting the k-value or to move to the next subgroup, click "Next Subgroup".

10. Once all k-values have been specified, the GUI will automatically change to "Summary" view.