Timeless is a side effect-free, functional, strongly-typed language. Syntax and semantics are inspired by naïve set theory, and by other functional languages including Haskell and Clojure.

Timeless is designed to have very simple and very clean syntax and semantics. One of the guiding principles of Timeless is that the compiler will gradually become more sophisticated over time, while maintaining backward compatibility. This doesn't necessarily mean the language specification will become more complicated, just that the compiler will understand more complicated expressions as the compiler improves.

For example, a fixed property of Timeless is that the compiler must be able to prove that all expressions are well-formed, i.e. in each function application, the range of the argument must be a subset of the domain of the applied function. This should prevent runtime exceptions except for resource depletion. Some well-formed expressions may be rejected by the compiler initially, but eventually accepted as the compiler improves.

## Data Types

Conceptually, there are five types of objects: numbers, symbols, characters, booleans, and functions (called "fns"). Everything else is made from those five types.

#### Numbers

Numbers, initially anyway, comprise integers (probably longs or bigints) and floats (probably doubles). For simplicity, it would be preferable if a float and an integer with the same numerical value are considered equal in Timeless. The set of numbers thus (conceptually anyway) includes each numerical value only once.

#### Symbols

Named objects, distinct from strings.

#### Characters

Characters are boxed Unicode code points.

#### Functions

Functions ("fns") always have arity one. Higher arity fns are represented by fns returning fns (i.e. currying).

The domain of a fn is all keys for which the fn defined and does not have the value `false`.

#### Sequences

Sequences (called "seqs") are functions with domain `0` to `n`, where `n` can be infinity. Strings are seqs of characters. The actual runtime representation of a seq is up to the compiler. We can assume (without knowing the exact representation) that the following functions on seqs run in constant time: `nth` (applying the seq to an integer), `cons` (on the left), `first`, and `rest`.

#### Strings

Strings are seqs of characters.

#### Set Fns

A "set fn" in Timeless is a boolean-valued function whose domain is a given set. The domain of a set fn comprises the keys for which the fn's value is `true`. Set fns are primarily useful in assertions.

## Well-formedness

