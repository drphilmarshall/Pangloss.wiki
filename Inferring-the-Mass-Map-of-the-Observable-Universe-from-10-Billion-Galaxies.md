Mapping the Universe is an activity of fundamental interest, linking as it does some of the biggest questions in modern astrophysics and cosmology: ​What is the Universe made of, and why is it accelerating? How do the initial seeds of structure form and grow to produce our own Galaxy? Wide field astronomical surveys, such as that planned with the [Large Synoptic Survey Telescope (LSST)](http://lsst.org), will provide measurements of billions of galaxies over half of the sky; we want to analyze these datasets with sophisticated statistical methods that allow us to create the most accurate map of the distribution of mass in the Universe to date. The sky locations, colors and brightnesses of the galaxies allow us to infer (approximately) their positions in 3D, and their stellar masses; the distorted apparent shapes of galaxies contain information about the gravitational effects of mass in other galaxies along the line of sight. 

We are currently taking the first step in using all of this information in a giant hierarchical inference of our Universe's cosmological and galaxy population model hyper-parameters, after explicit marginalization of the parameters describing millions - and perhaps billions - of i​ndividual galaxies. We need to develop the statistical machinery to perform this inference, and implement it at the appropriate computational scale. Training and testing will require large cosmological simulations, generating plausible mock galaxy catalogs; we plan to make all of our data public to enable further investigations of this type.


## SDSI 2014 Proposal

This project was proposed to, and subsequently funded by, the Stanford 
Data Science Initiative as a small student project. You can read the 
proposal text 
[here](https://github.com/drphilmarshall/Pangloss/wiki/SDSI-2014-Proposal). 
The local proposal team consists of [Risa Wechsler 
(PI)](https://github.com/risahw), [Phil 
Marshall](https://github.com/drphilmarshall), [Matt 
Becker](https://github.com/beckermr) and [Sam 
Skillman](https://github.com/sskillman), but we are continuing to work 
with our other Pangloss collaborators (undergraduate research student 
[Spencer Everett](https://github.com/sweverett) and the code's original 
developer [Tom Collett](https://github.com/tcollett)), and in future 
hope to collaborate with members of the Stanford statistics and computer 
science departments, as well as computational scientists in the LSST 
Data Management team at SLAC. Check out [our 
write-up](SDSI-Research-Brochure_October2015.v12.pdf) in the 2015 SDSI 
Research Brochure!

## Summer 2015

* **Weak Lensing Model Checking** Spencer Everett is leading the software engineering work needed in order for us to be able to start analyzing weak lensing data. You can [read his final report here](https://github.com/drphilmarshall/Pangloss/blob/wl/doc/FinalPaper_SEverett.pdf), and browse the following demos of his code:

   * **Mock Weak Lensing Catalogs:** We have Hilbert et al's ray-traced shear and convergence maps for the Millenium Simulation: Spencer has sampled these at random galaxy positions to make mock catalogs of lensed background galaxy ellipticity measurements: see [this demo](https://github.com/drphilmarshall/Pangloss/blob/wl/demos/MockCatalogs.ipynb). These catalogs will be the inputs to our mass model inferences.

   * **Pangloss Shear Prediction:** Our simple mass model has been [used in the past to predict convergence](http://arxiv.org/abs/1303.6564), but now we need it to predict the reduced shear. Spencer has implemented this upgrade, still in the weak lensing regime: see how well he has been able to predict the observed shapes so far in [this demo](https://github.com/drphilmarshall/Pangloss/blob/wl/demos/ShearPrediction.ipynb).

* **Giant Inference Options:** We have two inference methodologies in mind: importance sampling (as in the MBI weak lensing analysis, [Schneider et al 2014](http://arxiv.org/abs/1411.2608)), and [Approximate Bayesian Computation](https://github.com/drphilmarshall/ABC/issues/2) (which _may_ lend itself well to this problem). Some thinking and derivation is needed here: Tom, Matt and Phil have been [working on this](https://github.com/drphilmarshall/Pangloss/issues/23), and have made some [initial notes](https://www.dropbox.com/s/t1tm1czxr5ndcgq/Joint%20Hierarchical%20Inference%20of%20the%20Galaxy-Halo%20Connection%20and%20Cosmology%20from%20Photometric%20and%20Weak%20Lensing%20Survey%20Data%2C%20Spring%202015.pdf?dl=0).

## Future Plans

* **Speed-ups:** We need to figure out the rate-limiting step and speed it up. Our guess is that it's the calculation of the shear, we propose looking into speeding this up by separating out the mass prefactor, truncating halos as close in as we dare, and tabulating the functions needed for the shear and convergence in clever ways. For more discussion and some numbers, see [Spencer's report](https://github.com/drphilmarshall/Pangloss/blob/wl/doc/FinalPaper_SEverett.pdf).

* **Distributed Computation:** We are undoubtedly going to need to large numbers of cores just to evaluate the likelihood for the hyper-parameters (since this involves a huge integral over the properties of all individual halos in the field). There are some brief notes on this [here](https://www.dropbox.com/s/t1tm1czxr5ndcgq/Joint%20Hierarchical%20Inference%20of%20the%20Galaxy-Halo%20Connection%20and%20Cosmology%20from%20Photometric%20and%20Weak%20Lensing%20Survey%20Data%2C%20Spring%202015.pdf?dl=0) but need some advice from some CS people about how to perform such a high throughput massively parallel calculation. The SLAC CS and LSST DM database groups could help a lot here!
* **Including Groups and Clusters:** Perhaps starting from the output of an optical group and cluster finder, such as redMaPPer (Rozo, Rykoff et al) to improve the assignment of dark mass to the most massive collapsed objects. Repeating the simple tests of assuming known halo mass, known stellar mass, known richness etc will be important here.

### Possible future research projects:

* The Galaxy M*-Mhalo Relation
* The Cluster Richness-Mhalo Relation
* The Halo Mass Function
* Strong Lens line of sight contamination
* Cluster mass line of sight contamination

### Datasets we should be thinking about working on in future:

* The Millennium Simulation - ray-tracing by Stefan Hilbert
* The Dark Sky Simulations - ray-tracing by Matt Becker
* The CFHTLenS weak lensing catalog, and the CFHTLS photo-z (and M*?) catalogs.
