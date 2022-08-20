The default class for behavioral data provides a shell of methods and properties to calculate cycle times and store behavioral cycle data.

# mi_data_behavior

### PROPERTIES

* `rawBehav` - struct of raw behavior data and information
* `arrFiles` - list of files with raw behavioral data
* `strFldr` - path to where the data files are saved
* `cycle_select` - indicates what cycles have been analyzed

<br />

### METHODS

### obj = mi_data_behavior(ID, varargin)

> Inherited from mi_data

<br />

### add_cycleTimes(obj, data, dataInfo, Fs, varargin)

> Inherited from mi_data.add_data() with dataName = 'cycleTimes')

<br />

### build_behav(obj)

> Pull waveform data from data files according to data/cyleTimes

<br />

### r = get_behav(obj)

> Return behavior data as a matrix of raw waveform/PCA/ICA/etc.

<br />

### r = get_cycleTimes(obj) 

> Returns behavior cycle times as matrix of on/off pairs. Calls mi_data.get_data() with name 'cycleTimes'

<br />

# Inherited Classes

## mi_data_pressure

### PROPERTIES

* This class currently has no properties specified, but it inherits from mi_data_behavior. So the behavior functions are filled in here. 

### METHODS

### obj = mi_data_pressure(ID, varargin)

### set_data_files(obj, arrDataFiles, varargin)

> Sets files for data to be pulled from

* `arrDataFiles` - cell array of strings containing data file names

* `strFldrPath` (optional) - string path to where data files are saved

### build_behavior(obj)
> Process behavior pulls data to build raw waveform matrix

### [filterData] = filterBehavior(obj, behavior, cycleFreq, filterFreq)
> Prepares the raw behavioral data for analysis
* `behavior`
* `cycleFreq`
* `filterFreq`

### r = get_behavior(obj, timeBase, feature, start, dur, nSamp, varargin)
> Returns different features of behavior cycles after processing raw waveform matrix data
* `timeBase`(optional) - string containing time format. Either "time" or "phase"
* `feature`(optional) - string containing desired feature. Either "raw', 'pca', or 'residual'
* `start`(optional) - numeric value indicating that must correspond with the b_timeBase. Either in radians (0 to 2pi) or ms (integer)
* `dur`(optional) - numeric value indicating the duration corresponding with b_timeBase.  Either in *radians (0 to 2pi) or ms (integer)
* `nSamp`(optional) - integer indicating the number of samples
* `varagin`

<br />

