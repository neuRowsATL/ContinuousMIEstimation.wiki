The mi_analysis class is used as the basis for analysis objects that can handle data groupings and keeping track of mutual information estimates. Because different analyses may require different data metrics and different ways of grouping data, the mi_analysis class and its inherited classes are intended to provide the foundation and flexibility to adapt the library to your analysis needs.

## mi_analysis
**PROPERTIES**

`varNames`: indicates which data(s) to pull

`objData`: reference to which data object to pull from 

`objBehav`: reference to which behaviour object to pull from (optional)

`arrMIcore`: reference to to MIcore object

`sim_manager`: reference to the sim_manager object

`append`: specify whether to re-run analysis or just for k-values that have not been previously included

`verbose`: level of output for progress and troubleshooting/debugging

`notes`: indicates how much data has been omitted (optional)

`reparam`: indicates whether to re-parameterize 

**METHODS**

`obj = mi_analysis(objData, objBehav, varNames, varargin)`: Default constructor mi_analysis object

    **REQUIRED INPUTS**

    `objData`: reference to mi_data object

    `objBehav`: reference to mi_data object. Specified to be a behaviour type data object 

    `varNames`: cell array of strings

    `append`: logical value, defaulted to true

    `verbose`: integer value, defaulted to 1  

    `reparam`: integer value, defaulted to 2 

    Initializes an empty arrMIcore and sim_manager.

`buildMIs(obj, mi_data)`: Populates the arrMIcore given a data object

    **Required Inputs**
    
    `mi_data`: data used to populate the arrMIcore

`calcMIs(obj)`: calls run_sims() on the obj.sim_manager

`getMIs(obj)`: retrieves MI values from the core object and stores them in arrMICore

`r = returnMIs(obj)`: Returns the MI estimates and error in r.mi and r.err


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
