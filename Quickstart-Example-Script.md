# How to Run the MATLAB Library

In the folder `Example File and Scripts`, you will find three files: 
* `20200422_bl21lb21_example_data.mat`
* `Construct_dataObjs.m`
* `Run_NN_analysis.m`

_Note- prior to running any analysis, you will need to add the KSG folder to your global path and compile the c code._

Steps for Running Analysis: 
1. Add the repository to your path. 
2. Open `Construct_dataObjs.m` and run the script.
3. Open `Run_NN_analysis.m` and run the script.
4. Put the four analysis object files into their own individual folder.
5. Navigate to the folder of one analysis object file.
6. Open and run `make_kSelectionPlots.m`. Select the folder containing the analysis object. This script will make and save all the k plots for auditing.
7. Open each analysis object, and notate on your own document (I use an excel spreadsheet) what k values have been automatically selected by the algorithm. You can find this in `a_cc.arrMIcore(:,3)`. If there is a number, the algorithm has automatically selected a k value. If there is a warning message, you will need to manually select the rest using the k plots. 
8. For each analysis object, go through its respective k plots, and select k values for all groups for which the algorithm has failed to select a k value. 
* For each k plot, there are a total of 10 subplots. The topmost subplot shows the mutual information in bits (y-axis) of each k value from 1 through 9 (x-axis), while the bottom 9 plots are showing the mutual information (y-axis) of each data fraction (x-axis) of a single k value.
* The goal is to select the best k from analyzing all 10 subplots. The k value’s individual plot should show stability for the first 4 data fractions and when looking at the topmost subplot that shows all of the k values, the k value should be stable with its neighbors. Note, if there are no k values with data fraction stability or stability across k’s, then you will have to omit this MI estimate and you will not be able to select a k value.
9. After documenting your manually selected k values, in the command window, input `a_cc.aduitKs`. Then, manually enter k values for each subgroup for which the algorithm has failed to select a value. If there is a subgroup for which you have not selected a k value, you can type 'NONE'. Once you have finished manually selecting the k values, save the object with a different name that indicates that it has been audited. 
10. After saving the object, in the command window, input `a_cc.returnMIs` to get the mutual information and error of the object.

# Criteria for K Selection:

![Criteria for K Selection-01](https://user-images.githubusercontent.com/95668347/187983099-5d5f7b89-1c37-4bc0-8a06-b7bdc9aa99bc.png)
![Criteria for K Selection-02](https://user-images.githubusercontent.com/95668347/187983101-1e9b67da-8126-4d4b-a9fe-f3526b5b80c9.png)
![Criteria for K Selection-03](https://user-images.githubusercontent.com/95668347/187983105-f7b95c96-35fd-4113-874a-4d12070c3e38.png)
![Criteria for K Selection-04](https://user-images.githubusercontent.com/95668347/187983107-b84cf2ce-9cd3-4358-88f7-e533273a851f.png)
![Criteria for K Selection-05](https://user-images.githubusercontent.com/95668347/187983108-388ee899-4db0-4875-a2c7-c3a5e70d94dc.png)
![Criteria for K Selection-06](https://user-images.githubusercontent.com/95668347/187983110-efa308a8-4382-405e-983c-d9a33b18a8d8.png)
![Criteria for K Selection-07](https://user-images.githubusercontent.com/95668347/187983112-72ac593a-60a7-46a0-9870-4e748ed9ded1.png)
![Criteria for K Selection-08](https://user-images.githubusercontent.com/95668347/187983113-552b9f40-fa63-4f5b-92f6-ea2027e4fa89.png)
![Criteria for K Selection-09](https://user-images.githubusercontent.com/95668347/187983116-d489f382-7fef-41e8-9b3c-ba83514787e8.png)
![Criteria for K Selection-10](https://user-images.githubusercontent.com/95668347/187983118-0c0458f0-122d-448c-8d37-ec93dcabe3ee.png)
![Criteria for K Selection-11](https://user-images.githubusercontent.com/95668347/187983119-1eb26118-e414-45ed-8c83-80ddb428a135.png)
![Criteria for K Selection-12](https://user-images.githubusercontent.com/95668347/187983120-b84d7e35-ed4d-438b-99db-94ab71187264.png)
