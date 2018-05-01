# Adapter

## Intent
Convert the interface of a class into another interface clients expect. Adapter lets classes work together that couldn't otherwise because of incompatible interfaces.

## Applicability
Should be used when:
- You want to use an existing class, and its interface does not match the one you need.
- You want to create a reusable class that cooperates with unrelated or unforeseen classes.
- (Object adapter only) you need to use several existing subclasses, but it's impractical to adapt their interfaces by subclassing every one. An object adapter can adpat the interface of its parent class.

## Participants
- **Target**
  - Defines the domain-specific interface that Client uses.
- **Client**
  - Collaborates with objects conforming to the Target interface.
- **Adaptee**
  - Defines an existing interface that needs adapting.
- **Adapter**
  - Adapts the interface of Adaptee to the Target interface.

## Related Patterns
- [Bridge](Bridge.md) has a similar structure to an object adapter, but a different intent: it is meant to separate an interface from its implementation so that they can be varied easily and independently.
- [Decorator](Decorator.md) enhances another object without changing its interface, being more transparent to the application than an adapter is. As a consequence, Decorator supports recursive composition.
- [Proxy](Proxy.md) defines a representative or surrogate for another object and does not change its interface.