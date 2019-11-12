This class is designed to specifically process our data.

Properties

* This class currently has no properties specified, but it inherits from mi_data_behavior. So the behavior functions are filled in here. 

Methods

**Note:** There doesn't seem to be an instantiator for this class. We should make an instantiator. I should consider how classes and subclasses interact here. 

1. `set_source(obj,obj_files)`

    This sets the obj.raw_source property. 

2. `calc_cycles(obj, method)`

    **Note:** An input parser needs to be added to specify and validate the method input. 

    First the function specifies the property `obj.cycleMethod`. Next, it makes an empty vector called `cycle_wavs`.

    Next the function iterates through each file within the `obj.raw_source` property. It reads the intan file. 

    Next, the function uses my old lowpass filter on the data by making a Gaussian window. 

    **Note:** This is something that we will want to change because I changed the low pass filters in the behavior functions in the mi_data class. I will change it to the changes I made. 

    `if obj.cycleMethod == 'threshold'`: If this si the case, then the threshold is set to be 25% of the waveform amplitude. The indices of the threshold crossings are identified using: `find(diff(sign(behav_smoothed - cycle_thresh)) == 2)`. This identifies when the threshold is crossed in the increasing direction. The first and last crossings are dropped due to impartial cycles. 

    **Note:** I'm not sure if it is necessary to drop the first and last crossings at this stage --> Can we keep them here since we drop them automatically when we actually process the data? Although, we may want to keep this line here because of the way that we record the dataset in separate files. It is also unclear if this dropping cycles leads to errors in the beginning and end of each file since we do not use cycle offset values --> If this causes an error we would expect to see a periodic extra long cycle. 

    **Response to Note:** After looking more in detail at the rest of the code, I don't think the code as it is written should cause problems with concatonating many data files together because the cycles are concatonated after they are compiled into matrices. 

    Next, the function looks for cycles that are too long or too short using the function `bad_cycle = find(isoutlier(cycle_len) ==1)`. 

    **Note:** We should consider how the code is handling cycles that are taken out at this stage. If cycles are represented as onset times, then we probably just end up with some cycles that are too long. I think we should use cycle onset and offset times. 

    Next, `if obj.verbose > 2`, then a plot of the processed pressure cycles is made. 

    Next, an empty matrix of nan values is generated of dimension (nCycles, max(cycle_len)). 

    Next, the code iterates through each cycle. It pulls out the length of the cycle of interest depending on whether j is smaller than nCycles. 

    **Note:** I think there is a problem here. If j = length(cycle_ixs), then the code sets the size equal to the smallest of either the length from the last cycle_ix to the end of the pressure data or the size of the nan matrix. My problem with this is that since we omitted the last cycle_ix, then this will automatically inflate the length of this cycle. This might be where we want to move the code that omits the cycles. 

    Still within the same for loop, next the code fills in the matrix with the pressure data. 

    Outside the for loop, the pressure times are added to `obj.cycleTimes`. 

    Next, the size of the pressure matrix for that file is compared to the size of the pressure matrix from the rest of the data so far. If needbe, more nanvalues are added to the edges of which ever set of data needs it. Then the cycle matrix from that particular file is concatonated to the cycle data from files that have already been processed. 

     **Note:** It doesn't look like there are any other options for how to segment the data into cycles besides 'threshold'. When I combine the code, I should add the inputParser and add my peak detection version. This will make it very straightforward to run the analysis both ways. 

    **Note:** We will need to consider the way that the behavioral cycle times are documented for the neural data as well. We are _definitely_ keeping neural data that happens between cycles. We need to figure out how to omit neural data that happens during the between-file cycles. I'm not sure how to handle that without adding a cycleoffset time, but even if we do that, it will be a bit unclear how to grab the spikes, because we don't necessarily want to only focus on the spike times that occur between the cycle onset and offset. 

3. `r = get_feature(obj, format)` 

    This is where Bryce has that we need to implement my code from `objData.processBehavior(...)`. I will need to consider very carefully whether to move my code to this class, or whether to keep the processBehavior code elsewhere. 

    It seems that for ease-of-use, it might be better to implement the code at this level. This way we can keep the mi_data code as simple as possible. We can keep the user edits to other classes. 
    
    