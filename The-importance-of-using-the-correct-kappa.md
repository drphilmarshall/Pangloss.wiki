It's important to use the correct scheme for combining kappas from different redshifts. When you choose a biased sample of lines of sight the result from the Keeton scheme varies significantly from the additive scheme. It's important that we use an approximation that is good enough for our purpose: 1% accuracy on time delay distances.

![The importance of using the correct kappa combination scheme](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/N45_TEST.png)

Fig 1. Reconstructions of (top) kappa_add and (middle) kappa_keeton compared with (bottom) Stefan's ray-traced kappa. This is shown for 1000 lines of sight that have between 80 and 87 (inclusive) galaxies within 45 arcseconds that have [i+z]/2 magnitudes between 18.5 and 24.5. This roughly corresponds to <N_45>*[2.0+/-0.1].

![The importance of using the correct kappa combination scheme2](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/N45_1.png)

Fig 2. As figure one but shown for 1000 lines of sight that have between 38 and 45 (inclusive) galaxies within 45 arcseconds that have [i+z]/2 magnitudes between 18.5 and 24.5. This roughly corresponds to <N_45>*[1.0+/-0.1].

I've also investigated the bias in reconstructed kappa_add - raytraced kappa_hilbert. When you assume <kappa_rec> = 0, The bias is -0.00014, and there is a statistical error from not reconstructing infinite lines of sight, that goes as ~0.036/sqrt(N), although it's quite skewed until around N = 100.

![bias as a function of kappa_rec](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/isitbiasedL.png)

Fig 3. A binned version of kappaReconstruction - kappaRay-trace vs kappaReconstruction. All of the bins are consistent with no bias - but clearly the reconstruction method doesn't do a good job for kappa greater than ~0.1.

***

** Reconstruction Errors **