For each fn application, the compiler will attempt to check whether the range of the argument is a subset of the domain of the fn or operator. There are three outcomes: yes, no and indeterminate. If the outcome is no, a "not well-formed" error is produced. If the outcome is indeterminate (i.e. the compiler can't prove either way) a "can't prove well-formedness" error is produced. Over time the compiler may improve so that fewer expressions have indeterminate outcomes, and in particular more well-formed expressions are accepted.

In some cases the compiler may be able to prove well-formedness without proving that evaluation will halt.

The domain of a fn is all keys for which a fn is defined and for which the value of the fn isn't `false`.

There is an exception to the well-formedness criterion: for nested fn applications of the form `f (g x)`, where the range of `x` is not a subset of the domain of `g`, but the domain of `f` includes the key `false`, no well-formedness error is produced. This allows assertions such as `Num x && not (Int x)` to be well-formed.

Binary operator expressions of the form `a <op> b` are considered to be curried fn applications of the form `((<op>) a) b` when checking for well-formedness.

## Syntax

#### Names

Names are alphanumeric plus underscore and are case sensitive. There is a special name `_` which indicates that the value at that position will not be directly referenced elsewhere. Multiple `_`s in the same expression or clause do not refer to the same value.

#### Symbols

Same syntax as names, but with a leading single quote.

#### Characters

Characters have Clojure syntax. E.g. `\newline` and `\a`.

#### Strings

Strings have Java syntax.

#### Seqs other than strings

Seqs literal syntax is `[<exp>, <exp>, …]`.

#### Functions other than seqs

Function literal syntax is `{<clause>, …}`.

`<clause>` is `<key>` [ `: <such that>` ] [ `-> <val>` ]

`<key>` is an expression involving zero or more unbound names. `<such that>` is an assertion (a boolean-valued expression) involving the unbound names in `<key>`. The domain of the clause is all possible values of `<key>` where the unbound names are bound to values that make `<key>` well-formed, and such that the `<such that>` assertion has the value `true`. The scope of the bound names includes the `<val>` expression, which specifies the value of the fn clause when applied to an object in the domain of the clause.

The `<such-that>` assertion can involve unbound names that are not in the `<key>` expr, which are bound to values that make the assertion true. For the assertion `n>1`, only numbers greater than 1 are allowed. This is equivalent to the assertion `Num n && n>1`, but the `Num n` is superfluous.

When a fn is applied, bindings for the unbound names are generally determined by a stack-based parser combinator system. Only one set of bindings for a given key object is found, even if several are possible. E.g. for the key expr `a + b` where `a` and `b` are unbound, only one set of bindings of `a` and `b` will be found for a given sum.

For some `<key>` and `<such that>` expressions, the compiler may be able to prove they are well-formed, but still reject them if a strategy for binding the unbound names can't be devised.

Certain assertions which would normally be in the `<such-that>` expr can appear in the `<key>` expr in place of an unbound name. Such assertions must involve exactly one unbound name, except for equality operations, which must have an unbound name on the left side and an expr of one unbound name on the right.

Examples:

1. `{n : Int n -> inc n}` can be written `{Int n -> inc n}`.
2. `{Int n : i = inc n -> i}` can be written `{Int n && i = inc n -> i}`.

The bindings for the unbound names in `<key>` and `<such that>` extend only to the associated `<val>` in the clause, not the rest of the fn definition.

The domain contributions from each clause in a fn definition can overlap (i.e., have non-empty intersection). The first clause wins when more than one clause matches an input. Each clause must be independently well-formed (not just on the part of the domain that doesn't overlap previous clauses). That rule allows this identity to hold: `{<clause1>} | {<clause2>}` is equivalent to `{<clause1>, <clause2>}`.

Clauses in the fn definition can omit `-> <val>`, in which case the implied value is `true`.

#### Empty function

The empty fn is denoted `{}` or `[]` or `""`. `[]` and `""` are theoretically equal to `{}`, but carry the connotation of seq and string.

#### Function application

Function application is denoted by adjacency (with intervening whitespace if necessary or desired). Application is left-associative. Parens are only necessary for breaking precedence (so, grouping).

#### Infix operators

The infix operators are `+ - ^ * / < > <= >= & | -\ && || = /= ++ .. ...`.

`|` is union of fns, `&` is intersection of fns, `-\` is relative complement of fns. For all three operators, the values of the fn on the left take precedence over the values of the fn on the right. This precedence rule implies that `{<clause1>} | {<clause2>}` is equivalent to `{<clause1>, <clause2>}`.

`++` is seq concat. If the compiler has proved that one side of `++` is a string, the compiler is allowed to infer that the other side is also a string. A literal empty string is treated by the compiler as a string for the purpose of type inference, despite that formally `"" = []`.

`++` can operate on a literal character (on either side) which is coerced to a string containing just the character.

`..` and `...` generate seqs of integers or characters, inclusive or exclusive of the right-hand value, as in Ruby.

An infix operator can be surrounded by parens (Haskell-style) for use as a first-class function. Infix operators can also be curried on either side, e.g. `(3 -)` is the fn that subtracts its argument from three, and `(- 3)` is the fn that subtracts three from its argument. `(3 -)` and `((-) 3)` are equivalent.

As a special case, `(+3)` and `(-3)` represent positive and negative three, rather than curried infix operators. In contrast, `(/3)` is a curried operation.

#### Comments

Characters following a # on a line are comments.

#### Quoting

Expressions consisting only of names, literal strings, literal seqs and literal fns, without operators or fn applications, can be quoted so the quote distributes over all contained expressions and all names become symbols.

A backtick in place of a single quote has the same semantics as backquote in CL, or "syntax-quote" in Clojure. The unquote syntax is the same as Clojure's: `~` to insert the value of an expression, `~@` to splice the value of an expression (in seqs).

One way to define semantics for quoting fn applications would be to define a new pair type to represent the quoted application. An eval fn could then be defined to evaluate such pairs in the local context. This probably won't be included in the specification of Timeless, because (1) it isn't clear that eval (or macros defined with eval) would be useful in this language, and (2) the substitution property of the language would likely be violated. The substitution property is that the compiler is free to substitute the definition of a name wherever the name is used, due to the side effect-free purity of the language.

The literal syntax for pairs would require backquote, to prevent the compiler from compiling the pair as a fn application. E.g. ``{`(~x ~_) -> x}`` would return the left element of a pair.

If eval were available, literal seqs, and literal sets that don't involve unquoted names or fn applications would be homoiconic. Literal sets with unquoted names or fn applications can't be homoiconic because the clauses must be ordered, but could be represented by a pair with the symbol `'fn` on the left and a seq of clauses on the right.

## Predefined Names

Predefined names are built-in to the Timeless compiler, i.e. they are not themselves written in Timeless.

Some predefined set fns are: `Obj`, `Num`, `Int`, `Bool`, `Char`, `Str`, `Sym`.

`Set`, `Seq` are parameterized set fns, i.e. they take an additional arg, which is a set fn, e.g.:

* `Set Num x` is true when x is a set fn of numbers
* `Set (Set Int) x` is true when x is a set fn of set fns of integers
* `Seq Int x` is true when x is a seq with integer values

The parameterized set fn named `Fn` takes two set fn parameters: superset fns of the fn domains and images, e.g. `Fn Num Bool x` is true when x is a fn from some numbers (not necessarily all) into bools.

Generally, set fn names (and parametrized set fns, e.g. Set and Seq) are capitalized. The name of a set fn is generally the singular form of the type of elements of the set.

Other predefined fn names:

* `not` is logical negation. `not` can be applied to any value, returning `true` when applied to `false` and `false` when applied to any value other than `false`.
* `size` gives the size of the domain of any fn, including seqs and strings. (Therefore acts as a length function for seqs.)
* `nth` gives the nth element of a seq. This could have been defined recursively, but is instead predefined to ensure constant time execution.
* `Dom` or `Cod` make a set fn of the domain or codomain of a fn. Often, the codomain will be the range (the image of the domain) but in some cases the range is difficult to compute, so the codomain is some superset of the range.
* `char` gives the character with a given Unicode code point.

## Parser Combinators

Parser combinators are considered the normal facility for reducing or transforming sequences, e.g. transforming stdin to stdout.

Example: a parser combinator recognizer for Lisp s-expressions:

```
Alpha = Cod (\a..\z ++ \A..\Z)
Alphanum = Alpha | Cod (\0..\9 ++ \_)
```

```
Alphanum_str =
{[],
 [Alphanum _] ++ Alphanum_str _}
```

```
Sym_str =
{[Alpha _] ++ Alphanum_str _}
```

TODO: add whitespace rule

```
Balanced =
{Sym_str _,
"(" ++ Rep_star (Sym_str | Balanced) _ ++ ")"}
```

`Rep_star` is defined below.

Boolean-valued parser rule fns are typically capitalized, as they are set fns (possibly parameterized).

Timeless doesn't use regular expressions as (1) compile-time well-formedness guarantees for regexs would be difficult, and (2) the parser combinator system is an effective replacement for them.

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
map =
{Fn Obj Objf ->
 {[x] ++ r -> [f x] ++ map f r}}
```

```
filter =
{Fn Obj Bool pred ->
 {[x] ++ r : pred x -> [x] ++ filter pred r,
  [_] ++ r -> filter pred r}}
```

```
implies =
{Bool p -> {Bool q -> not p && q}}
```

```
Rep_star =
{Fn (Seq Obj) Bool rule ->
 {[],
  rule _ ++ Rep_star rule _}}
```

```
Rep_plus =
{Fn (Seq Obj) Bool rule ->
 {rule _,
  rule _ ++ Rep_plus rule _}}
```
