# Prototype

## Intent
Specify the kinds of objects to create using a prototypical instance, and create new objects by copying this prototype.

## Applicability
Should be used when:
- A system should be independent of how its products are created, composed, and represented, *and*
- The classes to instantiate are specified at run-time, for example, by dynamic loading, *or*
- You want to avoid building a class hierarchy of factories that parallels the class hierarchy of products, *or*
- Instances of a class can have one of only a few different combinations of state. 

## Participants
- **Prototype**
  - Declares an interface for cloning itself.
- **ConcretePrototype**
  - Implements an operation for cloning itself.
- **Client**
  - Creates a new object by asking a prototype to clone itself.

## Related Patterns
- Prototype and [Abstract Factory](AbstractFactory.md) are competing patterns in some ways, but can also be used together. An abstract factory might store a set of prototypes from which to clone and return products.
- Designs that make heavy use of the [Composite](Composite.md) and [Decorator](Decorator.md) often can benefit from Prototype as well.