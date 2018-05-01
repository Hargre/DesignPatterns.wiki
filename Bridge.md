# Bridge

## Intent
Decouple an abstraction from its implementation so that the two can vary independently.

## Applicability
Should be used when:
- You want to avoid a permanent binding between an abstraction and its implementation.
- Both abstractions and their implementations should be extensible by subclassing.
- Changes in the implementation of an abstraction should have no impact on clients.
- You want to share an implementation among multiple objects, and this fact should be hidden from the client.

## Participants
- **Abstraction**
  - Defines the abstraction's interface.
  - Maintains a reference to an object of type Implementor.
- **RefinedAbstraction**
  - Extends the interface defined by Abstraction.
- **Implementor**
  - Defines the interface for implementation classes. This interface doesn't need to correspond to Abstraction's interface.
- **ConcreteImplementor**
  - Implements the Implementor interface and defines its concrete implementation.

## Related Patterns
- An [Abstract Factory](AbstractFactory.md) can create and configure a particular Bridge.
- The [Adapter](Adapter.md) is geared toward making unrelated classes work together. It is usually applied to systems after they're designed. Bridge, on the other hand, is used up-front in the design.