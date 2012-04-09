# Reconstructing Every Galaxy - Is It Worth It, for Lens Cosmography?

Active investigators: Tom, Phil supported by Stefan

## Questions:

* How much of the total external convergence in a time delay lens system comes from visible galaxies? How does this change as a function of magnitude cut?
* Where are the most important galaxies? Do the massive galaxies dominate, or is it the the galaxies nearest the optical axis, or some combination of these?
* How many galaxies account for 50%, and 95% of the convergence on a typical line of sight?

* Can the Hilbert (ray-traced) convergence be recovered by halo model lightcone reconstruction? With what scatter and bias? Which recipes are the dominant sources of these uncertainties?


## Progress:

TC, PJM 2012-03-10

[Read more...](https://github.com/drphilmarshall/Pangloss/wiki/Reconstruction-Progress-2012-04-10)



We have written code to drill out a lightcone around any point in one of Stefan's halo catalogs. We can calculate kappa_keeton (a scheme for combining the contribution to kappa and gamma from halos at different redshifts) for every halo, assuming an NFW profile, and a concentration-mass relation. 

We don't yet include stellar mass. We cannot correctly account for the kappa expected from a smooth component, as we don't know how much of the MS matter is not held in the halos in the catalogs, and we are also worried about the validity of angular diameter distances (that go into the Keeton approximation) in such an inhomogeneous lightcone.

Below are two simple plots, showing the contents and lensing effect in a randomly selected line of sight. The kappa_keeton = 0.11 in this lightcone is fairly high, but it isn't particularly atypical. We expect these simple kappa estimates to be biased high, since we don't subtract the smooth component implied by our choice of cosmological matter density used in the distance estimates.

![view](http://www.ast.cam.ac.uk/~tcollett/view_of_a_lightcone.png)
Figure 1. Top: A view of all the galaxies in a cone, radius 5 arcseconds. Each yellow circle represents a galaxy, with area proportional to r band flux. Bottom: The same, but now in the y-redshift plane, and with black circles under plotted, area proportional to subhalo mass.

![keeton cont](http://www.ast.cam.ac.uk/~tcollett/curve_of_growth.png)
Figure 2. Top: The growth of kappa_keeton as a function of distance from the line of sight, including all the galaxies in the above cone. This is assuming z_l =0.6 and z_s =2.0. Bottom: lightcone contents, plotted in redshift and radial distance from the line of sight. Each yellow circle represents a galaxy, with area proportional to r band flux; the red circles represent the contribution to kappa_keeton from each galaxy. (The red circles are underplotted, so most are too small to see.) The vertical lines show the lens and source plane redshifts used in the convergence calculation.

Notes:
The growth curve keeps increasing with radius - this is due to our inability to subtract the smooth component - at large radii this should be asymptoting.

The kappa contribution is dominated by a few objects: presumably if we reconstruct their properties well then we will be able to pin down the kappa_total.  

As expected, if a halo isn't close to the line of sight or it isn't close to the lens plane, it needs to be huge to have a significant contribution to kappa_tot. 