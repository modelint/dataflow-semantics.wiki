Here we have a recipe for creating a particular kind of data flow Graph.

Graph Specifications can be preconfigured (populated) for any potential client of our domain.

Our specification allows the construction of Graphs with certain kinds of processes (Process Specifications) that may be included.

The specification defines an external interface that applies to any Graphs created from the same specification.

The Shlaer-Mellor metamodel, for example, may define a `Derived Attribute Formula` as a Graph Specification. A restricted set of metamodel actions will be permitted in this kind of Graph. The `Signal Action`, for example, would not be available while a `Navigate Action` would.

### Identifiers
1. Name

### Attributes

#### Name
A name that describes the purpose or usage of a given kind of Graph.

**Type:** Spec Name, based on String
