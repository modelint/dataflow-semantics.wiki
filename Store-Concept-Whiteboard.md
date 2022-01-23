_mint.dataflow.tn.3 / Leon Starr / Version 0.2.0_

Initially it seemed like we could do away with the DFD store symbol (and semantic) entirely by simply hiding the concept inside the Process definitions.

For example, in Shlaer-Mellor metamodel activities, stores are not needed to illustrate transient variables since the flows themselves represent those variables.

Also an `Update` action could accept a table of attribute value pairs to and the name of a class to update without explicitly showing any flow into the target class. But it probably is a good idea to show the updated class as a DFD store with an arrow from the action just to make it clear that the underlying class model is, in fact, being manipulated.

And, of course, other potential applications may have good uses for DFD Stores.

So let's ponder how to integrate a Store class into our existing dataflow-semantics domain with some initial whiteboards.

First let's sketch some example usages using the Shlaer-Mellor action metamodel client.

[[images/whiteboards/store-concept-10.png]]

Then we ask ourselves what rules and constraints apply to Stores. For example, we won't allow a flow from one Store to another without an intermediate Process.

[[images/whiteboards/store-concept-20.png]]

Finally, we sketch out a candidate class diagram update that appears to satisfy these constraints without mucking our existing model too much.

[[images/whiteboards/store-concept-30.png]]

#### Update Jan 17, 2022

Realized that the constraints are finer grained as the updated model still doesn't quite capture the rules and allows some illegal cases. Here, then is the definitive set of legal connections.

[[images/whiteboards/store-concept-40.png]]

