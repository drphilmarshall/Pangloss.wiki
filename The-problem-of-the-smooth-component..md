Problem: the halos in the catalogs (either simulated or reconstructed from photometric galaxy catalogs) do not contain all the mass in the Universe. The rest is presumably distributed in smaller clumps, along filaments and not in voids, but in any case hard to predict. Can this missing matter be modelled as a uniform density distribution, the "smooth component"? What does this smooth component do to the final observed kappa? What do we need to add/subtract in order to predict kappa accurately?  The Keeton approximation is obviously wrong;  kappa_keeton always adds! Is there a way to recover from this, such that the curves of growth asymptote to a constant value, and so that kappa_hilbert is accurately recovered in the MS fields?

***

Thoughts:

We need to work out how much matter is missing _in the whole catalogue_ as a function of redshift. Once we know this, we need a method for painting on the extra matter.

If we want to replace the missing matter there are only _several_ places we can put it:
a) Add mass to the halos, to account for the unresolved mass not found by the halo finder.
b) Place down mass according to some statistical prescription.

a) is actually not crazy: it corresponds to an assumption of "ultimate clustering", that all matter not associated with halos can be represented as belonging to a halo, and that the voids are literally empty. 

b) seems a more sensible option, but it's difficult to inform it. Presumably, there is more matter near a huge halo, than floating around in a void. But how much more? and where statistically is it? Note that scheme b) can be seen as a generalisation of a) - sticking more mass to the outer parts of halos is a statistical prescription! But does it add up? How much mass is present in the smooth component?

The amount of matter is in a void is very hard to measure. So how do we know if our line of sight is under- or over-dense, and by how much? We can trace over-densities by tracing halos, but we can't trace under-densities. Assuming uniform smooth component is the default with which may be stuck. Re tracing over-densitiesL: the N_45 method uses number counts of galaxies as a proxy for convergence, so a similar idea could be employed in three dimensions, relating halo number and mass to an estimate of the density of the smooth component in that slice of the cone. 

The mass budget is an important concept: however we assign mass, the global mean density at redshift z must end up being Omega_m*rho_crit(z). But the local mean density can vary: it's this that might be related to the number and mass of halos present in the locality.

***
Once we know how much mass we have to play with, we should try different scemes for putting it down. We should investigate them all, and see how well we can do.

1) The whole universe starts as a void.
2) We fill the void with the halos in our catalogue.
3) We fill in the remaining mass according to:
A. Add all the missing mass as a homogeneous fluid.
B. Add all the mass to (sub)halos, with a proportionality to their mass. This extra mass needn't be NFW.
C. Paint mass in filaments between halos, with mass proportional to halo masses, and scaling with halo seperations (I doubt this will work - but it's a reasonable physical model).
D. We combine ABC with a certain amount of the missing matter in each component such that the total missing mass is correct.  

***

Potential solutions:

1) Statistics: maybe we can't infer what's going on with the smooth component. We adopt a hybrid model of reconstructing what we see, and use a simulation to give us Pr(kappa_unseen|kappa_seen).

2) Reconstructions - see above