As we saw [before](https://github.com/drphilmarshall/Pangloss/wiki/Smooth-component:-solved%3F), It's possible to reconstruct kappa_hilbert fairly well.

Stefan has told us that his scheme for combining kappas is simply to add them, (neglecting any knowledge of strong lensing).

![kappa_additive](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Scatter/kappa_additive.png)

Fig 1. Reconstructing kappa for each halo and adding linearly. This seems to be no better or worse at recovering kappa_hilbert compared to kappa_keeton. It seems we can't beat the ~0.25 error on kappa_reconstruction - kappa_hilbert and it seems that the difference doesnt come from our method of summing kappas. 

How much worse do we do if we introduce a scatter to the Halo mass and Halo concentrations?
***
Adding a scatter to the halo concentration relation is effectively irrelevant - this is understandable, since we aren't reconstructing from concentration_truth, but from the best fit halo Mass-concentration relationship of Neto et al.
***
Adding a scatter to the halo mass is a much larger effect; it changes the smooth component from a single number to a distribution:

![smooth component](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Scatter/smoothvsmasserror.png)

At 0.3 dex error on log(M_halo), the scatter on the smooth component is ~the reconstruction error on kappa_reconstruct-kappa_hilbert. (These errors should add in quadrature).

Of course, adding a scatter to halo masses also introduces an error on the kappa_reconstruct too. Below are kappa_reconstruct histograms as a function of error on log(M_halo) (in dex)
![0.1](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Scatter/kappa0.1.png)
![0.3](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Scatter/kappa0.3.png)
![0.5](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Scatter/kappa0.5.png)

***
Reconstructing M_Halo from M_stellar:
![star efficiency](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Scatter/starformationefficiency.png)


Stefan's catalogue's M*-Mhalo relation looks wrong (at least for low mass halos.)

So how can we infer what the true M*-Mhalo errors will be?



