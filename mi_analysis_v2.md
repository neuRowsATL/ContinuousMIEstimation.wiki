Properties: same for both sets of code. 

1. **Instantiator**: Similar for both sets of code. 

    The primary difference is that mine initiates the sim object using: `mi_ksg_sims()`

    In contrast, Bryce's initiates the sim object using `mi_ksg_sims(0,3)`. 

    We should discuss how we want to initiate the sim object. We may want to add parameters as flags within the data class. We also may want to 

2. **`buildMIs(obj, mi_data)`**: 

    These functions are mostly similar. The primary difference is that my version calls reparamData depending on that property in `obj.objData`. I would like to change the way that the data reparameterizes the distribution by shuffling the indices. But the problem is that we may be concerned about non-stationarities. In my code, the data is reparameterized in each dimension independently, and each subgroup is reparameterized separately. So within each sub-group, a Gaussian distribution is made. 

    **Note:** I think this is also something that should be discussed with Bryce and maybe Ilya. Does it make sense to reparameterize the data to generate a Gaussian distribution within each subgroup. This is one of the challenges of having data that varies in its dimensionality. 

    Additionally, when `mi_ksg_core(...)` is called, my version sets the k values to 1:9. Bryce's version sets the k values to 3:8. I think we should stick with my k-values. 

    **Note:** I'm not sure what the third value within `obj.arrMIcore{iGroup,:}` is supposed to be. In both functions, that value is set to zero. 

3. `calcMIs(obj,varargin)`

    Bryce and I have similar functions here. The difference is that I added an input that lets us "append" new k-values to pre-existing calculations. This input has also been added to the call `obj.sim_manager.run_sims(append)`. Basically, rather than re-calculating things for new k-values, if `apend == true`, then we will only run calculations for k values that have not been run yet. 

    **Note:** We need to change this input at the level of the function `run_sims`. It needs to be changed so that even if append is set to true, if there have not been any calculations completed yet, the function will run the MI calculations for all of the k values. Currently, if there have not been any calculations run, then all the calculations are run. This should be simple to set up --> just an if statement. 

