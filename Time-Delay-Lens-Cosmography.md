The time delays between multiple images of gravitationally-lensed AGN and supernovae enable a physical distance measurement to be made. The accuracy of this measurement depends primarily on the lens model (constrained by high resolution follow-up imaging), the lens environment including line of sight weak lensing contamination, and _the time delay inferred from the image lightcurves_.

In [Liao et al (2014)]() we (the DESC strong lensing analysis working group) derived three simple metrics from the results of the first [time delay challenge](). These are 1) the time delay "Accuracy" (mean percentage error relative to the truth), 2) the time delay "Precision" (mean percentage uncertainty), and 3) the corresponding "Fraction" of useable systems (in the challenge sample). Based on the challenge entries' performance, these three metrics were found to depend on the night-to-night *cadence*, the *season* length, and the *campaign* length. These three quantities can also be thought of as metrics in the MAF sense, although they might better be described as "diagnostics". 

Here's the program:

* We set up a `Slicer` to divide the OpSim run into `seasons`
* We use custom MAF metric functions compute the `season` length (in months), `campaign` length (in seasons), and mean night-to-night `cadence` (in days)
* We combine these diagnostic metrics into the three combined metrics `Accuracy`, `Precision` and `Fraction`, and then plot these as skymaps and associated histograms. 

Lynne Jones walks you through the whole MAF calculation and plotting process [here](http://nbviewer.ipython.org/github/LSST-nonproject/sims_maf_contrib/blob/master/ipython/Time%20Delay%20Accuracy.ipynb). Check it out, her plots are really nice!