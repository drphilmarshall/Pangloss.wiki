# Millenium Simulation lightcone exploration is underway

_TC, PJM 2012-04-10_

We have initial curves of growth and kappa PDFs, using the Keeton approximation. We see a few galaxies dominate the convergence from within 1 arcminute from the line of sight, but also significant contributions from galaxies outside this aperture. The smooth mass component and correct distances are already a concern. 

***

We have written code to drill out a lightcone around any point in one of Stefan's halo catalogs. We can calculate kappa_keeton (a scheme for combining the contribution to kappa and gamma from halos at different redshifts) for every halo, assuming an NFW profile, and a concentration-mass relation. 

We don't yet include stellar mass. We cannot correctly account for the kappa expected from a smooth component, as we don't know how much of the MS matter is not held in the halos in the catalogs, and we are also worried about the validity of angular diameter distances (that go into the Keeton approximation) in such an inhomogeneous lightcone. Also, note that we are not yet reconstructing mass from the galaxy photometry, but rather just exploring the lightcones' mass distributions, to try and understand the lightcone radii we will likely need, as well as the uncertainty introduced by various inferences (notably zphot and M*) and scaling relations (notably M200-c, M*-M200).

Below are two simple plots, showing the contents and lensing effect in a randomly selected line of sight. The kappa_keeton = 0.11 in this lightcone is fairly high, but it isn't particularly atypical (as we show in the third plot in this post). We expect these simple kappa estimates to be biased high, since we don't subtract the smooth component implied by our choice of cosmological matter density used in the distance estimates.

***

![view](http://www.ast.cam.ac.uk/~tcollett/view_of_a_lightcone.png)

Figure 1. Top: A view of all the galaxies in a cone, radius 5 arcseconds. Each yellow circle represents a galaxy, with area proportional to r band flux. Bottom: The same, but now in the y-redshift plane, and with black circles under plotted, area proportional to subhalo mass.

***

![keeton cont](http://www.ast.cam.ac.uk/~tcollett/curve_of_growth.png)

Figure 2. Top: The growth of kappa_keeton as a function of distance from the line of sight, including all the galaxies in the above cone, for a lens at z_l =0.6 and source at z_s =2.0. Bottom: lightcone contents, plotted in redshift and radial distance from the line of sight. Each galaxy is represented by a yellow circle, with area proportional to r band flux; the red circles represent the contribution to kappa_keeton from each galaxy. (The red circles are plotted underneath the yellow circles, so most are too small to see.) The vertical lines show the lens and source plane redshifts used in the convergence calculation.

Notes for Figure 2:
The growth curve keeps increasing with radius - this is because we are always adding mass with more halos, without adding more void to balance it. At large radii this curve should be asymptoting.

The kappa contribution is dominated by a few objects, but these are not necessarily within 45" of the LOS - more distant objects do matter. Objects at redshifts near to that of the lens plane are important. 

As expected, if a halo isn't close to the line of sight or it isn't close to the lens plane, it needs to be huge to have a significant contribution to kappa_tot. 

***
Finally, a distribution of kappa_keetons:
![Keeton_distribution](http://www.ast.cam.ac.uk/~tcollett/Kappa_keeton_distribution.png)

Figure 3. kappa_keeton distribution for 1000 randomly chosen lens galaxies, with z_l = 0.6+/-0.02 and zs = 1.4. Halos in lightcones of 5 arcmin radius from the optical axis were included. Because we are overbudgeting the mass,  the centroid of our kappa_keeton distribution is too high, but promisingly the shape is similar to the figure in Suyu et al 2010.