The Data class is used as an API for customized data formats and processing. Because different experiments use different data formats, the Data class is intended to provide the flexibility to pre-process data from any format and to interface with the rest of the mutual information library.

# mi_data
### PROPERTIES

`ID` - unique identifier for data object

`data` - array of data

`Fs` - sampling rate in Hz

`verbose` - level of output for progress and troubleshooting/debugging 

<br />

### METHODS

#### obj = mi_data(ID, varargin)

* `ID` - unique identifier for data object

* `verbose` (optional) - Defaults to one for obj.b_Length

> Default constructor for mi_data object. Initializes obj.data to be an empty struct and obj.Fs to -1 until obj.add_data(...) is called.

<br />

#### add_data(obj, data, dataInfo, Fs, varargin)

* `data` - data matrix containing the appropriate data type

* `dataInfo` - String containing the file name

* `Fs` - sampling frequency of the data in Hz > 0

* `dataName` (optional) - string containing name for the data. Cannot start with a number, defaults to empty string

> Method for adding data to the mi_data object.

<br />

### r = get_data(obj, varargin)

* `name` - string/char used to name the output. defaulted to 'noname'.

> Method that returns obj.data of the mi_data object.

<br />

## INHERITED CLASSES

### [mi_data_behavior](https://github.com/neuRowsATL/ContinuousMIEstimation/wiki/Objects-%7C-Behavior-Data)

### [mi_data_neural](https://github.com/neuRowsATL/ContinuousMIEstimation/wiki/Objects-%7C-Neural-Data)