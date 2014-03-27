Timeless is a functional, side effect-free, [non-strict](http://en.wikipedia.org/wiki/Strict_programming_language) language. Timeless is designed to have very simple and very clean syntax and semantics, inspired by naïve set theory, by other functional languages including Haskell and Clojure, and by Prolog.

Because Timeless is side effect-free and non-strict, the compiler is free to lazily evaluate expressions, and to make any substitutions of expressions with other provably-equivalent expressions.

No monad facility is currently planned for Timeless. Consequently, it may be difficult to produce interactive request/response-style programs.

## Data types

There are seven types of objects: numbers, booleans, characters, sets, functions (called "fns"), vectors, and strings.

#### Numbers

Numbers, initially anyway, comprise integers (probably longs or bigints) and floats (probably doubles). For simplicity, it would be preferable if a float and an integer with the same numerical value are considered equal in Timeless. The set of numbers thus (conceptually anyway) includes each numerical value only once.

#### Booleans

`true` and `false`, distinct from all other objects.

#### Characters

Characters are boxed Unicode code points. The predefined fn `charToInt` can convert a character to a code point integer, or vice-versa via an equality assertion.

#### Sets

There are both predefined and user-defined sets. Predefined sets include `Obj`, the set of all objects (this is naïve set theory, so we won't worry much about Russell's Paradox), `Num`, `Int`, `Bool`, `Char`, `Set`, `Fn`, `Vec`, and `Str`. Sets are primarily useful in assertions.

Sets are not functions, but can be applied to values in the same way fns are applied, with boolean results. A set can be applied to any value.

#### Functions

Functions ("fns") always have arity one. Higher arity fns are represented by fns returning fns (i.e. currying).

Functions in Timeless normally have only one result value for each value in their domains, but it is possible for Timeless functions to be multi-valued. In a strict sense, such "functions" are actually relations or predicates. An example of such a multi-valued fn is:

`
{a ++ b -> a}
`

#### Vectors

Vectors are similar to fns with domain `0` to `n` (where `n` can be infinity), although vectors are distinct from fns. Vectors can be applied in the same way as fns. `Dom` and `Cod` apply to vectors in the same way they apply to fns.

The predefined fn `vecToFn` can convert a vector to a fn, or vice-versa via an equality assertion.

#### Strings

Strings are similar to vectors of characters, although strings are distinct from vectors (and from fns). Strings can be applied in the same way as vectors or fns. `Dom` and `Cod` apply to strings in the same way they apply to fns.

The predefined fn `strToVec` can convert a string to a vector, or vice-versa via an equality assertion.

## UTF-8 encoding

Timeless source files, and input and output streams to Timeless programs, have UTF-8 encoding. Some syntactic elements in Timeless have both ASCII and non-ASCII [alternative spellings](Timeless-Description#non-ascii-substitutions).

## Number syntax

Number literals consist of an optional sign followed by decimal digits, followed optionally by a decimal point and more decimal digits.

A leading sign character is interpreted by the compiler as a sign (rather than the subtraction or addition operator) only when the sign is preceded by `(`, `[`, `{`, `:`, `->` (or its non-ASCII alternatives), a comma, or an infix operator (perhaps with intervening whitespace).

There is no radix specifier; all numbers are decimal.

## Names

Names may contain any characters (including Unicode characters) except whitespace and `[](){}'".,:+-*/<>=&|!#\` and the non-ASCII syntactic elements of Timeless. Any character may be included in a name by escaping with a preceding backslash. Names are case sensitive. Names can't start with a digit unless escaped with a backslash.

For readability, names with escaped characters could be displayed in editors without the backslashes, perhaps colored to distinguish them from other syntax elements.

There is a special name `_` which indicates that the value at that position in an expression will not be directly referenced elsewhere. Multiple `_`s do not refer to the same value.

By convention, names of sets or fns whose values are sets begin with an upper case letter.

## Character and string syntax

Character literals consist of single quotes surrounding the character itself for all characters including Unicode characters. Three characters have alternative literal forms: `'newline'`, `'space'`, and `'tab'`.

String literals are delimited by double quotes. Any characters, including whitespace and Unicode characters, may be included in a string literal. Within the string literal, double quotes and backslashes are escaped with a preceding backslash.

There is no special syntax for whitespace characters in string literals.

There is no special Unicode escape sequence for either string or character literals because Timeless source files are assumed to have UTF-8 encoding.

## Vector syntax

The literal syntax for vectors is `[<expr>, <expr>, …]`.

## Function definitions

Function literal syntax is `{<clause>, …}`.

`<clause>` is `<key> -> <val>` or `<key> : <such that> -> <val>`. The `->` may be replaced with any of its [non-ASCII alternatives](Timeless-Description#non-ascii-substitutions).

`<such that>` is a boolean-value expression. A missing `<such that>` is `true`.

The compiler puts each clause into _normal_ form by generating new names `<key name>` and `<val name>` and rewriting the clause as

`<key name> : <key name> = <key> && <val name> = <val> && <such that> -> <val name>`.

Because of this rewriting of clause structure, it suffices hereafter to describe only the semantics of clauses in normal form, i.e. whose `<key>` and `<val>` expressions are single unbound names.

When a clause in normal form is applied to a value `v`, the name `<key>` in the `<such that>` expression is bound to the value `v`.

An expression is _well-formed_ if for every function application in the expression the argument is in the domain of the function.

Each clause is effectively a separate function definition. The domain of a clause is all those argument values for which the unbound names in `<such that>` have at least one set of bindings that make the `<such that>` expression both well-formed and true. The domain of a function is the union of the domains of the clauses of the function.

The domain contributions from each clause in a function can overlap (i.e., have non-empty intersection). The first clause wins when more than one clause applies to a value. If a clause fails to apply (i.e. the value is not in the domain of the clause) the next clause is tried. If the final clause fails to apply, the function returns a "fail" message to its caller to indicate that the value is not in the domain of the function. Such "fail" messages can propagate all the way out to the `stdout` expression.

Finding bindings of the unbound names for which the `<such that>` expression is well-formed and true often requires backtracking through the functions and operators used in the `<such that>`. Backtracking can be stopped after a successful binding of the unbound names within a given sub-expression by applying the unary "cut" operator `!` to the sub-expression. The `!` operator is written as if it were a function applied to an expression, but it is only a syntactic device to inform the compiler of where a "cut" should be placed.

In some cases the compiler can determine at compile time (by type checking) that the domain of a clause is empty. In such a case the compiler will generate a "not well-formed" error.

The scope of bindings of the unbound names in a `<such that>` expression extends only to the associated `<val>` in the same clause, not the rest of the function definition.

`<val>` can have multiple values for a given key value.

Note that shadowing is not possible in Timeless. Accidental use of bound names can be avoided in an editor if unbound names are highlighted in some way.

#### Embedded assertions

Given a normalized clause, an embedded membership or equality assertion is an expression of the form `<expr1> <op> <expr2>`, where `<op>` is `<-` or `=`, embedded within the `<such that>` expression. At compile time, such an assertion is replaced in the `<such that>` with `<expr1>`. The `<such that>` expression is then replaced with `<such that> && <expr1> <op> <expr2>`.

When `<op>` is `<-`, the left side can be missing, in which case a name is generated and inserted on the left side before the replacements are done.

This replacement of embedded membership or equality assertions is not performed if an assertion is most proximately embedded in a `&&`, `||` or `not` expression. Assertions of the form `(<op>) <expr1> <expr2>` are also not replaced. Membership expressions of the form `<set expr> <expr>` are also not replaced.

Examples:

<table>
  <tr>
    <th>function or set</th>
    <th>is equivalent to</th>
  </tr>
  <tr>
    <td><code>{&lt;- Int}</code></td>
    <td><code>{n : n &lt;- Int}</code></td>
  </tr>
  <tr>
    <td><code>{n &lt;- Int -> inc n}</code></td>
    <td><code>{n : n &lt;- Int -> inc n}</code></td>
  </tr>
  <tr>
    <td><code>{n &lt;- Int : i = inc n -> i}</code></td>
    <td><code>{n : n &lt;- Int && i = inc n -> i}</code></td>
  </tr>
  <tr>
    <td><code>{[a &lt;- Str, b &lt;- Str] -> a++b}</code></td>
    <td><code>{[a, b] : a &lt;- Str && b &lt;- Str -> a++b}</code></td>
  </tr>
  <tr>
    <td><code>{[a, b] &lt;- [Str, Str] -> a++b}</code></td>
    <td><code>{[a, b] : [a, b] &lt;- [Str, Str] -> a++b}</code></td>
  </tr>
</table>

## Set definitions

Set literal syntax is the same as function syntax, except that clauses omit `-> <val>`.

## Empty function and set

The empty fn is denoted `nil`. The empty set is denoted `{}`.

## Function application

Function application is denoted by adjacency (with intervening whitespace if necessary or desired). Application is left-associative. Parens are only necessary for breaking precedence (so, grouping).

Sets can be applied as if they were functions, returning booleans. A set can be applied to any value.

Vectors and strings can also be applied as if they were functions.

## Infix operators

The infix operators are `+ - * / < > <= >= << >> <- & | -- && || = /= ++ . .. ...`.

`<<` and `>>` and `<-` are subset-of, superset-of and member-of.

The right side of `<-` can be a set, a fn, or a vector. If `f <- g`, where `g` is a fn or vector, then `f` is a fn or vector with the same domain as `g` and such that `f x <- g x` for all `x` in the domain of `f`.

`x <- S` is equivalent to `S x` when `S` is a set, but not when `S` is a function.

`&`, `|`, and `--` are intersection, union, and relative complement of sets.

The union operator `|` can also operate on fns. The domain of `f | g` is the union of the domains of `f` and `g`. When the domains of `f` and `g` overlap, the values of `f` take precedence over those of `g`. This implies that `{<clause1>, <clause2>}` is equivalent to `{<clause1>} | {<clause2>}` for both set and fn literals. Combining fns in this way is particularly useful for writing parser rules.

`|` can also be used to add missing keys to a fn so that it can be passed to another fn. E.g. if the argument to `f` must be a fn with keys `"foo"` and `"bar"`, then a fn `g` which may be missing keys `"foo"` or `"bar"` can be passed as an argument to `f` with some default values for the missing keys as `f (g | {"foo" -> nil, "bar" -> nil})`.

`|` does not allow a set on one side with a function on the other. In the absence of information to the contrary, the compiler will infer that `|` applies to sets, not fns.

`&&`, `||`, and `not` apply only to booleans.

`.` is cons for vectors or strings. `.` is right-associative, so `[a, b, c]` is equivalent to `a.b.c.[]`. If the right side of `.` is a string, the left side must be a character.

`++` is concat for vectors or strings. `++` is right-associative. If one side of `++` is a string, the other must be also.

`++` is predefined, but `concat` could have been defined from `.` as:

```
concat =
{[] -> {v <- Vec -> v},
 "" -> {s <- Str -> s},
 e.v1 <- Vec -> {v2 <- Vec -> e.concat v1 v2},
 e.s1 <- Str -> {s2 <- Str -> e.concat s1 s2}}
```

`..` and `...` generate vectors of integers or characters, inclusive or exclusive of the right-hand value, as in Ruby.

An infix operator can be surrounded by parens for use as a first-class function. E.g. `(-) foo bar` is equivalent to `foo - bar`.

Infix operator expressions of the form `a <op> b` are considered to be curried fn applications of the form `((<op>) a) b` when checking for well-formedness.

## Predefined sets and functions

Predefined sets and fns are built-in to the Timeless compiler, i.e. they are not themselves written in Timeless.

The predefined sets are: `Obj`, `Num`, `Int`, `Bool`, `Char`, `Set`, `Fn`, `Vec`, `Str`.

Predefined fns include:

`Dom` and `Cod` return the domain and codomain of a fn, vector, or string. Often, the codomain will be the range (the image of the domain) but in some cases the range is difficult to compute, so the codomain is the smallest superset of the range that the compiler can easily figure out. The codomain of `a..b` or `a...b` is the set of integers or characters from `a` to `b`, inclusive or exclusive. The codomain of a literal vector or string is exactly the elements of the vector or string.

`len` gives the length of a vector or string, or the cardinality of a set or of the domain of a fn.

`charToInt` converts a character to an Unicode code point integer, or vice-versa via an equality assertion.
`strToVec` converts a string to a vector of characters, or vice-versa.
`vecToFn` converts a a vector to a fn with domain from `0` to `n`, or vice-versa.

`not` inverts a boolean. `not` is predefined, but could have been defined as:

```
not =
{true  -> false,
 false -> true}
```

### Parameterized types

`SetOf` and `VecOf` are fns that are applied to a set and return a set. E.g.:

* `SetOf Num` is the set of sets of numbers
* `SetOf (SetOf Int)` is the set of sets of sets of integers
* `VecOf Int` is the set of vectors with integer values

`SetOf` and `VecOf` are predefined, but could have been defined as:

```
SetOf = {S -> {T : T << S}}
VecOf = {S -> {v <- Vec : Cod v << S}}
```

## Importing definitions from another file

If `#use` is the first token on a line, what follows on the line must be a path to one or more Timeless source or object files. The path can be either absolute or relative to the folder containing the current file. The path may contain globs. The path must not include a `.tl` extension. Not including the extension makes paths simpler, but also allows the compiler to import either source or object files.

Importing a file brings the imported global (top-level) definitions into the current namespace. If a name `foo` is defined in the current file, it does not affect any name `foo` with local scope in an imported file.

## Comments

Characters following a `#` on a line are comments, except for `#use`.

## non-ASCII substitutions

For readability, some syntax elements can be replaced by non-ASCII equivalents:

* `->` `→` (U+2192)
* `->` `↦` (U+21A6)
* `->` `⟶` (U+27F6)
* `->` `⟼` (U+27FC)
* `&` `∩` (U+2229)
* `|` `∪` (U+222A)
* `&&` `∧` (U+2227)
* `||` `∨` (U+2228)
* `/=` `≠` (U+2260)
* `<=` `≤` (U+2264)
* `>=` `≥` (U+2265)
* `<<` `⊂` (U+2282)
* `<<` `⊆` (U+2286)
* `>>` `⊃` (U+2283)
* `>>` `⊇` (U+2287)
* `<-` `∈` (U+2208)
* `<-` `∊` (U+220A)

## Programs

A program is a file of global (top-level) definitions of the form `<unbound name> = <expression>`. The bindings are order-independent.

There is a pre-defined name `stdin`, which is bound to a lazy string of indefinite length, potentially infinite.

Each program must define the name `stdout`, e.g. `stdout = <some expression involving stdin>`. There is an implicit cut operator `!` applied to the definition of `stdout`, so that `stdout` has only a single value.

## Parser combinators

Parser combinators are considered the normal facility in Timeless for reducing or transforming vectors, e.g. transforming stdin to stdout. Functions or sets defined with `<key>` or `<such that>` expressions involving `++` recognize matching inputs via backtracking search at run time.

Parser rules defined as sets can only recognize vectors, whereas parser rules defined as functions can recognize and reduce or transform vectors.

The type of a `<key>` or `<such that>` expression defined with `++` is more general at compile time than at run time. At compile time the type inferred for `++` is just `Str` or `VecOf <some type>`. At run time, backtracking search determines whether such a clause succeeds.

#### Example: a combinatorial parser recognizer for Lisp S-expressions:

```
AlphaChar     = Cod('a'..'z' ++ 'A'..'Z')
AlphanumChar  = AlphaChar | Cod('0'..'9')
WSChar        = {'space', 'tab', 'newline'}
Alphanum      = {"", <-AlphanumChar . <-Alphanum}
Symbol        = {<-AlphaChar . <-Alphanum}
WS            = {<-WSChar . "", <-WSChar . <-WS)}
```

```
S\-expr = WS | Symbol | {"(" ++ <- Rep\* S\-expr ++ ")"}
```

```
Rule = SetOf Str
```

```
Rep\* =
{R <- Rule ->
 {"", <-R ++ <- Rep\* R}
}
```

```
Rep\+ =
{R <- Rule ->
 {<-R ++ <- Rep\* R}
}
```

```
stdout =
{<- Rep\+ S\-expr -> "match",
 <-Str            -> "no match"
}
stdin
```

#### Example: a combinatorial parser for Lisp S-expressions that builds an AST:

```
AlphaChar     = Cod('a'..'z' ++ 'A'..'Z')
AlphanumChar  = AlphaChar | Cod('0'..'9')
WSChar        = {'space', 'tab', 'newline'}
Alphanum      = {"", <-AlphanumChar . <-Alphanum}
Symbol        = {<-AlphaChar . <-Alphanum}
WS            = {<-WSChar . "", <-WSChar . <-WS)}
```

```
s\-expr =
{<-WS -> [],
 sym <- Symbol -> [sym],
 "(" ++ body ++ ")" -> [rep\* s\-expr body]
}
```

```
AST = Symbol | VecOf AST
```

```
Rule =
{r :
 Dom r << Str &&
 Cod r << AST
}
```

```
rep\* =
{r <- Rule ->
 {"" -> []} | rep\+ r
}
```

```
rep\+ =
{r <- Rule ->
 {s1 ++ s2 ->
  r s1 ++ rep\* r s2
 }
}
```

The generated AST is ignored in this definition of `stdout`:

```
stdout =
{s : ast = rep\+ s\-expr s -> "match",
 <-Str                     -> "no match"
}
stdin
```

which is equivalent to:

```
stdout =
{<- Dom(rep\+ s\-expr) -> "match",
 <-Str                 -> "no match"
}
stdin
```

#### Example: a combinatorial parser for recognizing strings whose length is composite, where all the characters are the same. Also works for the concatenation of a composite number of repeated strings.

```
Rep\* = {s -> {"", s ++ <- Rep\* s}}
Rep\+ = {s -> {s ++ <- Rep\* s}}

CompositeLength =
{s ++ <- Rep\+ s : len s > 1}
```

Alternatively,

```
CompositeLength =
{s ++ s ++ <- Rep\* s : len s > 1}
```

```
stdout =
{<-CompositeLength -> "composite",
 <-Str             -> "not composite"
}
stdin
```

## More examples

```
stdout = "Hello, world!"
```

```
Nat = {n <- Int : n>=0}
```

```
dec = {x -> x-1}
```

```
fact =
{0 -> 1,
 n <- Int : n>0 -> n * fact(dec n)
}
```

Note that the compiler has to know that `dec` applied to an integer is an integer, to prove well-formedness. This despite `dec` being defined on all numbers.

```
first =
{e.r -> e}
```

```
rest =
{e.r -> r}
```

Three equivalent definitions of `second`:

```
second =
{e1.e2.r -> e2}
```

```
second =
{s : len s >= 2 -> first(rest s)}
```

Unlike Clojure, fns such as `first` and `rest` require vectors or strings of length >= 1. In general, Timeless fns have the smallest domain possible, to allow better well-formedness checking.

The Timeless compiler can infer that `s` has length >= 2 from the domains of `first` and `rest`, so the definition of `second` can be simply:

```
second =
{s -> first(rest s)}
```

```
intToChar =
{n = charToInt c -> c}
```

```
vecToStr =
{v = strToVec s -> s}
```

```
FnToVec =
{f = vecToFn v -> v}
```

`.` is the cons operator, but `cons` could have been defined from `++` as:

```
cons =
{e -> {r <- Vec -> [e] ++ r,
       r <- Str -> vecToStr [e] ++ r}}
```

```
map =
{f ->
 {e.r -> f e . map f r}}
```

```
filter =
{pred ->
 {[]           -> [],
  e.r : pred e -> e . filter pred r,
  e.r          -> filter pred r}}
```

Alternatively:

```
filter =
{pred :
 f =
  {[]           -> [],
   e.r : pred e -> e . f r,
   e.r          -> f r}
 -> f}
```

```
identity = {x -> x}
```

```
take =
{0 -> [],
 n ->
 {s -> first s ++ take (dec n) (rest s)}}
```

```
implies =
{p -> {q -> not p && q}}
```

`Image` applied to a set `S` and a fn `f` returns the image of `S` under `f`:

```
Image =
{S <- Set -> {f -> Cod {S x -> f x}}}
```
