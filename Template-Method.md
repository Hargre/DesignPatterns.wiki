# Template Method 

## Intent
Define the skeleton of an algorithm in an operation, deferring some steps to subclasses.

## Applicability
Should be used to:
- Implement invariant parts of an algorithm once and leave it up to subclasses to implement the behaviour that can vary.
- When common behaviour among subclasses should be factored and localized in a common class to avoid duplication.
- Control subclasses extensions.

## Participants
- **AbstractClass*
  - Defines abstract primitive operations that concrete subclasses define to implement steps of an algorithm.
  - Implements a template method defining the skeleton of an algorithm.
- **ConcreteClass*
  - Implements the primitive operations to carry out subclass specific steps of the algorithm.

## Related Patterns