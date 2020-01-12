Timeless is both a functional and a logic language. Timeless is side effect-free and [non-strict](http://en.wikipedia.org/wiki/Strict_programming_language). The syntax and semantics of Timeless are inspired by mathematical notation, by naïve set theory, by functional languages including Haskell, and by Prolog.

Because Timeless is side effect-free and non-strict, the compiler is free to lazily evaluate expressions, and to make any substitutions of expressions with other provably-equivalent expressions.

Type checking in Timeless is dynamic because types are specified with assertions involving first-class objects such as sets.

# Table of Contents

* [Table of Contents](#table-of-contents)
* [Data types](#data-types)
  * [Numbers](#numbers)
  * [Booleans](#booleans)
  * [Symbols](#symbols)
  * [Arrows](#arrows)
  * [Tags](#tags)
  * [Functions](#functions)
  * [Sequences](#sequences)
  * [Strings](#strings)
  * [Sets](#sets)
  * [Tuples](#tuples)
* [Syntax](#syntax)
  * [UTF-8 encoding](#utf-8-encoding)
  * [Names](#names)
    * [Name declarations](#name-declarations)
  * [Whitespace](#whitespace)
  * [Wildcard](#wildcard)
  * [Null](#null)
  * [Number syntax](#number-syntax)
  * [Symbol syntax](#symbol-syntax)
    * [Quoting expressions](#quoting-expressions)
  * [Tag syntax](#tag-syntax)
  * [String syntax](#string-syntax)
  * [Sequence syntax](#sequence-syntax)
  * [Range syntax](#range-syntax)
  * [Tuple syntax](#tuple-syntax)
  * [Sequence and tuple sections](#sequence-and-tuple-sections)
  * [Function comprehension syntax](#function-comprehension-syntax)
  * [Set comprehension syntax](#set-comprehension-syntax)
  * [Pattern syntax](#pattern-syntax)
  * [Embedded assertions](#embedded-assertions)
  * [Empty literals](#empty-literals)
  * [Application syntax](#application-syntax)
  * [Operator syntax](#operator-syntax)
    * [Using operators as prefix functions](#using-operators-as-prefix-functions)
    * [Operator sections](#operator-sections)
    * [User-defined operators](#user-defined-operators)
    * [Precedence and associativity table](#precedence-and-associativity-table)
  * [Comments](#comments)
* [Semantics](#semantics)
  * [Bindings](#bindings)
  * [Multiple values](#multiple-values)
  * [Function comprehension semantics](#function-comprehension-semantics)
    * [Guards](#guards)
    * [Local context](#local-context)
    * [Multiple domain patterns](#multiple-domain-patterns)
    * [Domain pattern inheritance](#domain-pattern-inheritance)
    * [One clause with one domain pattern](#one-clause-with-one-domain-pattern)
    * [Multiple clauses with single domain patterns](#multiple-clauses-with-single-domain-patterns)
    * [Image semantics](#image-semantics)
    * [Placement of assertions](#placement-of-assertions)
  * [Set comprehension semantics](#set-comprehension-semantics)
  * [Destructuring expressions](#destructuring-expressions)
  * [Top level assertions](#top-level-assertions)
  * [Application semantics](#application-semantics)
  * [Type checking](#type-checking)
  * [Type policy](#type-policy)
* [Predefined names](#predefined-names)
  * [Predefined sets](#predefined-sets)
  * [Predefined operators](#predefined-operators)
    * [Cons](#cons)
    * [Concatenation](#concatenation)
    * [Union and intersection](#union-and-intersection)
      * [Union and intersection of functions](#union-and-intersection-of-functions)
      * [Function restriction](#function-restriction)
    * [Restriction operator](#restriction-operator)
    * [Set difference](#set-difference)
    * [Arrow operator](#arrow-operator)
    * [Tag operator](#tag-operator)
    * [Numeric comparison](#numeric-comparison)
    * [Set comparison](#set-comparison)
    * [Boolean operators](#boolean-operators)
    * [Function composition](#function-composition)
    * [Function application operator](#function-application-operator)
  * [Predefined functions](#predefined-functions)
    * [Numeric negation](#numeric-negation)
    * [Boolean negation](#boolean-negation)
    * [Domain and image](#domain-and-image)
    * [Cardinality](#cardinality)
* [Source files](#source-files)
* [Non-ASCII syntactic elements](#non-ascii-syntactic-elements)

# Data types

There are seven fundamental types of objects: numbers, booleans, symbols, sets, arrows, tags and tuples. Functions are sets of arrows. Sequences are a subset of functions, and strings are tagged sequences of numbers.

## Numbers

Numbers, initially anyway, comprise integers (probably longs or bigints) and floats (probably doubles). For simplicity, a float and an integer with the same numerical value are considered equal in Timeless. The set of numbers `Num` thus (conceptually anyway) includes each numerical value only once, and `Int ⊂ Num`.

There is a numeric value `∞` (also named `inf`) representing the cardinality of infinite sets. In Timeless all infinite sets are considered to have the same cardinality. E.g. `len Any = ∞`. `∞` is greater than all other numbers. `∞` is in the sets `Int` and `Num`.

## Booleans

`true` and `false`, distinct from all other objects.

## Symbols

Every name, except literal numbers, has an associated symbol object, distinct from all other objects. Symbols are mostly used as keys in functions, as a lighter-weight alternative to strings.

## Sets

There are both predefined and user-defined sets. Predefined sets include `Any`, the set of all objects (this is naïve set theory, so we won't worry much about Russell's Paradox), `Num`, `Int`, `Bool`, `Sym`, `Set`, `Arr`, `Tag`, `Seq` and `Str`. All predefined functions are also sets.

Sets are useful in assertions and, as functions, in applications.

Sets can be applied. A set `S` applied to `x` returns all the values of applying each element of `S` to `x`.

## Arrows

An arrow is a pair, similar to a tuple of arity two, but not a tuple, which maps one object to one other object. Arrows can be applied. The arrow `a->b` applied to `a` is `b`, applied to anything else is null.

## Tags

A tag is a pair, similar to arrows and tuples of arity two, but distinct from both. The left side of a tag must be a symbol, the right side can be any object. Tags are used to make objects distinct, i.e. unequal, that wouldn't otherwise be.

## Functions

All sets in Timeless can be applied, and thus are functions, but when we use the word "function" in this document, we're usually referring to a set whose domain is non-empty. This includes sets containing at least one arrow, sets containing such functions, and tags containing such functions. Note that the three sets `{a->b}`, `{a->b,0}` and `{{{a->b}}}` are "functions" according to this definition, as their domain is `{a}`.

There is no predefined set of such functions, because excluding sets whose domain is empty wouldn't be very useful.

Functions always have arity one. Higher arity functions are represented by functions returning functions (i.e. currying).

Functions in Timeless may be multivalued, i.e. a function may map an object in its domain to more than one object in its image. An example of a multivalued function is: `{s++_ -> s}`.

Timeless functions may also map objects to no values. The function `{_ -> null}` has domain `Any` and maps every object to no values.

Timeless functions play the roles that in other languages are played by two distinct types: lambdas (first class functions) and dictionaries (associative arrays).

## Sequences

Sequences are functions that map the natural numbers, or the first `n` natural numbers, to a single object for each.

Sequences can be applied in the same way as other functions. `Dm` and `Im` apply to sequences in the same way they apply to other functions.

## Strings

Strings are tags, where the left side is the symbol `'Str` and the right side is a sequence of non-negative integers that are in the set of valid Unicode codepoints.

Strings are considered functions and can be applied in the same way as other functions. `Dm` and `Im` apply to strings in the same way they apply to other functions.

## Tuples

Tuples are an alternative to sequences for containing multiple objects in a given order. There are no singleton or empty tuples.

The set `Set` includes tuples of sets, which are equal to products of sets, i.e. sets of tuples. E.g., `({1,2}, {3,4}) = {(1,3), (1,4), (2,3), (2,4)}`.

# Syntax

## UTF-8 encoding

Timeless source files, and input and output streams to Timeless programs, have UTF-8 encoding. Some predefined names in Timeless include non-ASCII Unicode characters, but can be written with alternative [ASCII equivalents](#non-ascii-syntactic-elements).

## Names

All names, including operator names, have the same composition rules, unlike Haskell. Names may be composed of any Unicode characters except whitespace (space, tab, newline), brackets `()[]{}`, and double quotes.

Literal numbers are considered names, which are bound to their own values. Literal strings are not considered names.

_Quote_ `'` and _unquote_ `~` are names, but have special interpretations and are not bound to values. The range indicator `..` and the comma `,` are also names with special interpretations that are treated syntactically like operators, with lower [precedence](#precedence-and-associativity-table) than all operators.

Names are case sensitive. By convention, names of sets, or functions whose values are sets, begin with an upper case letter.

If a sequence of characters in a Timeless source file could be parsed as two different names, the longer name wins. For example, `-->` is parsed as a single name, rather than `-` followed by `->`.

### Name declarations

Literal numbers don't have to be declared. Regular names don't have to be declared. _Regular_ names are composed of ASCII alphanumeric characters and underscore and don't begin with a numeral. Predefined names don't have to be declared.

Declaring a regular name with `#name` has no benefit. In particular, declaring a regular name doesn't avoid the need to separate it with whitespace from a following name when the two names together would be tokenized as a single name.

All other names must be declared with either `#name` or [`#op<|l|r>`](#user-defined-operators).

One or more non-operator names may be declared with <code>#name <i>(</i> &lt;<i>name</i>&gt; <i>)</i>+ </code>. The names in the declaration may be separated with either spaces or tabs.

A token that begins a declaration, namely `#name` or `#op<|l|r>`, must be the first token on a line.

Name declarations apply globally, before and after the declaration, so that files can be concatenated in any order.

## Whitespace

Whitespace (newline, tab, or space) is only necessary to separate names when the left-most of the names would be tokenized incorrectly otherwise.

Newlines are also used to separate assertions in [guards](#function-comprehension-syntax) and at [top-level](#source-files).

## Wildcard

The name `_`, called the _wildcard_, is bound to all objects. Every use of `_` can be thought of as a unique name, so any restrictions of the values of one `_` don't restrict the values of other `_`s.

## Null

The predefined name `null` is defined to have no values.

## Number syntax

Number literals consist of an optional negative sign followed by decimal digits, followed optionally by a decimal point and more decimal digits. The optional decimal point takes syntactic precedence over the [ASCII equivalent](#non-ascii-syntactic-elements) of the [composition operator](#function-composition).

There is no radix specifier; all finite number literals are decimal.

The names `∞` and `inf` are predefined to have an infinite value.

## Symbol syntax

A literal symbol is a quote `'` preceding a name, e.g. `` 'foo``. The quote and the name may be separated by whitespace.

Quoting a literal number yields the number rather than a symbol.

### Quoting expressions

A quote can precede a bracketed expression, i.e. parentheses, a literal set, or a literal sequence. The quote and the bracketed expression may be separated by whitespace.

Quoting a bracketed expression means that the immediate subexpressions, separated by commas, are implicitly quoted, with these effects:

- Quoting a name other than a literal number produces a symbol.
- Quoting a literal number or string yields the number or string.
- Quoting an application or operation, other than an arrow, tag or guard operation, leaves the value unchanged.
- Quoting an arrow (`->`) operation implicitly quotes both the left and right sides.
- Quoting a guard (`|`) or tag (`;`) operation implicitly quotes the left side only.
- Quoting an already quoted expression has no effect.
- Implicit quoting of a bracketed expression has the same effect as explicit quoting.

A name or bracketed expression can be protected from quoting by preceding it with the unquote mark `~`.

Examples:

`'{a -> b, c -> 3, d -> "a"} = {'a -> 'b, 'c -> 3, 'd -> "a"}`

`'[a,b,~c,d] = ['a,'b,c,'d]`

`'(a b) = a b`

`'(a = b) = (a = b)`

`'{a -> [b, c] | d} = {'a -> ['b, 'c] | d}`

`'[Str;a, Str;b] = ['Str;a, 'Str;b]`

## Tag syntax

Tags can be written using the `;` operator, with a symbol-valued expression on the left side and any expression on the right side.

## String syntax

A string can be written as a string literal delimited by double quotes, or as a tag literal whose left side is the symbol `'Str` and right side is an expression whose value is a sequence of numbers representing Unicode codepoints.

An example of the tagged literal form of a string is `'Str;[65, 66, 67]`.

Any Unicode characters, including whitespace, may be included in a string literal. Within the string literal, double quotes and backslashes are escaped with a preceding backslash.

There is no special syntax for whitespace characters in string literals.

There is no special Unicode escape sequence for string literals because Timeless source files are assumed to have UTF-8 encoding.

There is no literal syntax for individual characters that are not in strings, partly because they are just integers, and partly because there are simple alternatives to such literals and reserving a delimiter for this purpose would make it unavailable for use as an operator name. The character _A_ can be denoted as simply the number 65, or as `"A" 0`, since `"A"` is a function with domain `{0}`. The set comprising the characters _A_, _B_, and _C_ can be denoted `{65, 66, 67}` or `Im "ABC"`.

## Sequence syntax

The literal syntax for sequences, other than ranges, is <code>[ &lt;<i>expr</i>&gt; <i>(</i>, &lt;<i>expr</i>&gt;<i>)</i>* ]</code> or `[]`.

## Range syntax

Ranges of integers and floats can be written as in Haskell.

Some examples:

- `[0..]` is the sequence of natural numbers
- `[a..b]` is the sequence of numbers from `a` to `b` incrementing by one
- `[2,4..11] = [2,4,6,8,10]`.

## Tuple syntax

The literal syntax for tuples is <code>( &lt;<i>expr</i>&gt; <i>(</i>, &lt;<i>expr</i>&gt;<i>)</i>&#x207a; )</code>. There are no singleton or empty tuples, thus <code>( &lt;<i>expr</i>&gt; )</code> is not a tuple and `()` is not legal syntax.

## Sequence and tuple sections

Literal sequences and tuples that are missing one or more expressions, before or after commas, are functions ("sections") that produce sequences or tuples when applied to values to fill the missing positions.

Sequence sections can't include a range indicator `..`.

Unlike [operator sections](#operator-sections), the parentheses or brackets delimiting a sequence or tuple section are always required.

Some examples:

- `(,) 3 4 = (,4) 3 = (3,) 4 = (3,4)`
- `[,] 3 4 = [,4] 3 = [3,] 4 = [3,4]`
- `(,,) 3 4 5 = (3,4,) 5 = (,4,5) 3 = (,4,) 3 5 = (3,4,5)`

## Function comprehension syntax

Function comprehension syntax is <code>{ &lt;<i>clause</i>&gt; <i>(</i>, &lt;<i>clause</i>&gt;<i>)</i>* }</code>, where <code>&lt;<i>clause</i>&gt;</code> is <code>&lt;<i>pattern-form</i>&gt; <i>(</i>-> &lt;<i>pattern-form</i>&gt;<i>)</i>+</code>.

<code>&lt;<i>pattern-form</i>&gt;</code> is <code>&lt;<i>pattern</i>&gt;</code> or <code>&lt;<i>pattern</i>&gt; | &lt;<i>guard</i>&gt;</code>.

`->` can also be written as `-->`.

Each <code>&lt;<i>guard</i>&gt;</code> may be written as several expressions separated by newlines, which are joined together by implicit `∧` operators. This implies that if a newline occurs between the left and right sides of a function application at the top level of a guard, the application must be surrounded by parens.

The rightmost pattern form of each clause is called the _image pattern form_, composed of the _image pattern_ and optional _image guard_. All pattern forms to the left of the image pattern are called the _domain pattern forms_, each composed of a _domain pattern_ and optional _domain guard_.

Every clause must have an image pattern. The first clause in a function comprehension must have at least one domain pattern.

The second and subsequent clauses of a function comprehension may have the same number or fewer domain patterns than the first clause. The patterns of clauses with fewer patterns than the first clause must be preceded with `->` or `-->`. This leading arrow provides a visual cue that patterns are missing.

## Set comprehension syntax

Set comprehension syntax is <code>{ &lt;<i>clause</i>&gt; <i>(</i>, &lt;<i>clause</i>&gt;<i>)</i>* }</code>, where <code>&lt;<i>clause</i>&gt;</code> is <code>&lt;<i>pattern</i>&gt;</code> or <code>&lt;<i>pattern</i>&gt; | &lt;<i>guard</i>&gt;</code>.

The pattern and optional guard in each clause of a set comprehension is analogous to the image pattern form of a clause in a function comprehension.

## Pattern syntax

A pattern can be any expression, but any comparison operations within the pattern are interpreted as [embedded assertions](#embedded-assertions). Boolean-valued expressions within a pattern that are not comparison operations are not interpreted as embedded assertions.

Patterns are often [destructuring expressions](#destructuring-expressions).

## Embedded assertions

An _embedded assertion_ is an expression of the form <code>&lt;<i>pattern</i>&gt; &lt;<i>op</i>&gt; &lt;<i>expr</i>&gt;</code>, where <code>&lt;<i>op</i>&gt;</code> is a predefined comparison operator, i.e. `= ≠ < > ≤ ≥ ∉ ∈ ⊂ ⊃`.

The left side of an embedded assertion will often be the [wildcard](#wildcard) name `_`. The left side expression can be omitted entirely if the assertion is surrounded by parens. Thus, <code>(∈ &lt;<i>expr</i>&gt;)</code> in a pattern is equivalent to <code>(_ ∈ &lt;<i>expr</i>&gt;)</code>. This is an exception to the [section interpretation](#partial-application-of-operators) for operators. The parens can be omitted in the same cases that parens can be omitted for right sections.

Embedded assertions can be nested on the left. An embedded assertion that is immediately nested in another embedded assertion must be surrounded with parens.

Embedded assertions are really just syntactic sugar, because an embedded assertion in a pattern could be written equivalently as an assertion in the guard immediately following the pattern.

Examples:

<table>
  <tr>
    <th>function or set</th>
    <th>is equivalent to</th>
  </tr>
  <tr>
    <td><code>{∈Int}</code></td>
    <td><code>{n | n∈Int}</code></td>
  </tr>
  <tr>
    <td><code>{_∈Int}</code></td>
    <td><code>{n | n∈Int}</code></td>
  </tr>
  <tr>
    <td><code>{n∈Int -> inc n}</code></td>
    <td><code>{n | n∈Int -> inc n}</code></td>
  </tr>
  <tr>
    <td><code>{x -> x∈S}</code></td>
    <td><code>{x -> x | x∈S}</code></td>
  </tr>
  <tr>
    <td><code>{x>0 -> -x}</code></td>
    <td><code>{x | x>0 -> -x}</code></td>
  </tr>
  <tr>
    <td><code>{(∈Int)>0}</code></td>
    <td><code>{n | n∈Int ∧ n>0}</code></td>
  </tr>
  <tr>
    <td><code>{(a∈Str,b∈Str) -> a++b}</code></td>
    <td><code>{(a,b) | a∈Str ∧ b∈Str -> a++b}</code></td>
  </tr>
  <tr>
    <td><code>{(a,b)∈(Str,Str) -> a++b}</code></td>
    <td><code>{(a,b) | (a,b)∈(Str,Str) -> a++b}</code></td>
  </tr>
</table>

## Empty literals

The literal empty set is denoted `{}`.

The literal empty sequence `[]` and literal empty string `""` are equal, but may be considered different for purposes of compiler warnings.

## Application syntax

Prefix function application is denoted by adjacency, with intervening [whitespace](#whitespace) if necessary or desired.

Application denoted by adjacency is left-associative. Parens around the application argument are allowed, but are only necessary for overriding left-associativity.

Application by adjacency has higher precedence than all operators.

## Operator syntax

Operators are curried binary functions with infix syntax.

### Using operators as prefix functions

An operator can be surrounded by parens for use as a curried binary prefix function. Such a function, called the "prefix form" of an operator, is a first-class object which can be applied, to which other functions can be applied, and to which names can be bound. E.g., `a / b` is equivalent to `(/) a b`. An operator immediately surrounded by a comprehension or a literal tuple or sequence doesn't need surrounding parens to be considered a prefix function. E.g., `[*,/]` and `{0->*, 1->/}`.

There is no mechanism similar to the Haskell `` `foo` `` for using a prefix function name as an operator, because any name can be declared to be an operator.

### Operator sections

As in Haskell, partial application of operators is denoted by left and right sections. E.g., `a / b` is equivalent to `(a /) b` and `(/ b) a`. Such sections represent first-class function objects which can be applied, to which other functions can be applied, and to which names can be bound. A section immediately surrounded by a comprehension or a literal tuple or sequence doesn't need surrounding parens to be considered a prefix function. E.g., `[a *, a /]` and `{0->a *, 1->a /}`.

There are two exceptions to the interpretation of <code>(&lt;<i>op</i>&gt; &lt;<i>expr</i>&gt;)</code> as a section:

First, the prefix unary function `-` (numeric negation) can be distinguished from the binary operator `-`, if necessary, by surrounding both the prefix `-` and its argument with parens, e.g. `(-x)`. As in Haskell, this is an exception to the section interpretation, so that `(-x)` is not a right section of the operator `-`. As with the section interpretation, parens are not necessary in some cases.

Second, <code>(&lt;<i>op</i>&gt; &lt;<i>expr</i>&gt;)</code> in a pattern, where <code>&lt;<i>op</i>&gt;</code> is a predefined comparison operator, is not interpreted as a right section, but rather as an [embedded assertion](#embedded-assertions) with an implied `_` on the left side. As with the section interpretation, parens are not necessary in some cases.

### User-defined operators

Inspired by Haskell, a name can be declared to have operator (infix) syntax with a given precedence level between 0 and 9. One or more names are declared to be non-associative operators with

<code>#op &lt;<i>precedence level</i>&gt; <i>(</i> &lt;<i>name</i>&gt; <i>)</i>+ </code>.

Similarly, `#opl` and `#opr` declare left- and right-associative infix names.

The names in the declaration may be separated with either spaces or tabs. The precedence level can be omitted, in which case it defaults to 9.

`#op<|l|r>` must be the first token on a line. It is an error for a predefined name to appear in an `#op<|l|r>` declaration.

A name declared to be an operator must be surrounded by parens where it is defined. E.g. if `%` is declared to be an operator, `%` must be defined with an assertion `(%) = ...`.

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
    <td>right</td>
  </tr>
  <tr>
    <td><code>*</code></td>
    <td>10</td>
    <td>left</td>
  </tr>
  <tr>
    <td><code>/</code></td>
    <td>10</td>
    <td>left</td>
  </tr>
  <tr>
    <td><code>+</code></td>
    <td>9</td>
    <td>left</td>
  </tr>
  <tr>
    <td><code>-</code></td>
    <td>9</td>
    <td>left</td>
  </tr>
  <tr>
    <td><code>;</code></td>
    <td>9</td>
    <td>right</td>
  </tr>
  <tr>
    <td><code>:</code></td>
    <td>8</td>
    <td>right</td>
  </tr>
  <tr>
    <td><code>++</code></td>
    <td>8</td>
    <td>right</td>
  </tr>
  <tr>
    <td><code>=></code></td>
    <td>8</td>
    <td>right</td>
  </tr>
  <tr>
    <td><code>\</code></td>
    <td>7</td>
    <td>left</td>
  </tr>
  <tr>
    <td><code>∩</code></td>
    <td>7</td>
    <td>left</td>
  </tr>
  <tr>
    <td><code>∪</code></td>
    <td>6</td>
    <td>left</td>
  </tr>
  <tr>
    <td><code>~></code></td>
    <td>5</td>
    <td>right</td>
  </tr>
  <tr>
    <td><code>= ≠ &lt; &gt; ≤ ≥ ∈ ∉ ⊂ ⊃</code></td>
    <td>5</td>
    <td>non</td>
  </tr>
  <tr>
    <td><code>∧</code></td>
    <td>4</td>
    <td>right</td>
  </tr>
  <tr>
    <td><code>∨</code></td>
    <td>3</td>
    <td>right</td>
  </tr>
  <tr>
    <td><code>|</code></td>
    <td>2</td>
    <td>left</td>
  </tr>
  <tr>
    <td><code>-></code></td>
    <td>1</td>
    <td>right</td>
  </tr>
  <tr>
    <td><code>$</code></td>
    <td>0</td>
    <td>right</td>
  </tr>
</table>

Note that the predefined numeric and equality operators `= ≠ < > ≤ ≥` are formally non-associative, but [can be chained](#numeric-comparison) nonetheless.

## Comments

Characters following a `#` on a line are comments, except for `#name`, and `#op<|l|r>`.

# Semantics

## Bindings

Names are bound to all objects unless they are restricted by assertions. Assertions at the top level restrict names globally. Assertions within comprehensions restrict only within their [local context](#local-context).

An assertion within a comprehension can further restrict a name, in the local context, that has already been restricted in a surrounding context or at top level. In a sense, all names have global scope, but can become progressively more restricted in inner contexts.

## Multiple values

Expressions can have any number of values, including none. Expressions with no values are said to be _null-valued_.

Expressions propagate all their values to surrounding expressions. For example, if `x` has the two values `1` and `2`, then `x+1` has the two values `2` and `3`.

The values of an expression form a set and are thus theoretically unordered, but in practice, when multiple values are produced individually they are produced in a deterministic order. For example, the three values of `{s++_ -> s} "ab"` will always be produced in the order `""`, `"a"`, `"ab"`.

If an outer expression produces multiple values for each value of an inner expression, all the outer values for each inner value are produced before the outer values for the next inner value. E.g., if `x∈{"ab","cd"}`, then the values of `{s++_ -> s} x` will be produced in the order `""`, `"a"`, `"ab"`, `""`, `"c"`, `"cd"`. Note that `""` is produced twice, despite the values theoretically forming a set. In many cases it would be inefficient or prohibitively difficult to avoid producing duplicate values.

If `x∈Any` is asserted, then `x` has every object as a value.

If `x∈{}` is asserted, then `x` is null-valued. The name `null` is predefined to be null-valued.

## Function comprehension semantics

### Guards

Every pattern in a clause can have a guard immediately following the pattern. The guard is a boolean-valued expression asserted to be true. A guard assertion restricts the values of the immediately preceding pattern, which has the effect of restricting the values of names in the pattern, within the [local context](#local-context).

There is no semantic difference between an embedded assertion in a pattern, and the same assertion appearing instead in the guard immediately following the pattern.

A missing guard expression has the implicit value `true`.

### Local context

Assertions in a clause, both embedded assertions and guard assertions, restrict names within their _local context_. The local context is:

- the pattern form (both pattern and guard) that contains the assertion
- all pattern forms to the right of the assertion
- no other pattern forms

Assertions in a clause always apply only to that clause, not to other clauses in the same comprehension.

### Multiple domain patterns

A function comprehension with a single clause of the [form](#function-comprehension-syntax)

<code>{&lt;<i>pattern-form1</i>&gt; -> &lt;<i>pattern-form2</i>&gt; -> &lt;<i>pattern-form3</i>&gt; -> &lt;<i>pattern-form4</i>&gt;}</code>

is exactly equivalent to

<code>{&lt;<i>pattern-form1</i>&gt; -> {&lt;<i>pattern-form2</i>&gt; -> {&lt;<i>pattern-form3</i>&gt; -> &lt;<i>pattern-form4</i>&gt;}}}</code>.

This equivalence doesn't hold for function comprehensions with more than one clause. For example, these two function comprehensions are not exactly equivalent:

`f = {a∈A -> b∈B1 -> c1 a b, a∈A -> b∈B2 -> c2 a b}`

`g = {a∈A -> {b∈B1 -> c1 a b}, a∈A -> {b∈B2 -> c2 a b}}`

For most purposes, `f` and `g` are equivalent, because there is no difference between `f x y` and `g x y`. The subtle difference between `f` and `g` is apparent between `Dm f x`, which has the value `B1 ∪ B2`, and `Dm g x`, which has the two values `B1` and `B2`.

The difference between `f` and `g` arises from the difference in the implicit depth of the [recursive union](#union-and-intersection-of-functions) of the two clauses. The recursive depth can be specified explicitly. For example:

`h = {a∈A -> {b∈B1 -> c1 a b}} ∪2 {a∈A -> {b∈B2 -> c2 a b}}`

`f` is identical to `h`.

### Domain pattern inheritance

If the first clause in a function comprehension has `n` [domain pattern forms](#function-comprehension-syntax), then any subsequent clause of the comprehension with fewer than `n` domain pattern forms inherits the missing pattern forms from the leftmost pattern forms of the immediately preceding clause.

### One clause with one domain pattern

For a single clause with a single domain pattern, the domain set of the clause is entirely determined by the domain pattern and its optional guard, including any embedded assertions. The domain set is not restricted by the image pattern or the image guard, even if the image set is empty.

The domain set for a domain pattern is all the values of the pattern that make its embedded assertions and the domain guard true.

This definition of the domain set has the effect of restricting the bindings of domain pattern names throughout the [local context](#local-context).

In practice, the compiler won't know how to restrict names used within some complicated patterns. In some cases, the name can successfully be used within the domain pattern, but the compiler won't know how to use the restricted name in some other expression in the local context. The expressions that are guaranteed to successfully restrict their names are the [destructuring expressions](#destructuring-expressions).

### Multiple clauses with single domain patterns

A function comprehension with multiple clauses, each with one domain pattern, maps each object in the union of the domain sets of the clauses to all the values from every clause.

### Image semantics

The image set for an image pattern is all the values of the pattern that make its embedded assertions and the image guard true.

This implies that image assertions can restrict names throughout the image pattern form.

[Destructuring expressions](#destructuring-expressions) in the image pattern form are guaranteed to successfully restrict their names.

### Placement of assertions

There is little practical difference between placing an assertion in one pattern form or another in the same clause. For example, `f={a | a∈A -> h a}` and `g={a -> h a | a∈A}` are nearly equivalent, because there is no difference between `f x` and `g x` for any `x`. The subtle difference between `f` and `g` is apparent between `Dm f`, which is `A`, and `Dm g`, which is `Any`.

There is a similar near-equivalence for [multiple domain patterns](#multiple-domain-patterns).

## Set comprehension semantics

Each clause in a set comprehension has a pattern and optionally a guard. Set comprehensions have similar semantics to function comprehensions, as if they are function comprehensions with image pattern forms but no domain pattern forms.

This similarity is evident in the equivalence between

<code>{&lt;<i>domain-pattern-form</i>&gt; -> ∈{&lt;<i>image-pattern-form</i>&gt;}}</code> and

<code>{&lt;<i>domain-pattern-form</i>&gt; -> &lt;<i>image-pattern-form</i>&gt;}</code>.

## Destructuring expressions

The following list describes the _destructuring expressions_. When these expressions are used in a pattern, or on either side of an `=` operation in a guard, the compiler is guaranteed to successfully restrict names used within them.

* `:`, `++`, `->` and `;` operations,
* sequence literals,
* tuple literals,
* function comprehensions without guards and with single domain patterns that are atomic literals, i.e. literal numbers, booleans and strings,
* operations of the form `f ∪ _`, where `f` is a destructuring function comprehension,
* `+ - * /` operations, where one side is a literal number,
* unary `-`.

Currently, only `++` destructuring operations have multiple values.

Operator sections, sequence sections, and tuple sections are not destructuring expressions.

## Top level assertions

The top-level assertions can be considered to be joined by `∧` operators into a single assertion, so that evaluation of the top-level assertions is essentially equivalent to evaluating a guard expression in a clause.

It is an error for any name, except the [predefined name `null`](#null), to be so restricted at top level that it is null-valued.

## Application semantics

Sequences and strings can be applied, as they are functions.

Infix operations are evaluated as if they are curried function applications.

### Application of a function to multiple values

If `x` is multivalued, the set of values of `f x` is the union of the sets of values of `f y`, for each `y` a single value of `x`.

- Some values of `x` may be in the domain of `f` where others are not.

- Some of the values of `x` that are in the domain of `f` may have one or more values in the image of `f` where others do not.

- If none of the values of `x` are in the domain of `f`, the application is null-valued.

- If none of the values of `x` that are in the domain of `f` map to any values in the image of `f`, the application is also null-valued.

## Type checking

Type checking is dynamic (runtime) in Timeless. Explicit type checking is done when evaluating embedded assertions and guard assertions, and implicit type checking is done by checking that values are in the domain sets of functions applied to them, potentially resulting in null values. Explicit and implicit type checks in Timeless correspond to the control flow statements of other languages.

Explicit and implicit type checking are treated the same with regard to control flow, because they are equally valid ways of indicating type. Types that would be inferred in a statically-checked language like Haskell are detected in Timeless through domain checks.

Type failures, i.e. assertion failures and domain failures, are a part of normal control flow in Timeless and do not necessarily represent coding errors. A null-valued top-level expression, though, represents a coding error. Tracing facilities can help find the original source of the null value.

In general, type checking in Timeless is necessarily dynamic because assertions and domain checks can involve objects that are computed, rather than predefined. For example, set membership involving a computed set could be difficult or impossible to check at compile time.

In some cases, Timeless can do static type checking, either to improve efficiency of control flow, or to help find type errors. Type errors may be found if the compiler can prove that an assertion will always fail, or that an expression will always be null-valued. This will usually only work for the predefined operators.

## Type policy

There is a trade-off in Timeless, as in other dynamically-typed languages, between three approaches to typing a function definition:

1. Broadly asserting simple (non-dependent) types that cover all cases.
2. Using type assertions only for the cases that aren't implicitly typed, but with an overall simple type for the function.
3. Omitting type assertions, meaning some cases are implicitly typed while other cases are untyped.

The first approach yields a simple contract which can make programming easier ("safer") and also can sometimes allow static type checking. The second approach can have the advantages of the first approach while potentially being more efficient for some cases.

The third approach, omitting type assertions, means the code can be more efficient for all cases, but can also change the the type of the function to a [dependent type](https://en.wikipedia.org/wiki/Dependent_type), making static type checking difficult. Untyped cases can be especially efficient when the value of an argument isn't used, so a lazy value doesn't have to be forced just to check its type.

Functions described in this document generally follow either the first or second approach. The three approaches are illustrated in the definition of [`zip`](Library#zip).

# Predefined names

Predefined names are built in to the Timeless language, i.e. they are not themselves written in Timeless. Some names are predefined for efficiency and some because they can't be defined as Timeless code.

Some useful definitions that are not built in to the language are [here](Library).

## Predefined sets

The predefined set names are: `Any`, `Num`, `Int`, `Bool`, `Sym`, `Set`, `Arr`, `Tag`, `Seq`, and `Str`.

There is no predefined set of all tuples, as there are no functions that operate on tuples of all arities. However, [tuples of sets](#tuples) are in `Set`.

## Predefined operators

The predefined operators (infix functions), are `* / + - : ++ ∩ ∪ => ~> ; = ≠ < > ≤ ≥ ∈ ∉ ⊂ ⊃ ∧ ∨ |`.

### Cons

`:` is cons for sequences, including strings. `:` is right-associative, so `[a,b,c]` is equivalent to `a:b:c:[]`.

A object other than a non-negative integer can be cons'ed onto a string, forming a sequence that is not a string.

`:` is predefined, but could be defined in terms of `++` as:

```
#opr 6 :
(:) = {x -> s -> [x]++s}
```

### Concatenation

`++` is concat for sequences and strings. `++` is right-associative.

A non-string sequence can be concat'ed with a string, producing a string, as long as the non-string sequence contains numbers representing valid Unicode codepoints.

`++` is predefined, but could be defined in terms of `:` as:

```
#opr 6 ++
(++) = Seq=>Seq=>Seq ∩
{[]   -> s -> s,
 x:xs -> s -> x:(xs++s)}
```

### Union and intersection

The arguments of the union and intersection operators, `∪` and `∩`, are two sets or two functions.

#### Union and intersection of functions

There is a family of operators, `∪1 ∪2 ∪3`... and `∩1 ∩2 ∩3`..., called [recursive union and intersection](Recursive-set-operators), that operate on functions. The number in the operator name is the recursion depth.

The domain of `f ∪1 g`, where `f` and `g` are functions, is the union of the domains of `f` and `g`. The values of `(f ∪1 g) x` are the values of `f x` unioned with the values of `g x`. This implies that for a function comprehension with a single pattern in each clause, <code>{&lt;<i>clause1</i>&gt;, &lt;<i>clause2</i>&gt;}</code> is equivalent to <code>{&lt;<i>clause1</i>&gt;} ∪1 {&lt;<i>clause2</i>&gt;}</code>.

`∪1` can be used to add missing keys to a function so that it can be passed to another function. E.g. if the argument to `f` must be a function with keys `'foo` and `'bar`, then a function `g` which may be missing keys `'foo` or `'bar` can be passed as an argument to `f` with some default values for the missing keys as `f (g ∪1 {'foo->{}, 'bar->{}})`.

`∪` and `∩`, without an explicit recursion depth, can operate on two functions, in which case the compiler will attempt to guess the desired recursion depth from the context.

#### Function restriction

`∩` can be used to restrict the domain and image of a function comprehension. For example, `{n∈Int->foo n}` is equivalent to `{∈Int->∈Any} ∩ {n->foo n}`.

`∩` can also be used to restrict the domains and image of a curried function. For example, `{n ∈Int -> p ∈Bool -> (foo n p) ∈Int}` is equivalent to `{∈Int->∈Bool->∈Int} ∩ {n -> p -> foo n p}`.

### Restriction operator

The restriction operator `=>` produces a function useful for restricting, by intersection, the domain and image of another function.

`A=>B=>C` is equivalent to `{∈A->∈B->∈C}`.

`=>` is predefined, but could be defined as:

```
#opl 6 =>
(=>) =
{S∈Set -> T∈Set -> ∈S -> ∈T}
```

### Set difference

`\` is set difference, a.k.a. relative complement of sets.

`\` is predefined, but could be defined as:

```
#opl 5 \
(\) = Set=>Set=>Set ∩
{A -> B -> {x∈A | x∉B}}
```

### Arrow operator

The value of `a~>b` is the arrow object from `a` to `b`.

`~>` is right-associative.

### Tag operator

The value of `a;b` is the tag object with symbol `a` and value `b`.

`;` is right-associative.

### Numeric comparison

The numeric and equality comparison operators `= ≠ < > ≤ ≥` can be chained. For example, `a ≤ b = c < d` is equivalent to `a ≤ b ∧ b = c ∧ c < d`.

### Set comparison

`∈`, `∉`, `⊂` and `⊃` are _member of_, _not member of_, _subset of_ and _superset of_.

The right side of `∈` and `∉`, and each side of `⊂` and `⊃`, must be a set. Tuples of sets are considered Cartesian products of sets, which enables assertions such as `(n,s) ∈ (Int,Str)`.

Evaluation of `⊂` and `⊃` operations is handled differently for different kinds of sets, e.g. predefined sets, sets of constants, power sets, etc.

### Boolean operators

`∧`, `∨` apply only to booleans.

### Function composition

`f ∘ g` is the composition of functions `f` and `g`. Thus `(f ∘ g) x` is equivalent to `f (g x)`. `∘` is right-associative.

`∘` is predefined, but could be defined as:

```
#opr 9 ∘
(∘) = {f -> g -> x -> f (g x)}
```

### Function application operator

`f $ g $ x` is equivalent to `f (g x)`.

`$` is predefined, but could be defined as:

```
#opr 0 $
($) = {f -> x -> f x}
```

## Predefined functions

### Numeric negation

There is a prefix unary function `-` (numeric negation) which can be distinguished from the binary operator `-`, if necessary, by surrounding both the prefix `-` and its argument with parens, e.g. `(-x)`. As in Haskell, this is an exception to the section syntax, so that `(-x)` is not a right section of the operator `-`.

### Boolean negation

`¬` applies only to booleans.

`¬` is predefined, but could be defined as:

```
#name ¬
¬ = {true -> false, false -> true}
```

### Domain and image

`Dm` returns the domain set of a function. `Im` returns the image set of a function, meaning the image of the domain through the function. Some expressions involving `Dm` and `Im` won't be understandable to the compiler.

`Dm` can be applied to any set, returning the union of `Dm` applied to each element. `Dm` applied to an arrow is a singleton set of the left side of the arrow. `Dm` applied to anything other than a set or arrow is null. Similarly for `Im`.

`Dm` and `Im` can be applied to sequences, including strings. The image of a sequence is exactly the elements of the sequence.

The domain of a function comprehension <code>{&lt;<i>pattern1</i>&gt; -> &lt;<i>pattern2</i>&gt; | &lt;<i>guard</i>&gt;}</code> is entirely specified by <code>&lt;<i>pattern1</i>&gt;</code>, including its embedded assertions, whereas the image is entirely specified by <code>&lt;<i>pattern2</i>&gt;</code> and <code>&lt;<i>guard</i>&gt;</code>.

One way to express the image of a set `S` under a function `f` is `Im(f ∩ S=>Any)`.

Examples:

`Im "abc" = {65,66,67}`

`Im {"abc", "def"} = Im "abcdef"`

`Dm (1->2) = {1}`

### Cardinality

`len` applied to a function gives the cardinality of the domain of the function. `len` of a function with infinite domain is `∞`. The compiler will not always be able to determine cardinality.

`len` can be applied to sequences and sets.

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
