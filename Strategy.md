# Strategy

## Intent
Define a family of algorithms, encapsulate each one, and make them interchangeable. Strategy lets the algorithm vary independently from clients that use it.

## Applicability
Should be used when:
- Many related classes differ only in their behaviour.
- You need different variants of an algorithm. 
- An algorithm uses data clients shouldn't know about. Avoids exposing complex, algorithm-specific data structures.
- A class defines many behaviours, and these appear as multiple conditional statements in its operations. 

## Structure

## Related Patterns
Strategy objects often make good [flyweights](Flyweight.md).