Installation
============

Current CMSSW versions: **4_2_8** or **5_2_5**.  
The installation instructions are the same for both.  
NB CMSSW_5_2_4 is not supported.

Steps:

Get a supported CMSSW release area::

```bash
  scram pro -n MyWorkingAreaName CMSSW CMSSW_VERSION
```

Checkout the FinalStateAnalysis repository::

```bash
  cd MyWorkingAreaName/src
  git clone https://ekfriis@github.com/ekfriis/FinalStateAnalysis.git
```


Checkout the needed CMSSW tags:

```bash
  cd FinalStateAnalysis/recipe/
  # You need to have CVS access
  kinit me@CERN.CH
  # Make sure your CMSSW environment is set up
  cmsenv
  # Checkout needed packages and apply patches
  ./recipe.sh
```


For python plotting enhancements, install the custom python virtualenv and extra
packages (note this is *not* necessary for PAT tuple production)::

```bash
  ./install_python.sh
```

You can check the packages installed in the new python virtualenv
by setting up the environment::

```bash
  source environment.sh
```


and using the "yolk" python tool to query the installed packages::

```bash
  yolk -l
```
