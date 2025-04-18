People in my course often want to learn Bayesian approaches to do occupancy and or abudance modeling. Because of this, I have asked colleagues (special shout-out to Harold Eyster and Jens Ulrich) to share their experiences and resources and organized them here. 

Papers and repos:
* Occupancy modeling: [Habitat Restorations in an Urban Landscape Rapidly Assemble Diverse Pollinator Communities That Persist](https://onlinelibrary.wiley.com/doi/full/10.1111/ele.70037)
* Occupancy modeling: [Urban landscapes with more natural greenspace support higher pollinator diversity](https://esajournals.onlinelibrary.wiley.com/doi/abs/10.1002/eap.70005)
* Multispecies abundance model in Stan in [Functional traits and metacommunity theory reveal that habitat filtering and competition maintain bird diversity in a human shared landscape](https://onlinelibrary.wiley.com/doi/full/10.1111/ecog.06240) See REPO: https://doi.org/10.17605/OSF.IO/G2DA8. There's a README with the metadata, and the model is described in the paper
* Another multispecies abundance model in Stan in [Space-for-time substitutions exaggerate urban bird–habitat ecological relationships](https://besjournals.onlinelibrary.wiley.com/doi/10.1111/1365-2656.14194), see https://doi.dorg/10.17605/OSF.IO/KP2SR, with a README and the model is described in the paper
* This repo has abundance models in Stan for non-linear responses to environment (elevation): https://github.com/hneyster/mtnbirdnet (paper under review as of April 2025)

See also: Stan code in this repo under: analyses/misc/occupancy

Helpful resources:

* Max Joseph's guide to marginalization, which I think is especially useful for folks moving from JAGS to Stan, but I also found it really helpful: https://mbjoseph.github.io/posts/2020-04-28-a-step-by-step-guide-to-marginalizing-over-discrete-parameters-for-ecologists-using-stan/

* Not for Stan, but Kery and Schaub's book gave me a really good intro to Bayesian modeling for populations (Kery, M., & Schaub, M. (2011). Bayesian population analysis using WinBUGS: a hierarchical perspective. Academic Press. https://www.ebook.de/de/product/15567650/marc_kery_michael_schaub_bayesian_population_analysis_using_winbugs_a_hierarchical_perspective.html)

* Multiple people recommended (not for Stan) Kery and Royle's books to understand advanced occupancy models ("hierarchical modeling in ecology" and especilly book 2) : https://www.mbr-pwrc.usgs.gov/pubanalysis/keryroylebook/

* The most useful resource of all of these was Hiroki Ito's translation of Kery/Schaub's models to Stan: https://github.com/stan-dev/example-models/tree/master/BPA

Helpful comments:
* I just did a huge amount of playing around with simulation to get a better understanding of how to build up the complexity of the models! I made a super simple simulation file and stan occupancy model (see analyses/misc/occupancy), which I'm happy to share with anyone! 

* There are also a bunch of new Stan packages for occupancy modeling (flocker, occStan, etc.), but I haven't really used them because they've never been flexible enough for my purposes, but they're probably getting better and may be useful for others.