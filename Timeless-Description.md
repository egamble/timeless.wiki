Timeless is a side effect-free, functional, non-strict, strongly-typed language. Syntax and semantics are inspired by naïve set theory, and by other functional languages including Haskell and Clojure.

Timeless is designed to have very simple and very clean syntax and semantics. One of the guiding principles of Timeless is that the compiler will gradually become more sophisticated over time, while maintaining backward compatibility. This doesn't necessarily mean the language specification will become more complicated, just that the compiler will understand more complicated expressions as the compiler improves.

A fixed property of Timeless is that the compiler must be able to prove that all expressions are well-formed, i.e. in each function application, the range of the argument must be a subset of the domain of the applied function. This should prevent runtime exceptions except for resource depletion. Some well-formed expressions may be rejected by the compiler initially, but eventually accepted as the compiler improves.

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

There are both predefined and user-defined sets. Predefined sets include `Obj`, the set of all objects (this is naïve set theory, so we won't worry much about Russell's Paradox), `Num`, `Int`, `Bool`, `Char`, `Str`, `Set`, `Seq`, and `Fn`. Sets are primarily useful in assertions.

Sets are not functions, but can be applied to values in the same way fns are applied, with boolean results. A set can be applied to any value.

#### Functions

Functions ("fns") always have arity one. Higher arity fns are represented by fns returning fns (i.e. currying).

#### Sequences

Sequences (called "seqs") are functions with domain `0` to `n`, where `n` can be infinity. Strings are seqs of characters. The actual runtime representation of a seq is up to the compiler.

#### Strings

Strings are seqs of characters.

## Well-formedness

