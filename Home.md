==================================
The Final State Analysis Framework
==================================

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

See the main [README](https://github.com/uwcms/FinalStateAnalysis/blob/master/README.md "Title") for installation instructions.

Troubleshooting
---------------

If you have troubles, please consult the [[FAQ]] first.  Talk to Evan or file an 
issue on Github if you still can't figure it out.

More Information
----------------

- [[Using Git]]
- [[Developing in FSA]]
- [[The PAT Tuple]]
- [[PAT Tuple Publications]]
- [[Ntuple Tools]]
- [[Plot Tools]]
- [[Package Description]] for each subpackage
- List of provided [[EDM Plugins]]
- List of provided [[Helper Scripts]]