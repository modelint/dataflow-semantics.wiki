Input or output is indicated on a Process by a _process port_.

When we stamp out a Process on a Graph, a Process Port must be created for each Process Interface in the associated Process Specification.

Content flows either in or out of a Process Port, but never both ways.

### Identifiers
1. Name + Process + Graph
2. Port + Graph
3. Port + Graph + Content (super id)

### Attributes

#### Name
Each port is named uniquely local to the Process Port. The name should suggest the meaning or purpose of the conveyed Content.

For example, the `found instances` Process Interface on a `instance filter` Process Specification may correspond to an instance of Process Port named `selected duty station` on a Process named `lookup duty station`.

**Type:** Port Name, based on String