Properties: 

* `vars`: vector of integers

* `objData` : reference to which data object to pull from 

* `arrMIcore`: Reference to MI core object

* `sim_manager` : reference to sim manager object

* `notes` indicates how much data has been omitted

**Note:** These should be the same between mine and Bryce's versions of the code. 

Functions

1. Instantiator

    The only difference between my version and Bryce's version is in how the sim_manager object is generated. I use no inputs, and Bryce uses multiple inputs. 

    **Note:** We will want to check what these different inputs do and how we want the default to be. We should consider making flags at the level of mi_data to determine how we want the sim_manager to be set. This should be a discussion. 

2. buildMIs()

    Some differences here: 

    * I added a flag for reparameterizing the data. That happens here. I think this is an important feature. We may want to change how it is implemented --> because right now it doesn't work well with our data because our data is not stationary. 

     I would like to change the way that the data reparameterizes the distribution by shuffling the indices. But the problem is that we may be concerned about non-stationarities. In my code, the data is reparameterized in each dimension independently, and each subgroup is reparameterized separately. So within each sub-group, a Gaussian distribution is made. 

    **Note:** I think this is also something that should be discussed with Bryce and maybe Ilya. Does it make sense to reparameterize the data to generate a Gaussian distribution within each subgroup. This is one of the challenges of having data that varies in its dimensionality. 

    * Additionally, when `mi_ksg_core(...)` is called, my version sets the k values to 1:9. Bryce's version sets the k values to 3:8. I think we should stick with my k-values. 

    **Note:** I'm not sure what the third value within `obj.arrMIcore{iGroup,:}` is supposed to be. In both functions, that value is set to zero. 

3. calcMIs()

    Bryce and I have similar functions here. The difference is that I added an input that lets us "append" new k-values to pre-existing calculations. This input has also been added to the call `obj.sim_manager.run_sims(append)`. Basically, rather than re-calculating things for new k-values, if `apend == true`, then we will only run calculations for k values that have not been run yet.

    The primary difference here is that I added a feature so that you can append new k values to analysis objects where calculations have already been implemented for some of the k values. We may want to change how this feature is implemented. 

    **Note:** We need to change this input at the level of the function `run_sims`. It needs to be changed so that even if append is set to true, if there have not been any calculations completed yet, the function will run the MI calculations for all of the k values. Currently, if there have not been any calculations run, then all the calculations are run. This should be simple to set up --> just an if statement. 
