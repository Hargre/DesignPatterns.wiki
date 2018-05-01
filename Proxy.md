# Proxy

## Intent
Provide a surrogate or placeholder for another object to control access to it.

## Applicability
Several common situations in which the Proxy pattern is applicable:
- A remote proxy provides a local representative for an object in a different address space.
- A virtual proxy creates expensive objects on demand.
- A protection proxy controls access to the original object. 
- A smart reference is a replacement for a bare pointer that performs additional actions when an object is accessed.

## Participants
- **Proxy**
  - Maintains a reference that lets the proxy access the real subject. Proxy may refer to a Subject if the RealSubject and Subject interfaces are the same.
  - Provides an interface identical to Subject's so that a proxy can be substituted for the real subject.
  - Controls access to the real subject and may be responsible for creating and delegating it.
  - Other responsibilities depend on the kind of proxy.
- **Subject**
  - Defines the common interface for RealSubject and Proxy so that a Proxy can be used anywhere a RealSubject is expected.
- **RealSubject**
  - Defines the real object that the proxy represents.

## Related Patterns