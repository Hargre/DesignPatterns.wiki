# Iterator

## Intent
Provide a way to access the elements of an aggregate object in sequence without exposing its underlying representation.

## Applicability
Used to:
- Access an aggregate object's contents without exposing its internal representation.
- Support multiple traversals of aggregate objects.
- Provide a uniform interface for traversing different aggregate structures.

## Participants
- **Iterator**
  - Defines an interface for accessing and traversing elements.
- **ConcreteIterator**
  - Implements Iterator.
  - Keeps track of the current position in the traversal of the aggregate.
- **Aggregate**
  - Defines an interface for creating an Iterator.
- **ConcreteAggregate**
  - Implements the Iterator creation interface to return an instance of the proper ConcreteIterator.

## Related Patterns