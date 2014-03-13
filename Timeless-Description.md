Timeless is a side effect-free, functional, non-strict, dynamically-typed language. Syntax and semantics are inspired by naïve set theory, by other functional languages including Haskell and Clojure, and by Prolog.

Timeless is designed to have very simple and very clean syntax and semantics. One of the guiding principles of Timeless is that the compiler will gradually become more sophisticated over time, while maintaining backward compatibility. This doesn't necessarily mean the language specification will become more complicated, just that the compiler will understand more complicated expressions as the compiler improves.

Because Timeless is side effect-free and non-strict, the compiler is free to lazily evaluate expressions, and to make any substitutions of expressions with other provably-equivalent expressions.

No monad facility is currently planned for Timeless. Consequently, it may be difficult to produce interactive request/response-style programs.

## Data types

Conceptually, there are five types of objects: numbers, characters, booleans, sets, and functions (called "fns"). Everything else is made from those five types.

#### Numbers

Numbers, initially anyway, comprise integers (probably longs or bigints) and floats (probably doubles). For simplicity, it would be preferable if a float and an integer with the same numerical value are considered equal in Timeless. The set of numbers thus (conceptually anyway) includes each numerical value only once.

#### Characters

Characters are boxed Unicode code points.

#### Booleans

`true` and `false`, distinct from all other objects.

#### Sets

There are both predefined and user-defined sets. Predefined sets include `Obj`, the set of all objects (this is naïve set theory, so we won't worry much about Russell's Paradox), `Num`, `Int`, `Bool`, `Char`, `Str`, `Set`, `Vec`, and `Fn`. Sets are primarily useful in assertions.

Sets are not functions, but can be applied to values in the same way fns are applied, with boolean results. A set can be applied to any value.

#### Functions

Functions ("fns") always have arity one. Higher arity fns are represented by fns returning fns (i.e. currying).

#### Vectors

Vectors are functions with domain `0` to `n`, where `n` can be infinity. Strings are vectors of characters. The actual runtime representation of a vector is up to the compiler.

#### Strings

Strings are vectors of characters.

## UTF-8 encoding

