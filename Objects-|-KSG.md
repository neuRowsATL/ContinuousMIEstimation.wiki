At the core of the library are two classes that manage the bookkeeping of mutual information estimates and the actual running of the Kraskov-Grassberger-Stoegbauer algorithm to estimate entropy.

## mi_ksg_sims

### PROPERTIES

* `verbose` - level of output for reference and debugging
* `notes`
* `mi_core_arr = {}` - array of mi_core objects
* `thread_count` - number of available cores for running in parallel 
* `par_mode` - flag to run in parallel mode

<br /> 

### METHODS

### obj = mi_ksg_sims(mode, verbose)

> Default constructor of mi_ksg_sims objects. Defaults to running in parallel and no verbose output.

* `mode` - boolean value to determine to run in parallel or not
* `verbose` - level of output for reference and debugging

<br /> 

### add_sim(obj, obj_mi_core) 

> Method that adds a given core object to mi_core_arr property.

* `obj_mi_core` - a core obj to be added to run simulations on

<br />

### remove_sim(obj, idx)

> Removes a core object from the list of core objects given an index

* `idx` - index indicating which core object to remove

<br />

### run_sims(obj)

> Method for running simulations

<br /> 

## mi_ksg_core

### PROPERTIES

* `verbose` - determines level of output for reference and debugging
* `x` - matrix of x data
* `y` - matrix of y data
* `k_values` - array of k-values
* `mi_data` - object holding the MI value, error estimate, data fraction, and k-value
* `opt_k` - value of optimized k value; if -1, runs MI calculation without any error estimate
* `data_fracs = 10` - number of data fractions
* `data_frac_stab_mat` - data fraction stability matrix for auditing
* `k_val_stab_mat` - k value stability matrix for auditing 
* `append` - Specify whether to re-run all analysis or just run analysis for k-values that have not been previously included 
* `sim_obj` - sim_manager object
* `set_seed = false` - Can manually set to true for troubleshooting purposes 
* `analysis_failure` - Value changed if NaN value is returned for overall MI; defaulted to 'NONE'
<br />

### METHODS

### obj = mi_ksg_core(sim_obj, x, y, varargin)

> Constructor for mi_ksg_core object.

* `sim_obj` - mi_ksg_sim object to handle simulations
* `x` - matrix for x data
* `y` - matrix for y data
* `ks_arr` (optional) - array of k values. Defaulted for values from 1 to 9
* `opt_k` (optional) - value that is either -1, 0, or 1
* `append` (optional) - boolean value that is defaulted to true for the append property
* `verbose` (optional) - integer value for verbose property. defaulted to 1 

<br />

### r = get_core_dataset(obj) 

> Method to run mi calculations and returns an array of estimates

<br />

### set_core_data(obj, dataset)

> Method that takes the MI calculations and processes the results

* `dataset` - dataset retrieved from get_core_dataset() 

<br /> 

### r = get_mi(obj, errThreshold, varargin)

> Method that returns MI estimate and error

* `obj` - mi_ksg_core object
* `errThreshold` - error threshold in MI calculations for k values
* `k_value` (optional) - integer value defaulted to 0 used to determine k value. 

<br />

### find_k_value(obj)

> Method to determine the best k-value to use 

### r = get_opk_mi(obj)

> Method that returns the mutual information and error of the optimal k value

### r = get_singlek_mi(obj,k)

> Method that returns the mutual information and error of a given k value

* `k` - k value used for calculations

<br />

### r = get_stabMat_dataFrac(obj, k)

> Method that returns the stability matrix through the data fractions given a k value

* `k` - k value used for calculations

<br />

### r = test_dataFrac_stab(obj, dataFrac_stab_matrix)

> Method returns a data fraction stability weight for a single k value

* `dataFrac_stab_matrix` - stability matrix outputted from get_stabMat_dataFrac() 

<br />

### r = get_stabMat_kvals(obj, ks)

> Method that fills in the stability matrix for all data fraction with stable k values

* `ks` - array of k values 

<br /> 

### r = test_k_stab(obj, ks, stable_Ks, k_stability_matrix)

> Method that returns a vector containing the stability weights

* `ks` - array of k values
* `stable_ks` - array containing stable k values
* `k_stability_matrix` - matrix containing the stability weights of different k values

<br /> 

### r = fractionate_data(obj, k)

> Method that returns cell array of fractionated datasets with x-data, y-data, k-value, and ix

* `k` - k value used for calculations 

<br />