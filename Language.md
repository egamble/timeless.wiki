Timeless is both a functional and a logic language. Timeless is side effect-free and [non-strict](http://en.wikipedia.org/wiki/Strict_programming_language). The syntax and semantics of Timeless are inspired by mathematical notation, by naïve set theory, by functional languages including Haskell, and by Prolog.

Because Timeless is side effect-free and non-strict, the compiler is free to lazily evaluate expressions, and to make any substitutions of expressions with other provably-equivalent expressions.

Type checking in Timeless is dynamic because types are specified with assertions involving first-class objects such as sets.

# Table of Contents

* [Table of Contents](#table-of-contents)
* [Timeless source files](#timeless-source-files)
  * [Library files](#library-files)
* [Names](#names)
  * [Whitespace](#whitespace)
  * [Name declarations](#name-declarations)
  * [Wildcard](#wildcard)
* [Fundamental data types](#fundamental-data-types)
  * [Numbers](#numbers)
    * [Number syntax](#number-syntax)
  * [Booleans](#booleans)
  * [Symbols](#symbols)
    * [Symbol syntax](#symbol-syntax)
    * [Quoting expressions](#quoting-expressions)
  * [Arrows](#arrows)
  * [Tags](#tags)
  * [Sets](#sets)
  * [Tuples](#tuples)
  * [Null](#null)
* [Functions](#functions)
* [Sequences](#sequences)
* [Strings](#strings)
* [Syntax](#syntax)
  * [Arrow syntax](#arrow-syntax)
  * [Tag syntax](#tag-syntax)
  * [String syntax](#string-syntax)
  * [Sequence syntax](#sequence-syntax)
  * [Range syntax](#range-syntax)
  * [Tuple syntax](#tuple-syntax)
  * [Sequence and tuple sections](#sequence-and-tuple-sections)
  * [Set syntax](#comprehension-syntax)
  * [Bare expression](#bare-expression)
  * [Embedded assertions](#embedded-assertions)
  * [Empty literals](#empty-literals)
  * [Application syntax](#application-syntax)
  * [Operator syntax](#operator-syntax)
    * [Using operators as prefix functions](#using-operators-as-prefix-functions)
    * [Operator sections](#operator-sections)
    * [User-defined operators](#user-defined-operators)
    * [Precedence and associativity table](#precedence-and-associativity-table)
  * [Comments](#comments)
* [Equality](#equality)
* [Bindings](#bindings)
* [Multiple values](#multiple-values)
* [Set literal semantics](#set-literal-semantics)
* [Destructuring expressions](#destructuring-expressions)
* [Top level assertions](#top-level-assertions)
* [Application semantics](#application-semantics)
* [Type checking](#type-checking)
* [Type policy](#type-policy)
* [Operators](#operators)
  * [Comparison operators](#comparison-operators)
    * [Numeric comparison](#numeric-comparison)
    * [Set comparison](#set-comparison)
    * [Embedded assertions](#embedded-assertions)
    * [Chained comparisons](#chained-comparisons)
* [Predefined names](#predefined-names)
  * [Predefined sets](#predefined-sets)
  * [Predefined operators](#predefined-operators)
    * [Cons](#cons)
    * [Concatenation](#concatenation)
    * [Union and intersection](#union-and-intersection)
      * [Function restriction](#function-restriction)
    * [Arrow operator](#arrow-operator)
    * [Tag operator](#tag-operator)
    * [Boolean operators](#boolean-operators)
  * [Predefined functions](#predefined-functions)
    * [Numeric negation](#numeric-negation)
    * [Domain and image](#domain-and-image)
    * [Cardinality](#cardinality)
* [Non-ASCII syntactic elements](#non-ascii-syntactic-elements)

# Timeless source files

Timeless source files, and input and output streams to Timeless programs, have UTF-8 encoding. Some predefined names in Timeless include non-ASCII Unicode characters, but can be written with alternative [ASCII equivalents](#non-ascii-syntactic-elements).

A Timeless source file contains a single expression. A source file is executed by evaluating the expression. The value or values of that evaluation are the result of running the source code.

Initially, there will be many syntactically and semantically valid expressions that the Timeless interpreter (or compiler) can't evaluate. Over time, the interpreter/compiler will be improved, and more valid expressions will be evaluable.

Timeless source files typically have a `.tl` extension.

## Library files

Library source files are included with an `#include <filepath>` directive. `#include` must be the first token on a line. Regardless of where the `#include` directive is in a file, the included file is appended to the end of the source file. Library files can include other library files.

Some useful library definitions are [here](Library).

Other examples of Timeless code are [here](Examples).

# Names

All names, including operator names, have the same composition rules, unlike Haskell. Names may be composed of any Unicode characters except whitespace (space, tab, newline), brackets `()[]{}`, and double quotes.

Literal numbers are considered names, which are bound to their own values. Literal strings are not considered names.

_Quote_ `'` and _unquote_ `~` are names, but have special interpretations and are not bound to values. The range indicator `..` and the comma `,` are also names with special interpretations that are treated syntactically like operators, with lower [precedence](#precedence-and-associativity-table) than all operators.

Names are case sensitive. By convention, names of sets, or functions whose values are sets, begin with an upper case letter.

If a sequence of characters in a Timeless source file could be parsed as two different names, the longer name wins. For example, `-->` is parsed as a single name, rather than `-` followed by `->`.

## Whitespace

Whitespace (newline, tab, or space) is only necessary to separate names when the names would be tokenized incorrectly otherwise.

## Name declarations

Literal numbers don't have to be declared. Regular names don't have to be declared. _Regular_ names are composed of ASCII alphanumeric characters and underscore and don't begin with a numeral. Predefined names don't have to be declared.

Declaring a regular name with `#name` has no benefit. In particular, declaring a regular name doesn't avoid the need to separate it with whitespace from a following name when the two names together would be tokenized as a single name.

All non-regular names must be declared with either `#name` or [`#op<|a|l|r>`](#user-defined-operators). `#name` or `#op<|a|l|r>`, must be the first token on a line.

One or more non-operator names may be declared with <code>#name <i>(</i> &lt;<i>name</i>&gt; <i>)</i>+ </code>. The names in the declaration may be separated with either spaces or tabs.

Name declarations apply globally, before and after the declaration, including within `#include` files.

## Wildcard

The name `_`, called the _wildcard_, is always a [free name](#bindings). Every instance of `_` can be thought of as a unique name, so any assertions about the values of a particular `_` don't restrict the values of other `_`s.

# Fundamental data types

There are eight fundamental types of objects: numbers, booleans, symbols, sets, arrows, tags, tuples and null.

Functions are sets of arrows. Sequences are a subset of functions, and strings are tagged sequences of numbers.

## Numbers

Numbers, initially anyway, comprise integers (probably longs or bigints) and floats (probably doubles). For simplicity, a float and an integer with the same numerical value are considered equal in Timeless.

The names `Num` and `Int` are defined to be the set of all numbers and the set of integers. `Int ⊂ Num`.

There is a numeric value `∞` (also named `infinity`) representing the cardinality of infinite sets. In Timeless all infinite sets are considered to have the same cardinality. E.g. `size Any = ∞`. `∞` is greater than all other numbers. `∞` is in the sets `Int` and `Num`.

### Number syntax

Number literals consist of an optional negative sign followed by decimal digits, followed optionally by a decimal point and more decimal digits.

There is no radix specifier; all finite number literals are decimal.

## Booleans

`true` and `false`, distinct from all other objects.

## Symbols

Every name, except literal numbers, has an associated symbol object, distinct from all other objects. Symbols are mostly used as keys in functions, as a lighter-weight alternative to strings.

### Symbol syntax

A literal symbol is a quote `'` preceding a name, e.g. `` 'foo``. The quote and the name may be separated by whitespace.

Quoting a literal number yields the number rather than a symbol.

### Quoting expressions

A quote can precede a bracketed expression, i.e. parentheses, a literal set, or a literal sequence. The quote and the bracketed expression may be separated by whitespace.

Quoting a bracketed expression means that the immediate subexpressions, separated by commas, are implicitly quoted, with these effects:

- Quoting a name other than a literal number produces a symbol.
- Quoting a literal number or string yields the number or string.
- Quoting an application or operation, other than an arrow, tag, or guard operation, yields the value of the application or operation.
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

## Sets

Sets may be predefined or user-defined sets. Names of predefined sets include `Any`, the set of all objects (this is naïve set theory, so we won't worry much about Russell's Paradox), `Num`, `Int`, `Sym`, `Set`, `Fn`, `Seq` and `Str`.

Sets are useful in assertions and, as functions, in applications.

Sets can be applied. A set `S` applied to `x` yields all the values of applying each element of `S` to `x`.

`A=B`, where `A` and `B` are sets (including sequences and strings), is `true` if all the elements of `A` and `B` are equal.

## Arrows

An arrow is a pair, similar to a tuple of arity two, but not a tuple, which maps one object to one other object. Arrows can be applied. The arrow `a->b` applied to `a` is `b`, applied to anything else is `null`.

Two arrows are equal if both their left and right sides are equal.

## Tags

A tag, e.g. `a;b`, is a pair, similar to arrows and tuples of arity two, but distinct from both. The left side of a tag must be a symbol, the right side can be any object.

Two tags are equal if both their left and right sides are equal.

Tags are used to make objects distinct, i.e. unequal, that wouldn't otherwise be.

## Functions

All sets in Timeless can be applied, and thus are functions, but when we use the word "function" in this document, we're usually referring to a set whose domain is non-empty. This includes sets containing at least one arrow, sets containing such functions, and tags containing such functions. Note that the sets `{a->b,0}` and `{{{a->b}}}` are "functions" according to this definition, as their domain is `{a}`.

There is no predefined set of such functions, because excluding sets whose domain is empty wouldn't be very useful.

Functions always have arity one. Higher arity functions are represented by functions returning functions (i.e. currying).

Functions in Timeless may be multivalued, i.e. a function may map an object in its domain to more than one object in its image. An example of a multivalued function is: `{s++_ -> s}`.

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

## Null

`null` is an object distinct from all other object types. `null` is primarily used to indicate that an application of an arrow failed to match the left side of the arrow.

`null` is a member of the set `Any`.

# Syntax


## Arrow syntax

A `->` operation yields arrows. The left and right sides can be any expression, including `null`.

## Tag syntax

A `;` operation yields tags, with a symbol-valued expression on the left side and any expression on the right side.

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

## Set syntax

The literal syntax for sets, is <code>[ &lt;<i>clause</i>&gt; <i>(</i>, &lt;<i>clause</i>&gt;<i>)</i>* ]</code> or `{}`.

As coding convenience, a clause that starts with `->`, not in parens, is not a right section. Expressions are implicitly copied from the left side of the previous clause to make the two clauses have the same number of nested `->` operations. The previous clause must have enough nested `->` operations to copy, otherwise a syntax error is generated.

## Bare expression

An operation, or a section of an operation, is called _bare_ if it isn't immediately surrounded by parentheses on both sides.

## Embedded assertions

An comparison operation using one of the predefined comparison operators, i.e. `= ≠ < > ≤ ≥ ∉ ∈ ⊂ ⊃`, or such a comparison operation omitting a left argument, is called an _embedded assertion_ and expanded (in place) into a guard operation, except in specific situations.

Such an operation is not considered an embedded assertion, and is not expanded into a guard operation, when:
- it's not bare, i.e. it's immediately surrounded by parentheses, or
- it's the immediate right-hand argument of a guard operation, or
- it's an immediate argument of an `&&` or `||` operation.

The left side of an embedded assertion will often be the [wildcard](#wildcard) name `_`. The left side can also be omitted entirely, in which case `_` is assumed for the left side. This is an exception to the [section interpretation](#partial-application-of-operators) for operators.

An embedded assertion of the form `E1 <op> E2` expanded into `g | g = E1 && g <op> E2`, where `g` is a generated name.

Embedded assertions can't be nested, because they can't be surrounded by parentheses, and comparison operations are non-associative.

Embedded assertions are just syntactic sugar, because an embedded assertion can always be written as its expansion instead.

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
    <td><code>{(a∈Str,b∈Str) -> a++b}</code></td>
    <td><code>{(a,b) | a∈Str ∧ b∈Str -> a++b}</code></td>
  </tr>
  <tr>
    <td><code>{(a,b)∈(Str,Str) -> a++b}</code></td>
    <td><code>{(a,b) | (a,b)∈(Str,Str) -> a++b}</code></td>
  </tr>
</table>

## Empty literals

The literal empty set is denoted `{}`. The literal empty sequence is `[]`. The literal empty string is `""`.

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

Inspired by Haskell, a name can be declared to have operator (infix) syntax with a given precedence level. One or more names are declared to be non-associative operators with

<code>#op &lt;<i>precedence level</i>&gt; <i>(</i> &lt;<i>name</i>&gt; <i>)</i>+ </code>.

Similarly, `#opl` and `#opr` declare left- and right-associative infix names.

The names in the declaration may be separated with either spaces or tabs.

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
    <td><code>-></code></td>
    <td>2</td>
    <td>right</td>
  </tr>
</table>

Note that the predefined numeric and equality operators `= ≠ < > ≤ ≥` are formally non-associative, but [can be chained](#numeric-comparison) nonetheless.

## Comments

Characters following a `#` on a line are comments, except for `#name`, and `#op<|l|r>`.

# Semantics

## Equality

An equality operation `a=b` is `true` if `a` and `b` are:

- sets and all their elements are equal,
- arrows or tags, and both their left and right sides are equal
- tuples and all corresponding elements are equal

## Bindings

Names are bound to all objects unless they are restricted by assertions. Assertions at the top level restrict names globally. Assertions within comprehensions restrict only within their [local context](#local-context).

An assertion within a comprehension can further restrict a name, in the local context, that has already been restricted in a surrounding context or at top level. In a sense, all names have global scope, but can become progressively more restricted in inner contexts.

## Multiple values

Expressions have one or more values.

Expressions propagate all their values to surrounding expressions. For example, if `x` has the two values `1` and `2`, then `x+1` has the two values `2` and `3`.

The values of an expression form a set and are thus theoretically unordered, but in practice, when multiple values are produced individually they are produced in a deterministic order. For example, the three values of `{s++_ -> s} "ab"` will always be produced in the order `""`, `"a"`, `"ab"`.

If an outer expression produces multiple values for each value of an inner expression, all the outer values for each inner value are produced before the outer values for the next inner value. E.g., if `x∈{"ab","cd"}`, then the values of `{s++_ -> s} x` will be produced in the order `""`, `"a"`, `"ab"`, `""`, `"c"`, `"cd"`. Note that `""` is produced twice, despite the values theoretically forming a set. In many cases it would be inefficient or prohibitively difficult to avoid producing duplicate values.

If `x∈Any` is asserted, then `x` has every object as a value.

If `x∈{}` is asserted, then the expression containing the assertion has the value `null`.

## Set literal semantics

A clause expression in a set literal has all the values produced by setting all the unbound names in the clause to every value in `Any`.

There is no semantic difference between an embedded assertion in a pattern, and the same assertion appearing instead in the guard(s) surrounding the pattern.

Assertions in a clause always apply only to that clause, not to other clauses in the same comprehension.

In practice, the compiler won't know how to restrict names used within some complicated patterns. In some cases, the name can successfully be used within the domain pattern, but the compiler won't know how to use the restricted name in some other expression in the local context. The expressions that are guaranteed to successfully restrict their names are the [destructuring expressions](#destructuring-expressions).

## Destructuring expressions

The following list describes the _destructuring expressions_. When these expressions are used in a pattern, or on either side of an `=` operation in a guard, the compiler is guaranteed to successfully restrict names used within them.

* `:`, `++`, `->` and `;` operations,
* sequence literals,
* tuple literals,
* comprehensions without guards and with single domain patterns that are atomic literals, i.e. literal numbers, booleans and strings,
* operations of the form `f ∪ _`, where `f` is a destructuring comprehension,
* `+ - * /` operations, where one side is a literal number,
* unary `-`.

Currently, only `++` destructuring operations have multiple values.

Operator sections, sequence sections, and tuple sections are not destructuring expressions.

## Top level assertions

The top-level assertions can be considered to be joined by `∧` operators into a single assertion, so that evaluation of the top-level assertions is essentially equivalent to evaluating a guard expression in a clause.

It is an error for any name, except the [predefined name `null`](#null), to be so restricted at top level that its only value is `null`.

## Application semantics

Applying a set `S` to `x` yields all the values of applying each of the elements of `S` to `x`.

Applying an arrow `a->b` to `x` yields `b` if `a=x`, otherwise `null`.

Applying a tag `t;S` to `x` yields all the values of applying `S` to `x`.

When sequences and strings are applied to an index number in their domain sets, they return the corresponding element, otherwise `null`.

Applying any object other than a set, arrow or tag yields `null`.

Infix operations are evaluated as if they are curried function applications.

### Application of a function to multiple values

If `x` is multivalued, the set of values of `f x` is the union of the sets of values of `f y`, for each `y` a single value of `x`.

- Some values of `x` may be in the domain of `f` where others are not. If a `y` value of `x` is not in the domain of `f`, `f y` is `null`.

- Some of the values of `x` that are in the domain of `f` may have one or more values in the image of `f` where others do not.

## Type checking

Type checking is dynamic (runtime) in Timeless. Explicit type checking is done when evaluating embedded assertions and guard assertions, and implicit type checking is done by checking that values are in the domain sets of functions applied to them, potentially resulting in null values. Explicit and implicit type checks in Timeless correspond to the control flow statements of other languages.

Explicit and implicit type checking are treated the same with regard to control flow, because they are equally valid ways of indicating type. Types that would be inferred in a statically-checked language like Haskell are detected in Timeless through domain checks.

Type failures, i.e. assertion failures and domain failures, are a part of normal control flow in Timeless and do not necessarily represent coding errors. A top-level expression whose only value is `null`, though, represents a coding error. Tracing facilities can help find the reason for the restriction to `null`.

In general, type checking in Timeless is necessarily dynamic because assertions and domain checks can involve objects that are computed, rather than predefined. For example, set membership involving a computed set could be difficult or impossible to check at compile time.

In some cases, Timeless can do static type checking, either to improve efficiency of control flow, or to help find type errors. Type errors may be found if the compiler can prove that an assertion will always fail, or that an expression will always have only the `null` value. This will usually only work for the predefined operators.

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

The predefined set names are: `Any`, `Num`, `Int`, `Sym`, `Set`, `Seq`, and `Str`.

There is no predefined set of all tuples, as there are no functions that operate on tuples of all arities. However, [tuples of sets](#tuples) are in `Set`.

## Predefined operators

The predefined operators (infix functions), are `* / + - : ++ ∩ ∪ = ≠ < > ≤ ≥ ∈ ∉ ⊂ ⊃ ∧ ∨ | -> ;`.

### Cons

`:` is cons for sequences and strings. `:` is right-associative, so `[a,b,c]` is equivalent to `a:b:c:[]`.

Only integers that represent valid Unicode codepoints can be cons'ed onto a string.

### Concatenation

`++` is concat for sequences and strings. `++` is right-associative.

A non-string sequence can be concat'ed with a string, producing a string, as long as the non-string sequence contains numbers representing valid Unicode codepoints.

### Union and intersection

The arguments of the union and intersection operators, `∪` and `∩`, are two sets.

#### Function restriction

`∩` can be used to restrict the domain and image of a function. For example, `{n∈Int->foo n}` is equivalent to `{∈Int->∈Any} ∩ {n->foo n}`.

`∩` can also be used to restrict the domains and image of a curried function. For example, `{n ∈Int -> p ∈Bool -> (foo n p) ∈Int}` is equivalent to `{∈Int->∈Bool->∈Int} ∩ {n -> p -> foo n p}`.

### Arrow operator

The value of `a->b` is the arrow object from `a` to `b`.

`->` is right-associative. The arrow operator can also be written as `-->`.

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

## Predefined functions

### Numeric negation

There is a prefix unary function `-` (numeric negation) which can be distinguished from the binary operator `-`, if necessary, by surrounding both the prefix `-` and its argument with parens, e.g. `(-x)`. As in Haskell, this is an exception to the section syntax, so that `(-x)` is not a right section of the operator `-`.

### Domain and image

`Dm` returns the domain set of a function. `Im` returns the image set of a function, meaning the image of the domain through the function. Some expressions involving `Dm` and `Im` won't be understandable to the compiler.

`Dm` can be applied to any set, returning the union of `Dm` applied to each element. `Dm` applied to an arrow is a singleton set of the left side of the arrow. `Dm` applied to anything other than a set or arrow is `null`. Similarly for `Im`.

`Dm` and `Im` can be applied to sequences, including strings. The image of a sequence is exactly the elements of the sequence.

The domain of a comprehension <code>{&lt;<i>pattern1</i>&gt; -> &lt;<i>pattern2</i>&gt; | &lt;<i>guard</i>&gt;}</code> is entirely specified by <code>&lt;<i>pattern1</i>&gt;</code>, including its embedded assertions, whereas the image is entirely specified by <code>&lt;<i>pattern2</i>&gt;</code> and <code>&lt;<i>guard</i>&gt;</code>.

One way to express the image of a set `S` under a function `f` is `Im(f ∩ S=>Any)`.

Examples:

`Im "abc" = {65,66,67}`

`Im {"abc", "def"} = Im "abcdef"`

`Dm (1->2) = {1}`

### Cardinality

`size` applied to a set gives the cardinality of the set as an integer. `size` of a set with infinite cardinality is `∞`. The compiler will not always be able to determine cardinality.

`size` applied to a tag yields `size` applied to the right-hand value of the tag.

# Non-ASCII syntactic elements

For reference, the Unicode code points of all the non-ASCII characters in Timeless syntax are given below.

ASCII equivalents of the non-ASCII characters are also given, which are accepted by the Timeless compiler.

Glyphs for the arrows and inequalities can also be produced from their ASCII equivalents using a font with ligatures, such as Fira Code. The Fira Code ligatures for the arrows seem to look better than their non-ASCII equivalents.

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
    <td><code>&lt;&gt;</code></td>
  </tr>
  <tr>
    <td><code>∪</code></td>
    <td>U+222A</td>
    <td><code>&gt;&lt;</code></td>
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
    <td><code>→</code></td>
    <td>U+2192</td>
    <td><code>-&gt;</code></td>
  </tr>
  <tr>
    <td><code>⇒</code></td>
    <td>U+21D2</td>
    <td><code>=&gt;</code></td>
  </tr>
  <tr>
    <td><code>⟶</code></td>
    <td>U+27F6</td>
    <td><code>--&gt;</code></td>
  </tr>
  <tr>
    <td><code>∞</code></td>
    <td>U+221E</td>
    <td><code>infinity</code></td>
  </tr>
</table>
