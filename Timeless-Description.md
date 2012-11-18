Timeless is a side effect-free, functional, strongly-typed language. Syntax and semantics are inspired by naïve set theory, and by other functional languages including Haskell and Clojure.

Timeless is designed to have very simple and very clean syntax and semantics. One of the guiding principles of Timeless is that the compiler will gradually become more sophisticated over time, while maintaining backward compatibility. This doesn't necessarily mean the language specification will become more complicated, just that the compiler will understand more complicated expressions as the compiler improves.

For example, a fixed property of Timeless is that the compiler must be able to prove that all expressions are well-formed, i.e. in each function application, the range of the argument must be a subset of the domain of the applied function. Some well-formed expressions may be rejected by the compiler initially, but eventually accepted as the compiler improves.

## Data Types

Conceptually, there are only four types of objects: numbers, characters, booleans, and functions (called "fns"). Everything else is made from those four types.

#### Numbers

Numbers, initially anyway, comprise integers (probably longs or bigints) and floats (probably doubles). For simplicity, it would be preferable if a float and an integer with the same numerical value are considered equal in Timeless. The set of numbers thus (conceptually anyway) includes each numerical value only once.

#### Characters

Characters are boxed Unicode code points.

#### Functions

Functions always have arity one. Higher arity fns are represented by fns returning fns (i.e. currying).

#### Sequences

Sequences (called "seqs") are functions with domain `0` to `n`, where `n` can be infinity. Strings are seqs of characters. The actual runtime representation of a seq is up to the compiler. We can assume (without knowing the exact representation) that the following functions on seqs run in constant time: `nth` (applying the seq to an integer), `cons` (on the left), `first`, and `rest`.

#### Strings

Strings are seqs of characters.

#### Set Fns

A "set fn" in Timeless is a function whose domain is a given set and whose values are all true. Applying a set fn to an object not in the set gives a "not well-formed" compile error. Set fns are primarily useful in assertions.

## Syntax

#### Names

Names are alphanumeric plus underscore.

#### Strings

Strings have Java-like syntax.

