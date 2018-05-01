# Factory Method

## Intent
Define an interface for creating a object, but let subclasses decide which class to instantiate. Defers instantiation to subclasses.

## Applicability
Should be used when:
- A class can't anticipate the class of objects it must create.
- A class wants its subclasses to specify the objects it creates.
- Classes delegate responsibility to one of several helper subclasses, and you want to localize the knowledge of which helper subclass is te delegate.

## Participants
- **Product** 
  - Defines the interface of objects the factory method creates.
- **ConcreteProduct**
  - Implements the Product interface.
- **Creator**
  - Declares the factory method, which returns an object of type Product. Creator may also define a default implementation of the factory method that returns a default ConcreteProduct object.
  - May call the factory method to create a Product object.
- **ConcreteCreator**
  - Overrides the factory method to return an instance of a ConcreteProduct.

## Related Patterns
- [Abstract Factory](AbstractFactory.md) is often implemented with factory methods. 
- Factory methods are usually called within [Template Methods](TemplateMethod.md). 
- [Prototypes](Prototype.md) don't require subclassing Creator. However, they often require an Init operation on the Product class. Creator uses Init to initialize the object. Factory method doesn't require such.