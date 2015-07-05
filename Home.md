Features I dream of
===================
* linear/affine typing
* tagless GC
* nice array syntax
* runtime code generation
* macros


Ramblings
=========

## On AST transformations
Currently, the `Expr` module defines a type for language expressions.
However, at various stages of compilation, expressions need to be annotated with extra information.
For example, parsing a file containing source code results in an expression, but for error reporting we would like to also store positional information, e.g. starting/ending line/character number.
Similarly, given an `Expr.t`, the type checker should return a typed expression, where each sub-expression has also been annotated with its type.
Type checking shouldn't throw out positional information.
How can this be implemented?
Modules & functors?
Should this be implemented with any degree of genericity now?

## On parsing and macros
Currently, the syntax of the language is set in stone and the parser goes directly from source code to AST.
However, someday we will want macros, wherein the user can extend the language syntax.
In that case, it might make more sense to read in source code into an S-expression data structure which carries no information about the syntactic role of an expression, i.e. whether it's a conditional, application, abstraction, etc.
The parser then turns s-expressions into an AST, expanding macros as it goes.
This requires that the parser store a table of macro names and do a symbol lookup to disambiguate macros from function applications.