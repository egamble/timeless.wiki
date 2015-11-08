Timeless is a functional, side effect-free, [non-strict](http://en.wikipedia.org/wiki/Strict_programming_language) language. Timeless is designed to have simple syntax and semantics, inspired by naïve set theory, by mathematical notation, by other functional languages including Haskell, and by Prolog.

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
    * [Function comprehensions with a single pattern](#function-comprehensions-with-a-single-pattern)
    * [Function comprehensions with multiple patterns](#function-comprehensions-with-multiple-patterns)
    * [Function comprehensions with no patterns](#function-comprehensions-with-no-patterns)
  * [Set comprehension semantics](#set-comprehension-semantics)
  * [Shadowing and closures](#shadowing-and-closures)
  * [Embedded assertions](#embedded-assertions)
  * [Evaluation and backtracking](#evaluation-and-backtracking)
  * [Unification](#unification)
  * [Type checking and inference](#type-checking-and-inference)
  * [Type declarations](#type-declarations)
  * [Type policy](#type-policy)
* [Predefined functions](#predefined-functions)
  * [Predefined sets](#predefined-sets)
  * [Predefined infix functions](#predefined-infix-functions)
    * [Debugging assertions](#debugging-assertions)
    * [Cons](#cons)
    * [Concatenation](#concatenation)
    * [Union and intersection](#union-and-intersection)
      * [Recursive union and intersection](#recursive-union-and-intersection)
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
    * [Natural numbers](#natural-numbers)
    * [Sets of sets or sequences](#sets-of-sets-or-sequences)
    * [Image of a set under a function](#image-of-a-set-under-a-function)
  * [Library infix functions](#library-infix-functions)
    * [Function composition](#function-composition)
    * [Function application operator](#function-application-operator)
    * [Range](#range)
    * [Set difference](#set-difference)
    * [Function type](#function-type)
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

There is a numeric value `∞` representing the cardinality of infinite sets. In Timeless all infinite sets are considered to have the same cardinality. E.g. `len Any = ∞`. `∞` is greater than all other numbers. `∞` is in the sets `Int` and `Num`.

## Booleans

`true` and `false`, distinct from all other objects.

## Characters

Characters are boxed Unicode code points. The predefined fn `charInt` can convert a character to a code point integer. `intChar` is the inverse of `charInt`.

## Functions

Functions ("fns") always have arity one. Higher arity fns are represented by fns returning fns (i.e. currying).

Functions in Timeless normally have only one result value for each value in their domains, but it is possible for Timeless functions to be multi-valued. In a strict sense, such "functions" are actually relations or predicates. An example of such a multi-valued fn is:

`
{a ++ b ↦ a}
`

Timeless functions take both of the roles that in other languages are played by two distinct types: lambdas (first class functions) and dictionaries (associative arrays).

## Sequences

Sequences are fns with domain `0` to `n` (where `n` can be `∞`). Sequences can be applied in the same way as other fns. `Dm` and `Im` apply to sequences in the same way they apply to other fns.

## Strings

Strings are sequences of characters. Strings can be applied in the same way as other fns. `Dm` and `Im` apply to strings in the same way they apply to other fns.

## Sets

Sets are functions that map domain values to `true`. There are both predefined and user-defined sets. Predefined sets include `U`, the set of all objects (this is naïve set theory, so we won't worry much about Russell's Paradox), `Num`, `Int`, `Bool`, `Char`, `Set`, `Fn`, `Seq`, and `Str`. Sets are primarily useful in assertions.

## Tuples

Tuples are an alternative to sequences for containing multiple objects in a given order. There are no singleton or empty tuples.

The set `Fn` includes tuples of fns, which are considered to be fns that can be applied to tuples of the same arity. The set `Set` includes tuples of sets, which are considered to be Cartesian products of sets.

# Syntax

## UTF-8 encoding

Timeless source files, and input and output streams to Timeless programs, have UTF-8 encoding. Some syntactic elements in Timeless are non-ASCII Unicode characters.

## Atom separation

Atoms in Timeless comprise: names (including operator names), literal numbers, literal characters, and literal strings. Atoms must be separated from each other by `()[]{},|↦⟼`, or by at least one of newline (line feed), tab, or space.

## Names

Names (including operator names) are composed of any Unicode characters except newline, tab, and space. Names are case sensitive.

Names that contain characters which could be incorrectly parsed must be declared with <code>#name &lt;<i>name1</i>&gt; &lt;<i>name2</i>&gt; …</code>, where `#name` is the first token on a line. Names declared with `#infix<|a|l|r>` don't have to be declared with `#name`.

There is only one namespace, unlike in Haskell. Thus, prefix function and operator names are drawn from the same namespace.

The name consisting of a single underscore is used as a wild card in patterns.

By convention, names of sets or fns whose values are sets begin with an upper case letter.

## Number syntax

Number literals consist of an optional negative sign followed by decimal digits, followed optionally by a decimal point and more decimal digits.

There is no radix specifier; all finite number literals are decimal.

`∞` is also considered to be a number literal.

## Character and string syntax

Character literals consist of a backslash preceding the character itself for all characters including Unicode characters. Three characters have alternative literal forms: `\newline`, `\tab`, and `\space`.

String literals are delimited by either single or double quotes. Any characters, including whitespace and Unicode characters, may be included in a string literal. Within the string literal, single or double quotes (depending on the delimiters) and backslashes are escaped with a preceding backslash.

There is no special syntax for whitespace characters in string literals.

There is no special Unicode escape sequence for either string or character literals because Timeless source files are assumed to have UTF-8 encoding.

## Sequence syntax

The literal syntax for sequences is <code>[&lt;<i>expr</i>&gt;, …]</code>.

## Tuple syntax

The literal syntax for tuples is <code>(&lt;<i>expr</i>&gt;, &lt;<i>expr</i>&gt;, …)</code>. There are no singleton or empty tuples, thus <code>(&lt;<i>expr</i>&gt;)</code> is not a tuple and `()` is not legal syntax.

## Function comprehension syntax

Function comprehension syntax is <code>{&lt;<i>clause</i>&gt;, …}</code>.

<code>&lt;<i>clause</i>&gt;</code> is either <code>&lt;<i>pattern</i>&gt;<sup>*</sup> ↦ &lt;<i>value</i>&gt;</code> or <code>&lt;<i>pattern</i>&gt;<sup>*</sup> &lt;<i>case</i>&gt;<sup>+</sup></code>.

<code>&lt;<i>case</i>&gt;</code> is <code>| &lt;<i>guard</i>&gt; ↦ &lt;<i>value</i>&gt;</code>.

The last <code>&lt;<i>case</i>&gt;</code> can be <code>| ↦ &lt;<i>value</i>&gt;</code>.

All clauses in a function comprehension must have the same number of <code>&lt;<i>pattern</i>&gt;</code>s.

Adjacent patterns are an exception to the usual interpretation of adjacency as function application.

The character `⟼` is an alternative to `↦`.

## Set comprehension syntax

Set comprehensions have the same syntax as fn comprehensions except that each clause has at most one case and all clauses omit <code>↦ &lt;<i>value</i>&gt;</code>. Every clause has the implicit value `true`.

## Empty function

The empty fn (and empty set) is denoted `{}`.

The literal empty sequence `[]` and literal empty strings `''` and `""` are technically equal to the empty fn `{}`. Nonetheless, the compiler considers `[]` a sequence and `''` and `""` as strings for purposes of type inference.

## Application syntax

Prefix function application is denoted by adjacency, with intervening whitespace if necessary or desired. Intervening whitespace is necessary when both the fn and its argument are atoms.

Application denoted by adjacency is left-associative. Parens around the application argument are allowed, but are only necessary for overriding left-associativity. Application by adjacency has higher precedence than all operators.

## Operator syntax

Operators are curried binary fns with infix syntax.

### Using operators as prefix functions

An operator can be surrounded by parens for use as a curried binary prefix fn. Such a fn is a first-class object which can be applied, to which other fns can be applied, and to which names can be bound. E.g., `a / b` is equivalent to `(/) a b`. An operator immediately surrounded by a comprehension or a literal tuple or sequence doesn't need surrounding parens to be considered a prefix fn. E.g., `[*,/]` and `{0 ↦ *, 1 ↦ /}`.

### Partial application of operators

As in Haskell, partial application of operators is denoted by left and right sections. E.g., `a / b` is equivalent to `(a /) b` and `(/ b) a`. Such sections represent first-class function objects which can be applied, to which other fns can be applied, and to which names can be bound. A section immediately surrounded by a comprehension or a literal tuple or sequence doesn't need surrounding parens to be considered a prefix fn. E.g., `[a *, a /]` and `{0 ↦ a *, 1 ↦ a /}`.

There are two exceptions to the interpretation of <code>(&lt;<i>op</i>&gt; &lt;<i>expr</i>&gt;)</code> as a section:

First, the prefix unary fn `-` (numeric negation) can be distinguished from the binary operator `-`, if necessary, by surrounding both the prefix `-` and its argument with parens, e.g. `(-x)`. As in Haskell, this is an exception to the section interpretation, so that `(-x)` is not a right section of the operator `-`. As with the section interpretation, parens are not necessary in some cases.

Second, <code>(&lt;<i>op</i>&gt; &lt;<i>expr</i>&gt;)</code> in a pattern, where <code>&lt;<i>op</i>&gt;</code> is a predefined comparison operator, is not interpreted as a right section, but rather as an [embedded assertion](#embedded-assertions) with an implied `_` on the left side. As with the section interpretation, parens are not necessary in some cases.

### Predefined operators

The predefined operators are `* / + - : ++ ∩ ∪ = ≠ < > ≤ ≥ ∈ ∉ ⊂ ∧ ∨`.

The comparison operators `= ≠ < > ≤ ≥ ∈ ∉ ⊂` can be followed by `.` to indicate a [debugging assertion](#debugging-assertions).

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
    <td><code>∩</code></td>
    <td>6</td>
    <td>assoc</td>
    <td>yes</td>
  </tr>
  <tr>
    <td><code>∪</code></td>
    <td>5</td>
    <td>assoc</td>
    <td>yes</td>
  </tr>
  <tr>
    <td><code>--</code></td>
    <td>4</td>
    <td>left-assoc</td>
    <td>no</td>
  </tr>
  <tr>
    <td><code>→ ⇸</code></td>
    <td>4</td>
    <td>right-assoc</td>
    <td>no</td>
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

An operation `x ∈ S`, where `S` is a set, is evaluated by applying `S ∪ {_ ↦ false}` to `x`. A well-formedness error in the expressions that produce the left and right side values of the `∈` operation will cause the operation to fail rather than return `false`.

Evaluation of `⊂` operations is handled differently for different kinds of sets, e.g. predefined sets, sets of constants, power sets, etc.

A `∈` or `⊂` operation where the left side is an unbound name (or a tuple containing unbound names) is treated as a [type declaration](#type-declarations).

## Function comprehension semantics

### Function comprehensions with single patterns

Within a clause, <code>&lt;<i>guard</i>&gt;</code> is a boolean-valued expression. A missing guard expression is `true`.

A clause with more than one <code>&lt;<i>case</i>&gt;</code> is semantically equivalent to multiple clauses sharing the same <code>&lt;<i>pattern</i>&gt;</code>, each with a single <code>&lt;<i>case</i>&gt;</code>, but potentially more efficient.

Because of those equivalences, it suffices to describe only the semantics of clauses in the form <code>&lt;<i>pattern</i>&gt; | &lt;<i>guard</i>&gt; ↦ &lt;<i>value</i>&gt;</code>.

The compiler puts each clause into _normal_ form by generating a new name <code>&lt;<i>arg name</i>&gt;</code> and rewriting the clause with a new guard expression as

<code>&lt;<i>arg name</i>&gt; | &lt;<i>pattern</i>&gt; = &lt;<i>arg name</i>&gt; ∧ &lt;<i>guard</i>&gt; ↦ &lt;<i>value</i>&gt;</code>.

Because of this rewriting of clause structure, it further suffices to describe only the semantics of clauses in normal form, i.e. whose pattern is a single unbound name.

When a clause in normal form is applied to a value `v`, <code>&lt;<i>arg name</i>&gt;</code> is bound to the value `v` within the the guard and value expressions.

An expression is _well-formed_ with respect to a set of bindings if for every function application in the expression the argument is in the domain of the function.

Each clause is effectively a separate function definition. The domain of a clause in normal form is all the potential values of <code>&lt;<i>arg name</i>&gt;</code> for which the unbound names in the guard expression (outside of any contained comprehensions) have at least one set of bindings that make the guard expression both well-formed and true and the value expression well-formed.

For a function comprehension with single patterns, the domain is the union of the domains of the clauses. The domain contributions from each clause can overlap (i.e., have non-empty intersection). The first clause wins when more than one clause applies to a value.

The scope of bindings of the unbound names in a guard expression extends only to the value expression in the same clause, not the rest of the function definition.

The value expression can have multiple values for a given argument value. For example, the function `{a++b ↦ a}` is multi-valued.

### Function comprehensions with multiple patterns

A function comprehension with a single clause with more than one <code>&lt;<i>pattern</i>&gt;</code> is semantically equivalent to a comprehension with a single clause with only the first pattern, where the value is a function with the remaining patterns. E.g. <code>{&lt;<i>pattern1</i>&gt; &lt;<i>pattern2</i>&gt; | &lt;<i>guard</i>&gt; ↦ &lt;<i>value</i>&gt;}</code> is equivalent to <code>{&lt;<i>pattern1</i>&gt; ↦ {&lt;<i>pattern2</i>&gt; | &lt;<i>guard</i>&gt; ↦ &lt;<i>value</i>&gt;}}</code>.

A function comprehension with multiple clauses with multiple patterns can be thought of as the [recursive union](#recursive-union-and-intersection) of comprehensions with single clauses and multiple patterns.

In practice, multiple-pattern comprehensions are evaluated in the same way as single-pattern comprehensions, where if any pattern fails to match its argument, evaluation falls through to the next clause.

### Function comprehensions with no patterns

A function comprehension with no patterns is equivalent to the same comprehension with `_` as a pattern for each clause, which is applied to some value which is ignored. E.g. <code>{| &lt;<i>guard</i>&gt; ↦ &lt;<i>value1</i>&gt; | ↦ &lt;<i>value2</i>&gt;}</code> is equivalent to <code>{_ | &lt;<i>guard</i>&gt; ↦ &lt;<i>value1</i>&gt; | ↦ &lt;<i>value2</i>&gt;} true</code>.

## Set comprehension semantics

Set comprehensions have the same semantics as fn comprehensions, but where every clause has an implicit `true` value.

## Shadowing and closures

If a name is bound in an outer context, it retains that binding in all inner contexts. Thus, shadowing of a name in an outer context by a name in an inner context is not possible in Timeless.

However, another kind of shadowing is possible. Fn and set comprehensions are closures in the sense that they are evaluated in the lexical context where they were defined, rather than the lexical context where they are used. Therefore, if a name is unbound in the definition context, it remains unbound at the start of evaluation, even if the name is bound in the context around the evaluation. For example, if `foo = {n ↦ n+1}` and `bar = {n ↦ foo(n+10)}`, when evaluating `bar(1)` the `n` in `foo` is not bound to `1`.

Accidental use of bound names can be avoided in an editor if free names are highlighted. Define the _container_ of an expression to be the comprehension that most proximally contains the expression. A name is defined to be _free_ if it doesn't appear outside its container, except in other comprehensions. Such free names could be highlighted. Names at top level that are not predefined could also be highlighted.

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
    <td><code>{n ∈ Int ↦ inc n}</code></td>
    <td><code>{n | n ∈ Int ↦ inc n}</code></td>
  </tr>
  <tr>
    <td><code>{n ∈ Int | i = inc n ↦ i}</code></td>
    <td><code>{n | n ∈ Int ∧ i = inc n ↦ i}</code></td>
  </tr>
  <tr>
    <td><code>{x>0 ↦ -x}</code></td>
    <td><code>{x | x>0 ↦ -x}</code></td>
  </tr>
  <tr>
    <td><code>{(a ∈ Str, b ∈ Str) ↦ a++b}</code></td>
    <td><code>{(a,b) | a ∈ Str ∧ b ∈ Str ↦ a++b}</code></td>
  </tr>
  <tr>
    <td><code>{(a,b) ∈ (Str,Str) ↦ a++b}</code></td>
    <td><code>{(a,b) | (a,b) ∈ (Str,Str) ↦ a++b}</code></td>
  </tr>
  <tr>
    <td><code>{[a,b] ∈ [Str,Str] ↦ a++b}</code></td>
    <td><code>{[a,b] | [a,b] ∈ [Str,Str] ↦ a++b}</code></td>
  </tr>
</table>

## Evaluation and backtracking

The semantics of expression evaluation are as follows.

The top-level assertions can be considered to be joined by `∧` operators into a single assertion, so that evaluation of the top-level assertions is essentially equivalent to evaluating a guard expression in a clause.

Infix operations are evaluated as if they are curried function applications.

Function applications, except for `=` operations, are evaluated by first checking for well-formedness, i.e. that the value is in the domain of the function. If the value is not in the domain, a _fail_ message is returned to the evaluating context of the expression. If the value is in the domain, the first (or only) of the possible application values is returned to the evaluating context. If the evaluating context determines that the returned value is not useful, because it causes a well-formedness error elsewhere, then the next value will be returned, i.e., backtracking occurs. If none of the returned values are useful, a _fail_ message is returned.

Backtracking can be nested, meaning for each of multiple values in an evaluation context, multiple values may be explored in a sub-context.

When evaluating function applications where the fn is composed of more than one clause (assumed to be in normal form), the guard expression of each clause is evaluated in turn. If a guard expression is not well-formed or is false, the guard expression of the next clause is evaluated. If no guard expression is well-formed and true, then the function application is considered not well-formed and returns a _fail_ message.

A _fail_ message can propagate all the way to the outermost evaluation context, which indicates a programming error. The outermost context is either the REPL or the evaluation of `stdout`. A useful debugger could display the entire call stack through which the _fail_ message propagated, because it isn't necessarily obvious at which level the programming error occurred.

There is no _cut_ operator in Timeless, for now at least.

## Unification

`=` operations in guard expressions and at top-level are evaluated by attempting to unify the expression, meaning to find bindings for the unbound names on both sides of the operation that make both sides of the expression well-formed and satisfy the rest of the guard expression (or the rest of the top-level assertions). There may be multiple satisfying sets of bindings, which cause a function to be multi-valued.

An implication of the evaluation semantics of `=` operations is that `=` plays both of the roles that in other languages would be called assignment and equality testing.

Currently, unification of expressions with unbound names is limited to the so-called _destructuring_ expressions:

* `:` operations,
* `++` operations,
* sequence literals,
* tuple literals,
* fn comprehensions without guards and with patterns that are atomic literals, i.e. literal numbers, characters and strings,
* operations of the form `f ∪ _`, where `f` is a destructuring fn comprehension,
* `+ - * /` operations, where one side has no unbound names.

Destructuring expressions can contain unbound names, other destructuring expressions, and any expression with only bound names.

A destructuring fn comprehension `f` can only unify with a fn whose domain is equal to the domain of `f`. An operation `f ∪ _`, where `f` is a destructuring fn comprehension, will unify with any fn whose domain is a superset of the domain of `f`.

Currently, only `++` destructuring operations can have multiple bindings.

## Type checking and inference

Type checking is dynamic in Timeless. Explicit type checking is done when evaluating assertions in guard expressions, and implicit type checking is done when checking expressions for well-formedness. Explicit and implicit type "failures" are semantically meaningful, as they control flow in a program. Only when the failures propagate all the way up the call stack to `stdout` or the REPL are the failures considered errors.

Explicit and implicit type checking are treated the same with regard to control flow, because they are equally valid ways of indicating type. Types that would be inferred in a statically-checked language like Haskell are detected in Timeless through well-formedness checks.

Type checking is necessarily dynamic because assertions can involve objects that are computed, rather than predefined. For example, set membership involving a computed set could be difficult or impossible to check at compile time.

In some cases a Timeless compiler could, theoretically, do static type checking and type inference. To the extent static type analysis is possible, it could be useful for detecting unreachable clauses, finding cases that will propagate failures to `stdout` or the REPL, and optimizing generated code.

References in this document to "inference" refer to a theoretical static type checker.

## Type declarations

When the left side of a `∈` or `⊂` assertion is an unbound name in the current context, or a tuple containing unbound names, the assertion is called a type declaration and treated as a constraint on the name. An `=` assertion binding the unbound name must satisfy the constraint, or the bound value must be coerced into satisfying it. In particular, a function is coerced into satisfying a constraint by limiting its domain, and if necessary the domain of its values, etc.

In practice, a function is not actually modified to satisfy a type declaration. Instead, additional well-formedness checks on expressions involving the function are derived from the type declaration. These may be done at either compile time or evaluation time. The derived checks are semantically meaningful, meaning the checks can alter program flow, so the compiler must produce an error if it can't figure out how to do either compile-time or evaluation-time derived checks.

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

The predefined infix functions, a.k.a. operators, are `* / + - : ++ ∩ ∪ = ≠ < > ≤ ≥ ∈ ∉ ⊂ ∧ ∨`.

### Debugging assertions

The predefined comparison operators can be followed by `.`, i.e. `=. ≠. <. >. ≤. ≥. ∈. ∉. ⊂.`, to indicate to the compiler that the operation is a debugging assertion and can be omitted without changing the semantics of the program. A compiler option switches evaluation of such operations on and off.

Debugging assertions can be [embedded](#embedded-assertions) in patterns. When embedded debugging assertions are not evaluated, the compiler treats them as having been replaced by their left sides.

An editor could optionally optionally omit such operations, or highlight them rather than display the `.` suffix.

### Cons

`:` is cons for sequences, including strings. `:` is right-associative, so `[a,b,c]` is equivalent to `a:b:c:[]`.

A non-character object can be cons'ed onto a string.

`:` is predefined so it can be used as a pattern, but it could have been defined in terms of `++` as:

```
#infixr 7 :
(:) = {x s ↦ [x]++s}
```

### Concatenation

`++` is concat for sequences, including strings. `++` is associative.

A non-string sequence can be concat'ed with a string.

`++` is predefined so it can be used as a pattern, but it could have been defined in terms of `:` as:

```
#infixa 7 ++
(++) ∈ Seq → Seq → Seq
(++) =
{[]     s ↦ s,
 (x:xs) s ↦ x : (xs++s)}
```

### Union and intersection

`∪` and `∩` are union and intersection of sets.

The union operator `∪` can operate on non-set functions. The domain of `f ∪ g` is the union of the domains of `f` and `g`. When the domains of `f` and `g` overlap, the values of `f` take precedence over those of `g`. This implies that for a fn or set comprehension with a single pattern in each clause, <code>{&lt;<i>clause1</i>&gt;, &lt;<i>clause2</i>&gt;}</code> is equivalent to <code>{&lt;<i>clause1</i>&gt;} ∪ {&lt;<i>clause2</i>&gt;}</code>.

`∪` can be used to add missing keys to a fn so that it can be passed to another fn. E.g. if the argument to `f` must be a fn with keys `'foo'` and `'bar'`, then a fn `g` which may be missing keys `'foo'` or `'bar'` can be passed as an argument to `f` with some default values for the missing keys as `f (g ∪ {'foo' ↦ {}, 'bar' ↦ {}})`.

The intersection operator can operate on non-set functions. The domain of `f ∩ g` is the intersection of the domains of `f` and `g`. The values of `f` take precedence over those of `g`.

#### Recursive union and intersection

`∪∪`,`∪∪∪`,`∪∪∪∪` etc. and `∩∩`,`∩∩∩`,`∩∩∩∩` etc. are recursive union and intersection of functions.

To define recursive union, we assume there is a prefix function `runion` such that `runion 1 = (∪)`, `runion 2 = (∪∪)`, etc.

The domain of `runion n f g` is the union of the domains of `f` and `g`, and the value of `runion n f g x` when `x` is in the domains of both `f` and `g` is `runion (n-1) (f x) (g x)`.

For a fn or set comprehension with `n` patterns in each clause, <code>{&lt;<i>clause1</i>&gt;, &lt;<i>clause2</i>&gt;}</code> is equivalent to <code>runion n {&lt;<i>clause1</i>&gt;} {&lt;<i>clause2</i>&gt;}</code>.

Recursive intersection is defined similarly to recursive union. Recursive intersection can be used to limit the domains of patterns in a multiple-pattern fn comprehension.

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

`Dm` returns the domain set of a fn. `Im` returns the image set of a fn, meaning the image of the domain through the fn. The compiler will not always be able to figure out the image of a fn.

`Dm` and `Im` can be applied to sequences, including strings.

The image of `a..b` is the set of integers or characters from `a` to `b`. The image of a sequence is exactly the elements of the sequence.

### Cardinality

`len` applied to a fn gives the cardinality of the domain of the fn. `len` of a fn with infinite domain is `∞`. The compiler will not always be able to determine cardinality.

`len` can be applied to sequences and sets.

### Character conversion

`charInt` converts a character to an Unicode code point integer. `intChar` is the inverse of `charInt`.

# Library functions

These are definitions of fns that can be written in terms of predefined Timeless objects. Such definitions are imported via `#use`. The particular names chosen here are referenced elsewhere in this document, but could be changed as they are not built in to the compiler.

## Library sets and set-producing functions

### Natural numbers

```
Nat = {n ∈ Int | n≥0}
```

### Sets of sets or sequences

`SetOf` and `SeqOf` are fns that are applied to a set and return a set. E.g.:

* `SetOf Num` is the set of sets of numbers
* `SetOf (SetOf Int)` is the set of sets of sets of integers
* `SeqOf Int` is the set of sequences with integer values

```
SetOf = {S ↦ {T | T ⊂ S}}
```

```
SeqOf = {S ↦ {s ∈ Seq | Im s ⊂ S}}
```

Alternatively:

```
SeqOf = {S ↦ {s ∈ Seq ∩ (Nat ⇸ S)}
```

### Image of a set under a function

`ImOf` applied to a set `S` and a fn `f` returns the image of `S` under `f`:

```
ImOf = {S f ↦ Im {x ∈ S ↦ f x}}
```

## Library infix functions

The library infix functions, a.k.a. operators, defined so far are: `∘ $ .. -- → ⇸ ⊃`. 

### Function composition

`f ∘ g` is the composition of fns `f` and `g`. Thus `(f ∘ g) x` is equivalent to `f (g x)`. `∘` is associative.

```
#infixa 10 ∘
(∘) = {f g ↦ {x ↦ f (g x)}}
```

### Function application operator

`f $ g $ x` is equivalent to `f (g x)`.

```
#infixr 0 $
($) = {f x ↦ f x}
```
### Range

`a..b` generates a sequence of integers or characters from `a` to `b` inclusive. `a` and `b` must have the same type. `..` is non-associative.

The right side of an integer-valued range can be `∞`.

```
#infix 8 ..
(..) ∈ (Int → Int → SeqOf Int) ∪ (Char → Char → SeqOf Char)
(..) =
{a ∈ Int ↦
 {a ↦ [a],
  b | a<b ↦ a : (inc a..b)},

 c ∈. Char ↦
 {c ↦ [c],
  d | a = charInt c ∧
      b = charInt d ∧
      a<b
    ↦ c : (intChar(inc a)..d)}}
```

### Set difference

`--` is set difference, a.k.a. relative complement of sets.

```
#infixl 4 --
(--) ∈. Set → Set → Set
(--) = {A B ↦ {x ∈ A | x ∉ B}}
```

### Function type

`A → B` is the set of all fns with domain `A` and codomain `B`. Thus, if `f ∈ A → B`, `f` is a total function from `A` into `B`.

`A ⇸ B` is the set of all fns with domain a subset of `A` and codomain `B`. Thus, if `f ∈ A ⇸ B`, `f` is a partial function from `A` into `B`.

`→` and `⇸` are right-associative.

```
#infixr 4 →

(→) =
{(A ∈. Set) (B ∈. Set) ↦
 {f ∈. Fn | Dm f = A ∧ Im f ⊂ B}}
```

```
#infixr 4 ⇸

(⇸) =
{(A ∈. Set) (B ∈. Set) ↦
 {f ∈. Fn | Dm f ⊂ A ∧ Im f ⊂ B}}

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
id = {x ↦ x}
```

### Constant function

```
const = {x ↦ {y ↦ x}}
```

### Increment and decrement

```
inc = {x ↦ x+1}
dec = {x ↦ x-1}
```

### Conditional

`if` can be a function because Timeless is [non-strict](http://en.wikipedia.org/wiki/Strict_programming_language) and application arguments are lazily evaluated.

Note that `=` operations in the condition expression are equality tests, not assignments.

```
if =
{cond then else
 | cond ↦ then
 |      ↦ else}
```

### Boolean negation

```
¬ =
{true  ↦ false,
 false ↦ true}
```

### Logical implication

```
implies = {p q ↦ ¬p ∨ q}
```

### Flip

```
flip = {f ↦ {a b ↦ f b a}}
```

### Sequence extraction

```
first = {x:_ ↦ x}
```

```
rest = {_:xs ↦ xs}
```

Three equivalent definitions of `second`:

```
second = {_:x:_ ↦ x}
```

```
second = {s | len s ≥ 2 ↦ first (rest s)}
```

The Timeless compiler can infer that `s` has length ≥ 2 from the domains of `first` and `rest`, so the definition of `second` can be simply:

```
second = {s ↦ first (rest s)}
```

```
take ∈ Nat → Seq → Seq
take =
{0 _ ↦ [],
 n (x:xs) ↦ x : take (dec n) xs}
```

### Higher order sequence functions

```
map ∈ Fn → Seq → Seq
map =
{_ [] ↦ [],
 f (x:xs) ↦ f x : map f xs}
```

```
filter ∈ Set → Seq → Seq
filter =
{_ [] ↦ [],
 S (x:xs) | r = filter S xs ↦
  {| x ∈ S  ↦ x:r
   |        ↦ r}
}
```

```
remove ∈ Set → Seq → Seq
remove =
{_ [] ↦ [],
 S (x:xs) | r = remove S xs ↦
  {| x ∈ S  ↦ r
   |        ↦ x:r}
}
```

```
foldl ∈ (U ⇸ U ⇸ U) → U → Seq → Seq
foldl =
{_ z [] ↦ z,
 f z (x:xs) ↦ foldl f (f z x) xs}

reduce = foldl
```

```
foldr ∈ (U ⇸ U ⇸ U) → U → Seq → Seq
foldr =
{_ z [] ↦ z,
 f z (x:xs) ↦ f x (foldr f z xs)}
```

```
mapcat ∈ (U ⇸ Seq) → Seq → Seq
mapcat = {f s ↦ reduce (++) [] (map f s)}
```

### Zip

Several definitions of `zip` are given, illustrating various approaches to [type policy](#type-policy).

The first three definitions use simple type assertions that cover all cases.

```
zip =
{(a ∈ Seq) (b ∈ Seq)
  | a=[] ∨ b=[]      ↦ []
  | a=x:xs ∧ b=y:ys  ↦ (x,y) : zip xs ys}
```

```
zip ∈ Seq → Seq → SeqOf (U,U)
zip =
{[] _ ↦ [],
 _ [] ↦ [],
 (x:xs) (y:ys) ↦ (x,y) : zip xs ys}
```

```
zip =
{[] _ ↦ [],
 _ [] ↦ [],
 (x:xs) (y:ys) ↦ (x,y) : zip xs ys
} ∩∩ {(∈ Seq) (∈ Seq)}
```

The next definition is an example of declaring a type only for the cases that aren't implicitly typed, where the function has an overall non-dependent type.

```
zip =
{[] (∈ Seq) ↦ [],
 (∈ Seq) [] ↦ [],
 (x:xs) (y:ys) ↦ (x,y) : zip xs ys}
```

The last definition has no explicit type assertions, thereby allowing one argument to be a non-sequence when the other argument is `[]`, which means the function has a dependent type.

```
zip =
{[] _ ↦ [],
 _ [] ↦ [],
 (x:xs) (y:ys) ↦ (x,y) : zip xs ys}
```

# Source files

A Timeless source file contains global (top-level) assertions of the form <code>&lt;<i>name</i>&gt; &lt;<i>op</i>&gt; &lt;<i>expr</i>&gt;</code>, where <code>&lt;<i>op</i>&gt;</code> is one of `= ∈ ⊂`. The assertions are order-independent.

`∈` and `⊂` top-level assertions are treated as [type declarations](#type-declarations).

Eventually, the compiler may allow more kinds of global assertions, including destructuring assertions and other operators than `= ∈ ⊂`.

Top-level assertions must be separated by at least one newline. If the right side of a top-level assertion is an application that isn't surrounded by parens, there must not be a newline between the fn and argument of the application.

Timeless source files typically have a `.tl` extension.

## Importing definitions from another file

If `#use` is the first token on a line, what follows on the line must be a path to one or more Timeless source or object files. The path can be either absolute or relative to the folder containing the current file. The path may contain globs. The path must not include a `.tl` extension. Not including the extension makes paths simpler, but also allows the compiler to import either source or object files.

Importing a file brings the imported global (top-level) definitions into the current namespace. If a name `foo` is defined in the current file, it doesn't affect any name `foo` with local scope in an imported file, but produces an error if there is a top-level `foo` in the imported file.

## Command line programs

When Timeless code is run from the command line (rather than a REPL) there is a pre-defined name `stdin`, which is bound to a lazy string of indefinite length, potentially infinite. The source file must bind the name `stdout` to a string-valued expression, usually involving `stdin`. Simple examples are `stdout = "Hello, world!"` and `stdout = stdin`.

The compiler will arrange to output intermediate results to `stdout` at appropriate times. Regardless of what intermediate results have already been output, if the program reaches a point where there is no well-formed expression to evaluate, the program stops and errors. 

Only one string is output to `stdout`, even if there is more than one value of the `stdout` expression.

# Parser combinators

Timeless is well suited for writing parser combinators that recognize and transform sequences, e.g. transforming `stdin` to `stdout`. Function or set comprehensions with patterns containing `++` operations can recognize inputs via backtracking search.

Examples:

* [A parser that recognizes S-expressions and builds an AST](https://github.com/egamble/timeless/blob/master/src/tl/sexp.tl)
* [A parser that recognizes composite-length strings](https://github.com/egamble/timeless/blob/master/src/tl/composite.tl)

# Factorial example

```
fact =
{0 ↦ 1,
 n ∈ Nat ↦ n * fact (dec n)}
```

```
fact ∈ Nat → Nat
fact =
{0 ↦ 1,
 n ↦ n * fact (dec n)
}
```

# Non-ASCII syntactic elements

For reference, the Unicode code points of all the non-ASCII characters in Timeless syntax are given below.

Suggested ASCII equivalents of the non-ASCII characters are also given. These are not recognized by the Timeless compiler, but could be recognized, for example, by a Timeless-specific editor mode, or by a preprocessor, and translated into the correct non-ASCII syntax.

<table>
  <tr>
    <th>character</th>
    <th>code point</th>
    <th>ASCII equivalent</th>
  </tr>
  <tr>
    <td><code>↦</code></td>
    <td>U+21A6</td>
    <td><code>=&gt;</code></td>
  </tr>
  <tr>
    <td><code>⟼</code></td>
    <td>U+27FC</td>
    <td><code>==&gt;</code></td>
  </tr>
  <tr>
    <td><code>→</code></td>
    <td>U+2192</td>
    <td><code>-&gt;</code></td>
  </tr>
  <tr>
    <td><code>⇸</code></td>
    <td>U+21F8</td>
    <td><code>+&gt;</code></td>
  </tr>
  <tr>
    <td><code>∘</code></td>
    <td>U+2218</td>
    <td><code>.-</code></td>
  </tr>
  <tr>
    <td><code>∩</code></td>
    <td>U+2229</td>
    <td><code>&amp;-</code></td>
  </tr>
  <tr>
    <td><code>∪</code></td>
    <td>U+222A</td>
    <td><code>|-</code></td>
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
    <td><code>~-</code></td>
  </tr>
  <tr>
    <td><code>≠</code></td>
    <td>U+2260</td>
    <td><code>/=</code></td>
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
    <td><code>&lt;-</code></td>
  </tr>
  <tr>
    <td><code>∉</code></td>
    <td>U+2209</td>
    <td><code>/&lt;-</code></td>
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
