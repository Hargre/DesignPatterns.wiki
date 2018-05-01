# Facade

## Intent
Provide a unified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsysytem easier to use.

## Applicability
Should be used when:
- You want to provide a simple interface to a complex subsystem.
- There are many dependencies between clients and the implementation classes of an abstraction.
- You want to layer your subsystems. Use a facade to define an entry point to each subsystem level.

## Participants
- **Facade**
  - Knows which subsystem classes are responsible for a request.
  - Delegates client requests to appropriate subsystem objects.
- **Subsystem classes*
  - Implement subsystem functionality.
  - Handle work assigned by the Facade object.
  - Have no knowledge of the facade.

## Related Patterns
[Abstract Factory](AbstractFactory.md) can be used with Facade to provide an interface for creating subsytem objects in a subsystem-independent way. It can also be used as an alternative to Facade to hide platform-specific classes.
[Mediator](Mediator.md) is similar to Facade in that it abstracts functionality of existing classes. Its purpose, however, is to abstract communication between colleague objects, centralizing functionality that doesn't belong in any of them. In contrast, a facade merely abstracts the interface to subsystem objects to make them easier to use.
