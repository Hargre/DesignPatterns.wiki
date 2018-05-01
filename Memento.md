# Memento

## Intent
Without violating encapsulation, capture and externalize an object's internal state so that the object can be restored to this state later.

## Applicability
Used when:
- A snapshot of (some part of) an object's state must be saved so that it can be restored to that state later, and
- A direct interface to obtaining the state would expose implementation details and break encapsulation.

## Participants
- **Memento**
  - Stores internal state of the Originator, as much as needed.
  - Protects against access by objects other than the originator.
- **Originator**
  - Creates a memento containing a snapshot of its current internal state.
  - Uses the memento to restore its internal state.
- **Caretaker**
  - Is responsible for the memento's safekeeping.
  - Never operates on or examines the contents of a memento.

## Related Patterns