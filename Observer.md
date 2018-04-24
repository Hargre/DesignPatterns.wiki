# Observer

## Intent
Define a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.

## Applicability
Should be used when:
- An abstraction has two aspects, one dependent on the other. Encapsulating these aspects in separate objects lets you vary and reuse them independently.
- A change to an object requires changing others, and you don't know how many objects need to be changed.
- When an object should be able to notify other objects without making assumptions about who those objects are.

## Structure

![](uml/observer.png)

## Related Patterns