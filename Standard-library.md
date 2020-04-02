These are useful definitions of sets and functions that are collected into a standard library file.

## Table of Contents

* [Sets and set-producing functions](#sets-and-set-producing-functions)
  * [Set of booleans](#set-of-booleans)
  * [Sets of integers](#sets-of-integers)
  * [Sets of sets](#sets-of-sets)
  * [Sets of sequences](#sets-of-sequences)
* [Operators](#operators)
  * [Boolean operators](#boolean-operators)
  * [Ternary conditional](#ternary-conditional)
  * [Restriction operator](#restriction-operator)
  * [Set difference](#set-difference)
  * [Function composition](#function-composition)
  * [Application operator](#application-operator)
* [Prefix functions](#prefix-functions)
  * [Boolean negation](#boolean-negation)
  * [Conditional](#conditional)
  * [Identity](#identity)
  * [Constant function](#constant-function)
  * [Increment and decrement](#increment-and-decrement)
  * [Flip](#flip)
  * [Sequence extraction](#sequence-extraction)
  * [Higher order sequence functions](#higher-order-sequence-functions)
  * [Zip](#zip)
  * [Coerce to function](#coerce-to-function)
  * [Tag accessors](#tag-accessors)

## Sets and set-producing functions

### Set of booleans

```
| Bool = {true, false}
```

### Sets of integers

```
| Nat    = {n∈Int | n>=0}
| PosInt = {n∈Int | n>0}
| NegInt = {n∈Int | n<0}
```

### Sets of sets

`SetOf` is a function that is applied to a set and returns a set. E.g.:

* `SetOf Num` is the set of sets of numbers
* `SetOf (SetOf Int)` is the set of sets of sets of integers

Some equivalent definitions of `SetOf`:

```
| SetOf =
{S∈Set -> {⊂ S}}

| SetOf = Set=>Set ∩
{S -> {⊂ S}}
```

Normally a domain failure in an inner context is not propagated to an outer context, but this definition of `SetOf` propagates to the outer context a domain failure of the `⊂` operation in the inner context, via inequality with the empty set:

```
| SetOf =
{S -> {⊂ S} ≠ {}}
```

### Sets of sequences

`SeqOf` is a function that is applied to a set and returns a set. E.g., `SeqOf Int` is the set of sequences with integer values.

Some equivalent definitions of `SeqOf`:

```
| SeqOf = {S∈Set -> {s ∈ Seq | Im s ⊂ S}}

| SeqOf = {S∈Set -> {∈ Seq ∩ Int=>S}}
```

Normally a domain failure in an inner context is not propagated to an outer context, but this definition of `SeqOf` propagates to the outer context a domain failure of the `=>` operation in the inner context, via inequality with the empty set:

```
| SeqOf = {S -> {∈ Seq ∩ Int=>S} ≠ {}}
```

## Operators

### Boolean operators

Boolean operations apply only to booleans, otherwise have no values.

`∧` and `∨` are the conjunction and disjunction operators. `∧` and `∨` are associative.

`∧` and `∨` can also be written as `&&` and `||`.

```
#pr> = ∧ ∨ --> ->
#pr= ∧ &&
#pr= ∨ ||

#opa ∧ ∨ && ||

| (∧) = (&&) =
{true  -> true  -> true,
 true  -> false -> false,
 false -> true  -> false,
 false -> false -> false,
 false -> null  -> false,
 null  -> false -> false}
```

```
| (∨) = (||) =
{true  -> true  -> true,
 true  -> false -> true,
 false -> true  -> true,
 false -> false -> false,
 true  -> null  -> true,
 null  -> true  -> true}
```

This definition of `∨` allows `x ⊂ T ∨ x = 0`, when `x = 0`, to be true rather than have no values.

`-->` is the implication operator. `-->` is right-associative.

`-->` can also be written as `⟶`.

```
#opr ⟶ -->
#pr= ⟶ -->

| (⟶) = (-->) =
{true  -> true  -> true,
 true  -> false -> false,
 false -> true  -> true,
 false -> false -> true,
 false -> null  -> true,
 null  -> true  -> true}
```

These definitions of `∧`, `∨` and `-->` are consistent with each other by De Morgan's laws.

### Ternary conditional

`?` is the first operator in a ternary conditional. `?` is non-associative. The second operator in a ternary conditional is `$`, the [application operator](#application-operator). `?` has higher precedence than `$`, so a ternary conditional expression doesn't need parentheses within it.

`cond ? then $ else` has the values of `then` if `cond` is true (even when `else` has no values), and the values of `else` if `cond` is false (even when `then` has no values).

```
#pr> -> ? $ |

#op ?
| (?) =
{true -> then -> else -> then,
 true -> then -> null -> then,
 false -> then -> else -> else,
 false -> null -> else -> else}
```

### Restriction operator

The restriction operator `=>` produces a set useful for restricting, by intersection, the domain and image of a function.

`=>` is associative.

`=>` can also be written as `⇒`.

`=>` is a cross product for arrows. `A=>B=>C` is equivalent to `{∈A->∈B->∈C}`.

One way to express the image of a set `S` under a function `f` is `Im(f ∩ S=>Any)`.

```
#pr> ∘ \ => ∩
#pr= ⇒ =>
#opa ⇒ =>

| (⇒) = (=>) =
{S∈Set -> T∈Set -> {∈S -> ∈T}}
```

### Set difference

`\` is set difference, a.k.a. [relative complement](https://en.wikipedia.org/wiki/Complement_(set_theory)) of sets. `\` is left-associative.

```
#opl \

| (\) = Set=>Set=>Set ∩
{A -> B -> {x∈A | x∉B}}
```

### Function composition

`f ∘ g` is the composition of [generalized functions](Language_description#generalized-functions) `f` and `g`. Thus `(f ∘ g) x` is equivalent to `f (g x)`. `∘` is right-associative.

```
#opr ∘ .
#pr= ∘ .

| (∘) = (.) = {f -> g -> x -> f (g x)}
```

### Application operator

`f $ g $ x` is equivalent to `f (g x)`, where `f` and `g` are [generalized functions](Language_description#generalized-functions). `$` is right-associative.

```
#opr $

| ($) = {f -> x -> f x}
```

## Prefix functions

### Boolean negation

`¬` applies only to booleans.

```
#name ¬ !
| ! = ¬ = {true -> false, false -> true}
```

### Conditional

```
| if = (?)
```

### Identity

```
| id = {x -> x}
```

### Constant function

```
| const = {x -> {_ -> x}}
```

### Increment and decrement

```
| inc = {x -> x+1}
| dec = {x -> x-1}
```

### Flip

`f a b` is equivalent to `flip f b a`, where `f` is a generalized function.

`flip f` is arrow-valued, not function-valued. If a function is desired, write `{flip f}`.

```
| flip = {f -> a -> b -> f b a}
```

### Sequence extraction

```
| first = {x:_ -> x}
```

```
| rest = {_:xs -> xs}
```

Three equivalent definitions of `second`:

```
| second = {_:x:_ -> x}
```

```
| second = {s -> first(rest s) | len s≥2}
```

The `| len s≥2` can be omitted, because `first(rest s)` will return no values if the length of `s` is zero or one:

```
| second = {s->first(rest s)}
```

```
| take = Nat=>Seq=>Seq ∩
{0 -> _    -> [],
 n -> x:xs -> x: take(dec n)xs}
```

### Higher order sequence functions

`map` applies a generalized function to each element of a sequence to form another sequence.

```
| map = Any=>Seq=>Seq ∩
{_ -> []   -> [],
 f -> x:xs -> f x : map f xs}
```

```
| filter = Set=>Seq=>Seq ∩
{_ -> []   -> [],
 S -> x:xs -> x∈S ? x:r $ r | r=filter S xs}
```

```
| remove = Set=>Seq=>Seq ∩
{_ -> []   -> [],
 S -> x:xs -> x∈S ? r $ x:r | r=remove S xs}
```

```
| reduce = foldl = SetOf(Any=>Any=>Any)=>Any=>Seq=>Any ∩
{_ -> z -> []   -> z,
 f -> z -> x:xs -> foldl f (f z x) xs}
```

```
| foldr = SetOf(Any=>Any=>Any)=>Any=>Seq=>Any ∩
{_ -> z -> []   -> z,
 f -> z -> x:xs -> f x (foldr f z xs)}
```

```
| mapcat = SetOf(Any=>Seq)=>Seq=>Seq ∩
{f -> s -> reduce(++) [] (map f s)}
```

### Zip

Several definitions of `zip` are given, illustrating various approaches to [type policy](Language#type-policy).

The first two definitions use simple type assertions that cover all cases.

```
| zip =
{a∈Seq -> b∈Seq
  -> [] | a=[] ∨ b=[],
  -> (x,y): zip xs ys
  | a=x:xs
    b=y:ys
}
```

```
| zip = Seq=>Seq=>Seq ∩
{[]   -> _    -> [],
 _    -> []   -> [],
 x:xs -> y:ys -> (x,y): zip xs ys
}
```

The next definition is an example of declaring a type only for the cases that aren't implicitly typed, where the function has an overall non-dependent type.

```
| zip =
{[]   -> ∈Seq -> [],
 ∈Seq -> []   -> [],
 x:xs -> y:ys -> (x,y): zip xs ys
}
```

The last definition has no explicit type assertions, thereby allowing one argument to be a non-sequence when the other argument is `[]`, which means the function has a dependent type.

```
| zip =
{[]   -> _    -> [],
 _    -> []   -> [],
 x:xs -> y:ys -> (x,y): zip xs ys
}
```

### Coerce to function

A simple way to coerce a set `S` into a function is to intersect `S` with `Arr` to remove non-arrows, but this doesn't always yield a function with the same [domain and image sets](Language-description#domain-and-image-sets) as `S`, when `S` is treated as a [generalized function](Language-description#generalized-functions).

`toFn x`, where `x∈Any` is treated as a generalized function, yields a function with the same domain and image sets as `x`.

`toArr` coerces an object to multivalued arrows. `toFn` coerces an object to a function by wrapping the arrows generated by `toArr` in a set.

```
| toFn =
{x -> toArr x}

| toArr =
{a∈Arr -> a,
 _;x   -> toArr x,
 S∈Set -> toArr x | x ∈ S
}
```

### Tag accessors

```
| tagType = {t;_ -> t} 

| tagValue = {_;v -> v} 
```
