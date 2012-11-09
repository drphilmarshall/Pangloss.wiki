# Reconstructing Every Galaxy - Is It Worth It, for Lens Cosmography?

Active investigators: Tom, Phil supported by Stefan

## Questions:

* How much of the total external convergence in a time delay lens system comes from visible galaxies? How does this change as a function of magnitude cut?
* Where are the most important galaxies? Do the massive galaxies dominate, or is it the the galaxies nearest the optical axis, or some combination of these?
* How many galaxies account for 50%, and 95% of the convergence on a typical line of sight?

* Can the Hilbert (ray-traced) convergence be recovered by halo model lightcone reconstruction? With what scatter and bias? Which recipes are the dominant sources of these uncertainties?


## Progress:

[Outline of the Paper](https://github.com/drphilmarshall/Pangloss/wiki/Paper-Draft)

* **MS lightcone exploration is underway:** we have initial curves of growth and kappa PDFs, using the Keeton approximation. We see a few galaxies dominate the convergence from within 1 arcminute from the line of sight, but also significant contributions from galaxies outside this aperture. The smooth mass component and correct distances are already a concern. _TC, PJM 2012-04-10_  [Read more...](https://github.com/drphilmarshall/Pangloss/wiki/Reconstruction-Progress-2012-04-10)

* **Light cone reconstructions from halo (not photometric) catalogs:** based on the halo information in the catalogs, we have been "reconstructing" the external convergence at the lightcone centre, still within the Keeton approximation. The [halo truncation radius](https://github.com/drphilmarshall/Pangloss/wiki/Reconstruction-Progress-2012-04-24) is a key parameter. The mass budget is not yet balanced in these reconstructions - we have a strategy for dealing with the [smooth component](https://github.com/drphilmarshall/Pangloss/wiki/The-Problem-of-the-Smooth-Component). _TC, PJM 2012-04-24_ 

* **We can correct for the smooth component.** We've come up with a method to balance the overall mass budget, and inplemented it. The histograms of kappa keeton-hilbert are now centred on 0 (\pm ~0.002), with scatter at the 0.02 level: we've run up against a wall - matter not in the halo catalogue. [Read more...](https://github.com/drphilmarshall/Pangloss/wiki/Smooth-component:-solved%3F) . _TC 2012-05-22_ 

* **Scatter on the Halo Mass decreases the accuracy of kappa reconstruction.** We've investigated the effects of introducing scatter to the halo mass. Stefan's catalogue has an *interesting* M*-Mhalo relation, so we use Behroozi et al. instead. [Read more...](https://github.com/drphilmarshall/Pangloss/wiki/Scatter) . _TC 2012-06-05_ 

* **Satellites and abundance matching.** We've investigated the kappa contribution coming from satellites - it can be significant, and it's very hard to reconstruct satellite halo masses with abundance matching. [Read more...](https://github.com/drphilmarshall/Pangloss/wiki/satellites). _TC 2012-06-18_ 

* **Kappa pdfs for lightcones.** We've tested what happens when halo mass errors are introduced. For most lightcones, there is only a weak dependence on the inferred halo mass, but that's not always the case. [Read more...](https://github.com/drphilmarshall/Pangloss/wiki/Lightcone-PDFs) _TC 2012-06-28_ 


* **Bias and the need to use the correct kappa formalism.** If you are reconstructing overdense lines of sight < kappa keeton > is not equal to < kappa add >. We have to use the right one. We've also looked at the bias in assuming <kappa>=0 to correct for voids.  [Read more...](https://github.com/drphilmarshall/Pangloss/wiki/The-importance-of-using-the-correct-kappa) _TC 2012-07-13_ 


* **Shear, Long tails and B1608**  [Read more...](https://github.com/drphilmarshall/Pangloss/wiki/Shear,-B1608-and-long-tails.) _TC 2012-08-27_ 

* **Paper: figures and conclusions** [are here](https://github.com/drphilmarshall/Pangloss/wiki/Paper-Figures-and-Conclusions.) _TC 2012-10-01_


* **Regarding Comments** [click here](https://github.com/drphilmarshall/Pangloss/wiki/Response-to-Comments-on-Draft) _TC 2012-11-07_