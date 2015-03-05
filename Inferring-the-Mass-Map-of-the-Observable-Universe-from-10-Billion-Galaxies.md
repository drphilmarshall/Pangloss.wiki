Short summary goes here.

## SDSI 2014 Proposal

This project was proposed to, and subsequently funded by, the Stanford Data Science Initiative as a small student project. You can read the proposal text [here](https://github.com/drphilmarshall/Pangloss/wiki/SDSI-2014-Proposal). The proposal team consists of Risa Wechsler (PI), Phil Marshall, Matt Becker and Sam Skillman, but we are hoping to work with members of the Stanford statistics and computer science departments, as well as our other Pangloss collaborators.

## Work in progress, Plans

* **Mock Weak Lensing Catalogs:** We have Stefan's ray-traced shear and convergence maps for the Millenium Simulation: let's start by sampling these at galaxy positions with suitable density, and make mock catalogs of lensed ellipticity measurements. These will be the inputs to our mass model inferences.
* **Pangloss Shear Prediction:** Our simple mass model currently predicts convergence, but now we need it to predict the reduced shear. Let's do this upgrade, still in the weak lensing regime, and see how well we can predict the observed shapes.
* **Giant Inference Options:** We have two inference methodologies in mind: importance sampling (as in the MBI weak lensing analysis, Schneider, Marshall et al 2014), and approximate Bayesian computation (which may lend itself well to this problem). Some thinking and derivation is needed here.
* **Including Groups and Clusters:** Perhaps starting from the output of an optical group and cluster finder, such as redMaPPer (Rozo, Rykoff et al) to improve the assignment of dark mass to the most massive collapsed objects.

The following are some ideas for possible inference projects:

* **The Galaxy M*-Mhalo Relation**
* **The Cluster Richness-Mhalo Relation**
* **The Halo Mass Function**


