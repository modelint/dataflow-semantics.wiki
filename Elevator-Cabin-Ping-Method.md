_mint.dataflow.tn.5 / Leon Starr / Version 0.1.0_

To help validate the data flow semantics models as well as the [Shlaer-Mellor Metamodel](https://github.com/modelint/shlaer-mellor-metamodel/wiki), we diagram out some action language taken from the [Elevator 3 Case Study](https://github.com/modelint/elevator).

To follow this example, you will need to take a look at the [Elevator Class Diagram](https://github.com/modelint/elevator/blob/main/elevator-management/class-diagram/ev-cd.pdf) and the [Cabin.Ping method action language](https://github.com/modelint/elevator/blob/main/elevator-management/class-methods/cabin/ping.scrall).

#### Overview of the ping method

The ping method scans for requested floor destinations either above the [Cabin's](https://github.com/modelint/elevator/wiki/Cabin) current floor or below it. A direction of up or down is supplied as an input parameter to the method. Think of a submarine sonar ping that returns targets. That's why it's called 'ping'. But in this case we are pinging for requested stops and floors.

In the elevator application, a _stop request_ represents a numbered button push from inside the cabin. A passenger may request to stop at one or more floors from inside the cabin.

A _floor service_ is requested from outside the cabin by a passenger waiting at some floor wanting to go in a particular direction.

Look at the class diagram and you will see that stop requests for a given cabin correspond to the set of [Accessible Shaft Level](https://github.com/modelint/elevator/wiki/Accessible-Shaft-Level) instances with a `Stop requested` attribute set to `true`.

The goal of the ping method is to scan in the requested direction and choose the closest stop call or floor service in the SAME direction. If, for example, the requested direction is `up`, we want the nearest requested destination at or above the Cabin's current floor where either a stop is requested or there is an active up floor service request or both.

#### An example

Here we imagine a single [Shaft](https://github.com/modelint/elevator/wiki/Shaft) providing service to some [Bank](https://github.com/modelint/elevator/wiki/Bank) with 10 [Shaft Levels](https://github.com/modelint/elevator/wiki/Shaft-Level).

Each [Floor](https://github.com/modelint/elevator/wiki/Floor) has a name and a vertical height. The circle cross symbol indicates a stop request and the circled black arrow indicates a pending [Floor Service](https://github.com/modelint/elevator/wiki/Floor-Service).

Given that we will invoke the Ping method on the instance of Cabin in Shaft `S1`, Ping should return `Shaft Level [Shaft: S1, Floor:7]` as the nearest requested destination above the Cabin's current location at Floor `4`.

[[images/tn5-10.png]]

Before diving into the data flow diagram, it might be good time to scan the [action language](https://github.com/modelint/elevator/blob/main/elevator-management/class-methods/cabin/ping.scrall).

### The DFD

We now attempt to construct the data flow diagram represented by this action language.

To make sense of the peculiar notation (weird little forks and odd arrows on data flows and such), please [consult this note](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Data-Flow-Semantics-Tech-Note) in the Shlaer Mellor action metamodel.

Also, that process titled `Define criteria` that you see scattered about takes the input shown on the DFD and provides that to a predicate building domain (not modeled) which makes it possible to define complex predicates using the metamodel value (thin arrows) and scalar value (solid arrows) input which is then mapped back to the client domain, Shlaer-Mellor metamodel, in this case.

[[images/tn5-20.png]]

