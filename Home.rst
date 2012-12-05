==================================
The Final State Analysis Framework
==================================

.. contents :: :backlinks: none

Philosophy
----------

FinalStateAnalysis is a set of packages to do CMSSW data analyses.  There are
four main steps in the workflow:

1. [[The PAT Tuple]] is a central processing of AOD data into PAT tuples
2. The PAT Tuple is slimmed into flat ROOT ntuples using the [[Ntuple Tools]]
   package.
3. ROOT files with histograms are made from the ntuples using the [[Plot Tools]]
   package.
4. Final plots are made from the histograms

A number of useful helper tools are also provided in other packages.

Installation
------------

Current CMSSW versions: ``4_2_8`` or ``5_3_3``.  
The installation instructions are the same for both.  

Get a supported CMSSW release area::

```bash
  scram pro -n MyWorkingAreaName CMSSW CMSSW_VERSION
```

Checkout the FinalStateAnalysis repository::

```bash
  cd MyWorkingAreaName/src
  git clone https://github.com/uwcms/FinalStateAnalysis.git
```

This will checkout the lastest and greatest version of the code.  You might also want the HCP2012 compatible branch, if so you should additionally run:
```bash
cd FinalStateAnalysis
git checkout hcp2012
```
and then proceed as normal.

Checkout the needed CMSSW tags:

```bash
  cd FinalStateAnalysis/recipe/
  # You need to have CVS access
  kinit me@CERN.CH
  # Make sure your CMSSW environment is set up
  cmsenv
  # Checkout needed packages and apply patches
  # This enables all options.  You can turn off things you don't need.
  # NB that in the hcp2012 changes the options won't do anything.
  PATPROD=1 LUMI=1 LIMITS=1 ./recipe.sh
  # Compile
  cd ../../
  scram b -j 8
```

You must always set up the environment::

```bash
  source FinalStateAnalysis/environment.sh
```

For python plotting enhancements, install the custom python virtualenv and extra
packages (note this is *not* necessary for PAT tuple production)::

```bash
  ./install_python.sh
  yolk -l # List installed packages
```

Troubleshooting
---------------

If you have troubles, please consult the [[FAQ]] first.  Talk to Evan or file an 
issue on Github if you still can't figure it out.

More Information
----------------

- [[Using Git]]
- [[The PAT Tuple]]
- [[PAT Tuple Publications]]
- [[Ntuple Tools]]
- [[Plot Tools]]
- [[Package Description]] for each subpackage
- List of provided [[EDM Plugins]]
- List of provided [[Helper Scripts]]
