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

* `cycle_select`: indicates what cycles have been analyzed

<br />

### METHODS

### obj = mi_analysis(objData, objBehav, varNames, varargin)

> Default constructor mi_analysis object

* `objData` - reference to mi_data object

* `objBehav` - reference to mi_data object. Specified to be a behaviour type data object 

* `varNames` - cell array of strings

* `append` (optional) - logical value, defaulted to true

* `verbose` (optional) - integer value, defaulted to 1  

* `reparam` (optional) - logical value, defaulted to false

* `cycle_select` (optional) - integer value, defaulted to -1

<br />

### buildMIs(obj, mi_data) 

> Populates the arrMIcore given a data object

* `mi_data`: data used to populate the arrMIcore

<br />

### calcMIs(obj) 

> Calls run_sims() on the obj.sim_manager

<br />

### getMIs(obj) 

> Attempts to automatically select K value for each subgroup.  Retrieves MI values from the core object and stores them in arrMICore according to K selection. 

<br />

### r = returnMIs(obj) 

> Returns the MI estimates and error in r.mi and r.err 

<br />

### auditKs(obj)

> Go through each subgroup and determine if a K value was automatically selected. Allows user to manually enter K value for all subgroups without an auto-selected K value.

<br />

# Inherited Classes

## calc_count_behav
  
* `b_timeBase`
* `feature`
* `start`
* `dur`
* `nSamp`
* `nPC`

### METHODS

### obj = calc_count_behav(objData, objBehav, varNames, varargin) 

> default constructor

* `objData`
* `objBehav`
* `varNames`
* `b_timeBase` (optional) - string format for time. Either "time" or "phase", defaulted to "phase"
* `feature` (optional) - string containing desired feature. Either "raw', 'pca', or 'residual'. Defaulted to 'residual'
* `start` (optional) - numeric value indicating that must correspond with the b_timeBase. Either in radians (0 to 2pi) or ms (integer). Defaulted to pi/2.
* `dur` (optional) - numeric value indicating the duration corresponding with b_timeBase. Either in radians (0 to 2pi) or ms (integer). Defaulted to pi
* `nSamp` (optional) - integer indicating the number of samples. Defaulted to 11
* `nPC` (optional) - integer indicating the number of principle components used. Defaulted to 3

### buildMIs(obj)

> Method that populates the arrMIcore

<br />

## calc_count_count

* `discard_omittedData` - logical value, defaulted to false

### METHODS

### obj = calc_count_count(objData, objBehav, varNames, varargin)

> Default constructor
* `objData`
* `objBehav`
* `varNames`

### buildMIs(obj)

> Method that populates the arrMIcore

<br />

## calc_count_count_behav

* `b_timeBase`
* `feature`
* `start`
* `dur`
* `nSamp`
* `nPC`

### METHODS

### obj = calc_count_count_behav(objData, objBehav, varNames, varargin)
> Default constructor

* `objData`
* `objBehav`
* `varNames`
* `b_timeBase` (optional) - string format for time. Either "time" or "phase", defaulted to "phase"
* `feature` (optional) - string containing desired feature. Either "raw', 'pca', or 'residual'. Defaulted to 'residual'
* `start` (optional) - numeric value indicating that must correspond with the b_timeBase. Either in radians (0 to 2pi) or ms (integer). Defaulted to pi/2.
* `dur` (optional) - numeric value indicating the duration corresponding with b_timeBase. Either in radians (0 to 2pi) or ms (integer). Defaulted to pi
* `nSamp` (optional) - integer indicating the number of samples. Defaulted to 11
* `nPC` (optional) - integer indicating the number of principle components used. Defaulted to 3

### buildMIs(obj)

> Method that populates the arrMIcore

<br /> 

## calc_isi_isi

* `isi_cutoff` - cutoff in ms
* `isi_offset` - number of ISIs to offset
* `noise` - standard deviation of noise to add to isi in ms
* `shuffle` - boolean value whether to run code on mixed up spike times

### METHODS

### obj = calc_isi_isi(objData, objBehav, varNames, varargin)

> Default constructor

* `objData`
* `objBehav`
* `varNames`
* `isi_cutoff` (optional) - integer in ms units for cutoff, defaulted to 200
* `isi_offset` (optional) - integer in ms units for offset, defaulted to 1
* `noise` (optional) - number quantity in ms units for noise, defaulted to 0
* `shuffle` (optional) - boolean value for shuffling, defaulted to false

### buildMIs(obj)

> Method that populates the arrMIcore

<br /> 

## calc_timing_behav

* `n_timeBase`
* `b_timeBase`
* `feature`
* `start`
* `dur`
* `nSamp`
* `nPC`
* `discard_omittedData`

### METHODS 

