In the folder `Example File and Scripts`, you will find three files: 
* `20200422_bl21lb21_example_data.mat`
* `Construct_dataObjs.m`
* `Run_NN_analysis.m`

_Note- prior to running any analysis, you will need to add the KSG folder to your global path and compile the c code._

Steps for Running Analysis: 
1. Open `Construct_dataObjs.m`, and make sure the entire Repo is added to your path.
2. Run each section of the script. 
3. Open `Run_NN_analysis.m`
4. Run each section EXCEPT for the last section. 
5. Put the saved analysis object files into their own folder.
6. Navigate to that folder. 
7. Run `make_kSelectionPlots.m`. Select the folder containing the analysis objects. This script will make and save all the k plots for auditing. 
8. Open each analysis object, and notate on your own document (I use an excel spreadsheet) what k values have been automatically selected by the algorithm. You can find this in `a_cc.arrMIcore(:,3)`. If there is a number, the algorithm has automatically selected a k value. If there is a warning message, you will need to manually select the rest using the k plots. 
9. Go through the k plots, and select k values for all groups for which the algorithm has failed to select a k value. First look at data fraction stability (bottom nine plots) for each k value. The goal is to select a k value that has consistent MI estimates for each data fraction size. Priority should be given to the first four data fractions if it is not possible to find stability for all data fractions. After k values with stable data fractions are identified, you should look at the top plot to see if different k values result in different MI estimates. Select a k value from a group of consistent k values with stable data fractions that minimizes the error. Note, if there are no k values with data fraction stability or stability across ks, then you will have to omit this MI estimate, and you will not be able to select a k value.
10. After documenting your manually selected k values, you can run the bottom part of the script. You will be asked to manually enter k values for each subgroup for which the algorithm has failed to select a value. If there is a subgroup for which you have not selected a k value, you can type `'NONE'`. Be attentive to the numbers, and make sure to enter the correct k values for the correct subgroup. Running this function changes the property `k_audited` from `'No'` to `'Yes'`. 



* What types of features on which plots can/need to be used to check that script is being used correctly