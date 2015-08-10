Mapping the Universe is an activity of fundamental interest, linking as it does some of the biggest questions in modern astrophysics and cosmology: ​What is the Universe made of, and why is it accelerating? How do the initial seeds of structure form and grow to produce our own Galaxy? Wide field astronomical surveys, such as that planned with the [Large Synoptic Survey Telescope (LSST)](http://lsst.org), will provide measurements of billions of galaxies over half of the sky; we want to analyze these datasets with sophisticated statistical methods that allow us to create the most accurate map of the distribution of mass in the Universe to date. The sky locations, colors and brightnesses of the galaxies allow us to infer (approximately) their positions in 3D, and their stellar masses; the distorted apparent shapes of galaxies contain information about the gravitational effects of mass in other galaxies along the line of sight. Our proposed work is to take the first step in using all of this information in a giant hierarchical inference of our Universe's cosmological and galaxy population model hyper-parameters, after explicit marginalization of the parameters describing millions - and perhaps billions - of i​ndividual galaxies. We will need to develop the statistical machinery to perform this inference, and implement it at the appropriate computational scale. Training and testing will require large cosmological simulations, generating plausible mock galaxy catalogs; we plan to make all of our data public to enable further investigations of this type.


## SDSI 2014 Proposal

This project was proposed to, and subsequently funded by, the Stanford Data Science Initiative as a small student project. You can read the proposal text [here](https://github.com/drphilmarshall/Pangloss/wiki/SDSI-2014-Proposal). The proposal team consists of Risa Wechsler (PI), Phil Marshall, Matt Becker and Sam Skillman, but we are hoping to work with members of the Stanford statistics and computer science departments, as well as our other Pangloss collaborators.

## Work in progress, plans

* **Summer 2015**: We have engineering work to do, in order to start analyzing weak lensing data. We will be doing this in the context of the small datasets we are acquiring for the H0LiCOW project - read more about [simple halo models for small weak lensing datasets here](https://github.com/drphilmarshall/Pangloss/wiki/Simple-Halo-Models-for-Small-Weak-Lensing-Datasets).

***

* **Giant Inference Options:** We have two inference methodologies in mind: importance sampling (as in the MBI weak lensing analysis, [Schneider et al 2014](http://arxiv.org/abs/1411.2608)), and [Approximate Bayesian Computation](https://github.com/drphilmarshall/ABC/issues/2) (which _may_ lend itself well to this problem). Some thinking and derivation is needed here: Tom, Matt and Phil have been [working on this](https://github.com/drphilmarshall/Pangloss/issues/23), and have made some [initial notes](https://www.dropbox.com/s/t1tm1czxr5ndcgq/Joint%20Hierarchical%20Inference%20of%20the%20Galaxy-Halo%20Connection%20and%20Cosmology%20from%20Photometric%20and%20Weak%20Lensing%20Survey%20Data%2C%20Spring%202015.pdf?dl=0).
* **Mock Weak Lensing Catalogs:** We have Stefan's ray-traced shear and convergence maps for the Millenium Simulation: let's start by sampling these at galaxy positions with suitable density, and make mock catalogs of lensed ellipticity measurements. These will be the inputs to our mass model inferences.
* **Pangloss Shear Prediction:** [Our simple mass model currently predicts convergence](http://arxiv.org/abs/1303.6564), but now we need it to predict the reduced shear. Let's do this upgrade, still in the weak lensing regime, and see how well we can predict the observed shapes.
* **Speed-ups:** We need to figure out the rate-limiting step and speed it up. Our guess is that it's the calculation of the shear, we propose looking into speeding this up by separating out the mass prefactor, truncating halos as close in as we dare, and tabulating the functions needed for the shear and convergence in clever ways.
* **Distributed Computation:** We are undoubtedly going to need to large numbers of cores just to evaluate the likelihood for the hyper-parameters (since this involves a huge integral over the properties of all individual halos in the field). There are some brief notes on this [here](https://www.dropbox.com/s/t1tm1czxr5ndcgq/Joint%20Hierarchical%20Inference%20of%20the%20Galaxy-Halo%20Connection%20and%20Cosmology%20from%20Photometric%20and%20Weak%20Lensing%20Survey%20Data%2C%20Spring%202015.pdf?dl=0) but need some advice from some CS people about how to perform such a high throughput massively parallel calculation. The SLAC CS and LSST DM database groups could help a lot here!
* **Including Groups and Clusters:** Perhaps starting from the output of an optical group and cluster finder, such as redMaPPer (Rozo, Rykoff et al) to improve the assignment of dark mass to the most massive collapsed objects. Repeating the simple tests of assuming known halo mass, known stellar mass, known richness etc will be important here.

### Possible focused research projects:

* The Galaxy M*-Mhalo Relation
* The Cluster Richness-Mhalo Relation
* The Halo Mass Function
* Strong Lens line of sight contamination
* Cluster mass line of sight contamination

### Datasets we should be thinking about working on:

* The Millennium Simulation - ray-tracing by Stefan Hilbert
* The Dark Sky Simulations - ray-tracing by Matt Becker
* The CFHTLenS weak lensing catalog, and the CFHTLS photo-z (and M*?) catalogs.