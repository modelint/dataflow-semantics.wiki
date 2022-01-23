_mint.dataflow.tn.4 / Leon Starr / Version 0.2.0_

Realized that it's just not possible to nail all the connection and content constraints without considering each type of connection independently.  Here are the whiteboards I used to work all this out:

First I wanted to ensure that I was considering every possible connection on the data flow diagram. Key: EI/EO are external I/O to the graph represented by DFD rectangles. PI/PO are the input and output ports on Processes and S refers to the Store symbol (representing a Shlaer-Mellor class, for example)  This led to the identification of only five connection types each with its own possible rules for connecting and ensuring common content.

[[images/whiteboards/store-concept-50.png]]

SO then I attempted a quick model sketch to capture all five.  I needed a sixth relationship to nail the constraint on the commonality of Store, External Input and Process Output all being possible input to a Process simultaneously ensuring that at least one of these feeds each Process Input Port.

[[images/whiteboards/store-concept-60.png]]

Now that I knew I had a plausible model, I filled it out again checking to see which of the connections require common content and which ones don't.  Since the data in a store can be accessed as a variety of subsets (choice of attributes) the content constraint is not enforced for the (3) and (5) store read write accesses. And (6) constrains the 'every Process Input Port requires an input rule' which does not need to enforce content commonality since that's taken care of on (1), (2) and (4)

[[images/whiteboards/store-concept-70.png]]