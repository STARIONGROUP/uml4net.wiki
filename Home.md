Formal OMG docs on UML can be found here https://www.omg.org/spec/UML/


* All UML classes are implemented as an Interface to allow multiple inheritance
  * the interfaces are placed in a namespace(folder) as specified in the UML metamodel
  * Derived properties are implemented as functions. The following xml docs are placed on derived properties: `<remarks> Derived Property.</remarks>`
  * Subsetted properties get the following xml docs: `<remarks> Subsets <see cref="InterfaceName.PropertyName"/>.</remarks>`

* Composite Aggregation is captured with the **OwnerList<Element>** helper class
  * used also for references that are modelled with an upper-bound of 1

* In the **Uml.Implementation** namespace the classes are defined
  * Only the concrete Types from UML metamodel are implemented as concrete classes (abstract classes are explicitly implemented)
  * The **Element** type, the abstract super-type in Uml from which all classes derived is implemented as abstract class. All implementation classes derive from this abstract class
  * Each concrete implements the Interface with the same name.
  * _A concrete class that derives from a concrete class uses the class from the implementation namespace to derive from as well as the interface with the same name_ TBD