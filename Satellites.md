![Satellites ](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Satellites/Contributions.png)

**Fig. 1.** Proportion of kappa, mass and number contributed by galaxies different types of galaxy (central, satellite, or non-central) for 1000 LoS of reconstruction radius 3 arcmin. For all LoS (left) kappa>0.03 LoS (middle) and kappa<0.0 LoS (right).

1. Satellites don't contribute much mass, but they often contribute a significant amount of the convergence. Why? Satellites aren't that common in the simulation, they aren't very massive, so how can they still be important? Could it be because kappa is dominated by a small number of halos, and the rest is incremental?

2. Off central halos are rare and don't contain much of the total mass, and so don't often affect the kappa distribution.

***
So how many halos are genuinely important?

![important halos](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Satellites/howmanyareimportant.png)
**Fig. 2.** Histogram of nummber of 'important' halos along 1000 LoS. Important is defined as contributing an individual kappa greater than a certain threshold.

***
**Scatter in Halo Mass**
Last time we discussed issues with reconstructing halo mass from stellar mass. Tommaso asked to see what happens if we take the stellar masses and use the Behroozi relation to infer halo mass: 

![Behroozi stellar masses](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Satellites/kappaBehrooziStellartoHalo.png)

**Fig. 3.** Reconstruction of kappa, using Stefan's stellar masses, and the Behroozi relation to go from stellar mass to halo mass. No scatter is used on the Behroozi relation (although it isn't clear that a scatter is necessary)

But the Behroozi relation isn't valid for Satellites. As we saw before, satellites are sometimes important, though rarely dominant.

![Good Satellites]()

**Fig. 4.** As Fig 3. but the satellites do NOT have their mass reconstructed from the Behroozi relation - instead satellites are given the true M_Subhalo from Stefan's catalogue.


![Scattered Mstar]()

**Fig. 5.** As Fig 3. but with a 0.15 dex scatter on Stefan's stellar masses.


