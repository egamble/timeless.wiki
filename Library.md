These are useful definitions of sets and functions that can be collected into a standard library file.

## Table of Contents

* [Sets and set-producing functions](#sets-and-set-producing-functions)
  * [Sets of integers](#sets-of-integers)
  * [Set of arrows](#set-of-arrows)
  * [Set of functions](#set-of-functions)
  * [Set of tags](#set-of-tags)
  * [Set of booleans](#set-of-booleans)
  * [Sets of sets or sequences](#sets-of-sets-or-sequences)
* [Operators](#operators)
  * [Ternary if](#ternary-if)
  * [Restriction operator](#restriction-operator)
  * [Set difference](#set-difference)
  * [Function composition](#function-composition)
  * [Application operator](#application-operator)
  * [Guard operator](#guard-operator)
* [Functions](#functions)
  * [Identity](#identity)
  * [Constant function](#constant-function)
  * [Increment and decrement](#increment-and-decrement)
  * [If](#if)
  * [Logical implication](#logical-implication)
  * [Flip](#flip)
  * [Sequence extraction](#sequence-extraction)
  * [Higher order sequence functions](#higher-order-sequence-functions)
  * [Zip](#zip)
  * [Boolean negation](#boolean-negation)

## Sets and set-producing functions

### Sets of integers

```
Nat    = {(@Int)>=0}
PosInt = {(@Int)>0}
NegInt = {(@Int)<0}
```

### Set of arrows

```
Arr = Any => Any
```

### Set of functions

```
Fn = SetOf Arr
```

### Set of tags

```
Tag = {@Sym ; _}
```

### Set of booleans

```
Bool = {true, false}
```

### Sets of sets or sequences

`SetOf` and `SeqOf` are fns that are applied to a set and return a set. E.g.:

* `SetOf Num` is the set of sets of numbers
* `SetOf (SetOf Int)` is the set of sets of sets of integers
* `SeqOf Int` is the set of sequences with integer values

```
SetOf = {S@Set -> {⊂ S}}
```

```
SeqOf = {S@Set -> {s@Seq | Im s ⊂ S}}
```

Alternatively:

```
SeqOf = {S@Set -> Seq <> Nat~>S)}
```

## Operators

### Ternary if

```
#opr 0 ?
(?) =
{cond -> (then, else) -> then | cond,
                      -> else | ¬cond}
```

```
#opr 0 :?
(:?) =
{then -> else -> (then, else)}
```

### Restriction operator

The restriction operator `=>` produces a set useful for restricting, by intersection, the domain and image of a function.

`=>` is a cross product for arrows. `A=>B=>C` is equivalent to `{@A->@B->@C}`.

`=>` is associative, both right and left associatve.

One way to express the image of a set `S` under a function `f` is `Im(f <> S=>Any)`.

```
#opa 8 =>
(=>) =
{S@Set -> T@Set -> {@S -> @T}}
```

### Set difference

`\` is set difference, a.k.a. relative complement of sets.

```
#opl 7 \
(\) = Set=>Set=>Set <>
{A -> B -> {x@A | x∉B}}
```

### Function composition

`f . g` is the composition of functions `f` and `g`. Thus `(f . g) x` is equivalent to `f (g x)`. `.` is right-associative.

```
#opr 11 .
(.) = {f -> g -> x -> f (g x)}
```

### Application operator

`f $ g $ x` is equivalent to `f (g x)`.

```
#opr 0 $
($) = {f -> x -> f x}
```

### Guard operator

`x | P` is `x` if `P` is true, otherwise `⊥`. `|` is left-associative.

The right-hand expression in a guard operation is called an _assertion_.

```
#opl 0 |
(|) = {x -> true -> x}
```

## Functions

### Identity

```
id = {x -> x}
```

### Constant function

```
const = {x -> {_ -> x}}
```

### Increment and decrement

```
inc = {x -> x+1}
dec = {x -> x-1}
```

### If

Note that comparison operations in the condition expression will only work if the `if` expression is in a guard, rather than a pattern. In a pattern, comparisons are interpreted as embedded assertions.

```
if =
{cond@Bool -> then -> else -> then | cond,
                           -> else | !cond}
```

An equivalent definition:

```
if =
{true  -> then -> _    -> then,
 false -> _    -> else -> else}
```

### Logical implication

It isn't necessary to explicitly constrain `p` and `q` to `Bool`.

```
implies = {p -> q -> !p || q}
```

### Flip

```
flip = {f -> a -> b -> f b a}
```

### Sequence extraction

```
first = {x:_ -> x}
```

```
rest = {_:xs -> xs}
```

Three equivalent definitions of `second`:

```
second = {_:x:_ -> x}
```

```
second = {s -> first(rest s) | len s≥2}
```

The Timeless compiler can infer that `s` has length ≥ 2 from the domains of `first` and `rest`, so the definition of `second` can be simply:

```
second = {s->first(rest s)}
```

```
take = Nat=>Seq=>Seq <>
{0 -> _    -> [],
 n -> x:xs -> x:take(dec n)xs}
```

### Higher order sequence functions

```
map = Fn=>Seq=>Seq <>
{_ -> []   -> [],
 f -> x:xs -> f x : map f xs}
```

```
filter = Set=>Seq=>Seq <>
{_ -> []   -> [],
 S -> x:xs -> x@S?x:r:?r | r=filter S xs}
```

```
remove = Set=>Seq=>Seq <>
{_ -> []   -> [],
 S -> x:xs -> x@S?r:?x:r | r=remove S xs}
```

```
foldl = SetOf(Any=>Any=>Any)=>Any=>Seq=>Any <>
{_ -> z -> []   -> z,
 f -> z -> x:xs -> foldl f (f z x) xs}

reduce = foldl
```

```
foldr = SetOf(Any=>Any=>Any)=>Any=>Seq=>Any <>
{_ -> z -> []   -> z,
 f -> z -> x:xs -> f x (foldr f z xs)}
```

```
mapcat = SetOf(Any=>Seq)=>Seq=>Seq <>
{f -> s -> reduce(++) [] (map f s)}
```

### Zip

Several definitions of `zip` are given, illustrating various approaches to [type policy](Language#type-policy).

The first two definitions use simple type assertions that cover all cases.

```
zip =
{a@Seq -> b@Seq
  -> [] | a=[] || b=[],
  -> (x,y): zip xs ys
  | a=x:xs
    b=y:ys}
```

```
zip = Seq=>Seq=>Seq <>
{[]   -> _    -> [],
 _    -> []   -> [],
 x:xs -> y:ys -> (x,y): zip xs ys}
```

The next definition is an example of declaring a type only for the cases that aren't implicitly typed, where the function has an overall non-dependent type.

```
zip =
{[]   -> @Seq -> [],
 @Seq -> []   -> [],
 x:xs -> y:ys -> (x,y): zip xs ys}
```

The last definition has no explicit type assertions, thereby allowing one argument to be a non-sequence when the other argument is `[]`, which means the function has a dependent type.

```
zip =
{[]   -> _    -> [],
 _    -> []   -> [],
 x:xs -> y:ys -> (x,y): zip xs ys}
```

### Boolean negation

`¬` applies only to booleans.

```
#name ¬
¬ = {true -> false, false -> true}
```
