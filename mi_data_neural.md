Properties: 

'ID' : Unique identifier for data object

'data' : struct of data

'Fs': sampling rate in Hz

'verbose' : level of output for progress and troubleshooting/debugging

Functions

'obj = mi_data_neural(ID, varargin)': same as mi_data

'r = add_spikes(obj, data, dataInfo, Fs, varargin)' : same as add_data

'r = get_spikes(obj, varargin): 