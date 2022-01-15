Let's say that we have two Processes named A and B. A does not flow any Content directly to B, but we still need for B to wait until A has finished executing before it starts up. Perhaps A is manipulating some external resource that B requires and B needs to wait until that external resources until A has left it in the proper state. So rather than a Content dependency we have what you could call a control or an explicit sequencing dependency between the two Processes.

This sort of thing is depicted on a DFD as a dashed arrow from one Process to one or more other Processes.

### Identifiers
1. From process + To Process + Graph

### Attributes

No non-referential attributes
