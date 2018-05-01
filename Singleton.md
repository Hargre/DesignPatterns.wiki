# Singleton

## Intent
Ensure a class only has one instance, and provide a global point of access to it.

## Applicability
Should be used when:
- There must be exactly one instance of a class, and it must be accessible from a well-known access point.
- The sole instance should be extensible by subclassing, and clients should be able to use an extended instance without modifying their code.

## Participants
- **Singleton**
  - Defines an Instance operation that lets clients acess its unique instance. Instance is a class operation (static).
  - May be responsible for creating its own unique instance.

## Related Patterns
- [Abstract Factory](AbstractFactory.md), [Builder](Builder.md), [Prototype](Prototype.md).