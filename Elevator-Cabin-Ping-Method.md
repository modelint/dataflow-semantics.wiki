To help validate the data flow semantics models as well as the [Shlaer-Mellor Metamodel](https://github.com/modelint/shlaer-mellor-metamodel/wiki), we diagram out some action language taken from the [Elevator 3 Case Study](https://github.com/modelint/elevator).

To follow this example, you will need to take a look at the [Elevator Class Diagram](https://github.com/modelint/elevator/blob/main/elevator-management/class-diagram/ev-cd.pdf) and the [Cabin.Ping method action language](https://github.com/modelint/elevator/blob/main/elevator-management/class-methods/cabin/ping.scrall).

The ping method scans for requested floor destinations either above the Cabin's current floor or below it. A direction of up or down is supplied as an input parameter to the method.