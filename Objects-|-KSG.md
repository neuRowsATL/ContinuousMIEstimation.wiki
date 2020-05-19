At the core of the library are two classes that manage the bookkeeping of mutual information estimates and the actual running of the Kraskov-Grassberger-Stoegbauer algorithm to estimate entropy.

## mi_ksg_sims


## mi_ksg_core

**PROPERTIES**

`verbose`: for debugging purposes

`x`: matrix of x data

`y`: matrix of y data

`k_values`: k values for running the estimates on

`mi_data`: MI value, error estimate, data fraction, k_value

`opt_k`: Optimized k-value. If -1, only runs MI calculation without any error estimate

`data_fracs = 10`: The number of data fractions to go through 

`sim_obj`: sim manager object


**METHODS**

`mi_ksg_core()`

`r = get_core_dataset(obj, append)`

`set_core_data(obj, dataset, append)`

`r = get_mi(obj, k, errThreshold)`
 
`r = find_k_value(obj)`

`r = fractionate_data(obj, k)`





