A _port_ is any point where Content flows into or out of a Process.

### Identifiers
1. ID + Graph
2. ID + Graph + Content (super id)

### Attributes

#### ID
Each port is given an identification value unique to its Graph.

This attribute is necessary since the uniqueness of Process and Graph Ports is established differently. So when we consider them all together we need a different way to consistently tell them apart from one another.

Example values are `P1`, `P2`, `P3`, ... numbered uniquely per Graph.

**Type:** Port ID in the format `P<n>`, based on Nominal