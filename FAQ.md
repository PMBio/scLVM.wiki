####How do I install scLVM?
 Please have a look at the installation section of the README file. In brief, you need python 2.7 and [limix](https://github.com/PMBio/limix) and some dependencies (scipy, pylab, h5py).

####Who is behind scLVM?
scLVM was mainly developed at EMBL-EBI, in the groups of Oliver Stegle and John Marioni.

####Is there an R-package?
Currently, we only provide the python implementation. However, we are actively working on a wrapper for R which will allow you to run scLVM from R.

####scLVM requires an hdf5 file. How do I generate it?
Have a look at `transform_counts_demo.Rmd`. Here we illustrate how to we normalise raw read counts, test for significant variability of genes over technical noise and retrieve cell-cycle annotated genes.

####What exactly is stored in the hdf5 file?


####What if I don't have spike-ins?
If you don

####The correlation analysis is very slow. Is that normal?
As scLVM evaluates the pairwise correlations between all genes, this can take some time. However, if you have access to a cluster (or several cores on the machine you work on), it is straight-forward to parallelise the analysis. Have a look at the `run_analysisTcell.py` script - here we illustrate how this can be done. We also provide a script to collect the results from the individual run, `run_collect.py`.




