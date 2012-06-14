![Kappa add](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Satellites/kappaHILBERT.png)

**Fig 1.** Correction from last week. Adding kappas is _much_ better at reconstructing kappa_hilbert than anything I've done before. (But note, kappa_hilbert isn't necessarily the quantity that is degenerate with time delay distances, we need to look into this. This is an important concern even if halo reconstruction doesn't work out in the end.)

![Satellites](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Satellites/Contributions.png)

**Fig. 2.** Proportion of kappa, mass and number contributed by galaxies different types of galaxy (central, satellite, or non-central) for 1000 LoS of reconstruction radius 3 arcmin. For all LoS (left) kappa>0.03 LoS (middle) and kappa<0.0 LoS (right).

1. Satellites don't contribute much mass, but they often contribute a significant amount of the convergence. Why? Satellites aren't that common in the simulation, they aren't very massive, so how can they still be important? Could it be because kappa is dominated by a small number of halos, and the rest is incremental?

2. Off central halos are rare and don't contain much of the total mass, and so don't often affect the kappa distribution.

***
So how many halos are genuinely important?

![important halos](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Satellites/howmanyareimportant.png)
**Fig. 3.** Histogram of nummber of 'important' halos along 1000 LoS. Important is defined as contributing an individual kappa greater than a certain threshold.

***
**Scatter in Halo Mass**
Last time we discussed issues with reconstructing halo mass from stellar mass. Tommaso asked to see what happens if we take the stellar masses and use the Behroozi relation to infer halo mass: 

![Behroozi stellar masses](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Satellites/kappaBehrooziStellartoHalo.png)

**Fig. 4.** Reconstruction of kappa, using Stefan's stellar masses, and the Behroozi relation to go from stellar mass to halo mass. No scatter is used on the Behroozi relation (although it isn't clear that a scatter is necessary)

But the Behroozi relation isn't valid for Satellites. As we saw before, satellites are sometimes important, though rarely dominant. Reconstructing only the central halos (from the stellar masses) and giving the satellites their true M_Subhalo (from Stefan's catalogue), doesn't decrease the scatter compared to Fig 3.

![Scattered Mstar]()

**Fig. 5.** As Fig 4. but with a 0.15 dex scatter on Stefan's stellar masses.


