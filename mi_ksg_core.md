We end up with one core object for each mi_estimate subgroup

Properties

* `verbose` -for debugging purposes

* `x` - matrix of x data

* `y`- matrix of y data

* `k_values` - k values for running the estimates on

* `mi_data` - MI value, error estimate, data fraction, k_value 

    **Note:** This is where mine differs from Bryce's - mine lists k_value as a component of the mi_data array, but Bryce's does not. TBD whether this actually differs in the storage. 

* `opt_k` Optimized k-value. If -1, only runs MI calculation without any error estimate

    **Note:** The code for optimizing the k value doesn't seem to be working well right now. We will need to go through the plots by hand. 

* `data_fracs = 10` The number of data fractions to go through 

    **Note:** We may want to change this to 4 if we really only care about stability for at least four data fractions. This would give us more error estimates for more subgroups. 

* `sim_obj` - sim manager object


Methods

1. Instantiator

    These are the same for Bryce and my versions of the code. All of the properties are set here except data_fracs. Additionally, there is a call to `obj.add_sim(sim_obj, obj)` to add the new core object to the sim_manager list.

    **Note:** We should switch the way inputs are given to this function and use inputParser, but this is not a big deal, and we can do this later. 

2. `r = get_core_dataset(obj, append)`

    **Note:** This is where I have the optional `append` input, but Bryce's code does not. I want to keep this input, but I would like to adjust the code such that it can identify if there have not been any estimates run yet, even if `append == 1`, then we just run all the calculations from scratch. To do this, I will probably want to move the if statement with append outside the for loop and set it up so that there is a check to see if mi_data is empty and if not, then we append by only iterating through k-values that have not been run yet, and if it is empty then iterating through all the k values. 

    The purpose of this function is to set up all the datasets that will be sent through the mi_estimator. This function fills in the mi_data arrays for all the k values and all the data fractions. If `append == 1`, then it only iterates through k values that have not been filled in yet. The function calls `r = cat(1,r, fractionate_data(obj, obj.k_values(i)))`

    **Note:** I was having some trouble here previously because some of the key values that belonged to the different data fractions were equivalent. I'm not sure if I was able to fix it. We should make a point to check for that, and we should see if we need to change something to prevent the degeneracy. 

3. `set_core_data(obj, dataset, append)`

    The purpose of this function is the take the completed sim_manager calculations and process the results. The function iterates through each unique key and puts the estimates that share a key together. It identifies the number of data fractions that share the key, averages the mis from those data fractions and compiles that average, stdev, and k value together for storage. 

    Here the append flag adds the new `tmp_mi_data` on to the mi_data property that is stored in the core object. 

    `obj.mi_data` stores `{mean(mi), var(mi)^0.5, count, k}` for all the data fractions for all k values. This is true for both Bryce and my code. This means that the stdevs are the values that are stored in the core objects. We need to make sure this is consistent throughout. 

    **Note:** If I change append to be able to handle cases where there have not been any calculations even if it is set to true, then I will need to propagate that change to this function by simply adding a check to see if mi_data is empty. 

3. `r = get_mi(obj, k, errThreshold)`

    This function outputs the errors and mi-values. 

    **Note:** Bryce's version of the code takes in an error threshold, but my version does not. We should use Bryce's version here, but we should consider making some changes. 

    **Note:** The error code is different between Bryce's and mine as well. We need to go through this step-by-step. 
    * In Bryce's code, similarly to my code, `set_core_data` stores the stdevs of the mi estimates, not the variances. When my `get_mi(...)` function pulls these values out, it correctly labels them as the stdevs, but Bryce's function labels them as the variances. 

    **Note:** Based on looking through `findMI_KSG_stdev.m`, my version of the error code correctly outputs the error. Bryce's version outputs the error of the error. We will need to re-calculated everything that was run with Bryce's code. 

4. `r = find_k_value(obj)`
    I'm skipping this function because we decided that we don't have a good way to optimize the k value yet. 

5. `r = fractionate_data(obj, k)`

    This function segments the data into data fraction groups. 

    We iterate through each number of subsamples to make. First, we randomly permute the indices of x so that the subgroups of data are randomly selected. Then we segment the data into relatively equal sized subgroups. Next a while loop assigns a random hexadecimal key to the subsampled estimates. 

    **Note:** There may be something wrong with this while loop. We should check to see if the `strcmp(...)` is working the way we think it is. Some subsamples got eroneously clumped together in some of my runs of this script. 

    Next, the data is split into each subsampled group and filled into a cell array. 

    These functions look good, and should be working similarly. 

    **Note:** We should check to verify that the subsampled groups consist of what we think they consist of at this level. 




