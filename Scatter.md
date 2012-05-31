As we saw [before](https://github.com/drphilmarshall/Pangloss/wiki/Smooth-component:-solved%3F), It's possible to reconstruct kappa_hilbert fairly well.

But what happens if I introduce a scatter to the Halo mass and Halo concentrations?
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



