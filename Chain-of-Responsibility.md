# Chain of Responsibility

## Intent
Avoid coupling the sender of a request to its receiver by giving more than one object a chance do handle the request. Chain the receiving objects and pass the request along the chain until an object handles it.

## Applicability
Should be used when:
- More than one object may handle a request, and the handler isn't known a priori. 
- You want to issue a request to one of several objects without specifying the receiver explicitly.
- The set of objects that can handle a request should be specified dynamically.

## Participants
- **Handler**
  - Defines an interface for handling requests.
  - Implements the successor link (optional)
- **ConcreteHandler**
  - Handles requests it is responsible for.
  - Can access its successor.
  - If the ConcreteHandler can handle the request, it does so. Otherwise it forwards the request to its successor.
- **Client**
  - Initiates the request to a ConcreteHandler object on the chain.

## Related Patterns
- Often applied together with [Composite](Composite.md).