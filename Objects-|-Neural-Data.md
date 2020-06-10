The default neural data class takes an array of spike times and interfaces with other objects and functions in the mutual information library to produce spike counts for each cycle and spike time arrays for each cycle.

## mi_data_neural
### PROPERTIES 

`ID` : unique identifier for data object (Inherited from mi_data)

`data` : struct of data (Inherited from mi_data)

`Fs`: sampling rate in Hz (Inherited from mi_data)

`verbose` : level of output for progress and troubleshooting/debugging (Inherited from mi_data)

**METHODS**

`obj = mi_data_neural(ID, varargin)`: same as mi_data constructor

`add_spikes(obj, data, dataInfo, Fs, varargin)`: same as mi_data.add_data()

`r = get_spikes(obj, varargin)`: returns the spike data

    **OPTIONAL INPUTS**

    `format`: string containing the format to return the data in. "raw", "count", or "timing". Defaulted to 
    "raw"

    `cycleTimes`: array containing the cycle times for the spikes. Must be an N x 2 numeric array

    `timeBase`: string containing the format of time. "time" or "phase". Defaulted to "time"

    `name`: string containing the name of the data. Defaulted to "noname"

`r = get_count(obj, cycleTimes, varargin)`: returns the spike counts given cycle times

    **REQUIRED INPUTS**

    `cycleTimes`: array containing cycle times for the spikes. Must be an N x 2 numeric array

    **OPTIONAL INPUTS**

    `name`: string containing the name of the data. Defaulted to "noname"

`r = get_timing(obj, cycleTimes, varargin)`: returns spike times given cycle times

    **REQUIRED INPUTS**

    `cycleTimes`: array containing cycle times for the spikes. Must be an N x 2 numeric array

    **OPTIONAL INPUTS**

    `timeBase`: string containing the format of time. "time" or "phase. Defaulted to "time"

    `name`: string containing the name of the data. Defaulted to "noname"





