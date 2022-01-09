_mint.dataflow.tn.1 / Leon Starr / Version 0.1.0_

Here are some initial sketches that illustrate the concept of data flow semantics as a distinct domain used in conjunction with the Shlaer-Mellor metamodel. Will clean these up as I proceed so please excuse the atrocious handwriting.

Here is an initial sketch of the class model. A Process Specification is defined with a number of Port Specifications. These specifications can be used to stamp out Processes on a Graph (flow graph). Flows of the appropriate type must then be connected to the various Ports which may or may not be optional.

Since we want to eliminate the possibility of a Flow or Process all by itself, we model a relationship from Output Port to Input Port. It is one to many since an output can flow to multiple inputs. A constraint will be needed to prevent output to input on the same process (cycle on process).

Note that a Graph must have at least one Process and that a Process must have at least one Port (either input or output).

[[images/whiteboards/dfd-concept-10.png]]

And here's the second page:



[[images/whiteboards/dfd-concept-20.png]]