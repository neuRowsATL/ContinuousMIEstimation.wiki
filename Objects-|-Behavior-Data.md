The default class for behavioral data provides a shell of methods and properties to calculate cycle times and store behavioral cycle data.

## mi_data_behavior
**PROPERTIES**

`raw_source`: array or struct of raw files and data information 

`cycleMethod`: method used to calculate cycle times

`cycleTimes`: cycle onset times

`verbose`: boolean flag used to track progress and errors

**METHODS** 

`obj = mi_data_behvavior(varargin)`

    Just sets verbose using inputParser. 

`set_source()`

`calc_cycles()`

`get_feature()`

# Inherited Classes
## mi_data_pressure
**PROPERTIES**

* This class currently has no properties specified, but it inherits from mi_data_behavior. So the behavior functions are filled in here. 

**METHODS**

`set_source(obj,obj_files)`: This sets the obj.raw_source property. 

`calc_cycles(obj, method)`:

    
`r = get_feature(obj, format)` :
