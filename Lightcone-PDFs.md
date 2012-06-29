If we want to estimate the effect that uncertain convergence has on the time delay distance, then we need to make kappa pdfs.

In order to do this we need to make lots of individual realisations for each lightcone.

Firstly we take the true halo mass from the catalogues, and generate a stellar mass, according to the Behroozi relation. This stellar mass is then given an 'observed' stellar mass which is drawn from a log(Gaussian) centred on the true stellar mass, and width 0.15 dex.

From this observed stellar mass, we draw a halo mass, using the inverted Behroozi relation. P(Mhalo|Mstar)~ P(Mstar|Mhalo)*P(Mhalo) where P(Mhalo) is taken from the catalogue. (All of these relations are evaluated at the redshift of the object. The halo mass function is binned up into dz = 0.2, and the halo mass function in each redshift bin is fitted as a powerlaw.) The inverted Behroozi relation is shown in Fig. 1b.

![The behroozi relation](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/Behroozi.png)

**Fig. 1a.** The Behroozi relation. P(Mstar|Mhalo)

![The inverted Behroozi relation](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/BehrooziInverse.png)

**Fig. 1b.** The Inverted Behroozi relation: P(Mhalo|Mstar). This is created by multiplying the P(Mstar|Mhalo) by P(Mh) and renormalizing along the Mh direction.

***
Using the method outlined above, we can repeatedly draw stellar masses and halo masses, for the same lightcone, and generate a pdf for kappa. This kappa is then convolved with the typical reconstruction error on kappa_truth-kappa_hilbert (this accounts for the difference between n-body ray tracing, and our N-body NFW halo approach. This error is typically larger than the error from mass reconstruction, but it varies between lightcones - some are much easier to reconstruct than others. [more on this later] )

A randomly selected lightcone is shown in Fig 2. and its pdf is shown in Fig 3.

![Mass view](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/Massplot.png)

**Fig. 2.** The mass distribution near a randomly selected lightcone. Every halo in the the lightcone is shown, with their centres shown in red (centre defined as r < the NFW scale radius), and the outer regions shown in blue (out to r = 3*R_vir, where we truncate). Any halo that is individually contributing a kappa>0.0001 has a black dot at its centre.

![Kappa pdf](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/Singlepdf.png)

**Fig. 3.** P(Kappa) for the lightcone shown in Fig. 2. Following the method laid out above. This pdf assumes no redshift errors. [Interestingly, this pdf looks very similar to the pdf from lots of randomly selected lightcones. But it is definitely the right pdf!]

***

But was that lightcone a typical lightcone? How do the pdfs look for lots of lightcones? The pdfs are  non-Gaussian, but here we summarize them as a histograms of the standard deviation of each pdf. 

**Fig. 3.** The distribution of the width of the pdfs.

**Fig. 4.** Which cones are hard to reconstruct? which are easy?


Note. We have currently given up on the smooth component. We have set mean_kappa to 0, calculated from the kappa for 1000 different reconstructed lightcones.