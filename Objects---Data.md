The Data class is used as an API for customized data formats and processing. Because different experiments use different data formats, the Data class is intended to provide the flexibility to pre-process data from any format and to interface with the rest of the mutual information library.

## mi_data
**PROPERTIES**

`neurons`: cell array of spike times in MS.

`n_timebase`: either 'phase' or 'time'

`obj_behav`: Behavioral data object.

`b_length`: integer to indicate the number of points to keep for each behavioral cycle 

`b_windowOfInterest`

`b_startPhase`

`b_dataTransform`

`bFs`

`nFs`

`verbose`: level of output for progress and troubleshooting/debugging 

MISSING: 

`behavior` 

`cycleTimes`

`reparamData`

`data_ref`


**METHODS**

`mi_data(nFS,pFS,data_ref)`

    **Required Inputs**

    `nFs`: Sample frequency of the neural data

    `pFs` : Sample Frequency of the behavioral data

    All this function does is set nFs and bFs. It sets all the other properties to empty arrays except verbose. 

`add_spikes(obj, spike_times, varargin)`

     Optional Inputs:

    `n_timebase`

    `spike_times`

`add_behavior(obj,behavior)`

    All this function does is take in the behavior and call the function `obj.set_behavior()`

`set_behavior(obj, varargin)` 
    

`make_cycleTimes` : commented out- obsolete here. 

`filterBehavior(obj, behavior, cycleFreq, filterFreq)`


`getTiming(obj, dataNum)`


`getCount(obj, dataNum)`


`processBehavior()`