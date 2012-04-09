# Millenium Simulation lightcone exploration is underway

_TC, PJM 2012-04-10_

We have initial curves of growth and kappa PDFs, using the Keeton approximation. We see a few galaxies dominate the convergence from within 1 arcminute from the line of sight, but also significant contributions from galaxies outside this aperture. The smooth mass component and correct distances are already a concern. 

***

We have written code to drill out a lightcone around any point in one of Stefan's halo catalogs. We can calculate kappa_keeton (a scheme for combining the contribution to kappa and gamma from halos at different redshifts) for every halo, assuming an NFW profile, and a concentration-mass relation. 

We don't yet include stellar mass. We cannot correctly account for the kappa expected from a smooth component, as we don't know how much of the MS matter is not held in the halos in the catalogs, and we are also worried about the validity of angular diameter distances (that go into the Keeton approximation) in such an inhomogeneous lightcone.

Below are two simple plots, showing the contents and lensing effect in a randomly selected line of sight. The kappa_keeton = 0.11 in this lightcone is fairly high, but it isn't particularly atypical. We expect these simple kappa estimates to be biased high, since we don't subtract the smooth component implied by our choice of cosmological matter density used in the distance estimates.

***

![view](http://www.ast.cam.ac.uk/~tcollett/view_of_a_lightcone.png)

Figure 1. Top: A view of all the galaxies in a cone, radius 5 arcseconds. Each yellow circle represents a galaxy, with area proportional to r band flux. Bottom: The same, but now in the y-redshift plane, and with black circles under plotted, area proportional to subhalo mass.

***

![keeton cont](http://www.ast.cam.ac.uk/~tcollett/curve_of_growth.png)

Figure 2. Top: The growth of kappa_keeton as a function of distance from the line of sight, including all the galaxies in the above cone. This is assuming z_l =0.6 and z_s =2.0. Bottom: lightcone contents, plotted in redshift and radial distance from the line of sight. Each yellow circle represents a galaxy, with area proportional to r band flux; the red circles represent the contribution to kappa_keeton from each galaxy. (The red circles are underplotted, so most are too small to see.) The vertical lines show the lens and source plane redshifts used in the convergence calculation.

Notes for Figure 2:
The growth curve keeps increasing with radius - this is due to our inability to subtract the smooth component - at large radii this should be asymptoting.

The kappa contribution is dominated by a few objects, but these are not necessarily within 45" of the LOS - objects near the lens plane ARE important. 

As expected, if a halo isn't close to the line of sight or it isn't close to the lens plane, it needs to be huge to have a significant contribution to kappa_tot. 

***
Finally, a distribution of kappa_keetons:
![Keeton_distribution](http://www.ast.cam.ac.uk/~tcollett/Kappa_keeton_distribution.png)

Figure 3. Kappa_Keeton distribution for 1000 lines of sight, out to a radius of 5 arcmins, z_lens = 0.6+/-0.02, zs = 1.4. Because of the smooth component the horizontal position of our distribution is bogus, but promisingly the shape is similar to the figure in Suyu et al. 
