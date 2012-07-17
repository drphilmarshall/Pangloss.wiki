Not much this week, I've been writing. It's brought to the forefront the need to use the correct scheme for combining kappas from different redshifts. It's only obvious when you single out the doubly over-dense lines of sight, but the Keeton scheme varies significantly from the additive scheme if your subset of sightlines are large.

![The importance of using the correct kappa combination scheme](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/N45_TEST.png)

Fig 1. Reconstructions of (top) kappa_add and (middle) kappa_keeton compared with (bottom) Stefan's ray-traced kappa. This is shown for 1000 lines of sight that have between 80 and 87 (inclusive) galaxies within 45 arcseconds that have [i+z]/2 magnitudes between 18.5 and 24.5. This roughly corresponds to <N_45>*[2.0+/-0.1].

Following Keeton (2003), it is shown that kappa_keeton is the kappa that enters the mass sheet degeneracy for the image modelling. I think (although I would appreciate someone independent checking) that it's also the correct kappa for the time delays.


![The importance of using the correct kappa combination scheme2](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/http://www/~tcollett/Pangloss/pdfs/N45_1.png)

Fig 2. As figure one but shown for 1000 lines of sight that have between 38 and 45 (inclusive) galaxies within 45 arcseconds that have [i+z]/2 magnitudes between 18.5 and 24.5. This roughly corresponds to <N_45>*[1.0+/-0.1].

I've also investigated the bias in reconstructed kappa_add - raytraced kappa_hilbert. When you assume <kappa_rec> = 0, The bias is -0.00014, and there is a statistical error from not reconstructing infinite lines of sight, that goes as ~0.036/sqrt(N), although it's quite skewed until around N = 100.

![bias as a function of kappa_rec](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/isitbiasedTEST.png)

Fig 3. A binned version of kappaReconstruction - kappaRay-trace vs kappaReconstruction. (All the bins have at least 100 points). There is no significant bias, although clearly the scatter grows with kappaReconstruction.