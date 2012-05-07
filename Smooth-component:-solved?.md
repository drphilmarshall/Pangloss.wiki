We believe we've solved the [problem of the smooth component](https://github.com/drphilmarshall/Pangloss/wiki/The-Problem-of-the-Smooth-Component)!

The formalism is as follows:

0. Apply any selection cuts to your catalogue (e.g. a magnitude cut)
1. Bin the universe into redshift slices.
2. Calculate all the mass in each slice (neglecting any mass in halos that failed selection cuts). This requires a truncation radius to picked, which must be the same as the truncation radius used in the kappa reconstructions. [(We looked at truncation last time)](https://github.com/drphilmarshall/Pangloss/wiki/Reconstruction-Progress-2012-04-24)
3. Calculate kappa_slice using m_slice, area_slice and sigmacrit_slice
4. Add kappa_slices according to the keeton prescription

This leaves kappa_smooth, which is a function of truncation radius and magnitude cut. It can be calculated in ~20 seconds for a 1 square degree patch of stefan's catalogues. You only need to calculate it once, unless you change the truncation radius/selection cuts

![kappa histograms](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Smoothcorrected/3trunc.png)

Fig 1. A 'smooth corrected' histogram of kappa_keeton, kappa_hilbert and the difference between the two (1000 sightlines). The equation at the top is the bias and Gaussian scatter on kappa_keeton-kappa_hilbert.
