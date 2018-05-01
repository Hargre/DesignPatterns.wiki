# Intepreter

## Intent
Given a language, define a representation for its grammar along with an interpreter that uses the representation to interpret sentences in the language.

## Applicability
Use when there is a language to interpret and you can represent statements in the language as abstract syntax trees.

## Participants
- **AbstractExpression**
  - Declares an abstract Interpret operation that is common to all nodes in the AST.
- **TerminalExpression**
  - Implements an Interpret operation associated with terminal symbols in the grammar.
  - An instance is required for every terminal symbol in a sentence.
- **NonterminalExpression**
  - One such class for every rule in the grammar.
  - Maintains instance variables of type AbstractExpression.
  - Implements an interpret operation for nonterminals in the grammar.
- **Context**
  - Contains information global to the interpreter.
- **Client
  - Builds or is given an AST representing a sentence in the language defined by the grammar.
  - Invokes the Interpret operation.

## Related Patterns