The default neural data class takes an array of spike times and interfaces with other objects and functions in the mutual information library to produce spike counts for each cycle and spike time arrays for each cycle.

## mi_data_neural
**PROPERTIES**

`ID` : Unique identifier for data object

`data` : struct of data

`Fs`: sampling rate in Hz

`verbose` : level of output for progress and troubleshooting/debugging

**METHODS**

`obj = mi_data_neural(ID, varargin)`: same as mi_data

`r = add_spikes(obj, data, dataInfo, Fs, varargin)`: same as add_data

`r = get_spikes(obj, varargin)`: