# Visitor

## Intent
Represent an operation to be performed on the elements of an object structure. Visitor lets you define a new operation without changing the classes of the elements on which it operates.

## Applicability
- An object structure contains many classes of objects with differing interfaces, and you want to perform operations in those objects that depend on their concrete classes.
- Many distinct and unrelated operations need to be performed on objects in a object structure and you want to avoid polluting their classes with these operations.
- The classes defining the object structure rarely change, but you often want to define new operations over the structure.

## Participants
- **Visitor**
  - Declares a visit operation for each class of ConcreteElement in the object structure. The operation's name and signature identifies the class that sends the Visit request to the visitor.
- **ConcreteVisitor**
  - Implements each operation declared by Visitor. Provides the context for the algorithm and stores its local state.
- **Element**
  - Defines an Accept operation that takes a visitor as argument.
- **ConcreteElement**
  - Implements an Accept operation that takes a visitor as argument.
- **ObjectStructure**
  - Can enumerate its elements.
  - May provide a high-level interface to allow the visitor to visit its elements.
  - May either be a composite or a collection such as a list or set.

## Related Patterns