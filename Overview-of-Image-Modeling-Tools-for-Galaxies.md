# Overview of Image Modeling Tools for Galaxies

- This is a document prepared for the extragalactic science working group of [[CSST]] (The Chinese Space Station Telescope). 
- The motivations are:
	- Understand the pros and cons of available tools of different flavors on the market. Explore the possibility of applying them for CSST images and CSST extragalactic science.
	- Summarize the features available in these tools and identify other necessary features that will be useful for CSST. Help make plan for future development.
- In addition to the image fitting tools, we also include software that can generate 2-D image of galaxies.

- **A few take home messages**:
	1. There is no "silver bullet" for all. Need to choose your tool based on your exact scientific topic.
	2. The whole field is shifting toward model inference with a more statistical background. Forward modeling and generative modeling are becoming more common.
	3. Certain functionalities of "classical" codes are still missing in their new adaptations. e.g. the asymmetric features from `galfit v3`, or the efficiency of the original `ellipse` 1-D profile function in `IRAF`.

## Two-Dimensional Parametric Image Modeling

### Designed for detailed study of specific object

#### 1.  [`Galfit` by Chien Peng](https://users.obs.carnegiescience.edu/peng/work/galfit/galfit.html)

- `Galfit` is still the most popular 2-D image fitting tool on the market. 
	- Original [`galfit` paper](https://ui.adsabs.harvard.edu/abs/2002AJ....124..266P/abstract) and the [new `galfit v3.0` paper](https://ui.adsabs.harvard.edu/abs/2010AJ....139.2097P/abstract). 
- **Pros**:
	- Very **robust performance**. `Galfit` has been applied to a vast range of applications in extragalactic science.
	- Has well-maintained [website](https://users.obs.carnegiescience.edu/peng/work/galfit/galfit.html), [document](https://users.obs.carnegiescience.edu/peng/work/galfit/README.pdf), and [tutorial](https://users.obs.carnegiescience.edu/peng/work/galfit/TOP10.html), with many examples available.
	- **Very flexible**. Support a large number of [function types](https://users.obs.carnegiescience.edu/peng/work/galfit/example2) to describe astrophysical objects (both point source and extended one). Can fit very complex multiple-component models with [different constraints](https://users.obs.carnegiescience.edu/peng/work/galfit/EXAMPLE.CONSTRAINTS). 
	- So far, it is still the only tool that supports various features to [model the asymmetric structures in a galaxy](https://users.obs.carnegiescience.edu/peng/work/galfit/newfeatures.html) (e.g. spiral arm, lopsidedness, tidal features, dust lane, truncated profile, bending structure).
- **Cons**:
	- Currently there is no active developer working on it. The `C` source code is not *exactly* open source.
	- **Optimization algorithm** is relative "old fashion" (LM), which means 1) it is sensitive to initial guesses of parameters and local minimums of the $\chi^2$-space, so sometimes it is a little tricky to work with multi-object or multi-component fitting; 2) it does not provide very meaningful uncertainties of parameters, and does not reflect the internal degeneracy among parameters or components. `galfit` also cannot take advantage from multi-threading computation.
	- **User interface** is also a little outdated. `Galfit` is largely used as a command line tool that takes a special configuration file as input. And, since it is based on `C`, it is not easy to develop an organic API to interface with more popular interactive language such as `Python` or `IDL`.  User often needs to write their own "wrapper" functions to apply `Galfit` to a specific dataset. And it is not easy to integrate into large survey project without special care (but see the [`MegaMorph` project](https://github.com/MegaMorph))
	- The publicly available version is lack of the capability to fit multi-band or multi-epoch images. It is possible with some hack (e.g. [the `galfitm` code by `MegaMorph`](https://www.nottingham.ac.uk/astronomy/megamorph/)).

	- **Useful Resources**:
		- **Python wrappers**: There is no "official" one, but there are multiple examples of `galfit` wrappers publicly available on Github. For example, the [`GalfitPyWrap`](https://github.com/Grillard/GalfitPyWrap), [`GALFITWrapper`](GALFITWrapper), [`galfit-python-parser`](https://github.com/astronomeralex/galfit-python-parser), [`galaxywrap`](https://github.com/pslustig/galaxywrap).
		- Development by the [MegaMorph collaboration](https://www.nottingham.ac.uk/astronomy/megamorph/)
			- `galfitm`: a multi-band version of `galfit v3`.
			- [`galapagos` by MegaMorph](https://github.com/MegaMorph/galapagos): An `IDL`-based `galfit` extension to work on large number of galaxies on multi-band images.  There is also a [`C`-based version](https://github.com/MegaMorph/galapagos-c), but there has been no recent development.


#### 2.  [`Imfit` by Peter Erwin](https://www.mpe.mpg.de/~erwin/code/imfit/)

- Developed by [Peter Erwin](https://www.mpe.mpg.de/~erwin) at MPE, based on `C++`. It is an open source project hosted at [github](https://github.com/perwin/imfit). The design is similar to `galfit` in several ways so it takes little effort to learn how to use `imfit` for a `galfit` user. It also provides multiple improvements.
	- The official [`imfit` paper can be found here](https://ui.adsabs.harvard.edu/abs/2015ApJ...799..226E/abstract)
	- It is a relative new code but with rapidly increasing applications (123 citations by Nov, 2020).
	
- **Pros**:
	- **Flexible model choices**: compared to `galfit`, `imfit` provides even more options to fit different components of galaxies, such as Core-Sersic profile, Elliptical rings with Gaussian profiles, Analytic edge-on disk, and 3D density models of exponential disks, elliptical rings, and Ferrers bars. 
		- It is possible to add new component to `imfit` following the template it provides.
	- **Multiple choices of optimization algorithms**: In addition to the Levenberg-Marquardt algorithm adopted by `galfit`, `imfit` also provides Nelder-Mead and Differential Evolution algorithm, which are less efficient but more robust to local minimum.
	- **Support different likelihood**: Can use Cash-statistics that is more appropriate under low-S/N condition.
	- **Option for MCMC analysis**: `imfit` also provides an option to perform Markov chain Monte Carlo (MCMC) analysis of the model. It is a more statistically sound way to estimate uncertainties of model parameters.
	- **Multi-threading support**: `imfit` can be compiled to use `OpenMP` and take advantage of multiple cores.
	- Well maintained website with detailed [manual](https://www.mpe.mpg.de/~erwin/resources/imfit/imfit_howto.pdf), [example](https://www.mpe.mpg.de/~erwin/code/imfit/#example), and [tutorial](https://www.mpe.mpg.de/~erwin/code/imfit/markdown/index.html). And it is still being actively developed by the author.
- **Cons**:
	- It is still mainly designed as a standalone command line tools that require input configuration files. It takes effort to integrate it into a reduction pipeline. 
		- But the `C++` nature of `imfit` makes it possible to build organic API in `Python`. The author provides an "official" Python wrapper for it: [`PyImfit`](https://github.com/perwin/pyimfit)
	- Does not support simultaneous multi-band fitting. 
	- Does not support high-order asymmetric features as those in `galfit`.

- **Useful Resources**:
	- **Python wrappers**: There is an official Python wrapper [`PyImfit`](https://github.com/perwin/pyimfit). It provides an interface that can be used to apply Bayesian analysis to the 2-D model (see [example here](https://github.com/perwin/pyimfit/blob/master/docs/pyimfit_emcee.ipynb))
		- There is also another light-weighted Python wrapper [`Pymfit`](https://github.com/johnnygreco/pymfit) developed by Johnny Greco.
		
#### 3.  [`ProFit` Bayesian Profile Fitting of Galaxy Images](https://github.com/ICRAR/ProFit)

- `ProFit` is a "Bayesian galaxy fitting tool that uses a fast `C++` image generation library and a flexible interface to a large number of likelihood samplers." It is using `R` statistical programming language as the main interface, but also provide interface to `Python`.
- The main publication for `ProFit` [can be found here](https://ui.adsabs.harvard.edu/abs/2017MNRAS.466.1513R/abstract).

- **Pros**:
	- Fully open source project with well documented API. Core image generation algorithms can be seen as a separated `C++` package: [`libprofit`](https://github.com/ICRAR/libprofit). 
	- Support `sersic`, `coresersic`, `moffat`, `ferrer`, `king`, `brokenexp`, `sky` and `psf` components with the capability of extending to more.
	- **Accurate and fast pixel integration**: it provides higher accuracy of pixel integration than `GALFIT` (see Section 2.2 of the `ProFit` paper). 
	- **Truly designed for Bayesian statistical modeling**: taking advantage of the rich features of the `R`-language. Have careful consideration for the priors, likelihood, and sampling methods. It makes use of the `LaplacesDemon` package in `R`, also provides different methods for optimization. It also starts to support `DNest` diffusive nested sampling approach. 
	- Given the design of the code, it is easily **parallelized**.
	- Being actively developed. Although there is no detailed manual, the code and the API are very well documented. And they provide multiple interactive `R` notebooks as [tutorial and examples](https://rpubs.com/asgr/).
- **Cons**:
	- Although the `Python` interface is available, it is mainly for generating model images. It is not easy to take advantage of all the `R`-based features. Well `R`-language is very popular in statistic-related fields, it is a lesser known language in astrophysics.
		- Right now, most applications of `ProFit` are within the GAMA collaboration.
	- Do not yet support simultaneous multi-band fitting, although it is possible by using `libprofit` to generate models and setup an inference framework independently.
	- Do not support high-order morphological features.

- **Useful Resources**
	- [`libprofit` - a low-level C++ library that produces images based on different luminosity profiles](https://github.com/ICRAR/libprofit)
		- These are the core functions to generate model images. It has a nice [documentation website](https://libprofit.readthedocs.io/en/latest/index.html).
		- [`pyprofit` - a python wrapper for `libprofit`](https://github.com/ICRAR/pyprofit)
	- [`ProFound` - Source Extraction and Application to Modern Survey Data](https://github.com/asgr/ProFound)
		- Core package containing all the tools for simple and advanced source extraction. This is used for source detection, extraction and photometry, and also to create inputs for `ProFit`.

#### 4.  [`Lenstronomy` - Gravitational lensing software package by Simon Birrer](https://github.com/sibirrer/lenstronomy)

- `lenstronomy` is a multi-purpose package to model strong gravitational lenses while providing flexible capability to fit galaxy images. The lens modeling method is presented in [Birrer et al. 2015](https://ui.adsabs.harvard.edu/abs/2015ApJ...813..102B/abstract), and the `lenstronomy` code is introduced in [Birrer & Amara 2018](https://arxiv.org/abs/1803.09746v1). 
- `lenstronomy` is developed as a `astropy` affiliated package. It is a open source, `Python`-based project. It is being actively developed and maintained by a small community who is using google groups and Slack channel for communication.
	- It also has a well-maintained [document website](https://lenstronomy.readthedocs.io/en/latest/). 
	- There is a `Jupyter` Notebook demo for ["Galfitting" using `lenstronomy`](https://github.com/sibirrer/lenstronomy_extensions/blob/master/lenstronomy_extensions/Notebooks/galfitting.ipynb).
- `lenstronomy` provides a rich set of lensing computation tools. It also provide the basic capability of fitting galaxy image (e.g. using Sersic model). It is being applied to large sample of galaxies (~millions) from the HSC survey, and has demonstrated a great balance of efficiency and robustness of the results (). We will focus on its galaxy image fitting capability here.

- **Pros**:
	- Pure-Python code, designed in a very object-oriented, "Pythonic" style, so easy to learn and use. And construct a pipeline based on it to apply to large dataset without much trouble.
	- Support different optimization algorithms and statistical inference tools with MPI or multi-threading support, including Particle swarm optimization, `emcee`, `MultiNest`, `DyPolyChord`, or `Dynesty`.
	- Given its lens fitting capability, it is capable of fitting bending and shearing of a galaxy image.
	- **Multiband capability**: `lenstronomy` is explicitly designed to simultaneously model lenses in multiple bands. The `FittingSequence` class naturally handles an arbitrary number of data sets, all with their own descriptions.
	- Will be very useful for the CSST strong lensing working group.
- **Cons**:
	- The galaxy fitting capability can be more flexible. 
		- This is possible as `lenstronomy` is an open project and it welcomes contribution. 

- **Other Resources**
	- [`lenstronomy` extensions for applications, examples, and analysis scripts](https://github.com/sibirrer/lenstronomy_extensions)
	- [`fastell4py` - Python wrapper for the `FASTELL` Fortran code](https://github.com/sibirrer/fastell4py)

### Designed as an image analysis pipeline for large scale application:

- Software mentioned above focuses on detailed characterization of a small number of galaxies. Although they all support multi-object fitting, the input image is usually a small cutout that contains the targets. And it is often required to mask out "contaminating" objects on the image. So they do not function as a data analysis pipeline for large surveys.
- Meanwhile, there are 

#### 1. [`SExtractor` and its new version](https://github.com/astromatic/sextractor)

- The new on-line document can be found [here](https://sextractor.readthedocs.io/en/latest/) 

- As one of the most popular imaging analysis pipeline, `SExtractor` also has 2-D modeling fitting capability when PSF models (from `PSFEx`) are provided. A detailed description of the model fitting capability can be [found here](https://sextractor.readthedocs.io/en/latest/Model.html) or [in PDF format](https://readthedocs.org/projects/sextractor/downloads/pdf/des_dr1/).
- `SExtractor` supports Sersic exponential disk, and point source models now. It uses the [`LevMar`](http://users.ics.forth.gr/~lourakis/levmar/) implementation of the Levenberg-Marquardt algorithm for optimization. 1-$\sigma$  error estimates are provided for most measurement parameters; they are obtained from the full covariance matrix of the fit, which is itself computed by inverting the approximate Hessian matrix.

- **Pros**
	- **Efficiency**: can simultaneously run on multiple objects on the image, and can deal with large astronomical images. One can get the normal isophote magnitudes and the model fitting results at the same time.
	- Can deal with images in two filters using the "dual image" mode. 
- **Cons**
	- The model fitting is done on the segmentation of pixels belong to one object. So the process is tied to the detection threshold and deblending process. The sharp edge of the segmentation can cause issues.
	- The model fitting feature is not exactly well-known. Although there is fantastic [tutorial](http://astroa.physics.metu.edu.tr/MANUALS/sextractor/Guide2source_extractor.pdf) for `SExtractor`, it is for older versions and does not include the model fitting function.
	- The model fitting results are probably good for star-galaxy separation, color estimate, or basic sample selection. But they may not be good enough for careful study of galaxy structures.

- **Other Resources**
	- [`GPU-SExtractor` - Parallel Astronomical Source Extraction tool based on SExtractor by Bao-Xue Zhao](https://github.com/baoxuezhao/GPU-SExtractor)
		- Details about this improvement can be found in [Zhao+2013](https://ieeexplore.ieee.org/document/6683895).
	- [`SourceXtractor++` - The next generation SExtractor](https://github.com/astrorama/SourceXtractorPlusPlus)
		- Still under-development, documents can be found [here](https://sourcextractorplusplus.readthedocs.io/en/latest/Introduction.html).  It is based on `C++` and will be much more `Python` friendly. It is designed to be part of the data analysis pipeline of Euclid mission.
		- Some tutorials are already available in this [Github repo](https://github.com/astrorama/SourceXtractorTutorial). 
	- [`psfex` - Generate PSF super-tabulated models](https://github.com/astromatic/psfex)
		- This is used to produce the PSF model for model fitting in `SExtractor`. [Online document is here](https://psfex.readthedocs.io/en/latest/).

#### 2. [`Tractor` - Probabilistic astronomical source detection & measurement by Dustin Lang](https://github.com/dstndstn/tractor)

- `Tractor` is a pure `Python`, open source, probabilistic image analysis pipeline. It provides the capability to fit exponential disk, de Vacouleurs, and Sersic models to galaxy. It takes the **generative** approach of sampling from **models** of a galaxy.

- **Pros**:
	- Given its generative nature, `Tractor` can handle multi-epoch, multi-band, and multi-component "fitting". It can also deal with different astrometric and photometric calibrations of different images.
	- Designed as an image analysis pipeline, `Tractor` has great efficiency. `Tractor` has been applied to the LegacySurvey project and serves as the core analysis tool of the `legacypipe`. 
- **Cons**:
	- `Tractor` was initial designed as an "research code that only the authors use", hence it is not very easy to understand. Documentation is limited and it has a shallow learning curve.
		- The best document can be found [here](https://thetractor.readthedocs.io/en/latest/intro.html).
	- Unlike `SExtractor`, it is not designed as a command line tool that can be easily applied to an image with the default setting. Users need to write their own "driver" scripts based on the input data. 
	- Provides limited choice of models for galaxies. And, although the new version of `Tractor` does support the Sersic profile, it uses the multi-Gaussian expansion approximation of it. 
		- It is possible to [use `GalSim` (see introduction below) generated images in `Tractor`](https://thetractor.readthedocs.io/en/latest/galsim.html)
	
- **Useful Resources**
	- [`legacypipe` - DESI Imaging Legacy Surveys data reduction pipeline, using the `Tractor` framework](https://github.com/legacysurvey/legacypipe)
	- [The unWise catalog: WISE photometry for 400M SDSS sources is also using `Tractor` framework](https://arxiv.org/abs/1410.7397)
	- [The `Farmer`: Improved model-based photometry for the next generation of galaxy surveys](https://ui.adsabs.harvard.edu/abs/2019amgp.confE...9W/abstract)
		- It is a scalable HPC application of `Tractor`. Early stage code can be found [here](https://github.com/astroweaver/dev-tractor-pipeline)

#### 3. [`multiprofit` - Multi-object/band source modelling/galaxy fitting code](https://github.com/lsst-dm/multiprofit)

- `multiprofit`  is a Python astronomical source modeling code, inspired by `ProFit`, but made for LSST Data Management. 
- `multiprofit` is still under development. It can be seen as the next generation of `CModel` galaxy fitting pipeline originated from SDSS. 
- The "multi-"" aspect can be multi-object, multi-component, multi-band, multi-instrument, and someday multi-epoch.
- `multiprofit` can both fit everything using Gaussian mixtures and use `libprofit` or `galsim` as backend to generate "True" Sersic models.
- Although it is still in the early stage of development, it is worth some attention since it is designed to be applied to LSST.

#### 4. [`Celeste.jl` - calable inference for a generative model of astronomical images](https://github.com/jeff-regier/Celeste.jl)

- `Celeste.jl` is a generative modeling tool for astronomical images written in `Julia`.  It is designed to be [fully generative](http://proceedings.mlr.press/v37/regier15.pdf) and [highly scalable](https://arxiv.org/pdf/1801.10277.pdf).
- `Celeste.jl` performs approximate Bayesian inference algorithm described in [Regier et al. 2019](https://projecteuclid.org/euclid.aoas/1571277777). 
- Right now, `Celeste.jl` can model galaxies with Gaussian mixture approximation of Sersic profiles.
- Although with limited applications so far, `Celeste.jl` presents an interesting idea in the ages of large imaging surveys. It also showcases the potential of `Julia` language in astronomy. The idea of using likelihood-free inference methods is worth paying attention to.

### Tools can be used as backend for statistical modeling of galaxy image:

- Recently, ["forward modeling"](https://astronomy.stackexchange.com/questions/19687/what-does-forward-modeling-mean) and ["generative modeling"](https://en.wikipedia.org/wiki/Generative_model) under a more careful statistical background has become a new favorite way to perform inference in astrophysics. Using this framework, any tools that can efficiently generate (simulate or emulate) image of an astronomical object given certain parameters can be used as the "backend" of the inference process. 
- In theory, most of the tools mentioned above have the potential to become an "engine" for generating galaxy image. For example, both `galfit` and `imfit` provide functions to just generate model image based on input parameters. `Profit` even provides a separate library for this. And both `Tractor` and `Celeste.jl` are already adopting forward/generative modeling approach.
- Meanwhile, there are other software that is specifically designed to generate model images with high flexibility and/or high efficiency.

#### [`GalSim` - The modular galaxy image simulation toolkit](https://github.com/GalSim-developers/GalSim)

- `GalSim` is an open source project developed by the weak lensing community for the GREAT3 data challenge. It is designed to simulate complicated astronomical images with high fidelity. It is written in `C++` but also has a native `Python` interface for users.
	- Detailed document for `GalSim` can be found [here](https://galsim-developers.github.io/GalSim/_build/html/index.html#). And the publication for `GalSim` is [Rowe et al. 2014](https://arxiv.org/abs/1407.7676). `GalSim` also has a [wiki page with a lot of useful information](https://github.com/GalSim-developers/GalSim/wiki). 
- `GalSim` is the most sophisticated image simulation tool on the market. It provides the capability of considering almost every aspect of astronomical image modeling. 
- `GalSim` allows [a wide range of surface brightness profile](https://galsim-developers.github.io/GalSim/_build/html/sb.html) model for simulating galaxies and other objects. The model can be arbitrarily complex. It also support the using of [real galaxy image as input](https://galsim-developers.github.io/GalSim/_build/html/real_gal.html).
- `GalSim` is being used as the default image simulation engine for surveys like [LSST (`imSim`)](https://github.com/LSSTDESC/imSim) and [WFIRST](https://galsim-developers.github.io/GalSim/_build/html/wfirst.html)
- There is also a `TensorFlow` re-implementation of `GalSim` called [`GalFlow`](https://github.com/ml4astro/GalFlow) (Still under construction).

#### [`SKIRT` - Advanced radiative transfer in dusty systems](https://skirt.ugent.be/root/_landing.html)

- `SKIRT` is a 3-D radiation transfer code that is specialized in realistic modeling of dusty environment. "employs the Monte Carlo technique to emulate the relevant physical processes including scattering, absorption and emission by the transfer medium".  `SKIRT` is an open source project written in `C++` and `Python`.
	- Official publication: [SKIRT: The design of a suite of input models for Monte Carlo radiative transfer simulations](https://ui.adsabs.harvard.edu/abs/2015A%26C....12...33B/abstract) and [SKIRT: Hybrid parallelization of radiative transfer simulations](https://ui.adsabs.harvard.edu/abs/2017A%26C....20...16V/abstract)
	- `SKIRT` has been used to render galaxy images based on hydrodynamic simulations such as the EAGLE and IllustrisTNG simulations.
- `SKIRT` can also be used to generate realistic model image of galaxies. `SKIRT` first generates a 3-D model of the galaxy then projects it to a certain viewing angle through Monte Carlo photon shooting approach.
	- `SKIRT` is capable of generating 3-D Sersic model through [analytically deprojection](https://arxiv.org/abs/1009.4713). Also see [Baes & van Hese 2011](https://ui.adsabs.harvard.edu/abs/2011A%26A...534A..69B/abstract), [Baes & Ciotti 2019a](https://ui.adsabs.harvard.edu/abs/2019A%26A...630A.113B/abstract), and [Baes & Ciotti 2019b](https://ui.adsabs.harvard.edu/abs/2019A%26A...626A.110B/abstract).
	- The basic [tutorial for generation 2-D image of galaxy can be found here](https://skirt.ugent.be/version9/_tutorial_basics_mono.html).
- Currently the most updated version of `SKIRT` is [Version 9](https://github.com/SKIRT/SKIRT9). `SKIRT` has very thorough documentations and tutorials on [their project website](https://skirt.ugent.be/root/_landing.html)
	- It also comes with a [Python toolkit for working with `SKIRT9`](https://github.com/SKIRT/PTS9).
	- The publication: [`SKIRT 9`: Redesigning an advanced dust radiative transfer code to allow kinematics, line transfer and polarization by aligned dust grains](https://ui.adsabs.harvard.edu/abs/2020A%26C....3100381C/abstract).
- Before `SKIRT9`, `SKIRT` has a [`FitSKIRT` module](https://arxiv.org/abs/1212.0538) that can fit multi-band galaxy images.

####  Other generic tools

- [`astropy.modeling` module](https://docs.astropy.org/en/stable/modeling/predef_models2D.html) provides an easy way to generate 2-D image using different profiles, including Sersic and exponential disk.

- [`Sherpa` data modeling and fitting](https://sherpa.readthedocs.io/en/latest/index.html) library developed by the X-ray community can also simulate a series of 2-D models including de Vaucouleurs, exponential disk, Sersic, and shells.

### Codes with limited applications:

- [`Gim2d` - GIM2D: an IRAF package for the Quantitative Morphology Analysis of Distant Galaxies by Luc Simard](https://ui.adsabs.harvard.edu/abs/1998ASPC..145..108S/abstract)
	- It is the OG "bulge-disk decomposition" tool built within the `IRAF` environment. 

- [`BUDDA` - BUlge/Disk Decomposition Analysis by Ronaldo Eustaquio de Souza and Dimitri Alexei Gadotti](http://www.sc.eso.org/~dgadotti/budda.html).
	- A `Fortran 77` based command line tool with many applications on nearby galaxies.

- [`GASPHOT`: a tool for Galaxy Automatic Surface PHOTometry](https://ui.adsabs.harvard.edu/abs/2006A%26A...446..373P/abstract)
	- Single Sersic component fitting tool with a hybrid 1-D/2-D approach. Has been applied to the [The WIde-field Nearby Galaxy-cluster Survey (WINGS)](https://www.ing.iac.es/PR/SH/SH2008/wings.html)
	
- [`GALMORPH` - Galaxy image processing and morphological modeling by Joseph Hyde](https://repository.upenn.edu/dissertations/AAI3381624/)
	- The archived code can be found [here](https://code.google.com/archive/p/galmorph/). It is based on Adaptive Simulated Annealing (ASA) algorithm. It is based on `C` and has been applied to nearby early-type galaxy in SDSS (e.g. see [Hyde & Bernardi 2009](https://academic.oup.com/mnras/article/394/4/1978/1202989))

- [`bdfit` - Bulge-Disk Decomposition code by Claire Lackner](https://github.com/clackner2007/bdfit_lite).
	- `IDL`-based code for simple bulge-disk decomposition of SDSS galaxies. Used in Lackner & Gunn, MNRAS 2012.

## Two-Dimensional Non-Parametric Image Modeling

-  [`Scarlet` - Source separation in hyperspectral imaging data by Constrained Matrix Factorization](https://github.com/pmelchior/scarlet)
	- `Scarlet` is the next generation image "deblender" designed for future surveys such as the LSST. `Scarlet` models each object with a Spectral Energy Distribution (SED) and a non-parametric morphology, or multiple such components per source. So it can serve as a way to "model" complex galaxy images. In fact, given its non-parametric nature, `Scarlet` is capable of modeling asymmetric and very complex morphological features. 
	- The publication: [`SCARLET`: Source separation in multi-band images by Constrained Matrix Factorization](https://arxiv.org/abs/1802.10157)
		- And also the publication for the optimization algorithm behind `Scarlet`: [Proximal Adam: Robust Adaptive Update Scheme for Constrained Optimization](https://ui.adsabs.harvard.edu/abs/2019arXiv191010094M/abstract).
		- Introduction of `Scarlet` can be found in [this presentation by Peter Melchoir](https://www.dropbox.com/s/nic5s488nd2oayp/scarlet_introduction_07102019.pdf?dl=0).
	- `Scarlet` has a well-maintained [document website](https://pmelchior.github.io/scarlet/index.html) with some tutorials.

### Multi-Gaussian expansion or Gaussian mixture models

- This category includes the codes trying to fit an image of a galaxy with a combination of 2-D Gaussian components.

- [`MgeFit` - The MGE-Fit-Sectors method by Michelle Cappellari](http://www-astro.physics.ox.ac.uk/~mxc/software/#mge)
	- `MgeFit` is a robust technique to perform Multi-Gaussian Expansion (MGE) fits to galaxy images based on the algorithm presented in [Emsellem et al. 1994](https://ui.adsabs.harvard.edu/abs/1994A%26A...285..723E/abstract) and [Cappellari 2002](https://ui.adsabs.harvard.edu/abs/2002MNRAS.333..400C/abstract).
	- `MgeFit` is available in [`Python`](https://pypi.org/project/mgefit/) and `IDL`.
	- `MgeFit` model can be used in dynamical modeling of galaxies using algorithm like the Jeans Anisotropic Modelling (JAM) method.

- [`pygme` - PYthon Gaussian ModElling by Eric Emsellem](https://github.com/emsellem/pygme).
	- Based on the algorithm developed by [Monnet et al. 1992](https://ui.adsabs.harvard.edu/abs/1992A%26A...253..366M/abstract) and [Emsellem et al. 1994](https://ui.adsabs.harvard.edu/abs/1994A%26A...285..723E/abstract).
	- A new version [`pygme2`](https://github.com/emsellem/pygme2) is also available, although documentation or tutorial is lacking.

- [`mgetools` - A collection of python functions to calculate various quantities and perform various tasks for Multi-Gaussian Expansions (MGEs) by Laura Watkins](A collection of python functions to calculate various quantities and perform various tasks for Multi-Gaussian Expansions (MGEs)).

- [`ngmix` - Gaussian mixtures and image processing implemented in python by Erin Sheldon](https://github.com/esheldon/ngmix)

## One-Dimensional Photometry

- A great introduction to the general principles of 1-D surface brightness analysis can be found in [Milvang-Jensen & Jorgensen 1999](https://ui.adsabs.harvard.edu/abs/1999BaltA...8..535M/abstract)

- `stsdas.analysis.isophote` in `IRAF`
	- The "OG" of 1-D surface brightness analysis tool based on the algorithm by [Jedrzejewski 1987](https://ui.adsabs.harvard.edu/abs/1987MNRAS.226..747J/abstract).
	- **`isophote` is on its way to become obsolete along with the whole `IRAF` environment**. However, the 1-D surface brightness method is still useful in many aspects of galaxy structure studies.
	- It was adopted into the `STSDAS` library for `IRAF`.
		- Some of the original document for `isophote` [can be found here](http://stsdas.stsci.edu/documents/SUG/UG_33.html). The whole [STSDAS User's Guide](https://www.ira.inaf.it/Computing/manuals/stsdas/UserGuide.ps) can be found in GhostScript format.
		- The main function to perform the fitting is `ellipse`. There is also a useful introduction of [`isophote` by Michael Bolte](http://www.ucolick.org/~bolte/AY257/ay257L4_15.pdf).
		- When compiled, the functionality of `ellipse` is kept in a binary executable file `x_isophote.e` and the user doesn't need an `IRAF` environment to use it. It does require a system that supports 32-bit applications. Example of such usage can be found in the [`kungpao` package](https://github.com/dr-guangtou/kungpaoi). The main function is `kungpao.isophote.galSBP`. Example notebook can be [found here](https://github.com/dr-guangtou/kungpao/blob/master/demo/galsbp_example.ipynb) (This package is still under construction, so please use with caution.)
		- The binary executable files for `ellipse` and a few other key `IRAF` functions can be [found here](https://github.com/dr-guangtou/kungpao/tree/master/kungpao/iraf) for both `MacOSX` and `Linux` systems, though there is no guarantee that it will work on any version of these OS. 
	- Both `IRAF` and the `STSDAS` package are no longer being maintained. For `IRAF`, please see the [`IRAF` community distribution](https://iraf-community.github.io/). The source code is available [on Github](https://github.com/iraf-community/iraf)
		- [`PyRAF` - command language for IRAF based on the Python scripting language](https://iraf-community.github.io/pyraf.html)
		- The reference code for the `STSDAS/TABLES` library can be [found on Github](https://github.com/spacetelescope/stsdas_stripped).
	- [`ellipsefits` - Simple `Python` code for reading, analyzing, and plotting ellipse fits to galaxy isophotes by Peter Erwin](https://github.com/perwin/ellipsefits)
	- [`ISOFIT` - Fit Complex Isophotes and Construct Realistic Galaxy Models by Bogdan Ciambur](https://github.com/BogdanCiambur/ISOFIT)
		- Based on the method presented in [Ciambur 2015](https://arxiv.org/pdf/1507.02691.pdf), `ISOFIT` expand the original `ellipse` code to include higher-order Fourier modes. Therefore it is capable of fitting more morphological details.

- [`photutils.isophote`](https://photutils.readthedocs.io/en/stable/isophote.html)
	- The original `ellipse` algorithm has been adopted in `Python` and into the `astropy`-affiliated `photutils` package.
	- Detailed documents and examples are available on the `photutils` website. 
	- **Cons**: This is a "direct translation" of the original `IRAF` code into pure `Python` without much optimization, the efficiency is [significantly lower](https://github.com/astropy/photutils/issues/802) than the `IRAF` version especially when allowing the isophotal shape to vary along the radius. And some features from the original `IRAF` version is still missing (e.g. [the "force photometry" mode through an input `ellipse` table](https://github.com/astropy/photutils/issues/1096))
	

### Codes with limited applications:

- [`Archangel` - Galaxy photometry system by James Schombert](http://abyss.uoregon.edu/~js/archangel/)
	- A `Unix`-based package for surface brightness analysis of galaxies, including functions to perform ellipse fitting and profile fitting. It is written in `FORTRAN` and `Python`.  It has a well-written [document](http://abyss.uoregon.edu/~js/archangel/archangel.pdf).

- [`XVista` - An astronomical image processing system by Jon Holtzman](http://astronomy.nmsu.edu/holtz/xvista/index.html)
	- It provides functions to do surface photometry for galaxies including a procedure called `PROFILE` to perform elliptical isophotal fitting. [Document](http://astronomy.nmsu.edu/holtz/xvista/help/man/index.html) is available on its website.

- [`GALPHOT` - Galaxy surface photometry program by Marijn Franx](https://gitlab.astro-wise.org/omegacen/galphot)
	- Written in `FORTRAN`, but can be used as `IRAF` scripts. Some description can be [found here](http://adsabs.harvard.edu/full/1993ESOC...47...27F)
	
## Generative Models based on Machine Learning Techniques 

- With the fast advancing of machine learning, a brand new way to simulate or model galaxy images is on the horizon. 

- [Deep Generative Models for Galaxy Image Simulations by Francois Lanusse](https://ui.adsabs.harvard.edu/abs/2020arXiv200803833L/abstract)
	- Also see [Enabling Dark Energy Science with Deep Generative Models of Galaxy Image](https://arxiv.org/pdf/1609.05796.pdf)
	- [`galaxy2galaxy` - Library of models, datasets, and utilities to build generative models for astronomical images](https://github.com/ml4astro/galaxy2galaxy)
	
- [Morpheus: A Deep Learning Framework For Pixel-Level Analysis of Astronomical Image Data](https://morpheus-project.github.io/morpheus/)
	- The code can be found on [Github](https://github.com/morpheus-project/morpheus).

- [`DeepLeGATo` - Deep learning for galaxy surface brightness profile fitting](https://arxiv.org/abs/1711.03108)
	- The code appears to be not available in public. But a detailed introduction by the author can be [found in this presentation](http://sf2a.eu/semaine-sf2a/2018/presentations/S14/Tuccillo-DeepLearning-BordeauxSF2S2018.pdf).