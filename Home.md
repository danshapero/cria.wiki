Features I dream of
===================
* linear/affine typing
* tagless GC
* nice array syntax
* runtime code generation


Ramblings
=========
Currently, the `Expr` module defines a type for language expressions.
However, at various stages of compilation, expressions need to be annotated with extra information.
For example, parsing a file containing source code results in an expression, but for error reporting we would like to also store positional information, e.g. starting/ending line/character number.
Similarly, given an `Expr.t`, the type checker should return a typed expression, where each sub-expression has also been annotated with its type.
Type checking shouldn't throw out positional information.
How can this be implemented?
Modules & functors?
