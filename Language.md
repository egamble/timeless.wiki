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
  * [SetFns](#setfns)
* [Syntax](#syntax)
  * [UTF-8 encoding](#utf-8-encoding)
  * [Names](#names)
    * [Predefined special names](#predefined-special-names)
    * [User-defined special names](#user-defined-special-names)
  * [Whitespace](#whitespace)
  * [Number syntax](#number-syntax)
  * [Character and string syntax](#character-and-string-syntax)
  * [Sequence and tuple syntax](#sequence-and-tuple-syntax)
  * [Function comprehension syntax](#function-comprehension-syntax)
  * [Set comprehension syntax](#set-comprehension-syntax)
  * [Empty literals](#empty-literals)
  * [Application syntax](#application-syntax)
  * [Operator syntax](#operator-syntax)
    * [Using operators as prefix functions](#using-operators-as-prefix-functions)
    * [Operator sections](#operator-sections)
    * [User-defined operators](#user-defined-operators)
    * [Precedence and associativity table](#precedence-and-associativity-table)
  * [Comments](#comments)
* [Semantics](#semantics)
  * [Application semantics](#application-semantics)
  * [Sequence and tuple sections](#sequence-and-tuple-sections)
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
* [Predefined names](#predefined-names)
  * [Predefined sets](#predefined-sets)
  * [Predefined operators](#predefined-operators)
    * [SetFn operator](#setfn-operator)
    * [Cons](#cons)
    * [Concatenation](#concatenation)
    * [Union](#union)
    * [Intersection](#intersection)
      * [Domain restriction](#domain-restriction)
    * [Set difference](#set-difference)
    * [Sets of functions](#sets-of-functions)
    * [Numeric comparison](#numeric-comparison)
    * [Set comparison](#set-comparison)
    * [Boolean operators](#boolean-operators)
    * [Function composition](#function-composition)
    * [Function application operator](#function-application-operator)
    * [Range](#range)
  * [Predefined prefix functions](#predefined-prefix-functions)
    * [Numeric negation](#numeric-negation)
    * [Boolean negation](#boolean-negation)
    * [Domain and image](#domain-and-image)
    * [Cardinality](#cardinality)
    * [Character conversion](#character-conversion)
* [Source files](#source-files)
* [Non-ASCII syntactic elements](#non-ascii-syntactic-elements)

# Data types

There are six fundamental types of objects: numbers, booleans, characters, functions (called "fns"), sets and tuples. Sequences are a subtype of functions, and strings are a subtype of sequences.

## Numbers

Numbers, initially anyway, comprise integers (probably longs or bigints) and floats (probably doubles). For simplicity, a float and an integer with the same numerical value are considered equal in Timeless. The set of numbers `Num` thus (conceptually anyway) includes each numerical value only once, and `Int ⊂ Num`.

There is a numeric value `∞` (also named `inf`) representing the cardinality of infinite sets. In Timeless all infinite sets are considered to have the same cardinality. E.g. `len Any = ∞`. `∞` is greater than all other numbers. `∞` is in the sets `Int` and `Num`.

## Booleans

`true` and `false`, distinct from all other objects.

## Characters

Characters are boxed Unicode code points. The predefined fn `charInt` can convert a character to a code point integer. `intChar` is the inverse of `charInt`.

## Functions

Functions ("fns") always have arity one. Higher arity fns are represented by fns returning fns (i.e. currying).

Functions in Timeless normally have only one result value for each value in their domains, but it is possible for Timeless functions to be multivalued. In a strict sense, such "functions" are actually relations or predicates. An example of such a multivalued fn is:

`
{a++b-->a}
`

Timeless functions take both of the roles that in other languages are played by two distinct types: lambdas (first class functions) and dictionaries (associative arrays).

## Sequences

Sequences are fns with domain `0` to `n` (where `n` can be `∞`). Sequences can be applied in the same way as other fns. `Dm` and `Im` apply to sequences in the same way they apply to other fns.

## Strings

Strings are sequences of characters. Strings can be applied in the same way as other fns. `Dm` and `Im` apply to strings in the same way they apply to other fns.

## Sets

There are both predefined and user-defined sets. Predefined sets include `Any`, the set of all objects (this is naïve set theory, so we won't worry much about Russell's Paradox), `Num`, `Int`, `Bool`, `Char`, `Set`, `Fn`, `Seq`, `Str`, and `SetFn`. Sets are primarily useful in assertions.

## Tuples

Tuples are an alternative to sequences for containing multiple objects in a given order. There are no singleton or empty tuples.

The set `Fn` includes tuples of fns, which are considered to be fns that can be applied to tuples of the same arity. The set `Set` includes tuples of sets, which are considered to be Cartesian products of sets.

## SetFns

The predefined set `SetFn` comprises all sets, together with every constant function whose value is a member of `SetFn`. (A constant function is one where every value in the domain is mapped to the same value.)

For example, `{∈A -> ∈B --> C}`, where `A`, `B` and `C` are sets, is a member of `SetFn`.

# Syntax

## UTF-8 encoding

Timeless source files, and input and output streams to Timeless programs, have UTF-8 encoding. Some predefined names in Timeless include non-ASCII Unicode characters, but can be written with alternative [ASCII equivalents](#non-ascii-syntactic-elements).

## Names

There are two kinds of names: _normal_ and _special_. Normal names are composed of ASCII alphanumeric characters and underscore and may not begin with a digit.

Special names may be composed of any Unicode characters except newline, tab, space and ``()[]{}"'` ``. Special names may not begin with an ASCII alphanumeric character or underscore.

Special names don't have to be [whitespace-separated](#whitespace) from other names and literal numbers.

If a sequence of characters in a Timeless source file could be parsed as two different special names, the longer name wins. For example, `-->` is parsed as a single name, rather than `-` followed by `->`.

The name consisting of a single underscore, used as a wild card in patterns, is normal.

Names are case sensitive. By convention, names of sets, or fns whose values are sets, begin with an upper case letter.

### Predefined special names

All predefined operator names are special. The [ASCII equivalents](#non-ascii-syntactic-elements) of non-ASCII operator names are also special.

The arrows <code>-></code> and <code>--></code>, the guard indicator <code>|</code>, and the comma `,` are not operators, but are treated syntactically like operators, thereby special names, with lower [precedence](#precedence-and-associativity-table) than all operators.

The non-operator predefined special names are `¬` and `∞`. All other non-operator predefined names are normal. For example, `inf`, `len` and `Any` are normal names.

### User-defined special names

All [user-defined operator](#user-defined-operators) names are special. User-defined operators are defined with `#infix<|a|l|r>`.

Non-operator user-defined special names must be declared as such with <code>#name &lt;<i>name1</i>&gt; &lt;<i>name2</i>&gt; …</code>.

`#infix<|a|l|r>` and `#name` must be the first token on a line. `#infix<|a|l|r>` and `#name` apply only to code subsequent to the lines in which they appear, so that the parser can make a single pass over the file.

## Whitespace

Whitespace (newline, tab, or space) is necessary to separate two [normal](#names) names, two numbers, or a normal name and a number. [Special](#names) names and string and character literals don't have to be whitespace-separated.

Newlines are also used to separate assertions in [guards](#function-comprehension-syntax) and at [top-level](#source-files).

## Number syntax

Number literals consist of an optional negative sign followed by decimal digits, followed optionally by a decimal point and more decimal digits. The optional decimal point takes syntactic precedence over the [ASCII equivalent](#non-ascii-syntactic-elements) of the [composition operator](#function-composition).

There is no radix specifier; all finite number literals are decimal.

The names `∞` and `inf` are predefined to have an infinite value.

## Character and string syntax

Character literals consist of a backtick preceding the character itself for all characters including Unicode characters. Three characters have alternative literal forms: `` `newline``, `` `tab``, and `` `space``.

String literals are delimited by either single or double quotes. Any characters, including whitespace and Unicode characters, may be included in a string literal. Within the string literal, single or double quotes (depending on the delimiters) and backslashes are escaped with a preceding backslash.

There is no special syntax for whitespace characters in string literals.

There is no special Unicode escape sequence for either string or character literals because Timeless source files are assumed to have UTF-8 encoding.

## Sequence and tuple syntax

The literal syntax for sequences is <code>[ &lt;<i>expr</i>&gt; <i>(</i>, &lt;<i>expr</i>&gt;<i>)</i>* ]</code> or `[]`.

The literal syntax for tuples is <code>( &lt;<i>expr</i>&gt; <i>(</i>, &lt;<i>expr</i>&gt;<i>)</i>&#x207a; )</code>. There are no singleton or empty tuples, thus <code>( &lt;<i>expr</i>&gt; )</code> is not a tuple and `()` is not legal syntax.

The syntax for [sequence and tuple sections](#sequence-and-tuple-sections) is the same as for literal sequences and tuples, where one or more <code>( &lt;<i>expr</i>&gt;</code> is omitted from before or after a comma. Unlike [operator sections](#operator-sections), the parentheses or brackets delimiting a sequence or tuple section are always required.

## Function comprehension syntax

Function comprehension syntax is <code>{ &lt;<i>clause</i>&gt; <i>(</i>, &lt;<i>clause</i>&gt;<i>)</i>* }</code>, where <code>&lt;<i>clause</i>&gt;</code> is <code>&lt;<i>patterns</i>&gt; &lt;<i>guard-form</i>&gt; &lt;<i>value-form</i>&gt;</code>.

<code>&lt;<i>patterns</i>&gt;</code> is <code>&lt;<i>pattern</i>&gt; <i>(</i>-> &lt;<i>pattern</i>&gt;<i>)</i>*</code>.

<code>&lt;<i>guard-form</i>&gt;</code> is <code>| &lt;<i>guard</i>&gt;</code>.

<code>&lt;<i>value-form</i>&gt;</code> is <code>--> &lt;<i>value</i>&gt;</code>.

Both the <code>&lt;<i>patterns</i>&gt;</code> and the <code>&lt;<i>guard-form</i>&gt;</code> may be omitted. The <code>&lt;<i>patterns</i>&gt;</code> may not be omitted if the preceding clause had no <code>&lt;<i>guard-form</i>&gt;</code>.

The arrows `->` and `-->` are interchangeable, but a useful convention is that the rightmost arrow is `-->`.

The <code>&lt;<i>guard</i>&gt;</code> may be written as several expressions separated by newlines, which are joined together by implicit `∧` operators. This implies that if a newline occurs between the left and right sides of a fn application at the top level of the guard, the application must be surrounded by parens.

A clause with multiple patterns represents a curried function. All the clauses that have patterns within a function comprehension must have the same number of patterns. The first clause must have at least one pattern.

## Set comprehension syntax

Set comprehension syntax is <code>{ &lt;<i>clause</i>&gt; <i>(</i>, &lt;<i>clause</i>&gt;<i>)</i>* }</code>, where <code>&lt;<i>clause</i>&gt;</code> is <code>&lt;<i>pattern</i>&gt;</code> or <code>&lt;<i>pattern</i>&gt; | &lt;<i>guard</i>&gt;</code>.

## Empty literals

The literal empty set is denoted `{}`.

The literal empty sequence `[]` and literal empty strings `''` and `""` are technically equal. Nonetheless, the compiler considers `[]` a sequence and `''` and `""` as strings for purposes of type inference.

There is no literal for empty fns in general.

## Application syntax

Prefix function application is denoted by adjacency, with intervening [whitespace](#whitespace) if necessary or desired.

Application denoted by adjacency is left-associative. Parens around the application argument are allowed, but are only necessary for overriding left-associativity. Application by adjacency has higher precedence than all operators.

## Operator syntax

Operators are curried binary fns with infix syntax.

### Using operators as prefix functions

An operator can be surrounded by parens for use as a curried binary prefix fn. Such a fn is a first-class object which can be applied, to which other fns can be applied, and to which names can be bound. E.g., `a / b` is equivalent to `(/) a b`. An operator immediately surrounded by a comprehension or a literal tuple or sequence doesn't need surrounding parens to be considered a prefix fn. E.g., `[*,/]` and `{0-->*, 1-->/}`.

### Operator sections

As in Haskell, partial application of operators is denoted by left and right sections. E.g., `a / b` is equivalent to `(a /) b` and `(/ b) a`. Such sections represent first-class function objects which can be applied, to which other fns can be applied, and to which names can be bound. A section immediately surrounded by a comprehension or a literal tuple or sequence doesn't need surrounding parens to be considered a prefix fn. E.g., `[a *, a /]` and `{0-->a *, 1-->a /}`.

There are two exceptions to the interpretation of <code>(&lt;<i>op</i>&gt; &lt;<i>expr</i>&gt;)</code> as a section:

First, the prefix unary fn `-` (numeric negation) can be distinguished from the binary operator `-`, if necessary, by surrounding both the prefix `-` and its argument with parens, e.g. `(-x)`. As in Haskell, this is an exception to the section interpretation, so that `(-x)` is not a right section of the operator `-`. As with the section interpretation, parens are not necessary in some cases.

Second, <code>(&lt;<i>op</i>&gt; &lt;<i>expr</i>&gt;)</code> in a pattern, where <code>&lt;<i>op</i>&gt;</code> is a predefined comparison operator, is not interpreted as a right section, but rather as an [embedded assertion](#embedded-assertions) with an implied `_` on the left side. As with the section interpretation, parens are not necessary in some cases.

### User-defined operators

Inspired by Haskell, a name can be declared to have operator (infix) syntax with a given precedence level. A name is declared to be a non-associative operator with <code>#infix &lt;<i>precedence level</i>&gt; &lt;<i>name</i>&gt;</code>. `#infix` must be the first token on a line. Similarly, `#infixa`, `#infixl` and `#infixr` declare associative, left-associative, and right-associative infix names.

A name declared to be an operator must be surrounded by parens where it is defined. E.g. if `%` is declared to be an operator, `%` must be defined with an assertion `(%) = ...`.

It is an error for a predefined name to appear in an `#infix<|a|l|r>` declaration.

### Precedence and associativity table

These are the precedence levels and associativity of the predefined operators:

<table>
  <tr>
    <th>operators</th>
    <th>precedence level</th>
    <th>associativity</th>
  </tr>
  <tr>
    <td><code>∘</code></td>
    <td>11</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>*</code></td>
    <td>10</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>/</code></td>
    <td>10</td>
    <td>left-assoc</td>
  </tr>
  <tr>
    <td><code>+</code></td>
    <td>9</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>-</code></td>
    <td>9</td>
    <td>left-assoc</td>
  </tr>
  <tr>
    <td><code>..</code></td>
    <td>8</td>
    <td>non-assoc</td>
  </tr>
  <tr>
    <td><code>:</code></td>
    <td>7</td>
    <td>right-assoc</td>
  </tr>
  <tr>
    <td><code>++</code></td>
    <td>7</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>+></code></td>
    <td>7</td>
    <td>right-assoc</td>
  </tr>
  <tr>
    <td><code>∩</code></td>
    <td>6</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>∪</code></td>
    <td>5</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>\</code></td>
    <td>4</td>
    <td>left-assoc</td>
  </tr>
  <tr>
    <td><code>~></code></td>
    <td>3</td>
    <td>right-assoc</td>
  </tr>
  <tr>
    <td><code>= ≠ &lt; &gt; ≤ ≥ ∈ ∉ ⊂ ⊃</code></td>
    <td>3</td>
    <td>non-assoc</td>
  </tr>
  <tr>
    <td><code>∧</code></td>
    <td>2</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>∨</code></td>
    <td>1</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>$</code></td>
    <td>0</td>
    <td>right-assoc</td>
  </tr>
</table>

Note that the predefined numeric and equality operators `= ≠ < > ≤ ≥` are formally non-associative, but [can be chained](#numeric-comparison) nonetheless.

## Comments

Characters following a `#` on a line are comments, except for `#name`, and `#infix<|a|l|r>`.

# Semantics

## Application semantics

Sequences and strings can be applied, as they are functions. Tuples of fns can be applied to tuples of the same arity.

## Sequence and tuple sections

Literal sequences and tuples that are missing one or more expressions, before or after commas, are functions ("sections") that produce sequences or tuples when applied to values to fill the missing positions.

Some examples:

`(,) 3 4 = (,4) 3 = (3,) 4 = (3,4)`
`[,] 3 4 = [,4] 3 = [3,] 4 = [3,4]`
`(,,) 3 4 5 = (3,4,) 5 = (,4,5) 3 = (,4,) 3 5 = (3,4,5)`

## Function comprehension semantics

Within a [clause](#function-comprehension-syntax), <code>&lt;<i>guard</i>&gt;</code> is a boolean-valued expression. A missing guard expression is implicitly `true`.

All the clauses within a function comprehension that have any patterns must have the same number of patterns. A clause with multiple patterns represents a curried function.

### Function comprehensions with single patterns

For comprehensions with single patterns, the compiler puts each clause into _normal_ form by generating a new name <code>&lt;<i>arg name</i>&gt;</code> and rewriting the clause with a new guard expression as

<code>&lt;<i>arg name</i>&gt; | &lt;<i>pattern</i>&gt; = &lt;<i>arg name</i>&gt; ∧ &lt;<i>guard</i>&gt; --> &lt;<i>value</i>&gt;</code>.

Because of this rewriting of clause structure, it suffices to describe only the semantics of clauses in normal form, i.e. whose pattern is a single unbound name.

When a clause in normal form is applied to a value `v`, <code>&lt;<i>arg name</i>&gt;</code> is bound to the value `v` within the the guard and value expressions.

An expression is _well-defined_ with respect to a set of bindings if for every function application in the expression the argument is in the domain of the function. An expression that isn't well-defined is said to be _undefined_.

For single-pattern comprehensions, each clause is effectively a separate function definition. The domain of a clause in normal form is all the potential values of <code>&lt;<i>arg name</i>&gt;</code> for which the unbound names in the guard expression (outside of any contained comprehensions) have at least one set of bindings that make the guard expression both well-defined and true and the value expression well-defined.

The domain of the comprehension is the union of the domains of the clauses. The domain contributions from each clause can overlap (i.e., have non-empty intersection). The first clause wins when more than one clause applies to a value.

The scope of bindings of the unbound names in a guard expression extends only to the value expression in the same clause, not the rest of the function definition.

The value expression can have multiple values for a given argument value. For example, the function `{a++b-->a}` is multivalued.

### Function comprehensions with multiple patterns

A function comprehension with a single clause with multiple patterns is semantically equivalent to a comprehension with a clause with only the first pattern, where the value is a comprehension with the remaining patterns. E.g. <code>{&lt;<i>pattern1</i>&gt; -> &lt;<i>pattern2</i>&gt; | &lt;<i>guard</i>&gt; --> &lt;<i>value</i>&gt;}</code> is equivalent to <code>{&lt;<i>pattern1</i>&gt; -> {&lt;<i>pattern2</i>&gt; | &lt;<i>guard</i>&gt; --> &lt;<i>value</i>&gt;}}</code>.

A comprehension with multiple clauses with multiple patterns can be thought of as the [recursive union](Recursive-union#recursive-union) of the functions represented by each clause.

In practice, multiple-pattern comprehensions are evaluated in the same way as single-pattern comprehensions, where if any pattern fails to match its argument, evaluation falls through to the next clause.

### Clauses with no patterns

A clause without patterns inherits the patterns of the preceding clause in the comprehension, including any embedded assertions. A clause without patterns does not inherit the guard of the preceding clause.

The first clause must have at least one pattern.

## Set comprehension semantics

Set comprehensions have similar semantics to fn comprehensions, where every clause has one pattern.

## Shadowing and closures

If a name is bound in an outer context, it retains that binding in all inner contexts. Thus, shadowing of a name in an outer context by a name in an inner context is not possible in Timeless.

However, another kind of shadowing is possible. Fn and set comprehensions are closures in the sense that they are evaluated in the lexical context where they were defined, rather than the lexical context where they are used. Therefore, if a name is unbound in the definition context, it remains unbound at the start of evaluation, even if the name is bound in the context around the evaluation. For example, if `foo = {n-->n+1}` and `bar = {n-->foo(n+10)}`, when evaluating `bar(1)` the `n` in `foo` is not bound to `1`.

## Embedded assertions

An _embedded assertion_ is an expression of the form <code>&lt;<i>expr1</i>&gt; &lt;<i>op</i>&gt; &lt;<i>expr2</i>&gt;</code>, where <code>&lt;<i>op</i>&gt;</code> is a predefined comparison operator, i.e. `= ≠ < > ≤ ≥ ∉ ∈ ⊂ ⊃`, within the <code>&lt;<i>pattern</i>&gt;</code> of a clause.

At compile time, an embedded assertion is replaced in the <code>&lt;<i>pattern</i>&gt;</code> with a generated name <code>&lt;<i>name</i>&gt;</code>. The <code>&lt;<i>guard</i>&gt;</code> is then replaced with <code>&lt;<i>guard</i>&gt; ∧ &lt;<i>name</i>&gt; = &lt;<i>expr1</i>&gt; ∧ &lt;<i>name</i>&gt; &lt;<i>op</i>&gt; &lt;<i>expr2</i>&gt;</code>. No expression inside an embedded assertion is treated as an embedded assertion.

The left side of an embedded assertion will often be the wildcard name `_`. The left side expression can be omitted entirely if the assertion is surrounded by parens. Thus, <code>(∈ &lt;<i>expr</i>&gt;)</code> in a pattern is equivalent to <code>(_ ∈ &lt;<i>expr</i>&gt;)</code>. This is an exception to the [section interpretation](#partial-application-of-operators) for operators. The parens can be omitted in the same cases that parens can be omitted for right sections.

The left side of an embedded assertion can contain embedded assertions. An embedded assertion that is immediately nested in another embedded assertion must be surrounded with parens.

Examples:

<table>
  <tr>
    <th>function or set</th>
    <th>is equivalent to</th>
  </tr>
  <tr>
    <td><code>{∈Int}</code></td>
    <td><code>{n|n∈Int}</code></td>
  </tr>
  <tr>
    <td><code>{_∈Int}</code></td>
    <td><code>{n|n∈Int}</code></td>
  </tr>
  <tr>
    <td><code>{n∈Int-->inc n}</code></td>
    <td><code>{n|n∈Int-->inc n}</code></td>
  </tr>
  <tr>
    <td><code>{n∈Int|i=inc n-->i}</code></td>
    <td><code>{n|n∈Int ∧ i=inc n-->i}</code></td>
  </tr>
  <tr>
    <td><code>{x>0-->-x}</code></td>
    <td><code>{x|x>0-->-x}</code></td>
  </tr>
  <tr>
    <td><code>{(∈Int)>0}</code></td>
    <td><code>{n|n∈Int ∧ n>0}</code></td>
  </tr>
  <tr>
    <td><code>{(a∈Str,b∈Str)-->a++b}</code></td>
    <td><code>{(a,b)|a∈Str ∧ b∈Str-->a++b}</code></td>
  </tr>
  <tr>
    <td><code>{(a,b)∈(Str,Str)-->a++b}</code></td>
    <td><code>{(a,b)|(a,b)∈(Str,Str)-->a++b}</code></td>
  </tr>
  <tr>
    <td><code>{[a,b]∈[Str,Str]-->a++b}</code></td>
    <td><code>{[a,b]|[a,b]∈[Str,Str]-->a++b}</code></td>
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

The allowed destructuring expressions do not include operator sections, sequence sections, or tuple sections.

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

Functions described in this document generally follow either the first or second approach. The three approaches are illustrated in the definition of [`zip`](Library#zip).

# Predefined names

Predefined names are built in to the Timeless language, i.e. they are not themselves written in Timeless. Some names are predefined for efficiency and some because they can't be defined as Timeless code.

Some useful definitions that are not built in to the language are [here](Library).

## Predefined sets

The predefined set names are: `Any`, `Num`, `Int`, `Bool`, `Char`, `Set`, `Fn`, `Seq`, `Str`, `SetFn`.

There is no predefined set of all tuples, as there are no functions that operate on tuples of all arities. However, tuples of fns are in `Fn`, and tuples of sets are in `Set`.

## Predefined operators

The predefined infix functions, a.k.a. operators, are `* / + - : ++ ∩ ∪ +> ~> = ≠ < > ≤ ≥ ∈ ∉ ⊂ ⊃ ∧ ∨`.

### SetFn operator

[SetFns](#setfns) can be defined with the `+>` operator. The left side must be a set and the right side a SetFn.

`+>` is predefined, but could be defined as:

```
#infixl 7 +>
(+>) =
{S ∈Set -> T ∈SetFn --> {∈S --> T}}
```

### Cons

`:` is cons for sequences, including strings. `:` is right-associative, so `[a,b,c]` is equivalent to `a:b:c:[]`.

A non-character object can be cons'ed onto a string.

`:` is predefined, but could be defined in terms of `++` as:

```
#infixr 7 :
(:) = {x -> s --> [x]++s}
```

### Concatenation

`++` is concat for sequences, including strings. `++` is associative.

A non-string sequence can be concat'ed with a string.

`++` is predefined, but could be defined in terms of `:` as:

```
#infixa 7 ++
(++) = Seq+>Seq ∩
{[]   -> s --> s,
 x:xs -> s --> x:(xs++s)}
```

### Union

The arguments of the union operator `∪` are either two sets or two functions.

The domain of `f ∪ g`, where `f` and `g` are functions, is the union of the domains of `f` and `g`. When the domains of `f` and `g` overlap, the values of `f` take precedence over those of `g`. This implies that for a fn comprehension with a single pattern in each clause, <code>{&lt;<i>clause1</i>&gt;, &lt;<i>clause2</i>&gt;}</code> is equivalent to <code>{&lt;<i>clause1</i>&gt;} ∪ {&lt;<i>clause2</i>&gt;}</code>.

`∪` can be used to add missing keys to a fn so that it can be passed to another fn. E.g. if the argument to `f` must be a fn with keys `'foo'` and `'bar'`, then a fn `g` which may be missing keys `'foo'` or `'bar'` can be passed as an argument to `f` with some default values for the missing keys as `f (g ∪ {'foo'-->{}, 'bar'-->{}})`.

### Intersection

The arguments of the intersection operator `∩` are either two sets or a [SetFn](#setfns) and a function, in either order.

The intersection of a SetFn and a function `f` is defined recursively:

- `S ∩ f`, where `S` is a set, is a fn `g` with domain `S ∩ Dm f`, and where `g x = f x`.
- `S+>T ∩ f` is a fn `g` with domain `S ∩ Dm f`, where `g x = T ∩ (f x)`.

#### Domain restriction

The intersection operator `∩` can be used to restrict the domain of a fn comprehension. For example, `{n∈Int-->foo n}` is equivalent to `Int ∩ {n-->foo n}`.

`∩` can also be used to restrict the domains of a curried function. For example, `{n ∈Int -> c ∈Char -> p ∈Bool --> foo n c p}` is equivalent to `Int+>Char+>Bool ∩ {n->c->p --> foo n c p}`.

### Set difference

`\` is set difference, a.k.a. relative complement of sets.

`\` is predefined, but could be defined as:

```
#infixl 4 \
(\) = Set+>Set ∩
{A -> B --> {x∈A | x∉B}}
```

### Sets of functions

`A ~> B` is the set of all fns with domain a subset of `A` and image a subset of `B`. Thus, if `f∈A ~> B`, `f` is a partial function from `A` into `B`.

`Fn` is equivalent to `Any ~> Any`.

`~>` is right-associative.

### Numeric comparison

The numeric and equality comparison operators `= ≠ < > ≤ ≥` can be chained. For example, `a ≤ b = c < d` is equivalent to `a ≤ b ∧ b = c ∧ c < d`.

### Set comparison

`∈`, `∉`, `⊂` and `⊃` are _member of_, _not member of_, _subset of_ and _superset of_.

The right side of `∈` and `∉`, and each side of `⊂` and `⊃`, must be a set. Tuples of sets are considered Cartesian products of sets, which enables assertions such as `(n,s) ∈ (Int,Str)`.

Evaluation of `⊂` and `⊃` operations is handled differently for different kinds of sets, e.g. predefined sets, sets of constants, power sets, etc.

### Boolean operators

`∧`, `∨` apply only to booleans.

### Function composition

`f ∘ g` is the composition of fns `f` and `g`. Thus `(f ∘ g) x` is equivalent to `f (g x)`. `∘` is associative.

`∘` is predefined, but could be defined as:

```
#infixa 10 ∘
(∘) = {f -> g -> x --> f (g x)}
```

### Function application operator

`f $ g $ x` is equivalent to `f (g x)`.

`$` is predefined, but could be defined as:

```
#infixr 0 $
($) = {f -> x --> f x}
```

### Range

`a..b` generates a sequence of integers or characters from `a` to `b` inclusive, where `a≤b` or `intChar a ≤ intChar b`. `a` and `b` must have the same type. `..` is non-associative.

The right side of an integer-valued range can be `∞`, which is allowed because of lazy evaluation.

`..` is predefined, but could be defined as:

```
#infix 8 ..
(..) =
{m∈Int -> n∈Int
  | m = n --> [m],
  | m < n --> m:(inc m .. n),
 c∈Char -> d∈Char
  | c = d  --> [c],
  | charInt c < charInt d --> c:(intChar(inc m) .. d)}
```

## Predefined prefix functions

### Numeric negation

There is a prefix unary fn `-` (numeric negation) which can be distinguished from the binary operator `-`, if necessary, by surrounding both the prefix `-` and its argument with parens, e.g. `(-x)`. As in Haskell, this is an exception to the section syntax, so that `(-x)` is not a right section of the operator `-`.

### Boolean negation

`¬` applies only to booleans.

`¬` is predefined, but could be defined as:

```
#name ¬
¬ = {true --> false, false --> true}
```

### Domain and image

`Dm` returns the domain set of a fn. `Im` returns the image set of a fn, meaning the image of the domain through the fn. Some expressions involving `Dm` and `Im` won't be understandable to the compiler.

`Dm` and `Im` can be applied to sequences, including strings.

The image of `a..b` is the set of integers or characters from `a` to `b`. The image of a sequence is exactly the elements of the sequence.

One way to express the image of a set `S` under a fn `f` is `Im(f ∩ S)`.

### Cardinality

`len` applied to a fn gives the cardinality of the domain of the fn. `len` of a fn with infinite domain is `∞`. The compiler will not always be able to determine cardinality.

`len` can be applied to sequences and sets.

### Character conversion

`charInt` converts a character to an Unicode code point integer. `intChar` is the inverse of `charInt`.

# Source files

A Timeless source file contains one or more global (top-level) assertions, which are boolean-valued expressions. The assertions are separated by newlines. This implies that if a newline occurs between the left and right sides of a function application at the top level of a file, the application must be surrounded by parens.

Semantically, the top level assertions are joined together by implicit `∧` operators into a single assertion, hence are order-independent. The assertions constrain the values of names. A name can be constrained by more than one assertion.

Initially, the compiler won't understand some assertions. The compiler will first understand quality and membership assertions.

Currently, libraries are included by concatenating with a source file before loading. Some useful library definitions are [here](Library).

Other examples of Timeless code are [here](Examples).

Timeless source files typically have a `.tl` extension.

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
