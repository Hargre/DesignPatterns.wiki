# Mediator

## Intent
Define an object that encapsulates how a set of objects interact. Keep objects from referring to each other explicitly.

## Applicability
Should be used when:
- A set of objects communicate in well-defined but complex ways.
- Reusing an object is difficult because it refers to and communicates with many other objects.
- A behaviour that's distributed between several classes should be customizable without a lot of subclassing.

## Participants
- **Mediator**
  - Defines an interface for communicating with Colleague objects.
- **ConcreteMediator**
  - Implements cooperative behaviour by coordinating Colleague objects.
  - Knows and maintains its Colleagues.
- **Colleague classes**
  - Each Colleague class knows its Mediator object.
  - Each colleague communicates with its mediator whenever it would have otherwise communicated with another colleague.

## Related Patterns