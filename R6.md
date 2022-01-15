## R6 / Generalization

[[Port]] _is a_ [[Graph Port]] _or_ [[Process Port]]

---

All Ports are the same in that they represent the flow of Content in an inward or outward direction. Furthermore, every Port is constrained to transmit specific Content.

### Formalization
    <subclass>.(Port, Graph, Content) -> Port.(ID, Graph, Content)

The super id is used so that Content defined for a Port is available when making a Connection.

