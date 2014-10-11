####How do I install scLVM?
 Please have a look at the installation section of the README file. In brief, you need python 2.7 and [limix](https://github.com/PMBio/limix) and some dependencies (scipy, pylab, h5py).

####Who is behind scLVM?
scLVM was mainly developed at EMBL-EBI, in the groups of Oliver Stegle and John Marioni.

####Where can I learn more about the scLVM algorithm ?
Check out our recent paper on scLVM which is currently in press:

Buettner F, Natarajan KN, Casale FP, Proserpio V, Scialdone A, Theis FJ, Teichmann SA, Marioni JC & Stegle O, 2014. Accounting for cell-to-cell heterogeneity in single-cell RNA-Seq data reveals novel structure between cells, Nat Biotech, in press.

####Is there an R-package?
Currently, we only provide the python implementation. However, we are actively working on an interface for R which will allow you to run scLVM from R.

####scLVM requires an hdf5 file. How do I generate it?
Have a look at `transform_counts_demo.Rmd`. Here we illustrate how to we normalise raw read counts, test for significant variability of genes over technical noise and retrieve cell-cycle annotated genes.

####What exactly is stored in the hdf5 file?
scLVM requires the following input:
 - Normalised gene expression data: LogNcountsMmus
 -Technical noise (in log space): LogVar_techMmus
 - Gene symbols: gene_names
 - Heterogeneous genes (boolean vector): genes_heterogen
 - Cell cycle genes (vector of indices): cellcyclegenes_filter
Check out our R demo scripts on how to generate these data form your raw read counts.

####scLVM uses spike-ins to estimate the technical noise. What if I don't have spike-ins?
If you don't have spike ins, you can use a log-linear fit to estimate the relation between mean read count and squared coefficient of variation. This can then be interpreted as baseline variation and used in lieu of the technical noise estimates form spike-ins. For details on this procedure, have a look at the supplement of or paper.

####The correlation analysis is very slow. Is that normal?
As scLVM evaluates the pairwise correlations between all genes, this can take some time. However, if you have access to a cluster (or several cores on the machine you work on), it is straight-forward to parallelise the analysis. Have a look at the `run_analysisTcell.py` script - here we illustrate how this can be done. We also provide a script to collect the results from the individual run, `run_collect.py`.

####How do I cite scLVM?
Please cite our scLVM as follows:

Buettner F, Natarajan KN, Casale FP, Proserpio V, Scialdone A, Theis FJ, Teichmann SA, Marioni JC & Stegle O, 2014. Accounting for cell-to-cell heterogeneity in single-cell RNA-Seq data reveals novel structure between cells, Nat Biotech, in press.