For each fn application, the compiler will attempt to check whether the range of the argument is a subset of the domain of the fn or operator. There are three outcomes: yes, no and indeterminate. If the outcome is no, a "not well-formed" error is produced. If the outcome is indeterminate (i.e. the compiler can't prove either way) a "can't prove well-formedness" error is produced. Over time the compiler may improve so that fewer expressions have indeterminate outcomes, and in particular more well-formed expressions are accepted.

Examples of expressions that are syntactically and semantically correct and well-formed, but not yet accepted by the compiler, include functions with dependent types such as:

`{[a, b] : a < b -> b - a}`

In some cases the compiler may be able to prove well-formedness without proving that evaluation will halt.

Binary operator expressions of the form `a <op> b` are considered to be curried fn applications of the form `((<op>) a) b` when checking for well-formedness.

## UTF-8 encoding

Timeless source files, and input and output streams to Timeless programs, have UTF-8 encoding.

## Number syntax

Number literals consist of an optional sign followed by decimal digits, followed optionally by a decimal point and more decimal digits.

A leading sign character is interpreted by the compiler as a sign (rather than the subtraction or addition operator) only when the sign is preceded by `(`, `[`, `{`, `:`, `->`, a comma, or an infix operator (perhaps with intervening whitespace).

There is no radix specifier; all numbers are decimal.

## Names

Names are alphanumeric plus underscore and are case sensitive. Names can't start with a digit.

There is a special name `_` which indicates that the value at that position will not be directly referenced elsewhere. Multiple `_`s in the same expression or clause do not refer to the same value.

Names may contain any characters (including Unicode characters) when surrounded by single quotes. In quoted names, single quotes and backslashes are escaped with a preceding backslash. A quoted name may comprise the same characters as an operator with no conflict. E.g., `'+'` is not the same as the operator `+`.

There is one enforced naming rule. A "setish" value is either a set or a fn whose values are setish. Names can be bound to setish values if and only if they start with an upper case letter. The compiler takes advantage of this rule in recognizing type assertions in `<key>` expressions. Currently the compiler only understands setish fns that have a fixed "arity", i.e. that must be applied a fixed number of times (regardless of the argument values) before returning a set.

## Character and string syntax

Character literals consist of a backslash followed by the character itself for all characters including Unicode characters. Three characters have alternative literal forms: `\newline`, `\space`, and `\tab`.

String literals are delimited by double quotes. Any characters, including whitespace and Unicode characters, may be included in a string literal. Within the string literal, double quotes and backslashes are escaped with a preceding backslash.

There is no special syntax for whitespace characters in string literals.

There is no special Unicode escape sequence for either string or character literals because Timeless source files are assumed to have UTF-8 encoding.

## Seq syntax

The literal syntax for seqs (other than strings) is `[<exp>, <exp>, …]`.

## Function definitions

Function literal syntax is `{<clause>, …}`.

`<clause>` is `<key> [ : <such that> ] -> <val>`.

Each clause is effectively a separate function definition. The domain contributions from each clause can overlap (i.e., have non-empty intersection). The first clause wins when more than one clause matches a value.

`<key>` is an expression involving zero or more unbound names. Without the optional `<such that>`, the domain of the clause is all possible values of `<key>` where the unbound names are bound to values that make `<key>` well-formed. The scope of the bindings includes the `<val>` expression, which specifies the value of the fn clause when applied to an object in the domain of the clause.

The optional `<such that>` boolean expression is an assertion that restricts the possible values of the unbound names in `<key>`. The `<such that>` assertion can contain sub-assertions joined by `&&`. The `<such that>` assertion can bind additional names via equality sub-assertions. To avoid ambiguity, unbound names must appear within the left-hand expression of an equality sub-assertion to be bound.

Note that shadowing is not possible in Timeless.

The scope of the bindings extend only to the associated `<val>` in the clause, not the rest of the fn definition.

#### Binding strategy

When a fn is applied, only one set of bindings for a given key object is found, even if several are possible. E.g. for the key expr `a + b` where `a` and `b` are unbound, only one set of bindings of `a` and `b` will be found for a given sum. It is unspecified, but deterministic, which set of bindings will be found.

For some `<key>` and `<such that>` expressions, the compiler may be able to prove they are well-formed, but still reject them if a strategy for binding the unbound names can't be devised.

#### Assertions as keys

As a notational convenience, certain assertions can appear in the `<key>` expr in place of a name or destructuring pattern. Such assertions are expressions of the form `<set exp> <pattern>` where `<set exp>` is a set-valued expression containing no unbound names and `<pattern>` is a destructuring pattern, i.e. an unbound name or a literal expression containing only destructuring patterns. At compile time, such assertions are replaced in the `<key>` with their `<pattern>`s, and added as sub-assertions to the `<such that>` expr.

The naming rule that capitalized names are bound only to setish values helps the compiler recognize assertions in a `<key>` expr.

Examples of assertions as keys:

1. `{Int n -> inc n}` equivalent to `{n : Int n -> inc n}`
2. `{Int n : i = inc n -> i}` equivalent to `{n : Int n && i = inc n -> i}`
3. `{[Str a, Str b] -> a ++ b}` equivalent to `{[a, b] : Str a && Str b -> a ++ b}`

#### Type inference

In some cases, the compiler may be able to infer that additional assertions are needed to restrict the domain of the clause sufficiently to make the `<val>` expression, or any assertions in the `<key>` or `<such that>`, well-formed. In these cases, the necessary assertions are added silently.

Such type inference makes most simple type assertions unnecessary.

Examples:

1. `{Bool p -> {Bool q -> not p && q}}` can be written `{p -> {q -> not p && q}}`.
2. `{Seq s : size s >= 2 -> first (rest s)}` can be written `{s -> first (rest s)}`.
3. `{Num n : n < 1 -> 0}` can be written `{n : n < 1 -> 0}`.

In the absence of information to the contrary, the compiler will infer that the left-hand value of an application is a fn, not a set.

## Set definitions

Set literal syntax is the same as function syntax, except that clauses omit `-> <val>`.

## Empty function and set

The empty fn is denoted `nil` or `[]` or `""`. `[]` and `""` are equal to `nil`, but carry the connotation of seq and string for purposes of type inference.

The empty set is denoted `{}`.

## Function application

Function application is denoted by adjacency (with intervening whitespace if necessary or desired). Application is left-associative. Parens are only necessary for breaking precedence (so, grouping).

Sets can be applied as if they are functions, returning booleans.

## Infix operators

The infix operators are `+ - * / < > <= >= << >> & | -- && || = /= ++ . .. ...`.

`<<` and `>>` are subset and superset.

`&`, `|`, and `--` are intersection, union, and relative complement of sets.

The union operator `|` can also operate on functions. The domain of `f | g` is the union of the domains of `f` and `g`. When the domains of `f` and `g` overlap, the values of `f` take precedence over those of `g`. This implies that `{<clause1>, <clause2>}` is equivalent to `{<clause1>} | {<clause2>}` for both set and function literals. Combining functions in this way is particularly useful for writing parser combinators.

`|` can also be used to add missing keys to a fn so that it can be passed to another fn. E.g. if the argument to `f` must be a fn with keys `"foo"` and `"bar"`, then a fn `g` which may be missing keys `"foo"` or `"bar"` can be passed as an argument to `f` with some default values for the missing keys as `f (g | {"foo" -> nil, "bar" -> nil})`.

`|` does not allow a set on one side with a function on the other. In the absence of information to the contrary, the compiler will infer that `|` applies to sets, not fns.

`&&`, `||`, and `not` apply only to booleans.

`++` is seq concat. If the compiler has proved that one side of `++` is a particular type of seq (such as string), the compiler is allowed to infer that the other side is the same type. A literal empty string is treated by the compiler as a string for the purpose of type inference, despite that formally `"" = []`.

`.` is seq cons. `.` is right-associative, so `[a, b, c]` is equivalent to `a.b.c.[]`.

`..` and `...` generate seqs of integers or characters, inclusive or exclusive of the right-hand value, as in Ruby.

An infix operator can be surrounded by parens for use as a first-class function. E.g. `(-) foo bar` is equivalent to `foo - bar`.

## Predefined sets and functions

Predefined sets and fns are built-in to the Timeless compiler, i.e. they are not themselves written in Timeless.

The predefined sets are: `Obj`, `Num`, `Int`, `Bool`, `Char`, `Str`, `Set`, `Seq`, `Fn`.

Predefined fns include:

`Dom` and `Cod` return the domain and codomain of a fn, respectively. Often, the codomain will be the range (the image of the domain) but in some cases the range is difficult to compute, so the codomain is some superset of the range.

`size` gives the size of a set or of the domain of a fn, including seqs and strings. (Therefore acts as a length function for seqs.)

`char` gives the character with a given Unicode code point.

`not` inverts a boolean. `not` is predefined, but could have been defined as:

```
not =
{true  -> false,
 false -> true}
```

### Parameterized types

`SetOf` and `SeqOf` are fns that are applied to a set and return a set. E.g.:

* `SetOf Num` is the set of sets of numbers
* `SetOf (SetOf Int)` is the set of sets of sets of integers
* `SeqOf Int` is the set of seqs with integer values

`SetOf` and `SeqOf` are predefined, but could have been defined as:

```
SetOf = {S -> {T : T << S}}
SeqOf = {S -> {Seq s : Cod s << S}}
```

### Cartesian product

`X` applied to a set-valued fn `g` gives the Cartesian product of `g`, i.e. the set of all fns `f` where `Dom f = Dom g` and `f x` is a member of `g x` for every `x` in `Dom f`. E.g.:

```
X [Int, Char] [1, \a] = true
X {"foo" -> Int, "bar" -> Char} {"foo" -> 1, "bar" -> \a} = true
```

`X` is predefined, but could have been defined as:

```
X =
{g : Cod g << Set ->
 {f : Dom f = Dom g && Dom f = {x : (g x) (f x)}}}
```

This definition is probably too obscure for realistic Timeless compilers to deal with.

## No conditionals

No if-then-else function is provided, because in many cases the "then" and "else" expressions can't be simultaneously well-formed.

## Parser combinators

Parser combinators are considered the normal facility for reducing or transforming sequences, e.g. transforming stdin to stdout. Functions or sets defined with `<key>` expressions involving `.` or `++` can do backtracking at runtime via a stack machine.

Parser combinators defined as sets can only recognize sequences, whereas parser combinators defined as functions can recognize and reduce or transform sequences.

To ensure well-formedness for parser combinator functions, the initial function or set to be applied to a sequence must be defined with a final clause that accepts all sequences from some simply-defined set, such as the set of strings.

Timeless doesn't use regular expressions as compile-time well-formedness guarantees for regexs would be difficult, and the parser combinator system is an effective replacement for them.

Example: a parser combinator recognizer for Lisp s-expressions:

```
Alpha = Cod (\a..\z ++ \A..\Z)
Alphanum = Alpha | Cod (\0..\9)
WS = {\space, \tab, \newline}
```

```
AlphanumStr =
{"",
 Alphanum _ . AlphanumStr _}
```

```
SymStr =
{Alpha _ . AlphanumStr _}
```

```
WSStr =
 {[WS _],
  WS _ . WSStr _}
```

```
S_exp =
 WSStr |
 SymStr |
 {"(" ++ 'Rep*' S_exp _ ++ ")"}
```

```
'Rep*' =
{SetOf Seq rule ->
 {[],
  rule _ ++ 'Rep*' rule _}}
```

```
'Rep+' =
{SetOf Seq rule ->
 {rule _,
  rule _ ++ 'Rep+' rule _}}
```

```
stdout =
 {S_exp _ -> "match",
          -> "no match"}
 stdin
```

## Comments

Characters following a `#` on a line are comments.

## Unicode substitutions

For readability, some syntax elements can be replaced by Unicode equivalents:

* `->` `→` (U+2192)
* `&` `∩` (U+2229)
* `|` `∪` (U+222A)
* `&&` `∧` (U+2227)
* `||` `∨` (U+2228)
* `/=` `≠` (U+2260)
* `<=` `≤` (U+2264)
* `>=` `≥` (U+2265)
* `<<` `⊂` (U+2282)
* `>>` `⊃` (U+2283)

## Programs

A program is a file of binding assertions of the form `<unbound name> = <expression>`. The bindings are order-independent.

There is a pre-defined name `stdin`, which is bound to a string of indefinite length, potentially infinite. (Treated by the compiler as a lazy sequence.)

Each program must define the name `stdout`, e.g. `stdout = <some expression involving stdin>`.

## More examples

```
stdout = "Hello, world!"
```

```
Nat = {Int n : n >= 0}
```

```
dec = {x -> x - 1}
```

```
fact =
{0 -> 1,
 Int n : n > 0 -> n * fact (dec n)
}
```

Note that the compiler has to know that `dec` applied to an integer is an integer, to prove well-formedness. This despite `dec` being defined on all numbers.

```
first =
{e._ -> e}
```

```
rest =
{_.r -> r}
```

Three equivalent definitions of `second`:

```
second =
{_.e._ -> e}
```

```
second =
{s : size s >= 2 -> first (rest s)}
```

Unlike Clojure, fns such as `first` and `rest` require seqs of length >= 1. In general, Timeless fns have the smallest domain possible, to allow better well-formedness checking.

The Timeless compiler can infer that `s` has length >= 2 from the domains of `first` and `rest`, so the definition of `second` can be simply:

```
second =
{s -> first (rest s)}
```

`.` is the cons operator, but `cons` could have been defined from `++` as:

```
cons =
{x -> {r -> [x] ++ r}}
```

```
map =
{f ->
 {e.r -> f e . map f r}}
```

```
filter =
{pred ->
 {e.r : pred e -> e . filter pred r,
  _.r -> filter pred r}}
```

```
implies =
{p -> {q -> not p && q}}
```

`Image` applied to a set `S` and a fn `f` returns the image of `S` under `f`:

```
Image =
{Set S -> {f -> Cod {S x -> f x}}}
```
