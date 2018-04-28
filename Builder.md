# Builder

## Intent
Separate the construction of a complex object from its representation so that the same construction process can create different representations.

## Applicability
Should be used when:
- The algorithm for creating a complex object should be independent of the parts that make up the object and how they're assembled.
- The construction process must allow different representations for the object that's constructed.

## Structure

## Related Patterns
- [Abstract Factory](AbstractFactory.md) also constructs complex objects, but its emphasis is on families of product objects, and it returns the product immediately.
- A [Composite](Composite.md) is often what the Builder returns.