> This changelog reflects edits that have been pushed to the master branch unless otherwise noted

### v2.0.5 - July 29, 2020 `master` `qa` `dev`

* Added audit plot functionality for multi dim data using pca in mi_ksg_viz.
* Added color map joint dist plots for spike count joint histogram audit plots in mi_ksg_viz.
* Added input parser to mi_ksg_sims.
* Added raster plot function to mi_ksg_viz.
* Added accessory script to make k dependence/data fraction plots. 
* Example data and scripts available in Example folders

### v2.0.4
* Added function to mi_analysis to manually enter k values.
* Added a set_seed property to mi_ksg_core to track whether seed was set. Property defaults to false.
* Added a check in mi_analysis to see if there is enough data to analyze after splitting into timing subgroups.
* Added density map for calc_count_count plots

### v2.0.3 
* Refined k-value selection method: audits only necessary if recommended by algorithm.

### v2.0.2
* Updated k-value selection method
* Updated calc_isi_isi to support new version of pipeline (previously incomplete)
* Edited check for cycle spike counts to avoid error of dropping outlier cycles

### v2.0.1 
* Added functionality to core/sims classes to append data to existing simulations that have been completed or to run all data together
* Updated code to automate k-value optimization

# v2.0.0
* Updated overall class structure/hierarchy/inheritance

### v1.0.8
* Finished adding verbose outputs
* Finished mi_pipeline_test workflow
* Finished updating shell classes, shell functions, constructors, etc.

### v1.0.7
* Added inputParser code to functions
* Started reorganization of overall software architecture: updated function names, updated function arguments, updated class parameters
* Added verbose arguments throughout for debugging, command line progress updates, and figure outputs
* Added mi_pipeline_test.m
* Uploaded test data

### v1.0.6
* Updated code to calculate determine error of MI estimate
* Added function to reparameterize data

### v1.0.5
* Added code to process behavior/pressure data
* Propagated changes and updated for consistency across classes

### v1.0.4
* Added function to "automate" selection of k-value based on STD of MI estimates from data fractions and stability of estimates for data fractions and across k-values
* Added code to allow for isi comparisons with different time delays/index offsets
* Added class for simulating data

### v1.0.3
* Minor edits to code throughout library
* Updated names of classes and functions for consistency

### v1.0.2
* Added cross-compatibility for PC and Mac to Unix call in MIxnyn
* Outlined analysis and data classes
* Updated example script to reflect addition of analysis and data classes

### v1.0.1
* Updated file name for zwspxnyn for parallelization
* Completed first draft of classes for sims and core
* Outlined functions for data fractions, k-dependence, nearest-neighbors plots
* Added code to divide mutual information by log(2) to convert from nats to bits

# v1.0.0
* Outline of overall class architecture added to repository

# v0.0.0
* Repository initialization from EmoryUniversityTheoreticalBiophysics/ContinuousMIEstimation