### obj = calc_timing_behav(objData, objBehav, varNames, varargin)

> Default constructor

* `objData`
* `objBehav`
* `varNames`
* `n_timeBase` (optional) - string containing time format. Either "time" or "phase", defaulted to "time"
* `b_timeBase` (optional) - string containing time format. Either "time" or "phase", defaulted to "phase"
* `feature` (optional) - string containing desired feature. Either "raw', 'pca', or 'residual'. Defaulted to 'residual'
* `start` (optional) - numeric value indicating that must correspond with the b_timeBase. Either in radians (0 to 2pi) or ms (integer). Defaulted to pi/2.
* `dur` (optional) - numeric value indicating the duration corresponding with b_timeBase. Either in radians (0 to 2pi) or ms (integer). Defaulted to pi
* `nSamp` (optional) - integer indicating the number of samples. Defaulted to 11
* `nPC` (optional) - integer indicating the number of principle components used. Defaulted to 3
* `discard_omittedData` - boolean value indicating if data had to be discarded. Defaulted to true

### buildMIs(obj)

> Method that populates the arrMIcore

<br />

## calc_timing_count

* `n_timeBase`
* `discard_omittedData` 

### METHODS

### obj = calc_timing_count(objData, objBehav, varNames, varargin)

> Default constructor 

* `objData`
* `objBehav`
* `varNames`
* `n_timeBase` (optional) - string containing time format. Either "time" or "phase", defaulted to "time"
* `discard_omittedData` - boolean value indicating if data had to be discarded. Defaulted to true

### buildMIs(obj) 

> Method that populates the arrMIcore

<br />

## calc_timing_count_behav

* `n_timeBase`
* `b_timeBase`
* `feature`
* `start`
* `dur`
* `nSamp`
* `nPC`
* `discard_omittedData` 

### obj = calc_timing_behav(objData, objBehav, varNames, varargin)

> Default constructor 

* `objData`
* `objBehav`
* `varNames`
* `n_timeBase` (optional) - string containing time format. Either "time" or "phase", defaulted to "time"
* `b_timeBase` (optional) - string containing time format. Either "time" or "phase", defaulted to "phase"
* `feature` (optional) - string containing desired feature. Either "raw', 'pca', or 'residual'. Defaulted to 'residual'
* `start` (optional) - numeric value indicating that must correspond with the b_timeBase. Either in radians (0 to 2pi) or ms (integer). Defaulted to pi/2.
* `dur` (optional) - numeric value indicating the duration corresponding with b_timeBase. Either in radians (0 to 2pi) or ms (integer). Defaulted to pi
* `nSamp` (optional) - integer indicating the number of samples. Defaulted to 11
* `nPC` (optional) - integer indicating the number of principle components used. Defaulted to 3
* `discard_omittedData` - boolean value indicating if data had to be discarded. Defaulted to true

### buildMIs(obj)

> Method that populates the arrMIcore

<br />

## calc_timing_timing

* `n_timeBase`
* `discard_omittedData` 

### METHODS

### obj = calc_timing_count(objData, objBehav, varNames, varargin)

* `objData`
* `objBehav`
* `varNames`
* `n_timeBase` (optional) - string containing time format. Either "time" or "phase", defaulted to "time"
* `discard_omittedData` - boolean value indicating if data had to be discarded. Defaulted to true

### buildMIs(obj) 

> Method that populates the arrMIcore

<br />

## calc_timing_timing_behav

* `n_timeBase`
* `b_timeBase`
* `feature`
* `start`
* `dur`
* `nSamp`
* `nPC`
* `discard_omittedData` 

### METHODS

### obj = calc_timing_timing_behav(objData, objBehav, varNames, varargin)

> Default constructor 

* `objData`
* `objBehav`
* `varNames`
* `n_timeBase` (optional) - string containing time format. Either "time" or "phase", defaulted to "time"
* `b_timeBase` (optional) - string containing time format. Either "time" or "phase", defaulted to "phase"
* `feature` (optional) - string containing desired feature. Either "raw', 'pca', or 'residual'. Defaulted to 'residual'
* `start` (optional) - numeric value indicating that must correspond with the b_timeBase. Either in radians (0 to 2pi) or ms (integer). Defaulted to pi/2.
* `dur` (optional) - numeric value indicating the duration corresponding with b_timeBase. Either in radians (0 to 2pi) or ms (integer). Defaulted to pi
* `nSamp` (optional) - integer indicating the number of samples. Defaulted to 11
* `nPC` (optional) - integer indicating the number of principle components used. Defaulted to 3
* `discard_omittedData` - boolean value indicating if data had to be discarded. Defaulted to true

### buildMIs(obj)

> Method that populates the arrMIcore

<br />
