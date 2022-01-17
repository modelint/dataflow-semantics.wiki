Certain units of Content persists before, during and after execution of a Graph. Each such unit is represented by a DFD data store which we will simply refer to as a _store_.

In the Shlaer-Mellor metamodel application, each Store will represent a modeled class.

### Identifiers
1. ID + Graph
2. Name + Graph
3. ID + Graph + Content (super identifier)

### Attributes

#### ID
A unique value in the format S<n> where n is a Nominal value, thus S1, S2, S3 ...

This value makes it easier to defined the Source.ID type which forms the union of Process and Store IDs.

**Type:** Store ID, based on the Nominal type

#### Name
A name that describes the Store. In the Shlaer-Mellor metamodel application, this will always be a class name.

**Type:** Store Name, based on String