As we saw [before](https://github.com/drphilmarshall/Pangloss/wiki/Smooth-component:-solved%3F), It's possible to reconstruct kappa_hilbert fairly well.

But what happens if I introduce a scatter to the Halo mass and Halo concentrations?
***
Adding a scatter to the halo mass, changes the smooth component from a single number to a distribution:

![smooth component](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Scatter/smoothvsmasserror.png)

At 0.3 dex error on log(M_halo), the scatter on the smooth component is ~the reconstruction error on kappa_reconstruct-kappa_hilbert. (These errors should add in quadrature).

Of course, getting halo masses wrong will introduce an error on the kappa_reconstruct too. Below are kappa_reconstruct histograms as a function of error on log(M_halo) (in dex)
![0.1](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Scatter/kappa0.1.png)
![0.3](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Scatter/kappa0.3.png)
![0.5](http://www.ast.cam.ac.uk/~tcollett/Pangloss/Scatter/kappa0.5.png)
