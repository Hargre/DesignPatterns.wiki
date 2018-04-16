# Composite

## Intent
Compose objects into tree structures to represent part-whole hierarchies. Composite lets clients treat individual objects and compositions of objects uniformly.

## Applicability
Should be used when:
- You want to represent part-whole hierarchies of objects.
- You want clients to be able to ignore the difference between compositions of objects and individual objects.

## Structure

![](uml/composite.png)

## Related Patterns
- If implemented such that an object has a reference to its parent, this link can be used for a [Chain Of Responsibility.](ChainOfResponsibility.md)

- Often used together with [Decorator.](Decorator.md)

- [Flyweight](Flyweight.md) allows component sharing, but without referencing their parents.

- [Iterator](Iterator.md) can be used to traverse components.

- [Visitor](Visitor.md) localizes operations and behavior that would otherwise be distributed across Composite and Leaf classes.