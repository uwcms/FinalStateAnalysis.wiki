Ntuple Tools
============

TODO: improve this.

The final state analysis package is built around the [[PATFinalState Data Format]].
This abstract object corresponds to a "final state candidate," like 
μ+τ, and encapsulates all of the interesting information needed by
the analyst.   The advantage of the single object is that is both
lightweight and that it holds references to all of the interesting information
in the event.  You can compose complex observables using only a single
object, enabling many tasks to use the string cut parser.  This allows new cuts
to be implemented quickly, and without writing any C++ code.
