Examples of Timeless code.

# Table of Contents

* [Parser combinators](#parser-combinators)
  * [A parser that recognizes S-expressions and builds an AST](https://github.com/egamble/timeless/blob/master/src/tl/sexp.tl)
  * [A parser that recognizes composite-length strings](https://github.com/egamble/timeless/blob/master/src/tl/composite.tl)
* [Factorial](#factorial)
* [Library](Library)

# Parser combinators

Timeless is well suited for writing parser combinators that recognize and transform sequences, e.g. transforming `stdin` to `stdout`. Function or set comprehensions with patterns containing `++` operations can recognize inputs via backtracking search.

Examples:

* [A parser that recognizes S-expressions and builds an AST](https://github.com/egamble/timeless/blob/master/src/tl/sexp.tl)
* [A parser that recognizes composite-length strings](https://github.com/egamble/timeless/blob/master/src/tl/composite.tl)

# Factorial

```
fact =
 {0       -> 1,
  n ∈ Nat -> n * fact (dec n)}
```

```
fact =
 {0   -> 1,
  n   -> n * fact (dec n)}
∩ Nat
```
