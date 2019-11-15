We end up with one core object for each mi_estimate subgroup

Properties

* `verbose` -for debugging purposes

* `x` - matrix of x data

* `y`- matrix of y data

* `k_values` - k values for running the estimates on

* `mi_data` - MI value, error estimate, data fraction, k_value

* `opt_k` Optimized k-value. If -1, only runs MI calculation without any error estimate

* `data_fracs = 10` The number of data fractions to go through 

* `sim_obj` - sim manager object


Methods

1. Instantiator

    These are the same for Bryce and my versions of the code. All of the properties are set here except data_fracs. Additionally, there is a call to `obj.add_sim(sim_obj, obj)` to add the new core object to the sim_manager list.

    **Note:** We should switch the way inputs are given to this function and use inputParser, but this is not a big deal, and we can do this later. 

2. `r = get_core_dataset(obj, append)`

3. `set_core_data(obj, dataset, append)`


3. `r = get_mi(obj, k, errThreshold)`
 

4. `r = find_k_value(obj)`
    I'm skipping this function because we decided that we don't have a good way to optimize the k value yet. 

5. `r = fractionate_data(obj, k)`





