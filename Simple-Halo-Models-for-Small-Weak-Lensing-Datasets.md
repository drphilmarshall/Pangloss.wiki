Notes in preparation for Summer 2015.  

## Goals:

* Gain the ability to predict weak lensing data;
* Test the Pangloss halo model's ability to match weak lensing data in a 40x40arcmin field;
* Report to the H0LICOW group about prospects for analyzing the HE0435 weak lensing dataset.

Stretch goals:

* Be able to to simulate the analysis of sample weak lensing + photometric catalogs
* Be able to compute the log probability of such a catalog given a halo model
* Compare the resulting posterior predictive distributions for convergence, against the global PDF from the simple number counts procedure.

## Tasks:

**1) Weak Lensing Data Analysis Tools**

* Select a Millennium Simulation analog lens galaxy, matched to HE0435 in lens redshift and velocity dispersion). Extract 40x40 arcmin shear and convergence maps, and galaxy catalog, centered on this Fake0435 object. 
* Write Pangloss code to generate mock ellipticity catalogs, given the Fake0435 convergence and shear maps. These will assume random background source positions, ns = 10 galaxies/square arcmin, and zs = 1.6 for all sources. This is all Millennium Simulation specific, but ns and zs should be options. 
* Produce a mock weak lensing catalog, using the ray-traced shear and convergence maps, for Fake0435, using this new code.
* Extend the Pangloss Lightcone class with methods to predict the (reduced) shear at a given catalog of positions within its field, due to the halos in its field.
* Add a method to write out a mock ellipticity catalog given that set of halos (for functional testing).
* Code up (as ellipticity catalog class methods) and investigate various diagnostic summary statistics, to see how well the halo model can reproduce the ray-traced weak lensing maps. Tangential ellipticity averaged in annuli, ellipticity correlation functions will both be interesting.

The first three steps could be adapted to work with Matt's new mocks instead. Comparing Millennium with one or more different cosmology simulations is a long-standing goal of the H0LiCOW group.

**2) Towards Hierarchical Inference with Weak Lensing Data**

* Upgrade Pangloss to generate N mock MCMC sample catalogs of stellar mass and photo-z (as if from LSST level 2)
* Upgrade Pangloss to draw interim N halo mass sample catalogs to match the Mstar and zp catalogs
* Extend Pangloss to compute the log probability for the Mstar, zp and ellipticity catalog, given all the halo parameters. This log prob will depend on the current values of various hyper-parameters, so this task could be pretty involved) 
* Compute log likelihood for each sample catalog, and use them to weight the Pangloss predictions of convergence at the lens analog position (at the centre of the field).
* Compare with the results of an N45 number counts analysis
 

