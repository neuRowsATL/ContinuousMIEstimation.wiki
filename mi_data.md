**mi_data**

Properties

* neurons: cell array of spike times in MS. --> We should change this to seconds like mine and add the extra n_timebase parameter option

* n_timebase: either 'phase' or 'time' n--> add 'time_ms' and 'time_s' to be specific and to allow the default storage to be seconds. 

* **obj_behav:** Behavioral data object. This is where we have to make a design choice. Do we want to behavior as a separate object, or do we want keep all the manipulating behavior in the mi_data class?

* b_length: integer to indicate the number of points to keep for each behavioral cycle --> we have a difference in case here. 

* b_windowOfInterest: same as bark-rach

* b_startPhase: same as bark-rach

* b_dataTransform: same as bark-rach

* bFs: same

* nFs: same

***verbose:** level of output for progress and troubleshooting/debugging --> verbose is no longer in any of Rachel's functions, but I think we should add it back. 

MISSING: 

* behavior: this is replaced by obj_behav. This is where we need to make a design choice. But the design choice will need to be propogated through all of the analysis classes and subclasses.

* cycleTimes: also replaced with obj_behav

* reparamData: --> when we merge, we may want to change this so that we shuffle the indices of x and y together before we reparameterize, but this may hide the nonstationarity. We should discuss this. 

* data_ref: This is useful for Rachel's purposes. 


1. **Instantiator** `obj.mi_data(nFS,pFS,data_ref)`

    Required Inputs

    `nFs`: Sample frequency of the neural data

    `pFs` : Sample Frequency of the behavioral data

    Optional Inputs: none --> For this older version, the optional inputs are in their respective functions. None of the default properties of the mi_data class are specified in the instantiator function. I think we should move the defaults here, similarly to my code.

    All this function does is set nFs and bFs. It sets all the other properties to empty arrays except verbose. 

2. **add_spikes(obj, spike_times, varargin)**

     Optional Inputs:

    `n_timebase`

    `spike_times`: The idea here was to set this up so that we could change obj.n_timebase using this function without adding new spikes. However, this function only works if you include spike_times as an input here. I think we should shift this function the bark-rach's version. 

3. **`add_behavior(obj,behavior)`**

    All this function does is take in the behavior and call the function `obj.set_behavior()`

4. **`set_behavior(obj, varargin)`**

    This function used to be similar to bark-rach's function `add_behavior()`. However, much of the old version is commented out because it is accommodated by the pressure cycles class. 

    The entire part that segments the behavior into cycles is taken care of in the pressure cycles object, so this portion is commented out. 

    Next, the property `b_timebase` is set. 

    Something important here is that Bryce has line 172: `p.KeepUnmatched = true % allows for arguments that are not yet added to parser`. bark-rach changed the code in this function to just avoid this problem. We should be aware of whether we have issues with this and how we move things as we merge the code. 

    Next, the properties `b_length`, `b_dataTransform`, and `b_startPhase`, `b_windowOfInterest` are set. 

    So basically, in this version of the code, the only purpose of the function `set_behavior()` is to set the behavioral parameters. I have moved many of these parameters to the instantiator function. The two parameters that are set in the `add_behavior` function in my version are `b_startPhase` and `b_windowOfInterest`. 

    **Note:** This will be one of the most challenging parts to consider --> How do we want mi_data and mi_data_behavior to interface with each other? Do we want the behavioral properties to live in mi_data? We want users to have to edit as little as possible. Ideally, I would like all the behavioral storage to live in the mi_data_behavior/pressure class, but I would like to be able to interface with the parameters for processing behavior at the level of mi_data. At somepoint we will have to make some assumptions about how the data is processed, and we won't be able to anticipate everything. 
    

5. `make_cycleTimes` : commented out- obsolete here. 

6. `filterBehavior(obj, behavior, cycleFreq, filterFreq)`

    This function filters the behavior using Gaussian smoothing. When I looked more closely at what the Gaussian smoothing function was doing, it was difficult for me to have a firm understanding of how this smoothing was affecting the data --> it was causing large changes in amplitude. I changed this function in my code to use the matlab function LPF. I think we should change this to what I have. 

7. `getTiming(obj, dataNum)`

    This function takes all the spike times from the neuron corresponding to data num. It also pulls the cycle times from the `obj.obj_behav.cycleTimes`. It multiplies these times by 1000 to match the units of the spike times. 

    **CHANGE:** So we will need to resolve how we want to store our cycle times. Should they be stored in the behavior object or in the data object. We will also need to resolve how we calculate the cycle times. This change is going to need to be propogated through to the analysis classes. I think at the very least, at the level of the objects, we should store everything in seconds and convert to MS using parameters like `n_timebase`. In Bryce's version, cycle times are stored just as a vector within the obj.obj_behav.cycleTimes. In my version, they are stored as within a cell array in `obj.cycleTimes`. In my version, I document the peak times and the corresponding peak value in case we wanted to use the peak value to omit any cycles. This is going to need to be a discussion. 

    For the most part, beginning here, the functions follow similar logic. 
    
    **Note:** when Bryce's function iterates through cycle_ts, it uses `size(cycle_ts, 1)`. Mine uses `length(cycle_ts)`. I switched to this for my function because this way it works no matter which dimension is the longer dimension for the cycles. 

    The `phase` switch is the same. The `time` switch is the same as my `time_s`. My code has a `time_ms` switch. Again, there is a difference in how the spike times are stored in the first place between our functions. 

8. `getCount(obj, dataNum)`

     Similarly to `getTiming`, this function takes the spike times and cycle times from the data object. 

    **Note:** The discrepancy between Bryce and my code that was present in `getTiming` about how to get cycleTimes is also present here. 

    This function follows a similar protocol to `getTiming`. When it iterates through cycles, my code uses the `length(cycle_ts)` function, but Bryce's code uses the `size(cycle_ts, 1)` function. 

9. `processBehavior()`

    Conceptually, my version and Bryce's version are the same. I have done some troubleshooting and cleaned up my version from a previous version of this code. The purpose of this function is to process the behavior that we will eventually send through the MI analysis. I think we should keep my version of this code. This function is called in each analysis class that deals with behavior. But as long as we keep track of how the data is stored in this class and how the data is processed in each function, we should be good to go. We will likely want to do a second sanity check after the merging happens. 


    
    
