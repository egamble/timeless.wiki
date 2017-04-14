Some possible extensions to Timeless. This document is written as if these extensions were part of the language, but they might not be useful enough.

# Table of Contents

* [Table of Contents](#table-of-contents)
* [Optional operations](#optional-operations)
* [Recursive union and intersection](#recursive-union-and-intersection)

# Optional operations

The predefined comparison operators and the restriction operator can be followed by `.`, i.e. `=. ≠. <. >. ≤. ≥. ∈. ∉. ⊂. :∈.`, to indicate to the compiler that the operation is optional and can be omitted without changing the semantics of the program. Optional operations can be useful for both debugging and documentation. A compiler option can switch evaluation of such operations on and off.

Optional comparison assertions can be [embedded](Language#embedded-assertions) in patterns. When embedded optional assertions are not evaluated, the compiler treats them as having been replaced by their left sides.

An editor could optionally omit such operations, or highlight them rather than display the `.` suffix.

# Recursive union and intersection

`∪∪`,`∪∪∪`,`∪∪∪∪` etc. and `∩∩`,`∩∩∩`,`∩∩∩∩` etc. are recursive union and intersection of functions.

The recursive union and intersection operators are pre-defined for practicality, but could be defined in terms of `runion` and `rintersection`:

```
#infixa 5 ∪∪
#infixa 5 ∪∪∪
(∪∪) = runion 2
(∪∪∪) = runion 3
# etc.
```

```
#infixa 6 ∩∩
#infixa 6 ∩∩∩
(∩∩) = rintersection 2
(∩∩∩) = rintersection 3
# etc.
```

```
runion =
  {1        -> (∪),
   n        -> {f -> g  -> {x ∈ Dm f ∩ Dm g -> runion (n-1) (f x) (g x),
                             x ∈ Dm f        -> f x,
                             x ∈ Dm g        -> g x}}}
    
:∈ Dm(1..∞) => Fn ~> Fn ~> Fn
```

```
rintersection =
  {1        -> (∩),
   n        -> {f -> g  -> {x ∈ Dm f ∩ Dm g -> rintersection (n-1) (f x) (g x)}}}
   
:∈ Dm(1..∞) => Fn ~> Fn ~> Fn
```

For a fn or set comprehension with `n` patterns in each clause, <code>{&lt;<i>clause1</i>&gt;, &lt;<i>clause2</i>&gt;}</code> is equivalent to <code>runion n {&lt;<i>clause1</i>&gt;} {&lt;<i>clause2</i>&gt;}</code>.
