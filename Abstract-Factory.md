# Abstract Factory

## Intent
Provide an interface for creating families of related or dependent objects without specifying their concrete classes.

## Applicability
Should be used when:
- A system should be independent of how its products are created, composed and represented.
- A system should be configured with one of multiple families of objects.
- A family of related product objects is designed to be used together, and you need to enforce this constraint.
- You want to provide a class library of products, and you want to reveal just their interfaces, not their implementations.

## Participants
- **AbstractFactory**
  - Declares an interface for operations that create abstract product objects.
- **ConcreteFactory**
  - Implements the operations to create concrete product objects.
- **AbstractProduct**
  - Declares an interface for a type of product object.
- **ConcreteProduct**
  - Defines a product object to be created by the corresponding concrete factory.
  - Implements the AbstractProduct interface.
- **Client**
  - Uses only interfaces declared by AbstractFactory and AbstractProduct classes.

## Related Patterns
- AbstractFactory classes are often implemented with [Factory Methods](FactoryMethod.md), but can also be implemented with [Prototype](Prototype.md).
- A concrete factory is often a [Singleton](Singleton.md).