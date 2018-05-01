# State

## Intent
Allow an object to alter its behaviour when its internal change. The object will appear to change its class.

## Applicability
- An object's behaviour depends on its state and it must change its behaviour at run-time depending on that state.
- Operations have large, multipart conditional statements that depend on the object's state.

## Participants
- **Context**
  - Defines the interface of interest to clients.
  - Maintains an instance of a ConcreteState subclass that defines the current state.
- **State**
  - Defines an interface for encapsulating the behavior associated with a particular state of the Context.
- **ConcreteState subclasses**
  - Each subclass implements a behavior associated with a state of the Context.

## Related Patterns