Timeless source files, and input and output streams to Timeless programs, have UTF-8 encoding. Some syntactic elements in Timeless have both ASCII and non-ASCII [alternative spellings](Timeless-Description#non-ascii-substitutions).

## Number syntax

Number literals consist of an optional sign followed by decimal digits, followed optionally by a decimal point and more decimal digits.

A leading sign character is interpreted by the compiler as a sign (rather than the subtraction or addition operator) only when the sign is preceded by `(`, `[`, `{`, `:`, `->` (or its non-ASCII alternatives), a comma, or an infix operator (perhaps with intervening whitespace).

There is no radix specifier; all numbers are decimal.

## Names

Names may contain any characters (including Unicode characters) except whitespace and `[](){}'".,:+-*/<>=&|#` and the non-ASCII syntactic elements of Timeless. Any character may be included in a name by escaping with a preceding backslash. Names are case sensitive. Names can't start with a digit unless escaped with a backslash.

For readability, names with escaped characters could be displayed in editors without the backslashes, perhaps colored to distinguish them from other syntax elements.

By convention, names of sets or fns whose values are sets begin with an upper case letter.

## Character and string syntax

Character literals consist of single quotes surrounding the character itself for all characters including Unicode characters. Three characters have alternative literal forms: `'newline'`, `'space'`, and `'tab'`.

String literals are delimited by double quotes. Any characters, including whitespace and Unicode characters, may be included in a string literal. Within the string literal, double quotes and backslashes are escaped with a preceding backslash.

There is no special syntax for whitespace characters in string literals.

There is no special Unicode escape sequence for either string or character literals because Timeless source files are assumed to have UTF-8 encoding.

## Vector syntax

The literal syntax for vectors (other than strings) is `[<expr>, <expr>, …]`.

## Function definitions

Function literal syntax is `{<clause>, …}`.

`<clause>` is `<key> -> <val>` or `<key> : <such that> -> <val>`. The `->` may be replaced with any of its [non-ASCII alternatives](Timeless-Description#non-ascii-substitutions).

Each clause is effectively a separate function definition. The domain contributions from each clause can overlap (i.e., have non-empty intersection). The first clause wins when more than one clause matches a value.

`<key>` is an expression involving zero or more unbound names. Without the optional `<such that>`, the domain of the clause is all possible values of `<key>` where the unbound names are bound to values that make `<key>` well-formed. ("Well-formed" means functions are applied only to objects in their domains.) The scope of the bindings includes the `<val>` expression, which specifies the value of the fn clause when applied to an object in the domain of the clause.

Binary operator expressions of the form `a <op> b` are considered to be curried fn applications of the form `((<op>) a) b` when checking for well-formedness.

The compiler only allows `<key>` expressions that are "patterns", where a pattern is: a name, a constant expression (i.e. with no unbound names), a vector literal of patterns, a function literal whose keys are constant expressions and values are patterns, a `++` or `.` operation whose arguments are patterns, or a membership assertion whose right expression is constant and whose left expression is either a pattern or missing.

The optional `<such that>` boolean expression is an assertion that restricts the possible values of the unbound names in `<key>`. The `<such that>` assertion can contain sub-assertions joined by `&&`.

The `<such that>` assertion can bind additional names via equality sub-assertions. Patterns (as defined above) with unbound names can appear on either side of an equality sub-assertion. The compiler will perform a simple form of unification of such assertions by attempting to order them so that the bindings make sense. For example, `{x : a = {"foo" -> b} && x = {"bar" -> a} -> b}`, where `a` and `b` are unbound outside of the expression, makes sense only if the second sub-assertion generates a binding for `a`, and the first sub-assertion uses the bound value of `a` to generate a binding for `b`.

The scope of bindings from the `<key>` and `<such that>` expressions extends only to the associated `<val>` in the same clause, not the rest of the fn definition.

Note that shadowing is not possible in Timeless. Accidental use of bound names can be avoided in an editor if unbound names in `<key>` and `<such that>` expressions are colored.

Currently, `<key>` or `<such that>` expressions with unbound names that have more than one possible binding for a given domain value are disallowed, except for expressions containing `++`. E.g. a key expression of `a+b`, where `a` and `b` are unbound, is disallowed. Eventually such expressions may be allowed via some type of [constraint programming](http://en.wikipedia.org/wiki/Constraint_programming) system, just as expressions involving `++` are resolved at run time with a [backtracking mechanism](Timeless-Description#parser-combinators).

#### Assertions in keys

At compile time, membership assertions in `<key>` of the form `[<pattern>] <- <expr>` are replaced in the `<key>` with `<pattern>` (or with a new name if a pattern is missing) and added as sub-assertions to the `<such that>` expr.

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

#### Flow of control

Before code generation, the compiler moves the `<key>` and `<val>` expressions into the `<such that>` as equality sub-assertions, and attempts to reorder all the sub-assertions so that names are bound before they are referenced.

At run time, when a function is called, control is given to the first clause and proceeds through each sub-assertion in turn. If any assertion is false, or any application is not well-formed, the clause determines that the input value is not in its domain, and yields control to the next clause. If the final clause determines that the input value is not in its domain, the function returns a "not well-formed" message to its caller.

The "not well-formed" messages can propagate all the way to the `stdout` function.

#### Type inference

In some cases, the compiler might infer through static type analysis that additional membership assertions would avoid "not well-formed" messages. In such cases the assertions are added silently. An added benefit of such type analysis is that in some cases the compiler may be able to detect and warn when the domain of a clause is empty.

## Set definitions

Set literal syntax is the same as function syntax, except that clauses omit `-> <val>`.

## Empty function and set

The empty fn is denoted `nil` or `[]` or `""`. `[]` and `""` are equal to `nil`, but carry the connotation of vector and string for purposes of type inference.

The empty set is denoted `{}`.

## Function application

Function application is denoted by adjacency (with intervening whitespace if necessary or desired). Application is left-associative. Parens are only necessary for breaking precedence (so, grouping).

Sets can be applied as if they are functions, returning booleans. A set can be applied to any value.

## Infix operators

The infix operators are `+ - * / < > <= >= << >> <- & | -- && || = /= ++ . .. ...`.

`<<` and `>>` and `<-` are subset-of, superset-of and member-of.

The right side of `<-` can be either a set or a fn. If `f <- g`, where `g` is a fn, then `f` is a fn with the same domain as `g` and such that `f x <- g x` for all `x` in the domain of `f`.

`x <- S` is equivalent to `S x` when `S` is a set, but not when `S` is a function.

`&`, `|`, and `--` are intersection, union, and relative complement of sets.

The union operator `|` can also operate on fns. The domain of `f | g` is the union of the domains of `f` and `g`. When the domains of `f` and `g` overlap, the values of `f` take precedence over those of `g`. This implies that `{<clause1>, <clause2>}` is equivalent to `{<clause1>} | {<clause2>}` for both set and fn literals. Combining fns in this way is particularly useful for writing parser rules.

`|` can also be used to add missing keys to a fn so that it can be passed to another fn. E.g. if the argument to `f` must be a fn with keys `"foo"` and `"bar"`, then a fn `g` which may be missing keys `"foo"` or `"bar"` can be passed as an argument to `f` with some default values for the missing keys as `f (g | {"foo" -> nil, "bar" -> nil})`.

`|` does not allow a set on one side with a function on the other. In the absence of information to the contrary, the compiler will infer that `|` applies to sets, not fns.

`&&`, `||`, and `not` apply only to booleans.

`.` is vector cons. `.` is right-associative, so `[a, b, c]` is equivalent to `a.b.c.[]`.

`++` is vector concat. `++` is right-associative. If the compiler has proved that one side of `++` is a particular type of vector (such as string), the compiler is allowed to infer that the other side is the same type. A literal empty string is treated by the compiler as a string for the purpose of type inference, despite that formally `"" = []`.

`++` is predefined, but `concat` could have been defined from `.` as:

```
concat =
{[]   -> {v -> v},
 e.v1 -> {v2 -> e.concat v1 v2}}
```

`..` and `...` generate vectors of integers or characters, inclusive or exclusive of the right-hand value, as in Ruby.

An infix operator can be surrounded by parens for use as a first-class function. E.g. `(-) foo bar` is equivalent to `foo - bar`.

## Predefined sets and functions

Predefined sets and fns are built-in to the Timeless compiler, i.e. they are not themselves written in Timeless.

The predefined sets are: `Obj`, `Num`, `Int`, `Bool`, `Char`, `Str`, `Set`, `Vec`, `Fn`.

Predefined fns include:

`Dom` and `Cod` return the domain and codomain of a fn, respectively. Often, the codomain will be the range (the image of the domain) but in some cases the range is difficult to compute, so the codomain is the smallest superset of the range that the compiler can easily figure out. The codomain of `a..b` or `a...b` is the set of integers or characters from `a` to `b`, inclusive or exclusive. The codomain of a literal vector is exactly the elements of the vector.

`len` gives the cardinality of a set or of the domain of a fn, including vectors and strings. (Therefore acts as a length function for vectors.)

`char` gives the character with a given Unicode code point.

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

Each program must define the name `stdout`, e.g. `stdout = <some expression involving stdin>`.

## Parser combinators

Parser combinators are considered the normal facility in Timeless for reducing or transforming vectors, e.g. transforming stdin to stdout. Functions or sets defined with key expressions involving `++` recognize matching inputs via backtracking search at run time.

Parser rules defined as sets can only recognize vectors, whereas parser rules defined as functions can recognize and reduce or transform vectors.

The type of a key expression defined with `++` is more general at compile time than at run time. At compile time the type inferred for `++` is simply `VecOf <some type>`. At run time, a clause first checks the more general type, dropping to the next clause if the check fails, and otherwise runs the backtracking search (collecting results while searching), dropping to the next clause if the search fails.

#### Example: a combinatorial parser recognizer for Lisp S-expressions:

```
AlphaChar     = Cod('a'..'z' ++ 'A'..'Z')
AlphanumChar  = AlphaChar | Cod('0'..'9')
WSChar        = {'space', 'tab', 'newline'}
Alphanum      = {"", <-AlphanumChar . <-Alphanum}
Symbol        = {<-AlphaChar . <-Alphanum}
WS            = {[<-WSChar], <-WSChar . <-WS)}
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
WS            = {[<-WSChar], <-WSChar . <-WS)}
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

Unlike Clojure, fns such as `first` and `rest` require vectors of length >= 1. In general, Timeless fns have the smallest domain possible, to allow better well-formedness checking.

The Timeless compiler can infer that `s` has length >= 2 from the domains of `first` and `rest`, so the definition of `second` can be simply:

```
second =
{s -> first(rest s)}
```

`.` is the cons operator, but `cons` could have been defined from `++` as:

```
cons =
{x -> {r -> [x]++r}}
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
