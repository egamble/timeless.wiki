Timeless is a functional, side effect-free, [non-strict](http://en.wikipedia.org/wiki/Strict_programming_language) language. The syntax and semantics of Timeless are inspired by mathematical notation, by naïve set theory, by other functional languages including Haskell, and by Prolog.

Because Timeless is side effect-free and non-strict, the compiler is free to lazily evaluate expressions, and to make any substitutions of expressions with other provably-equivalent expressions.

Type checking in Timeless is dynamic because types are specified with assertions involving first-class objects such as sets.

# Table of Contents

* [Table of Contents](#table-of-contents)
* [Data types](#data-types)
  * [Numbers](#numbers)
  * [Booleans](#booleans)
  * [Characters](#characters)
  * [Functions](#functions)
  * [Sequences](#sequences)
  * [Strings](#strings)
  * [Sets](#sets)
  * [Tuples](#tuples)
* [Syntax](#syntax)
  * [UTF-8 encoding](#utf-8-encoding)
  * [Atom separation](#atom-separation)
  * [Names](#names)
  * [Number syntax](#number-syntax)
  * [Character and string syntax](#character-and-string-syntax)
  * [Sequence syntax](#sequence-syntax)
  * [Tuple syntax](#tuple-syntax)
  * [Function comprehension syntax](#function-comprehension-syntax)
  * [Set comprehension syntax](#set-comprehension-syntax)
  * [Empty function](#empty-function)
  * [Application syntax](#application-syntax)
  * [Operator syntax](#operator-syntax)
    * [Using operators as prefix functions](#using-operators-as-prefix-functions)
    * [Partial application of operators](#partial-application-of-operators)
    * [Predefined operators](#predefined-operators)
    * [User-defined operators](#user-defined-operators)
    * [Precedence and associativity table](#precedence-and-associativity-table)
  * [Comments](#comments)
* [Semantics](#semantics)
  * [Application semantics](#application-semantics)
  * [Set membership semantics](#set-membership-semantics)
  * [Function comprehension semantics](#function-comprehension-semantics)
    * [Function comprehensions with single patterns](#function-comprehensions-with-single-patterns)
    * [Function comprehensions with multiple patterns](#function-comprehensions-with-multiple-patterns)
    * [Clauses with no patterns](#clauses-with-no-patterns)
  * [Set comprehension semantics](#set-comprehension-semantics)
  * [Shadowing and closures](#shadowing-and-closures)
  * [Embedded assertions](#embedded-assertions)
  * [Binding of names](#binding-of-names)
  * [Evaluation and backtracking](#evaluation-and-backtracking)
  * [Type checking and inference](#type-checking-and-inference)
  * [Type policy](#type-policy)
* [Predefined functions](#predefined-functions)
  * [Predefined sets](#predefined-sets)
  * [Predefined infix functions](#predefined-infix-functions)
    * [Cons](#cons)
    * [Concatenation](#concatenation)
    * [Union and intersection](#union-and-intersection)
    * [Recursive union and intersection](#recursive-union-and-intersection)
    * [Restricted constant function](#restricted-constant-function)
    * [Sets of functions](#sets-of-functions)
    * [Numeric comparison](#numeric-comparison)
    * [Set comparison](#set-comparison)
    * [Boolean operators](#boolean-operators)
  * [Predefined prefix functions](#predefined-prefix-functions)
    * [Numeric negation](#numeric-negation)
    * [Domain and image](#domain-and-image)
    * [Cardinality](#cardinality)
    * [Character conversion](#character-conversion)
* [Library functions](#library-functions)
  * [Library sets and set-producing functions](#library-sets-and-set-producing-functions)
    * [Sets of integers](#sets-of-integers)
    * [Sets of sets or sequences](#sets-of-sets-or-sequences)
  * [Library infix functions](#library-infix-functions)
    * [Function composition](#function-composition)
    * [Function application operator](#function-application-operator)
    * [Range](#range)
    * [Set difference](#set-difference)
    * [Superset](#superset)
  * [Library prefix functions](#library-prefix-functions)
    * [Identity](#identity)
    * [Constant function](#constant-function)
    * [Increment and decrement](#increment-and-decrement)
    * [Conditional](#conditional)
    * [Boolean negation](#boolean-negation)
    * [Logical implication](#logical-implication)
    * [Flip](#flip)
    * [Sequence extraction](#sequence-extraction)
    * [Higher order sequence functions](#higher-order-sequence-functions)
    * [Zip](#zip)
* [Source files](#source-files)
  * [Importing definitions from another file](#importing-definitions-from-another-file)
  * [Command line programs](#command-line-programs)
* [Parser combinators](#parser-combinators)
  * [A parser that recognizes S-expressions and builds an AST](https://github.com/egamble/timeless/blob/master/src/tl/sexp.tl)
  * [A parser that recognizes composite-length strings](https://github.com/egamble/timeless/blob/master/src/tl/composite.tl)
* [Factorial example](#factorial-example)
* [Non-ASCII syntactic elements](#non-ascii-syntactic-elements)

# Data types

There are five fundamental types of objects: numbers, booleans, characters, functions (called "fns") and tuples. Sets and sequences are subtypes of functions, and strings are a subtype of sequences.

## Numbers

Numbers, initially anyway, comprise integers (probably longs or bigints) and floats (probably doubles). For simplicity, a float and an integer with the same numerical value are considered equal in Timeless. The set of numbers `Num` thus (conceptually anyway) includes each numerical value only once, and `Int ⊂ Num`.

There is a numeric value `∞` representing the cardinality of infinite sets. In Timeless all infinite sets are considered to have the same cardinality. E.g. `len U = ∞`. `∞` is greater than all other numbers. `∞` is in the sets `Int` and `Num`.

## Booleans

`true` and `false`, distinct from all other objects.

## Characters

Characters are boxed Unicode code points. The predefined fn `charInt` can convert a character to a code point integer. `intChar` is the inverse of `charInt`.

## Functions

Functions ("fns") always have arity one. Higher arity fns are represented by fns returning fns (i.e. currying).

Functions in Timeless normally have only one result value for each value in their domains, but it is possible for Timeless functions to be multivalued. In a strict sense, such "functions" are actually relations or predicates. An example of such a multivalued fn is:

`
{a++b -> a}
`

Timeless functions take both of the roles that in other languages are played by two distinct types: lambdas (first class functions) and dictionaries (associative arrays).

## Sequences

Sequences are fns with domain `0` to `n` (where `n` can be `∞`). Sequences can be applied in the same way as other fns. `Dm` and `Im` apply to sequences in the same way they apply to other fns.

## Strings

Strings are sequences of characters. Strings can be applied in the same way as other fns. `Dm` and `Im` apply to strings in the same way they apply to other fns.

## Sets

Sets are functions that map all domain values to `true`. There are both predefined and user-defined sets. Predefined sets include `U`, the set of all objects (this is naïve set theory, so we won't worry much about Russell's Paradox), `Num`, `Int`, `Bool`, `Char`, `Set`, `Fn`, `Seq`, and `Str`. Sets are primarily useful in assertions.

## Tuples

Tuples are an alternative to sequences for containing multiple objects in a given order. There are no singleton or empty tuples.

The set `Fn` includes tuples of fns, which are considered to be fns that can be applied to tuples of the same arity. The set `Set` includes tuples of sets, which are considered to be Cartesian products of sets.

# Syntax

## UTF-8 encoding

Timeless source files, and input and output streams to Timeless programs, have UTF-8 encoding. Some syntactic elements in Timeless can be [non-ASCII Unicode characters](#non-ascii-syntactic-elements).

## Atom separation

Atoms in Timeless comprise: names (including operator names), literal numbers, literal characters, and literal strings. Atoms must be separated from each other by `()[]{}`, or delimiters within function comprehensions, or by at least one of newline (line feed), tab, or space.

## Names

Names (including operator names) may be composed of any Unicode characters except newline, tab, and space, but names that contain characters which could be incorrectly parsed must be declared with <code>#name &lt;<i>name1</i>&gt; &lt;<i>name2</i>&gt; …</code>, where `#name` is the first token on a line. Names declared with `#infix<|a|l|r>` don't have to be declared with `#name`.

There is only one namespace, unlike in Haskell. Thus, prefix function and operator names are drawn from the same namespace.

The name consisting of a single underscore `_` is used as a wild card in patterns.

Names are case sensitive. By convention, names of sets, or fns whose values are sets, begin with an upper case letter.

## Number syntax

Number literals consist of an optional negative sign followed by decimal digits, followed optionally by a decimal point and more decimal digits.

There is no radix specifier; all finite number literals are decimal.

`∞` is also considered to be a number literal.

## Character and string syntax

Character literals consist of a backtick preceding the character itself for all characters including Unicode characters. Three characters have alternative literal forms: `` `newline``, `` `tab``, and `` `space``.

String literals are delimited by either single or double quotes. Any characters, including whitespace and Unicode characters, may be included in a string literal. Within the string literal, single or double quotes (depending on the delimiters) and backslashes are escaped with a preceding backslash.

There is no special syntax for whitespace characters in string literals.

There is no special Unicode escape sequence for either string or character literals because Timeless source files are assumed to have UTF-8 encoding.

## Sequence syntax

The literal syntax for sequences is <code>[ &lt;<i>expr</i>&gt; <i>(</i>, &lt;<i>expr</i>&gt;<i>)</i>* ]</code> or `[]`.

## Tuple syntax

The literal syntax for tuples is <code>( &lt;<i>expr</i>&gt; <i>(</i>, &lt;<i>expr</i>&gt;<i>)</i>&#x207a; )</code>. There are no singleton or empty tuples, thus <code>( &lt;<i>expr</i>&gt; )</code> is not a tuple and `()` is not legal syntax.

## Function comprehension syntax

Function comprehension syntax is <code>{ &lt;<i>clause</i>&gt; <i>(</i>, &lt;<i>clause</i>&gt;<i>)</i>* }</code>, where <code>&lt;<i>clause</i>&gt;</code> is <code>&lt;<i>clause-pattern</i>&gt; &lt;<i>clause-guard</i>&gt; &lt;<i>clause-value</i>&gt;</code>.

<code>&lt;<i>clause-pattern</i>&gt;</code> is <code>&lt;<i>pattern</i>&gt; <i>(</i>-> &lt;<i>pattern</i>&gt;<i>)</i>*</code>.

<code>&lt;<i>clause-guard</i>&gt;</code> is <code>| &lt;<i>guard</i>&gt;</code>.

<code>&lt;<i>clause-value</i>&gt;</code> is <code>-> &lt;<i>value</i>&gt;</code>.

Both <code>&lt;<i>clause-pattern</i>&gt;</code> and <code>&lt;<i>clause-guard</i>&gt;</code> may be omitted.

All the clauses within a function comprehension that have any patterns must have the same number of patterns.

The arrow <code>-></code> and guard indicator <code>|</code> are not operators. Syntactically they have lower precedence than all operators.

## Set comprehension syntax

Set comprehensions are fn comprehensions with clauses that omit the <code>&lt;<i>clause-value</i>&gt;</code> part, since all of a set's domain values map to `true`. Each clause in a set comprehension has exactly one pattern, so a clause is either <code>&lt;<i>pattern</i>&gt;</code> or <code>&lt;<i>pattern</i>&gt; | &lt;<i>guard</i>&gt;</code>.

## Empty function

The empty fn (and empty set) is denoted `{}`.

The literal empty sequence `[]` and literal empty strings `''` and `""` are technically equal to the empty fn `{}`. Nonetheless, the compiler considers `[]` a sequence and `''` and `""` as strings for purposes of type inference.

## Application syntax

Prefix function application is denoted by adjacency, with intervening whitespace if necessary or desired. Intervening whitespace is necessary when both the fn and its argument are atoms.

Application denoted by adjacency is left-associative. Parens around the application argument are allowed, but are only necessary for overriding left-associativity. Application by adjacency has higher precedence than all operators.

## Operator syntax

Operators are curried binary fns with infix syntax.

### Using operators as prefix functions

An operator can be surrounded by parens for use as a curried binary prefix fn. Such a fn is a first-class object which can be applied, to which other fns can be applied, and to which names can be bound. E.g., `a / b` is equivalent to `(/) a b`. An operator immediately surrounded by a comprehension or a literal tuple or sequence doesn't need surrounding parens to be considered a prefix fn. E.g., `[*,/]` and `{0 -> *, 1 -> /}`.

### Partial application of operators

As in Haskell, partial application of operators is denoted by left and right sections. E.g., `a / b` is equivalent to `(a /) b` and `(/ b) a`. Such sections represent first-class function objects which can be applied, to which other fns can be applied, and to which names can be bound. A section immediately surrounded by a comprehension or a literal tuple or sequence doesn't need surrounding parens to be considered a prefix fn. E.g., `[a *, a /]` and `{0 -> a *, 1 -> a /}`.

There are two exceptions to the interpretation of <code>(&lt;<i>op</i>&gt; &lt;<i>expr</i>&gt;)</code> as a section:

First, the prefix unary fn `-` (numeric negation) can be distinguished from the binary operator `-`, if necessary, by surrounding both the prefix `-` and its argument with parens, e.g. `(-x)`. As in Haskell, this is an exception to the section interpretation, so that `(-x)` is not a right section of the operator `-`. As with the section interpretation, parens are not necessary in some cases.

Second, <code>(&lt;<i>op</i>&gt; &lt;<i>expr</i>&gt;)</code> in a pattern, where <code>&lt;<i>op</i>&gt;</code> is a predefined comparison operator, is not interpreted as a right section, but rather as an [embedded assertion](#embedded-assertions) with an implied `_` on the left side. As with the section interpretation, parens are not necessary in some cases.

### Predefined operators

The predefined operators are `* / + - : ++ ∩ ∩2 ∩3… ∪ ∪2 ∪3… => ~> = ≠ < > ≤ ≥ ∈ ∉ ⊂ ∧ ∨`.

### User-defined operators

Inspired by Haskell, a name can be declared to have operator (infix) syntax with a given precedence level. A name is declared to be a non-associative operator with <code>#infix &lt;<i>precedence level</i>&gt; &lt;<i>name</i>&gt;</code>. `#infix` must be the first token on the line. Similarly, `#infixa`, `#infixl` and `#infixr` declare associative, left-associative, and right-associative infix names.

A name declared to be an operator must be surrounded by parens where it is defined. E.g. if `%` is declared to be an operator, `%` must be defined with an assertion `(%) = ...`.

It is an error for a predefined name to appear in an `#infix<|a|l|r>` declaration.

### Precedence and associativity table

These are the precedence levels and associativity of the predefined operators and of the library operators defined so far:

<table>
  <tr>
    <th>operators</th>
    <th>precedence level</th>
    <th>associativity</th>
    <th>predefined?</th>
  </tr>
  <tr>
    <td><code>∘</code></td>
    <td>11</td>
    <td>assoc</td>
    <td>no</td>
  </tr>
  <tr>
    <td><code>*</code></td>
    <td>10</td>
    <td>assoc</td>
    <td>yes</td>
  </tr>
  <tr>
    <td><code>/</code></td>
    <td>10</td>
    <td>left-assoc</td>
    <td>yes</td>
  </tr>
  <tr>
    <td><code>+</code></td>
    <td>9</td>
    <td>assoc</td>
    <td>yes</td>
  </tr>
  <tr>
    <td><code>-</code></td>
    <td>9</td>
    <td>left-assoc</td>
    <td>yes</td>
  </tr>
  <tr>
    <td><code>..</code></td>
    <td>8</td>
    <td>non-assoc</td>
    <td>no</td>
  </tr>
  <tr>
    <td><code>:</code></td>
    <td>7</td>
    <td>right-assoc</td>
    <td>yes</td>
  </tr>
  <tr>
    <td><code>++</code></td>
    <td>7</td>
    <td>assoc</td>
    <td>yes</td>
  </tr>
  <tr>
    <td><code>=></code></td>
    <td>7</td>
    <td>right-assoc</td>
    <td>yes</td>
  </tr>
  <tr>
    <td><code>∩ ∩2 ∩3…</code></td>
    <td>6</td>
    <td>assoc</td>
    <td>yes</td>
  </tr>
  <tr>
    <td><code>∪ ∪2 ∪3…</code></td>
    <td>5</td>
    <td>assoc</td>
    <td>yes</td>
  </tr>
  <tr>
    <td><code>\</code></td>
    <td>4</td>
    <td>left-assoc</td>
    <td>no</td>
  </tr>
  <tr>
    <td><code>~></code></td>
    <td>3</td>
    <td>right-assoc</td>
    <td>yes</td>
  </tr>
  <tr>
    <td><code>= ≠ &lt; &gt; ≤ ≥ ∈ ∉ ⊂</code></td>
    <td>3</td>
    <td>non-assoc</td>
    <td>yes</td>
  </tr>
  <tr>
    <td><code>⊃</code></td>
    <td>3</td>
    <td>non-assoc</td>
    <td>no</td>
  </tr>
  <tr>
    <td><code>∧</code></td>
    <td>2</td>
    <td>assoc</td>
    <td>yes</td>
  </tr>
  <tr>
    <td><code>∨</code></td>
    <td>1</td>
    <td>assoc</td>
    <td>yes</td>
  </tr>
  <tr>
    <td><code>$</code></td>
    <td>0</td>
    <td>right-assoc</td>
    <td>no</td>
  </tr>
</table>

Note that the predefined numeric and equality operators `= ≠ < > ≤ ≥` are formally non-associative, but [can be chained](#numeric-comparison) nonetheless.

## Comments

Characters following a `#` on a line are comments, except for `#use`, `#name`, and `#infix<|a|l|r>`.

# Semantics

## Application semantics

Sets, sequences and strings can be applied, as they are functions. Tuples of fns can be applied to tuples of the same arity.

## Set membership semantics

A set is a fn that maps all domain values to `true`. An operation `x ∈ S`, where `S` is a set, is evaluated by applying `S ∪ {_ -> false}` to `x`. An `∈` operation is undefined rather than `false` if either of the operands is undefined.

Evaluation of `⊂` operations is handled differently for different kinds of sets, e.g. predefined sets, sets of constants, power sets, etc.

## Function comprehension semantics

Within a [clause](#function-comprehension-syntax), <code>&lt;<i>guard</i>&gt;</code> is a boolean-valued expression. A missing guard expression is implicitly `true`.

All the clauses within a function comprehension that have any patterns must have the same number of patterns.

### Function comprehensions with single patterns

For comprehensions with single patterns, the compiler puts each clause into _normal_ form by generating a new name <code>&lt;<i>arg name</i>&gt;</code> and rewriting the clause with a new guard expression as

<code>&lt;<i>arg name</i>&gt; | &lt;<i>pattern</i>&gt; = &lt;<i>arg name</i>&gt; ∧ &lt;<i>guard</i>&gt; -> &lt;<i>value</i>&gt;</code>.

Because of this rewriting of clause structure, it suffices to describe only the semantics of clauses in normal form, i.e. whose pattern is a single unbound name.

When a clause in normal form is applied to a value `v`, <code>&lt;<i>arg name</i>&gt;</code> is bound to the value `v` within the the guard and value expressions.

An expression is _well-defined_ with respect to a set of bindings if for every function application in the expression the argument is in the domain of the function. An expression that isn't well-defined is said to be _undefined_.

For single-pattern comprehensions, each clause is effectively a separate function definition. The domain of a clause in normal form is all the potential values of <code>&lt;<i>arg name</i>&gt;</code> for which the unbound names in the guard expression (outside of any contained comprehensions) have at least one set of bindings that make the guard expression both well-defined and true and the value expression well-defined.

The domain of the comprehension is the union of the domains of the clauses. The domain contributions from each clause can overlap (i.e., have non-empty intersection). The first clause wins when more than one clause applies to a value.

The scope of bindings of the unbound names in a guard expression extends only to the value expression in the same clause, not the rest of the function definition.

The value expression can have multiple values for a given argument value. For example, the function `{a++b -> a}` is multivalued.

### Function comprehensions with multiple patterns

A function comprehension with a single clause with multiple patterns is semantically equivalent to a comprehension with a clause with only the first pattern, where the value is a comprehension with the remaining patterns. E.g. <code>{&lt;<i>pattern1</i>&gt; -> &lt;<i>pattern2</i>&gt; | &lt;<i>guard</i>&gt; -> &lt;<i>value</i>&gt;}</code> is equivalent to <code>{&lt;<i>pattern1</i>&gt; -> {&lt;<i>pattern2</i>&gt; | &lt;<i>guard</i>&gt; -> &lt;<i>value</i>&gt;}}</code>.

A comprehension with multiple clauses with multiple patterns can be thought of as the [recursive union](Extensions#recursive-union-and-intersection) of comprehensions with single clauses and multiple patterns.

In practice, multiple-pattern comprehensions are evaluated in the same way as single-pattern comprehensions, where if any pattern fails to match its argument, evaluation falls through to the next clause.

### Clauses with no patterns

A clause without patterns inherits the patterns of the preceding clause in the comprehension, including any embedded assertions. A clause without patterns does not inherit the guard of the preceding clause.

As a special case, a comprehension whose first clause has no patterns is equivalent to the same comprehension with `_` as a pattern for each clause, which is applied to some value which is ignored. E.g. <code>{| &lt;<i>guard</i>&gt; -> &lt;<i>value1</i>&gt;, -> &lt;<i>value2</i>&gt;}</code> is equivalent to <code>{_ | &lt;<i>guard</i>&gt; -> &lt;<i>value1</i>&gt;, _ -> &lt;<i>value2</i>&gt;} true</code>.

## Set comprehension semantics

Set comprehensions have the same semantics as fn comprehensions, but where every clause has an implicit `true` value.

## Shadowing and closures

If a name is bound in an outer context, it retains that binding in all inner contexts. Thus, shadowing of a name in an outer context by a name in an inner context is not possible in Timeless.

However, another kind of shadowing is possible. Fn and set comprehensions are closures in the sense that they are evaluated in the lexical context where they were defined, rather than the lexical context where they are used. Therefore, if a name is unbound in the definition context, it remains unbound at the start of evaluation, even if the name is bound in the context around the evaluation. For example, if `foo = {n -> n+1}` and `bar = {n -> foo(n+10)}`, when evaluating `bar(1)` the `n` in `foo` is not bound to `1`.

## Embedded assertions

An _embedded assertion_ is an expression of the form <code>&lt;<i>expr1</i>&gt; &lt;<i>op</i>&gt; &lt;<i>expr2</i>&gt;</code>, where <code>&lt;<i>op</i>&gt;</code> is a predefined comparison operator, i.e. `= ≠ < > ≤ ≥ ∉ ∈ ⊂`, within the <code>&lt;<i>pattern</i>&gt;</code> of a clause.

At compile time, an embedded assertion is replaced in the <code>&lt;<i>pattern</i>&gt;</code> with a generated name <code>&lt;<i>name</i>&gt;</code>. The <code>&lt;<i>guard</i>&gt;</code> is then replaced with <code>&lt;<i>guard</i>&gt; ∧ &lt;<i>name</i>&gt; = &lt;<i>expr1</i>&gt; ∧ &lt;<i>name</i>&gt; &lt;<i>op</i>&gt; &lt;<i>expr2</i>&gt;</code>. No expression inside an embedded assertion is treated as an embedded assertion.

The left side of an embedded assertion will often be the wildcard name `_`. The left side expression can be omitted entirely if the assertion is surrounded by parens. Thus, <code>(∈ &lt;<i>expr</i>&gt;)</code> in a pattern is equivalent to <code>(_ ∈ &lt;<i>expr</i>&gt;)</code>. This is an exception to the [section interpretation](#partial-application-of-operators) for operators. The parens can be omitted in the same cases that parens can be omitted for right sections.

Examples:

<table>
  <tr>
    <th>function or set</th>
    <th>is equivalent to</th>
  </tr>
  <tr>
    <td><code>{∈ Int}</code></td>
    <td><code>{n | n ∈ Int}</code></td>
  </tr>
  <tr>
    <td><code>{_ ∈ Int}</code></td>
    <td><code>{n | n ∈ Int}</code></td>
  </tr>
  <tr>
    <td><code>{n ∈ Int -> inc n}</code></td>
    <td><code>{n | n ∈ Int -> inc n}</code></td>
  </tr>
  <tr>
    <td><code>{n ∈ Int | i = inc n -> i}</code></td>
    <td><code>{n | n ∈ Int ∧ i = inc n -> i}</code></td>
  </tr>
  <tr>
    <td><code>{x>0 -> -x}</code></td>
    <td><code>{x | x>0 -> -x}</code></td>
  </tr>
  <tr>
    <td><code>{(a ∈ Str, b ∈ Str) -> a++b}</code></td>
    <td><code>{(a,b) | a ∈ Str ∧ b ∈ Str -> a++b}</code></td>
  </tr>
  <tr>
    <td><code>{(a,b) ∈ (Str,Str) -> a++b}</code></td>
    <td><code>{(a,b) | (a,b) ∈ (Str,Str) -> a++b}</code></td>
  </tr>
  <tr>
    <td><code>{[a,b] ∈ [Str,Str] -> a++b}</code></td>
    <td><code>{[a,b] | [a,b] ∈ [Str,Str] -> a++b}</code></td>
  </tr>
</table>

## Binding of names

To describe the binding of names in normalized clauses it suffices to describe the unification of `=` operations in guard expressions.

`=` operations in guard expressions and at top level are evaluated by attempting to unify the expression, meaning to find bindings for the unbound names on both sides of the operation that make both operands well-defined and satisfy the rest of the guard expression (or the rest of the top-level assertions). There may be multiple satisfying sets of bindings, which cause a function to be multivalued.

An implication of the evaluation semantics of `=` operations is that `=` plays both of the roles that in other languages would be called assignment and equality testing.

Either or both sides of an `=` operation may be any expression with only bound names.

If the expression on either side of an `=` operation has any unbound names it must be one of the so-called _destructuring_ expressions:

* `:` operations,
* `++` operations,
* sequence literals,
* tuple literals,
* fn comprehensions without guards and with single patterns that are atomic literals, i.e. literal numbers, booleans, characters and strings,
* operations of the form `f ∪ _`, where `f` is a destructuring fn comprehension,
* `+ - * /` operations, where one side is a literal number,
* unary `-`.

Destructuring expressions can contain unbound names, other destructuring expressions, and any expression with only bound names.

A destructuring fn comprehension `f` can only unify with a fn whose domain is equal to the domain of `f`. An operation `f ∪ _`, where `f` is a destructuring fn comprehension, will unify with any fn whose domain is a superset of the domain of `f`.

Currently, only `++` destructuring operations can have multiple bindings.

## Evaluation and backtracking

The semantics of expression evaluation are as follows.

The top-level assertions can be considered to be joined by `∧` operators into a single assertion, so that evaluation of the top-level assertions is essentially equivalent to evaluating a guard expression in a clause.

Infix operations are evaluated as if they are curried function applications.

Function applications, except for `=` operations, are evaluated by first checking that the application is well-defined, i.e. that the value is in the domain of the function. If the value is not in the domain, an _undefined_ message is returned to the evaluating context of the expression. If the value is in the domain, the first (or only) of the possible application values is returned to the evaluating context. If the evaluating context determines that the returned value is not useful, because it causes an expression to be undefined, then the next value will be returned, i.e., backtracking occurs. If none of the returned values are useful, an _undefined_ message is returned.

Backtracking can be nested, meaning for each of multiple values in an evaluation context, multiple values may be explored in a sub-context.

When evaluating function applications where the fn is composed of more than one clause (assumed to be in normal form), the guard expression of each clause is evaluated in turn. If a guard expression is undefined or is false, the guard expression of the next clause is evaluated. If no guard expression is well-defined and true, then the function application returns an _undefined_ message.

An _undefined_ message can propagate all the way to the outermost evaluation context, which indicates a programming error. The outermost context is either the REPL or the evaluation of `stdout`.

There is no _cut_ operator in Timeless, for now at least.

## Type checking and inference

Type checking is dynamic in Timeless. Explicit type checking is done when evaluating assertions in guard expressions, and implicit type checking is done when checking that expressions are well-defined. Explicit and implicit type checks are semantically meaningful, as they control flow in a program. Only when _undefined_ messages propagate all the way up the call stack to `stdout` or the REPL are they considered errors.

Explicit and implicit type checking are treated the same with regard to control flow, because they are equally valid ways of indicating type. Types that would be inferred in a statically-checked language like Haskell are detected in Timeless through domain checks.

Type checking is necessarily dynamic because assertions can involve objects that are computed, rather than predefined. For example, set membership involving a computed set could be difficult or impossible to check at compile time.

In some cases a Timeless compiler could, theoretically, do static type checking and type inference. To the extent static type analysis is possible, it could be useful for detecting unreachable clauses, finding cases that will propagate _undefined_ messages to `stdout` or the REPL, and optimizing generated code.

References in this document to "inference" refer to a theoretical static type checker.

## Type policy

There is a trade-off in Timeless, as in other dynamically-typed languages, between three approaches to typing a function definition:

1. Broadly asserting simple (non-dependent) types that cover all cases.
2. Using type assertions only for the cases that aren't implicitly typed, but with an overall simple type for the function.
3. Omitting type assertions, meaning some cases are implicitly typed while other cases are untyped.

The first approach yields a simple contract which can make programming easier ("safer") and also, theoretically, allow static type checking. The second approach can have the advantages of the first approach while potentially being more efficient for some cases.

The third approach, omitting type assertions, means the code can be more efficient for all cases, but can also change the the type of the function to a [dependent type](https://en.wikipedia.org/wiki/Dependent_type), making static type checking difficult. Untyped cases can be especially efficient when the value of an argument isn't used, so a lazy value doesn't have to be forced just to check its type.

Functions described in this document generally follow either the first or second approach. The three approaches are illustrated in the definition of [`zip`](#zip).

# Predefined functions

Predefined fns are built in to the Timeless compiler, i.e. they are not themselves written in Timeless. Some fns are predefined for efficiency and some because they can't be defined as Timeless code.

## Predefined sets

The names of the predefined sets are: `U`, `Num`, `Int`, `Bool`, `Char`, `Set`, `Fn`, `Seq`, `Str`.

There is no predefined set of all tuples, as there are no functions that operate on tuples of all arities. However, tuples of fns are in `Fn`, and tuples of sets are in `Set`.

## Predefined infix functions

The predefined infix functions, a.k.a. operators, are `* / + - : ++ ∩ ∩2 ∩3… ∪ ∪2 ∪3… => ~> = ≠ < > ≤ ≥ ∈ ∉ ⊂ ∧ ∨`.

### Cons

`:` is cons for sequences, including strings. `:` is right-associative, so `[a,b,c]` is equivalent to `a:b:c:[]`.

A non-character object can be cons'ed onto a string.

`:` is predefined so it can be used as a pattern, but it could be defined in terms of `++` as:

```
#infixr 7 :
(:) = {x -> s -> [x]++s}
```

### Concatenation

`++` is concat for sequences, including strings. `++` is associative.

A non-string sequence can be concat'ed with a string.

`++` is predefined so it can be used as a pattern, but it could be defined in terms of `:` as:

```
#infixa 7 ++
(++) =
  {[]   -> s   -> s,
   x:xs -> s   -> x:(xs++s)}
∩2 Seq  => Seq
```

### Union and intersection

`∪` and `∩` are union and intersection of sets.

The union operator `∪` can operate on non-set functions. The domain of `f ∪ g` is the union of the domains of `f` and `g`. When the domains of `f` and `g` overlap, the values of `f` take precedence over those of `g`. This implies that for a fn or set comprehension with a single pattern in each clause, <code>{&lt;<i>clause1</i>&gt;, &lt;<i>clause2</i>&gt;}</code> is equivalent to <code>{&lt;<i>clause1</i>&gt;} ∪ {&lt;<i>clause2</i>&gt;}</code>.

`∪` can be used to add missing keys to a fn so that it can be passed to another fn. E.g. if the argument to `f` must be a fn with keys `'foo'` and `'bar'`, then a fn `g` which may be missing keys `'foo'` or `'bar'` can be passed as an argument to `f` with some default values for the missing keys as `f (g ∪ {'foo' -> {}, 'bar' -> {}})`.

The intersection operator can operate on non-set functions. The domain of `f ∩ g` is the intersection of the domains of `f` and `g`. The values of `f` take precedence over those of `g`.

# Recursive union and intersection

`∪2`,`∪3` etc. and `∩2`,`∩3` etc. are recursive union and intersection of functions.

The recursive union and intersection operators are pre-defined, but could be defined in terms of `runion` and `rintersection`:

```
#infixa 5 ∪2
#infixa 5 ∪3
(∪2) = runion 2
(∪3) = runion 3
# etc.
```

```
#infixa 6 ∩2
#infixa 6 ∩3
(∩2) = rintersection 2
(∩3) = rintersection 3
# etc.
```

```
runion =
  {1 -> (∪),
   n -> {f -> g  -> {x ∈ Dm f ∩ Dm g -> runion (n-1) (f x) (g x),
                     x ∈ Dm f        -> f x,
                     x ∈ Dm g        -> g x}}}
 ∩ PosInt
```

```
rintersection =
  {1 -> (∩),
   n -> {f -> g  -> {x ∈ Dm f ∩ Dm g -> rintersection (n-1) (f x) (g x)}}}
 ∩ PosInt
```

For a fn or set comprehension with `n` patterns in each clause, <code>{&lt;<i>clause1</i>&gt;, &lt;<i>clause2</i>&gt;}</code> is equivalent to <code>runion n {&lt;<i>clause1</i>&gt;} {&lt;<i>clause2</i>&gt;}</code>.

### Restricted constant function

`S => c` is the constant function, restricted to domain `S`, that always returns `c`. It is predefined, but could be defined as:

```
#infixa 7 =>
(=>) = {S -> c -> {∈ S -> c}}
```

A set `S` is equal to `S => true`.

`=>` is right-associative.

### Sets of functions

`A ~> B` is the set of all fns with domain a subset of `A` and image a subset of `B`. Thus, if `f ∈ A ~> B`, `f` is a partial function from `A` into `B`.

`Fn` is equivalent to `U ~> U`.

`~>` is right-associative.

### Numeric comparison

The numeric and equality comparison operators `= ≠ < > ≤ ≥` can be chained. For example, `a ≤ b = c < d` is equivalent to `a ≤ b ∧ b = c ∧ c < d`.

### Set comparison

`∈`, `∉` and `⊂` are _member of_, _not member of_ and _subset of_.

The right side of `∈` and `∉`, and each side of `⊂`, must be a set. Tuples of sets are considered Cartesian products of sets, which enables assertions such as `(n,s) ∈ (Int,Str)`.

### Boolean operators

`∧`, `∨` apply only to booleans.

## Predefined prefix functions

### Numeric negation

There is a prefix unary fn `-` (numeric negation) which be distinguished from the binary operator `-`, if necessary, by surrounding both the prefix `-` and its argument with parens, e.g. `(-x)`. As in Haskell, this is an exception to the section syntax, so that `(-x)` is not a right section of the operator `-`.

### Domain and image

`Dm` returns the domain set of a fn. `Im` returns the image set of a fn, meaning the image of the domain through the fn. Some expressions involving `Dm` and `Im` won't be understandable to the compiler.

`Dm` and `Im` can be applied to sequences, including strings.

The image of `a..b` is the set of integers or characters from `a` to `b`. The image of a sequence is exactly the elements of the sequence.

Since sets are functions in Timeless, a set `S` is equal to `Im S`.

One way to express the image of a set `S` under a fn `f` is `Im(f ∩ S)`.

### Cardinality

`len` applied to a fn gives the cardinality of the domain of the fn. `len` of a fn with infinite domain is `∞`. The compiler will not always be able to determine cardinality.

`len` can be applied to sequences and sets.

### Character conversion

`charInt` converts a character to an Unicode code point integer. `intChar` is the inverse of `charInt`.

# Library functions

These are definitions of fns that can be written in terms of predefined Timeless objects. Such definitions are imported via `#use`. The particular names chosen here are referenced elsewhere in this document, but could be changed as they are not built in to the compiler.

## Library sets and set-producing functions

### Sets of integers

```
Nat    = {n ∈ Int | n≥0}
PosInt = {n ∈ Int | n>0}
NegInt = {n ∈ Int | n<0}
```

### Sets of sets or sequences

`SetOf` and `SeqOf` are fns that are applied to a set and return a set. E.g.:

* `SetOf Num` is the set of sets of numbers
* `SetOf (SetOf Int)` is the set of sets of sets of integers
* `SeqOf Int` is the set of sequences with integer values

```
SetOf = {S -> {T | T ⊂ S}}
```

```
SeqOf = {S -> {s ∈ Seq | Im s ⊂ S}}
```

Alternatively:

```
SeqOf = {S -> Seq ∩ (Nat ~> S)}
```

## Library infix functions

The library infix functions, a.k.a. operators, defined so far are: `∘ $ .. \ ⊃`. 

### Function composition

`f ∘ g` is the composition of fns `f` and `g`. Thus `(f ∘ g) x` is equivalent to `f (g x)`. `∘` is associative.

```
#infixa 10 ∘
(∘) = {f -> g -> x -> f (g x)}
```

### Function application operator

`f $ g $ x` is equivalent to `f (g x)`.

```
#infixr 0 $
($) = {f -> x -> f x}
```

### Range

`a..b` generates a sequence of integers or characters from `a` to `b` inclusive, where `a≤b` or `intChar a ≤ intChar b`. `a` and `b` must have the same type. `..` is non-associative.

The right side of an integer-valued range can be `∞`, which is allowed because of lazy evaluation.

```
#infix 8 ..
(..) =
  {m ∈ Int ->
    {m -> [m],
     n ∈ Int
       | m<n
       -> m:(inc m..n)},

   c ∈ Char ->
    {c -> [c],
     d ∈ Char
       | m=charInt(c) ∧
         n=charInt(d) ∧
         m<n
       -> c:(intChar(inc m)..d)}}
```

### Set difference

`\` is set difference, a.k.a. relative complement of sets.

```
#infixl 4 \
(\) =
  {A   -> B   -> {x ∈ A | x ∉ B}}
∩2 Set => Set
```

### Superset

`⊃` is _superset of_.

```
#infix 3 ⊃
(⊃) = flip (⊂)
```

## Library prefix functions

### Identity

```
id = {x -> x}
```

### Constant function

```
const = {x -> y -> x}
```

### Increment and decrement

```
inc = {x -> x+1}
dec = {x -> x-1}
```

### Conditional

`if` can be a function because Timeless is [non-strict](http://en.wikipedia.org/wiki/Strict_programming_language) and application arguments are lazily evaluated.

Note that `=` operations in the condition expression are equality tests, not assignments.

```
if =
  {cond -> then -> else | cond -> then,
                               -> else}
```

### Boolean negation

```
¬ =
  {true  -> false,
   false -> true}
```

### Logical implication

```
implies = {p -> q -> ¬p ∨ q}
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
second = {s | len s ≥ 2 -> first (rest s)}
```

The Timeless compiler can infer that `s` has length ≥ 2 from the domains of `first` and `rest`, so the definition of `second` can be simply:

```
second = {s -> first (rest s)}
```

```
take =
  {0   -> _    -> [],
   n   -> x:xs -> x : take (dec n) xs}
∩2 Nat => Seq
```

### Higher order sequence functions

```
map =
  {_  -> []   -> [],
   f  -> x:xs -> f x : map f xs}
∩2 Fn => Seq
```

```
filter =
  {_   -> []                     -> [],
   S   -> x:xs | r = filter S xs -> {| x ∈ S -> x:r,
                                             -> r}}
∩2 Set => Seq
```

```
remove =
  {_   -> []                     -> [],
   S   -> x:xs | r = remove S xs -> {| x ∈ S -> r,
                                             -> x:r}}
∩2 Set => Seq
```

```
foldl =
  {_         -> z  -> []   -> z,
   f         -> z  -> x:xs -> foldl f (f z x) xs}
∩3 (U~>U~>U) => U  => Seq

reduce = foldl
```

```
foldr =
  {_         -> z -> []   -> z,
   f         -> z -> x:xs -> f x (foldr f z xs)}
∩3 (U~>U~>U) => U => Seq
```

```
mapcat =
  {f        -> s   -> reduce (++) [] (map f s)}
∩2 (U~>Seq) => Seq
```

### Zip

Several definitions of `zip` are given, illustrating various approaches to [type policy](#type-policy).

The first two definitions use simple type assertions that cover all cases.

```
zip =
  {a ∈ Seq -> b ∈ Seq | a=[] ∨ b=[]     -> [],
                      | a=x:xs ∧ b=y:ys -> (x,y) : zip xs ys}
```

```
zip =
  {[]   -> _    -> [],
   _    -> []   -> [],
   x:xs -> y:ys -> (x,y) : zip xs ys}
∩2 Seq  => Seq
```

The next definition is an example of declaring a type only for the cases that aren't implicitly typed, where the function has an overall non-dependent type.

```
zip =
  {[]    -> ∈ Seq -> [],
   ∈ Seq -> []    -> [],
   x:xs  -> y:ys  -> (x,y) : zip xs ys}
```

The last definition has no explicit type assertions, thereby allowing one argument to be a non-sequence when the other argument is `[]`, which means the function has a dependent type.

```
zip =
  {[]   -> _    -> [],
   _    -> []   -> [],
   x:xs -> y:ys -> (x,y) : zip xs ys}
```

# Source files

A Timeless source file contains global (top-level) assertions of the form <code>&lt;<i>name</i>&gt; = &lt;<i>expr</i>&gt;</code>. The assertions are order-independent.

Top-level assertions must be separated by at least one newline.

Timeless source files typically have a `.tl` extension.

## Importing definitions from another file

If `#use` is the first token on a line, what follows on the line must be a path to one or more Timeless source or object files. The path can be either absolute or relative to the folder containing the current file. The path may contain globs. The path must not include a `.tl` extension. Not including the extension makes paths simpler, but also allows the compiler to import either source or object files.

Importing a file brings the imported global (top-level) definitions into the current namespace. If a name `foo` is defined in the current file, it doesn't affect any name `foo` with local scope in an imported file, but produces an error if there is a top-level `foo` in the imported file.

## Command line programs

When Timeless code is run from the command line (rather than a REPL) there is a predefined name `stdin`, which is bound to a lazy string of indefinite length, potentially infinite. The source file must bind the name `stdout` to a string-valued expression, usually involving `stdin`. Simple examples are `stdout = "Hello, world!"` and `stdout = stdin`.

The compiler will arrange to output intermediate results to `stdout` at appropriate times. Regardless of what intermediate results have already been output, if the program reaches a point where all the remaining expressions to evaluate are undefined, the program stops and errors. 

Only one string is output to `stdout`, even if there is more than one value of the `stdout` expression.

# Parser combinators

Timeless is well suited for writing parser combinators that recognize and transform sequences, e.g. transforming `stdin` to `stdout`. Function or set comprehensions with patterns containing `++` operations can recognize inputs via backtracking search.

Examples:

* [A parser that recognizes S-expressions and builds an AST](https://github.com/egamble/timeless/blob/master/src/tl/sexp.tl)
* [A parser that recognizes composite-length strings](https://github.com/egamble/timeless/blob/master/src/tl/composite.tl)

# Factorial example

```
fact =
  {0       -> 1,
   n ∈ Nat -> n * fact (dec n)}
```

```
fact =
  {0   -> 1,
   n   -> n * fact (dec n)}
 ∩ Nat
```

# Non-ASCII syntactic elements

For reference, the Unicode code points of all the non-ASCII characters in Timeless syntax are given below.

ASCII equivalents of the non-ASCII characters are also given, which are accepted by the Timeless compiler.

<table>
  <tr>
    <th>character</th>
    <th>code point</th>
    <th>ASCII equivalent</th>
  </tr>
  <tr>
    <td><code>∘</code></td>
    <td>U+2218</td>
    <td><code>.</code></td>
  </tr>
  <tr>
    <td><code>∩</code></td>
    <td>U+2229</td>
    <td><code>&amp;-</code></td>
  </tr>
  <tr>
    <td><code>∪</code></td>
    <td>U+222A</td>
    <td><code>|+</code></td>
  </tr>
  <tr>
    <td><code>∧</code></td>
    <td>U+2227</td>
    <td><code>&amp;&amp;</code></td>
  </tr>
  <tr>
    <td><code>∨</code></td>
    <td>U+2228</td>
    <td><code>||</code></td>
  </tr>
  <tr>
    <td><code>¬</code></td>
    <td>U+00AC</td>
    <td><code>!</code></td>
  </tr>
  <tr>
    <td><code>≠</code></td>
    <td>U+2260</td>
    <td><code>!=</code></td>
  </tr>
  <tr>
    <td><code>≤</code></td>
    <td>U+2264</td>
    <td><code>&lt;=</code></td>
  </tr>
  <tr>
    <td><code>≥</code></td>
    <td>U+2265</td>
    <td><code>&gt;=</code></td>
  </tr>
  <tr>
    <td><code>∈</code></td>
    <td>U+2208</td>
    <td><code>@</code></td>
  </tr>
  <tr>
    <td><code>∉</code></td>
    <td>U+2209</td>
    <td><code>!@</code></td>
  </tr>
  <tr>
    <td><code>⊂</code></td>
    <td>U+2282</td>
    <td><code>&lt;&lt;</code></td>
  </tr>
  <tr>
    <td><code>⊃</code></td>
    <td>U+2283</td>
    <td><code>&gt;&gt;</code></td>
  </tr>
  <tr>
    <td><code>∞</code></td>
    <td>U+221E</td>
    <td><code>inf</code></td>
  </tr>
</table>
