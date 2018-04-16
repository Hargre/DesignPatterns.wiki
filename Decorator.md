# Decorator

## Intent
Attach aditional responsibilities to an object dinamically. An alternative to subclassing for extending functionality.

## Applicability
Should be used when:
- Adding responsibilities to individual objects dinamically and without affecting other objects.
- Adding responsibilities that can be withdrawn.
- Extending by subclassing is impractical, e.g., there is a large number of independent extensions that would produce a very large number of combinations, or when a class definition is hidden or unavailable for subclassing.

## Structure
![](uml/decorator.png)

## Implementation Notes
- It's not always necessary to have an abstract Decorator class, if you need to add only one responsibility.
- The Component class should be lightweight, that is, it should focus on defining an interface and defer the definition of data to its subclasses.

## Related Patterns
- [Adapter](Adapter.md) - A decorator differs from an adapter in that it only changes an object's responsibilites, not its interface. An adapter changes the whole interface of an object.

- [Composite](Composite.md) - A decorator can be viewed as a composite with only one component. However, it is intended for adding responsibilites, not object aggregation.

- [Strategy](Strategy.md) - Both are alternatives for changing an object, but a Decorator is better suited for external changes, while a Strategy may change the internals of an object.