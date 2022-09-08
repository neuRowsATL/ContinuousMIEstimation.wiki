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

![Criteria for K Selection-01](https://user-images.githubusercontent.com/95668347/189017966-11903caa-e6d7-453f-9e43-cf4dfcd38886.png)
![Criteria for K Selection-02](https://user-images.githubusercontent.com/95668347/189017967-7496df0b-c996-4b14-9bb8-4ff1043a4192.png)
![Criteria for K Selection-03](https://user-images.githubusercontent.com/95668347/189017968-3b72f9fd-56d1-4a00-b845-c3be64b5391f.png)
![Criteria for K Selection-04](https://user-images.githubusercontent.com/95668347/189017970-942189e8-18ea-410f-867e-cace955122e0.png)
![Criteria for K Selection-05](https://user-images.githubusercontent.com/95668347/189017971-170ae8ba-2744-4a81-9308-e42ca3bff32a.png)
![Criteria for K Selection-06](https://user-images.githubusercontent.com/95668347/189017973-ffbd2248-124b-4b8c-81c8-a21b28cb03f2.png)
![Criteria for K Selection-07](https://user-images.githubusercontent.com/95668347/189017974-5cf706c1-ea4d-4e98-8492-d4639898681f.png)
![Criteria for K Selection-08](https://user-images.githubusercontent.com/95668347/189017976-87304a8c-0fd6-4d7d-b050-a80d121cc00d.png)
![Criteria for K Selection-09](https://user-images.githubusercontent.com/95668347/189017978-fc514be3-1719-4762-bf2b-58efef2be654.png)
![Criteria for K Selection-10](https://user-images.githubusercontent.com/95668347/189017980-6d82f7d2-2cf8-4ba2-8e5d-ee3af43f49a0.png)
![Criteria for K Selection-11](https://user-images.githubusercontent.com/95668347/189017983-fa9e6352-b579-4179-b955-d0feb1331520.png)
![Criteria for K Selection-12](https://user-images.githubusercontent.com/95668347/189017984-c6540bf2-47e8-46d4-b6e3-bdef2bda4235.png)