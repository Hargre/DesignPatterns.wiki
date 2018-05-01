# Command

## Intent
Encapsulate a request as an object, thereby letting you parametrize clients with different requests, queue or log requests, and support undoable operations.

## Applicability
Should be used when you want to:
- Parametrize objects by an action to perform.
- Specify, queue and execute requests at different times.
- Support undo.
- Support logging changes so that they can be reapplied in case of a crash.
- Structure a system around high-level operations build on primitives operations.

## Participants
- **Command**
  - Declares an interface for executing an operation.
- **ConcreteCommand**
  - Defines a binding between a Receiver object and an action.
  - Implements Execute by invoking the corresponding operation(s) on Receiver.
- **Client**
  - Creates a ConcreteCommand object and sets its receiver.
- **Invoker**
  - Asks the command to carry out the request.
- **Receiver**
  - Knows how to perform the operations associated with carrying out a request. Any class may serve as a Receiver.

## Related Patterns