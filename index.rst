
==================================
The Final State Analysis Framework
==================================

Philosophy
----------

FinalStateAnalysis is a set of packages to do CMSSW data analyses.  There are
four main steps in the workflow:

1. Conversion of AOD data into PAT tuples
2. Generation of flat ROOT ntuples (trees) from the PAT tuples
3. Generation of ROOT files with histograms from ntuples
4. Final plots from histograms

The final state analysis package is built around the data format PATFinalState.
This abstract which encapsulates all of the interesting information needed by
the analyst.   Another way of imagining the PATFinalState is that it represents
a single row in an ntuple.  The advantage of the single object is that is both
lightweight and that it holds references to all of the interesting information
in the event.  Thus you can compose complex observables using only a single
object, enabling many tasks to use the string cut parser.  This allows new cuts
to be implemented quickly, and without writing any C++ code.

Contents
========

.. toctree::
   :maxdepth: 1

   intro
   readme
   install
   troubleshooting
   pat_tuple
   pat_tuple_generation
   pat_tuple_list
   tools
   edmplugins
   version_control

