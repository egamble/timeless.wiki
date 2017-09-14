# Table of Contents

* [Table of Contents](#table-of-contents)
* [Recursive union](#recursive-union)
* [Formal definition of recursive union operators](#formal-definition-of-recursive-union-operators)


# Recursive union

`∪1`,`∪2`,`∪3`, ... are operators for recursive union of functions.

Because the fundamental function objects in Timeless have arity one, functions of higher arity must be _curried_. A curried fn applied to its first argument returns another fn that can be applied to its second argument, etc.

The domain of a non-curried fn can be extended by union with another non-curried fn.

To extend curried fns in a manner similar to extending non-curried fns, Timeless provides a family of recursive union operators. `∪1` is the basic [union](Language#union) operator for non-curried fns. `∪2` operates on curried fns of arity two, `∪3` operates on curried fns of arity three, etc.

Timeless does not provide a universal-arity union operator that would do the work of the entire family of recursive union operators by recurring exhaustively until no more recursion is possible. Such an operator would not be useful because, in many cases, the final values of curried fns are objects which are themselves fns, such a strings. Such final values are not intended to be combined in a recursive union.

# Formal definition of recursive union operators

The recursive union operators are predefined, but could be defined in terms of `runion`:

```
#infixa 5 ∪1
#infixa 5 ∪2
#infixa 5 ∪3
(∪1) = runion 1
(∪2) = runion 2
(∪3) = runion 3
# etc.
```

```
runion =
 {1         -> S -> T --> {x | x∈S ∨ x∈T},
  (n∈Int)>1 -> f -> g --> {x | x∈Dm f ∧ x∈Dm g --> runion(n-1)(f x)(g x),
                               x∈Dm f          --> f x,
                               x∈Dm g          --> g x}}
```
