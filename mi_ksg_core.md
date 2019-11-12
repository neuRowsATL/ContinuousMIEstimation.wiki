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

    **Note:** If I change append to be able to handle cases where there have not been any calculations even if it is set to true, then I will need to propogate that change to this function by simply adding a check to see if mi_data is empty. 

3. `r = get_mi(obj, k, errThreshold)`

    This function outputs the errors and mi-values. 

    **Note:** Bryce's version of the code takes in an error threshold, but my version does not. We should use Bryce's version here, but we should consider making some changes. 




