Properties: 

* `vars`: vector of integers

* `objData` : reference to which data object to pull from 

* `arrMIcore`: Reference to MI core object

* `sim_manager` : reference to sim manager object

* `notes` indicates how much data has been omitted

**Note:** These should be the same between mine and Bryce's versions of the code. 

Functions

1. Instantiator

    The only difference between my version and Bryce's version is in how the sim_manager object is generated. I use no inputs, and Bryce uses multiple inputs. We will want to check what these different inputs do and how we want the default to be. We should consider making flags at the level of mi_data to determine how we want the sim_manager to be set. This should be a discussion. 

2. buildMIs()

    Some differences here: 

    * I added a flag for reparameterizing the data. That happens here. I think this is an important feature. We may want to change how it is implemented --> because right now it doesn't work well with our data because our data is not stationary. 

    * On my version, the default k is 1-9. 

3. calcMIs()

    The primary difference here is that I added a feature so that you can append new k values to analysis objects where calculations have already been implemented for some of the k values. We may want to change how this feature is implemented. 