# Flyweight

## Intent
Use sharing to support large numbers of fine-grained objects efficiently.

## Applicability
Should be used when all of the following are true:
- An application uses a large number of objects.
- Storage costs are high because of the sheer quantity of objects.
- Most object state can be made extrinsic.
- Many groups of objects may be replaced by relatively few shared objects once extrinsic state is removed.
- The application doesn't depend on object identity. Since flyweight objects may be shared, identity tests will return true for conceptually distinct objects.

## Participants
- **Flyweight**
  - Declares an interface through which flyweights can receive and act on extrinsic state.
- **ConcreteFlyweight**
  - Implements the Flyweight interface and adds storage for intrinsic state, if any. It must be sharable. Any state it stores must be independent of the ConcreteFlyweight object's context.
- **UnsharedConcreteFlyweight**
  - Not all Flyweight subclasses need to be shared.
- **FlyweightFactory**
  - Creates and manages flyweight objects.
  - Ensures that flyweights are shared properly.
- **Client**
  - Maintains a reference to flyweight(s).
  - Computes or stores the extrinsic state of flyweight(s).

## Related Patterns
- Flyweight is often combined with [Composite](Composite.md).
- It's often best to implement [State](State.md) and [Strategy](Strategy.md) objects as flyweights.