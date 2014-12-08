* scLVM is mainly written in python and particularly easy to install using the [anaconda](https://store.continuum.io/cshop/anaconda) python distribution.
 
* It requires Python 2.7 with
  - scipy, h5py, numpy, pylab

* scLVM relies heavily on [limix](https://github.com/PMBio/limix) (version 0.6.4 or higher), which can be installed using ``pip install limix`` on most systems.

* If you would like to use the non-linear GPLVM for visualisation, you we suggest you use the [GPy](https://github.com/SheffieldML/GPy) package. This can be installed using `pip install GPy` 

* Preprocessing setps are executed in R and require R>3.0

* If you would like to use the R wrapper you need to install [rPython](http://cran.r-project.org/web/packages/rPython/). In case you have several python versions installed on your machine, have a look [here](http://cran.r-project.org/web/packages/rPython/INSTALL) on how you can make sure you use the correct version (2.7).