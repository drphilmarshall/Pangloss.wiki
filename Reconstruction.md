# Reconstructing Every Galaxy - Is It Worth It, for Lens Cosmography?

Active investigators: Tom, Phil supported by Stefan

## Questions:

* How much of the total external convergence in a time delay lens system comes from visible galaxies? How does this change as a function of magnitude cut?
* Where are the most important galaxies? Do the massive galaxies dominate, or is it the the galaxies nearest the optical axis, or some combination of these?
* How many galaxies account for 50%, and 95% of the convergence on a typical line of sight?

* Can the Hilbert (ray-traced) convergence be recovered by halo model lightcone reconstruction? With what scatter and bias? Which recipes are the dominant sources of these uncertainties?


## Progress:
We have written code to drill out a cone around any point in Stefan's lightcone files. We can calculate Kappa_keeton (a scheme for combining kappas and gammas at different redshifts) for every halo, assuming an NFW profile, and inferring a concentration parameter. We cannot correctly subtract the Kappa expected from a smooth component, as we don't know how much of the MS matter is not in the catalogs.

I (TC) am also worried about the validity of angular diameter distances (that go into the Keeton approximation) in an inhomogeneous lightcone.

Below are two simple plots, showing a randomly selected line of sight. Kappa_keeton = 0.11 is fairly high, but because we can't subtract the smooth component this line of sight isn't particularly atypical.

(Top) A view of all the galaxies in a cone, radius 5 arcseconds. Each yellow circle represents a galaxy, with area proportional to r band flux. (Bottom) The same, but now in the y-redshift plane, and with black circles under plotted, area proportional to subhalo mass.
![view](http://www.ast.cam.ac.uk/~tcollett/view_of_a_lightcone.png)

(Top) The growth of kappa_keeton as a function of distance from the line of sight, including all the galaxies in the above cone. This is assuming z_l =0.6 and z_s =2.0. (Bottom) Redshift vs line of sight distance. Each yellow circle represents a galaxy, with area proportional to r band flux, and the red cicles represent the contribution to kappa_keeton from each galaxy (red circles are underplotted, so most are too small to see). The vertical lines are the lens and source planes.
![keeton cont](http://www.ast.cam.ac.uk/~tcollett/curve_of_growth.png)

Notes:
The growth curve keeps increasing with radius - this is due to our inability to subtract the smooth component - at large r scales this should be asymptoting.

The kappa contribution is dominated by a few objects: If we reconstruct their properties well enough then we can pin down the kappa_total, but get them slightly wrong and we'll reconstruct the wrong kappa_total. 

If a halo isn't close to the line of sight or it isn't close to the lens plane, it needs to be huge to have a significant contribution to kappa_tot