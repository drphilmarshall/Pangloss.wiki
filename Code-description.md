# Configuration 

Define your experiment in a file called <experiment>.config so the code knows what you want it
to do. A commented example is given **[here](https://github.com/drphilmarshall/Pangloss/blob/master/pangloss/example_catalog.txt)**. 

# Classes


## [Lightcone](https://github.com/drphilmarshall/Pangloss/blob/master/pangloss/lightcone.py)

The primary "lightcone" class defines a volume of space, containing galaxies and their properties. A lightcone is instantiated from an input catalog, and returns (among other things) estimates of lensing convergence given various assumptions.



The "kappamap" class allows Hilbert's convergence maps, obtained by
full-on ray-tracing, to be loaded and queried by position - this
provides truth at each sky position.

distances.py is a class calculating cosmologically useful quantities i.e
comoving distances. Written by Matt Auger.

The "grid" class creates a framework of redshift slices upon which
useful quantities are pre-calculated/

# Function libraries

The other files in pangloss contain useful functions.

LensingProfiles.py contains functions needed to calculate the
convergence and shear caused by various halo profiles.

Relations.py contains the neto and maccio halo mass to concentration
relation and the behroozi stellar mass to halo mass relation. 

LensingFunc.py contains functions to calculate the lensing scale factor,
beta, and critical density, sigma_crit. # I think this is obsolete and
never used. TC

MakeCones.py will drill out and save lightcones, this is rather slow and
allows the process to be done only once, they can then be re-loaded as
needed.

AnalyseCones.py will take cones and reconstruct their kappa_halo and
mu_halo.

MakeCalibrationGuide.py takes the result of AnalyseCones applied to
calibration lines of sight with known kappa and mu and then generates a
joint distribution P(kappa_ext, mu_ext, kappa_halos, mu_halos)



kappamap

Stefan's convergence maps can be read in and interpolated to a
particular sky position. The map data are available as raw binary, but
the kappamap class writes a map out in FITS format every chance it gets.
The maps are for convergence at a lens plane at zd=0.5, with source at
redshift 1.6 (as in the case of B1608).





TC & PJM