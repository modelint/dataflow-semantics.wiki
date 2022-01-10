An input or output on either a Process or a Graph.

### Identifiers
1. Name + Level + Spec

### Attributes

#### Name
A descriptive name that describes the purpose of the Interface.

**Type:** Interface Name, based on String

#### Level
Whether this is a Graph or Process level Interface.

**Type:** `[ process | graph ]`

#### Spec
Either a Graph or Process Specification name (depending on the value of Level)

**Type:** Spec Name, based on String

#### Direction
Which way the Content flows, into or out of the Process or Graph.

**Type:** `[ input | output ]`