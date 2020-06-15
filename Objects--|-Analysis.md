The mi_analysis class is used as the basis for analysis objects that can handle data groupings and keeping track of mutual information estimates. Because different analyses may require different data metrics and different ways of grouping data, the mi_analysis class and its inherited classes are intended to provide the foundation and flexibility to adapt the library to your analysis needs.

## mi_analysis
### PROPERTIES

* `varNames`: indicates which data(s) to pull

* `objData`: reference to which data object to pull from 

* `objBehav`: reference to which behaviour object to pull from (optional)

* `arrMIcore`: reference to to MIcore object

* `sim_manager`: reference to the sim_manager object

* `append`: specify whether to re-run analysis or just for k-values that have not been previously included

* `verbose`: level of output for progress and troubleshooting/debugging

* `notes`: indicates how much data has been omitted (optional)

* `reparam`: indicates whether to re-parameterize 

* `k_audited = 'No'`: indicates whether the k-values have been manually audited

<br />

### METHODS

### obj = mi_analysis(objData, objBehav, varNames, varargin)

> Default constructor mi_analysis object

* `objData`: reference to mi_data object

* `objBehav`: reference to mi_data object. Specified to be a behaviour type data object 

* `varNames`: cell array of strings

* `append` (optional): logical value, defaulted to true

* `verbose` (optional): integer value, defaulted to 1  

* `reparam` (optional): integer value, defaulted to 2 

<br />

### buildMIs(obj, mi_data) 

> Populates the arrMIcore given a data object

* `mi_data`: data used to populate the arrMIcore

<br />

### calcMIs(obj) 

> Calls run_sims() on the obj.sim_manager

<br />

### getMIs(obj) 

> Retrieves MI values from the core object and stores them in arrMICore

<br />

### r = returnMIs(obj) 

> Returns the MI estimates and error in r.mi and r.err

<br />

### auditKs(obj)

> Go through each subgroup and determine if a K value was automatically selected

<br />

## Inherited Classes
## calc_count_behav
### PROPERTIES
    `b_timeBase`:

    `feature`:

    `start`:

    `dur`:

    `nSamp`:

    `nPC`:

### METHODS
`obj = calc_count_behav(objData, objBehav, varNames, varargin)`: default constructor

    **REQUIRED INPUTS**

    `objData`

    `objBehav`

    `varNames`

    *OPTIONAL INPUTS**

    `b_timeBase`: string format for time. Either "time" or "phase", defaulted to "phase"

    `feature`: string containing desired feature. Either "raw', 'pca', or 'residual'. Defaulted to 
    'residual'

    `start`: numeric value indicating that must correspond with the b_timeBase. Either in radians (0 to 
    2pi) or ms (integer). Defaulted to pi/2.

    `dur`: numeric value indicating the duration corresponding with b_timeBase. Either in radians (o to 
    2pi) or ms (integer). Defaulted to pi

    `nSamp`: integer indicating the number of samples. Defaulted to 11

    `nPC`: integer indicating the number of principle components used. Defaulted to 3

`buildMIs(obj)`

## calc_count_count

## calc_count_count_behav

## calc_isi_isi

## calc_timing_behav

## calc_timing_count

## calc_timing_count_behav

## calc_timing_timing

## calc_timing_timing_behav
