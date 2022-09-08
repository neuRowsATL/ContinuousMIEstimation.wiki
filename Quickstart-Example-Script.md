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

![Criteria for K Selection-01](https://user-images.githubusercontent.com/95668347/189017764-9134dfce-d559-4492-9835-e0265cbe7b60.png)
![Criteria for K Selection-02](https://user-images.githubusercontent.com/95668347/189017765-cf6a7000-92cf-4bc7-a157-7cc28e4b6990.png)
![Criteria for K Selection-03](https://user-images.githubusercontent.com/95668347/189017767-7a309817-80f9-494e-b95e-8f66141b6b90.png)
![Criteria for K Selection-04](https://user-images.githubusercontent.com/95668347/189017769-e3d2ba6e-4952-4385-8856-7aa33b916bed.png)
![Criteria for K Selection-05](https://user-images.githubusercontent.com/95668347/189017771-0a487333-e7c5-4816-8eec-2498a7fbc49c.png)
![Criteria for K Selection-06](https://user-images.githubusercontent.com/95668347/189017772-0989e437-d452-4f11-8997-379fcbe1ebf8.png)
![Criteria for K Selection-07](https://user-images.githubusercontent.com/95668347/189017774-0367ae81-8404-421f-abf9-5f57d5cd0c19.png)
![Criteria for K Selection-08](https://user-images.githubusercontent.com/95668347/189017776-6b4acb49-ddad-4e09-8e74-0ccae9ab0b5c.png)
![Criteria for K Selection-09](https://user-images.githubusercontent.com/95668347/189017778-5bb008cd-04b8-4697-91f2-9d2537910965.png)
![Criteria for K Selection-10](https://user-images.githubusercontent.com/95668347/189017780-a7e96dc8-b62a-4c54-b450-ceed4fe772d3.png)
![Criteria for K Selection-11](https://user-images.githubusercontent.com/95668347/189017782-04659ef8-98bf-4fe6-a1e3-2c9bf01a354c.png)
![Criteria for K Selection-12](https://user-images.githubusercontent.com/95668347/189017783-ae9bb840-b863-4d28-a62d-450c7a7b61f9.png)