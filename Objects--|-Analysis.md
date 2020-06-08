The mi_analysis class is used as the basis for analysis objects that can handle data groupings and keeping track of mutual information estimates. Because different analyses may require different data metrics and different ways of grouping data, the mi_analysis class and its inherited classes are intended to provide the foundation and flexibility to adapt the library to your analysis needs.

## mi_analysis
**PROPERTIES**

`vars`: vector of integers

`varNames`: indicates which data(s) to pull

`objData`: reference to which data object to pull from

`objBehav`: reference to which behavior object to pull from (optional) 

`arrMIcore`: reference to MI core object

`sim_manager`: reference to sim manager object

`append`: specify whether to re-run analysis or just for k-values that have not been previously included

`verbose`: level of output for progress and troubleshooting/debugging 

`notes`: indicates how much data has been omitted (optional)

`reparam`: indicates whether to re-parameterize 


**METHODS**

`mi_analysis()`

`buildMIs()`

`calcMIs()`

`getMIs()`

`r = returnMIs()`


# Inherited Classes
## calc_count_behav

## calc_count_count

## calc_count_count_behav

## calc_isi_isi

## calc_timing_behav

## calc_timing_count

## calc_timing_count_behav

## calc_timing_timing

## calc_timing_timing_behav
