## Table of Contents

* [Table of Contents](#table-of-contents)
* [Recursive union and intersection](#recursive-union-and-intersection)
* [Universal-arity syntactic sugar](#universal-arity-syntactic-sugar)
* [Constant function](#constant-function)
* [Domain restriction of curried functions](#domain-restriction-of-curried-functions)
* [Formal definition of recursive union and intersection](#formal-definition-of-recursive-union-and-intersection)


## Recursive union and intersection

`∪1`,`∪2`,`∪3` etc. and `∩1`,`∩2`,`∩3` etc. are recursive union and intersection of functions.

Because function objects in Timeless have arity one, to define a function that can be applied to more than one argument, the function must be curried. A curried fn applied to its first argument returns another fn that can be applied to its second argument, etc.

A function of one argument can be extended by union with another fn of one argument, by the definition of [union](Language#union-and-intersection). Likewise, the domain of a fn of one argument can be restricted by intersection with another fn of one argument.

To extend or restrict curried fns in a similar manner to extension or restriction of fns of one argument, Timeless provides a family of recursive union and intersection operators. The `∪1` and `∩1` operators provide the basic [union and intersection](Language#union-and-intersection) operations for non-curried fns. `∪2` and `∩2` combine curried fns of two arguments, `∪3` and `∩3` fns of three arguments, etc.

## Universal-arity syntactic sugar

Timeless does not provide a universal-arity union (or intersection) operator that would do the work of the entire family of recursive union (and intersection) operators by recurring exhaustively until no more recursion is possible. Such an operator would not be useful because, in many cases, the final values of curried fns are objects which are themselves fns, such a strings. Such final values are not intended to be combined in a recursive union or intersection.

Timeless does provide syntactic sugar `∪` and `∩` which give the illusion of universal-arity union and intersection operators. At compile time, the right-hand side of `∪` and `∩` operations is analyzed to determine an intended arity, and the `∪` or `∩` is replaced by the operator of the determined arity.

If the right side of such an operation is a function comprehension, the number of patterns in the clauses determines the intended arity. If the right side is a `=>` [operation](#constant-function), the number of nested `=>` operators determines the intended arity. Otherwise, the arity is determined to be one.

If the right-hand side of a union or intersection operation indicates an arity different from what the programmer intends, the programmer must explicitly indicate the arity of the operator, rather than using `∪` or `∩`.

The main Timeless language description uses `∪` or `∩` in all examples, rather than the operators with explicit arity, but such usage should be understood as syntactic sugar.

## Constant function

`=>` is the constant function operator. `S => c` generates the constant function, restricted to domain `S`, that always returns `c`. `=>` is predefined, but could be defined as:

```
#infixa 7 =>
(=>) = {S -> c -> {∈ S -> c}}
```

A set `S` is equal to `S => true`.

`=>` is right-associative.

## Domain restriction of curried functions

The domain of a non-curried fn can be restricted by intersecting with a set. The domains of each argument of a curried fn can be restricted by recursively intersecting with a [constant fn](#constant-function), the values of which may be constant fns, etc.

For example, `{n ∈ Int -> c ∈ Char -> p ∈ Bool -> foo n c p}` is equivalent to `{n -> c -> p -> foo n c p} ∩ Int => Char => Bool`. Note that in this example, the `∩` [syntactic sugar](#universal-arity-syntactic-sugar) will be replaced at compile time with a `∩3` operator, because the compiler determines the intended arity to be three, based on the number of nested `=>` operations on the right-hand side of the intersection operation.

## Formal definition of recursive union and intersection

The recursive union and intersection operators are pre-defined, but could be defined in terms of `runion` and `rintersection`:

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
#infixa 6 ∩1
#infixa 6 ∩2
#infixa 6 ∩3
(∩1) = rintersection 1
(∩2) = rintersection 2
(∩3) = rintersection 3
# etc.
```

```
runion =
  {1               -> {S -> T -> {x | x ∈ S ∨ x ∈ T}},
   n ∈ Int | n > 1 -> {f -> g -> {x | x ∈ Dm f ∧ x ∈ Dm g -> runion (n-1) (f x) (g x),
                                  x ∈ Dm f                -> f x,
                                  x ∈ Dm g                -> g x}}}
```

```
rintersection =
  {1               -> {S -> T -> {x | x ∈ S ∧ x ∈ T}},
   n ∈ Int | n > 1 -> {f -> g -> {x | x ∈ Dm f ∧ x ∈ Dm g -> rintersection (n-1) (f x) (g x)}}}
```
