We believe we've solved the [problem of the smooth component](https://github.com/drphilmarshall/Pangloss/wiki/The-Problem-of-the-Smooth-Component)!

The formalism is as follows:

0. Apply any selection cuts to the catalogue (e.g. a magnitude cut)
1. Bin the universe into redshift slices.
2. Calculate all the mass in each slice (neglecting any mass in halos that failed selection cuts). This requires a truncation radius to picked, which must be the same as the truncation radius used in the kappa reconstructions. [(We looked at truncation last time)](https://github.com/drphilmarshall/Pangloss/wiki/Reconstruction-Progress-2012-04-24)
3. Calculate kappa_slice according to (TotalMass_slice/area_slice)/sigmacrit_slice
4. Add kappa_slices according to the keeton prescription, to give kappa_smooth.
5. Subtract kappa_smooth from the total kappa_keeton of each line of sight.

The kappa_smooth is a function of truncation radius and magnitude cut. It can be calculated in ~20 seconds for a 1 square degree patch of Stefan's catalogues. You only need to calculate it once, unless you change the truncation radius or the selection cuts (i.e. magnitude). This correction doesn't account for the finite nature of our apperture, but if the apperture >> the truncation radius, this should be a small correction.

![kappa histograms](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Smoothcorrected/1.png)

Fig 1. A 'smooth corrected' histogram of kappa_keeton, kappa_hilbert and the difference between the two (1000 sightlines). The equation at the top is the bias and Gaussian scatter on kappa_keeton-kappa_hilbert.

![kappa histograms](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Smoothcorrected/2.png)

Fig 1a. As Figure 1, but with kappa_TC in place of kappa_keeton. kappa_TC is given by kappa_TC = (1-beta)*kappa_deflector. This is the simplest possible rescaling of kappa, and removes the shear dependence of kappa_keeton.

[recall that kappa_keeton is (kappa_TC+(beta^2-beta)(kappa_d^2-gamma_d^2))/((1-(beta*kappa_d)^2)-(beta*gamma_d)^2)]


***
# Can we minimize the scatter/bias on the kappa_TC-kappa_hilbert?

![radius](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Smoothcorrected/4.png)

Fig 2 Truncation Radius.
***
![radius](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Smoothcorrected/3.png)
Fig 3 Reconstruction Apperture

***

Fig 4 Reconstruction depth

***
A reminder of our 3 questions:

* How much of the total external convergence in a time delay lens system comes from visible galaxies? How does this change as a function of magnitude cut?

* Where are the most important galaxies? Do the massive galaxies dominate, or is it the the galaxies nearest the optical axis, or some combination of these? How many galaxies account for 50%, and 95% of the convergence on a typical line of sight?

* Can the Hilbert (ray-traced) convergence be recovered by halo model lightcone reconstruction? With what scatter and bias? Which recipes are the dominant sources of these uncertainties?