These are useful definitions of sets and functions that can be collected into a library file to be concatenated with other source files before loading.

## Table of Contents

* [Sets and set-producing functions](#sets-and-set-producing-functions)
  * [Sets of integers](#sets-of-integers)
  * [Sets of sets or sequences](#sets-of-sets-or-sequences)
* [Functions](#functions)
  * [Identity](#identity)
  * [Unrestricted constant function](#unrestricted-constant-function)
  * [Increment and decrement](#increment-and-decrement)
  * [Conditional](#conditional)
  * [Logical implication](#logical-implication)
  * [Flip](#flip)
  * [Sequence extraction](#sequence-extraction)
  * [Higher order sequence functions](#higher-order-sequence-functions)
  * [Zip](#zip)
      
## Sets and set-producing functions

### Sets of integers

```
Nat    = {(∈Int)≥0}
PosInt = {(∈Int)>0}
NegInt = {(∈Int)<0}
```

### Sets of sets or sequences

`SetOf` and `SeqOf` are fns that are applied to a set and return a set. E.g.:

* `SetOf Num` is the set of sets of numbers
* `SetOf (SetOf Int)` is the set of sets of sets of integers
* `SeqOf Int` is the set of sequences with integer values

```
SetOf = {S --> {T | T ⊂ S}}
```

```
SeqOf = {S --> {s∈Seq | Im s ⊂ S}}
```

Alternatively:

```
SeqOf = {S --> Seq ∩ (Nat~>S)}
```

## Functions

### Identity

```
id = {x --> x}
```

### Unrestricted constant function

```
const = {x -> y --> x}
```

`const x` is equivalent to `U +> x`.

### Increment and decrement

```
inc = {x --> x+1}
dec = {x --> x-1}
```

### Conditional

`if` can be a function because Timeless is [non-strict](http://en.wikipedia.org/wiki/Strict_programming_language) and application arguments are lazily evaluated.

Note that `=` operations in the condition expression are equality tests, not assignments.

It isn't necessary to explicitly constrain `cond` to `Bool`.

```
if =
{cond -> then -> else | cond --> then,
                             --> else}
```

Ternary conditional operator:

```
#infixr 0 ?
(?) =
{cond -> (then,else) | cond --> then,
                            --> else}
```

```
#infixr 0 :?
(:?) =
{then -> else --> (then,else)}
```

### Logical implication

It isn't necessary to explicitly constrain `p` and `q` to `Bool`.

```
implies = {p -> q --> ¬p ∨ q}
```

### Flip

```
flip = {f -> a -> b --> f b a}
```

### Sequence extraction

```
first = {x:_ --> x}
```

```
rest = {_:xs --> xs}
```

Three equivalent definitions of `second`:

```
second = {_:x:_ --> x}
```

```
second = {s | len s ≥ 2 --> first(rest s)}
```

The Timeless compiler can infer that `s` has length ≥ 2 from the domains of `first` and `rest`, so the definition of `second` can be simply:

```
second = {s --> first(rest s)}
```

```
take = Nat+>Seq ∩
{0 -> _ --> [],
 n -> x:xs --> x: take(dec n) xs}
```

### Higher order sequence functions

```
map = Fn+>Seq ∩
{_ -> [] --> [],
 f -> x:xs --> f x : map f xs}
```

```
filter = Set+>Seq ∩
{_ -> [] --> [],
 S -> x:xs | r = filter S xs --> x∈S ? x:r :? r}
```

```
remove = Set+>Seq ∩
{_ -> [] --> [],
 S -> x:xs | r = remove S xs --> x∈S ? r :? x:r}
```

```
foldl = (U~>U~>U)+>U+>Seq ∩
{_ -> z -> [] --> z,
 f -> z -> x:xs --> foldl f (f z x) xs}

reduce = foldl
```

```
foldr = (U~>U~>U)+>U+>Seq ∩
{_ -> z -> [] --> z,
 f -> z -> x:xs --> f x (foldr f z xs)}
```

```
mapcat = (U~>Seq)+>Seq ∩
{f -> s --> reduce(++) [] (map f s)}
```

### Zip

Several definitions of `zip` are given, illustrating various approaches to [type policy](Language#type-policy).

The first two definitions use simple type assertions that cover all cases.

```
zip =
{a∈Seq -> b∈Seq
  | a=[] ∨ b=[] --> [],
  | x:xs=a
    y:ys=b --> (x,y): zip xs ys}
```

```
zip = Seq+>Seq ∩
{[]   -> _    --> [],
 _    -> []   --> [],
 x:xs -> y:ys --> (x,y): zip xs ys}
```

The next definition is an example of declaring a type only for the cases that aren't implicitly typed, where the function has an overall non-dependent type.

```
zip =
{[]   -> ∈Seq --> [],
 ∈Seq -> []   --> [],
 x:xs -> y:ys --> (x,y): zip xs ys}
```

The last definition has no explicit type assertions, thereby allowing one argument to be a non-sequence when the other argument is `[]`, which means the function has a dependent type.

```
zip =
{[]   -> _    --> [],
 _    -> []   --> [],
 x:xs -> y:ys --> (x,y): zip xs ys}
```