There is no single-character syntax defined yet. Backslash is undesirable for characters (because it's used for the relative complement operator). Maybe single quotes for characters, but it would be nice to reserve those for some other purpose. Single-character syntax isn't really necessary, because `"f" 0` represents the character 'f'.

#### Seqs other than strings

Seqs literal syntax is `[<exp>, <exp>, …]`.

#### Functions other than seqs

Function literal syntax is `{<clause>, …}`.

`<clause>` is `<key>` [ `: <such that>` ] [ `-> <val>` ], where `<key>` is one of these two forms:

1. an assertion, i.e. a boolean-valued expression, involving exactly one unbound name
2. a non-boolean-valued expression involving zero or more unbound names

For form 1, when the fn is applied, the unbound name will be bound to the argument. The allowed arguments for the clause are those for which `<key>` is defined and has the value `true`. E.g., `{Str s -> s ++ "bar"}` can be applied to any string.

For form 2, the allowed arguments of the clause are all the values of `<key>` for which there exist values for the unbound names such that `<key>` is defined. E.g. `{[x] ++ r -> x}` can be applied to any seq.

`<such that>` is an optional boolean-valued expression (an assertion) with any number of unbound names, which additionally restricts the allowed arguments of the clause. E.g. `{Str s : s = [x] ++ r -> x}` can be applied only to strings.

Many-to-one fn clauses are rejected by the compiler. E.g. `{+ x y -> x}` is rejected, because each value of `+ x y` produces more than one value of `x`, whereas `{[x] ++ r -> x}` is ok.

The bindings for the unbound names in `<key>` and `<such that>` extend only to the associated `<val>` in the clause, not the rest of the fn definition.

Each assertion restricts the allowed values of the unbound names to those objects that allow the assertion to be true. For the assertion `n>1`, only numbers greater than 1 are allowed. This is equivalent to the assertion `Num n && n>1`, but the `Num n` is superfluous.

The domain contributions from each clause in a fn definition can overlap (i.e., have non-empty intersection). The first clause wins when more than one clause matches an input.

For the purpose of proving that a `<val>` expression is well-formed, the compiler need consider only the objects that actually match the `<key>`. I.e., objects that would match the `<key>`, but also match an earlier `<key>`, are not considered.

Clauses in the fn definition can omit `-> <val>`, in which case the implied value is `true`.

#### Empty function

The empty fn is denoted `{}` or `[]` or `""`. `[]` and `""` are theoretically equal to `{}`, but carry the connotation of seq and string.

#### Function application

Function application is denoted by adjacency (with intervening whitespace if necessary or desired). Application is left-associative. Parens are only necessary for breaking precedence (so, grouping).

#### Infix operators

The infix operators are `+ - ^ * / < > <= >= & | \ && || = /= ++`.

`|` is union of fns, `&` is intersection of fns, backslash is relative complement of fns.

Logical negation is the function named `not`, which can be applied to any fn `f`, returning the set fn of all values not in the domain of `f`. `f \ g` is equivalent to `f & not g`.

Note that `{<clause1>} | {<clause2>}` is equivalent to `{<clause1>, <clause2>}`.

`++` is seq concat. If the compiler has proved that one side of `++` is a string, the compiler is allowed to infer that the other side is also a string. A literal empty string is treated by the compiler as a string for the purpose of type inference, despite that formally `"" = []`.

`++` can operate on a character (on either side) which is coerced to a string containing just the character.

Each operator can be surrounded by parens (Haskell-style) for use as a first-class function.

#### Negative numbers

Negative number literals must be surrounded by parens, except when preceded by an infix operator.

#### Comments

Characters following a # on a line are comments.

## Predefined Names

Predefined names are built-in to the Timeless compiler, i.e. they are not themselves written in Timeless.

Some predefined set fns are: `Obj`, `Num`, `Int`, `Bool`, `Char`, `Str`.

`Set`, `Seq` are parameterized set fns, i.e. they take an additional arg, which is a set fn, e.g.:

* `Set Num x` is true when x is a set fn of numbers
* `Set (Set Int) x` is true when x is a set fn of set fns of integers
* `Seq Int x` is true when x is a seq with integer values

The parameterized set fn named `Fn` takes two additional args: the domain and co-domain set fns, e.g. `Fn Num Bool x` is true when x is a fn from numbers into bools.

Generally, set fn names (and parametrized set fns, e.g. Set and Seq) are capitalized. The name of a set fn is generally the singular form of the type of elements of the set.

Other predefined fn names:

* `not` (described above)
* `size` gives the size of the domain of any fn, including seqs and strings. (Therefore acts as a length function for seqs.)
* `nth` gives the nth element of a seq. This could have been defined recursively, but is instead predefined to ensure constant time execution.

## Parser Combinator

Parser combinator functions will be pre-defined and will be considered the normal facility for transforming sequences, e.g. stdin to stdout. The p.c. functions are still being designed.

The parser combinator functions will improve over time, allowing more complicated grammars to be efficiently parsed, while maintaining backward compatibility.

Map and reduce fns will be available, but parser combinators will be preferred.

## Programs

A program is a comma-separated file of assertions. Generally those assertions have the form `<name> = <expression>`.

There is a pre-defined name `stdin`, which is bound to a string of indefinite length, potentially infinite. (Treated by the compiler as a lazy sequence.)

Each program must define the name `stdout`, e.g. `stdout = <some expression involving stdin>`.

## Examples

```
Nat = {Int n && n>=0}
```

```
dec =
{Num x -> x-1}
```

```
fact =
{0 -> 1,
 Int n && n>0 -> n * fact(dec n)
}
```

Note that `fact(dec n)` would still be well-formed if the key were `Nat n`, despite `(dec 0)` being out of the domain of fact, because the earlier key `0` prevents `n` from being 0.

Note that the compiler has to know that `dec` applied to an integer is an integer, to prove well-formedness. This despite `dec` being defined on all numbers.

```
first =
{[x] ++ r -> x}
```

```
rest =
{[x] ++ r -> r}
```

Two equivalent definitions of `second`:

```
second =
{[x y] ++ r -> y}
```

```
second =
{Seq Obj s && size s >= 2 -> first(rest s)}
```

Unlike Clojure, fns such as `first` and `rest` require seqs of length >= 1. In general, Timeless fns have the smallest domain possible, to allow better well-formedness checking.

Eventually, the Timeless compiler may be able to infer that `s` is a seq of length >= 1 from the domains of `first` and `rest`, in which case the definition of `second` would become:

```
second =
{s -> first(rest s)}
```


```
cons =
{x -> {Seq Obj r -> [x] ++ r}}
```

`nth` is a predefined name for efficiency, but it could have been defined like this:

```
nth =
{Seq Obj s ->
 {0 -> first s,
  Nat n -> nth (rest s) (n-1)
 }
}
```

```
implies =
{Bool p -> {Bool q -> not p && q}}
```