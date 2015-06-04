==================================
The Final State Analysis Framework
==================================

Philosophy
----------

Final State Analysis (FSA) is the software package used by the University of Wisconsin CMS group (and friends) for creating [ntuples](What is an Ntuple) from official CMS AOD or miniAOD EDM files. The ntuples created by FSA are [*flat*](What is a flat Ntuple?) and follow a predictable naming and organizational format for ease of use in analysis code. 

Workflow
------------

1. Starting with MiniAOD

2. Starting with AOD

  1. [[The PAT Tuple]] is a central processing of AOD data into PAT tuples (7 and 8 TeV analyses only)
  2. The PAT Tuple is slimmed into flat ROOT ntuples using the [[Ntuple Tools]]
   package.
  3. ROOT files with histograms are made from the ntuples using the [[Plot Tools]]
   package. (Typically, users create there own plotting scripts. This package is not maintained.)
  4. Final plots are made from the histograms

3. Additional Tools

Installation
------------

See the main [README](https://github.com/uwcms/FinalStateAnalysis/blob/master/README.md "Title") for installation instructions.

Troubleshooting
---------------

If you have troubles, please consult the [[FAQ]] first. File an 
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