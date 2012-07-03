If we want to estimate the effect that uncertain convergence has on the time delay distance, then we need to make kappa pdfs.

In order to do this we need to make lots of individual realisations for each lightcone.

Firstly we take the true halo mass from the catalogues, and generate a stellar mass, according to the Behroozi relation. This stellar mass is then given an 'observed' stellar mass which is drawn from a log(Gaussian) centred on the true stellar mass, and width 0.15 dex.

From this observed stellar mass, we draw a halo mass, using the inverted Behroozi relation. P(Mhalo|Mstar)~ P(Mstar|Mhalo)*P(Mhalo) where P(Mhalo) is taken from the catalogue. (All of these relations are evaluated at the redshift of the object. The halo mass function is binned up into dz = 0.2, and the halo mass function in each redshift bin is fitted as a powerlaw.) The inverted Behroozi relation is shown in Fig. 1b.

![The behroozi relation](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/BehrooziConf.png)

**Fig. 1a.** The Behroozi relation. P(Mstar|Mhalo)

![The inverted Behroozi relation](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/InvBehrooziConf.png)

**Fig. 1b.** The Inverted Behroozi relation: P(Mhalo|Mstar). This is created by multiplying the P(Mstar|Mhalo) by P(Mh) and renormalizing along the Ms direction.

***
Using the method outlined above, we can repeatedly draw stellar masses and halo masses, for the same lightcone, and generate a pdf for kappa. This kappa is then convolved with the typical reconstruction error on kappa_truth-kappa_hilbert (this accounts for the difference between n-body ray tracing, and our N-body NFW halo approach. This error is typically larger than the error from mass reconstruction, but it varies between lightcones - some are much easier to reconstruct than others. [more on this later] )

A randomly selected lightcone is shown in Fig 2. and its pdf is shown in Fig 3.

![Mass view](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/Massplot.png)

**Fig. 2.** The mass distribution near a randomly selected lightcone. Every halo in the the lightcone is shown, with their centres shown in red (centre defined as r < the NFW scale radius), and the outer regions shown in blue (out to r = 3*R_vir, where we truncate). Any halo that is individually contributing a kappa>0.0001 has a black dot at its centre.

![Kappa pdf](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/Singlepdf.png)

**Fig. 3.** P(Kappa) for the lightcone shown in Fig. 2. Following the method laid out above. This pdf assumes no redshift errors. [Interestingly, this pdf looks fairly similar to the pdf from lots of randomly selected lightcones. But it is definitely the right pdf!]

***

But was that lightcone a typical lightcone? How do the pdfs look for lots of lightcones? The pdfs are  non-Gaussian, (long tail: realizations where the mass of a nearby halo is overestimated) so I summarize the widths of the pdfs here as half of the 68% confidence level.

![kappa widths](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/half68.png)

**Fig. 3.** The distribution of the width of the pdfs for 1000 realizations of 1000 different lines of sight. Width is defined as half of the interval containing the central 68% of the samples. One sample with a width of 0.17 is not shown here.

Clearly some Lines of sight are harder to reconstruct than others. But are there observable properties, that can tell us if the LoS will be hard to reconstruct or not?

![widths vs mean](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/half68vsKappa.png)

**Fig. 4.** The widths of the kappa pdfs vs the mean of the pdfs. For low kappa, the width is dominated by the intrinsic scatter term added for the scatter on kappa_hilbert-kappa_reconstruct_truth, whereas high kappa LoS show larger widths - they have more mass on them so they are harder to reconstruct.

***
Is there a bias in the reconstructions? 



![widths vs mean](http://www.ast.cam.ac.uk/~tcollett/Pangloss/pdfs/bias.png)

**Fig. 5.** The difference between mean reconstructed kappa and kappa hilbert (both y-axes) plotted against kappa_hilbert (left x-axis) and mean_kappa_reconstruct (right x-axis). There is clearly a bias compared to kappa_hilbert (but this isn't an observable), but the reconstructed mean does not appear biased. The mean value of kappa_hilbert-mean_kappa_reconstruct is 0.0016 - perfectly reasonable given 1000 samples and kappa_reconstruct having typical widths of ~0.03.

I (TC) take the results of Fig 4. to mean that kappa_hilbert still includes some physics that we aren't including, but that the reconstruction process isn't fundamentally biased.


***
**Conclusions**

1) If we can get spectroscopic redshifts for those few halos, then we can reconstruct fairly tight pdfs. (But remember, not many halos are important, so we don't need too many spectra. And we can pre-estimate the important halos from their colours and photo-z) I'll soon be looking at how well we can do with photo-zs only.

2) Large kappa LoS are much harder to accurately reconstruct than small kappa LoS. If you are very close to a halo, then small uncertainties in the halo mass become large uncertainties in the reconstructed kappa.

BUT. No photo-z uncertainties so far. AND assumed all halos with mass over 10^10 follow the Behroozi relation. (I then trimmed out the halos with Mstar <10^7, since I felt this was pushing the Behroozi relation too far, so it's really a limit on Mhalo of about 10^10.5 - halos below this were not reconstructed. [possible room for improvement?])

_TC 2012-30-06_



***
Note. We've altered the method for calculating the smooth component - we have set mean_kappa to 0, calculated from the kappa for 1000 different reconstructed lightcones.