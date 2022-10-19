Timeless is a [functional](https://en.wikipedia.org/wiki/Functional_programming) programming language. Timeless is side effect-free and [non-strict](http://en.wikipedia.org/wiki/Strict_programming_language). The syntax and semantics of Timeless are inspired by mathematical notation, by [naïve set theory](https://en.wikipedia.org/wiki/Naive_set_theory), by functional languages including Haskell, and by [logic programming](https://en.wikipedia.org/wiki/Logic_programming).

Because Timeless is [pure](https://en.wikipedia.org/wiki/Pure_function), i.e. side effect-free, and non-strict, the compiler is free to lazily evaluate expressions, and to make any substitutions of expressions with other provably-equivalent expressions.

Type checking in Timeless is dynamic because types are specified with assertions involving first-class objects such as sets.

# Table of contents

* [Table of contents](#table-of-contents)
* [Timeless source files](#timeless-source-files)
  * [Limitation on top-level assertions](#limitation-on-top-level-assertions)
  * [Included files](#included-files)
  * [Comments](#comments)
* [Names](#names)
  * [Whitespace](#whitespace)
  * [Name declarations](#name-declarations)
  * [Wildcard](#wildcard)
* [Data types](#data-types)
  * [Numbers](#numbers)
    * [Number syntax](#number-syntax)
  * [Booleans](#booleans)
  * [Symbols](#symbols)
    * [Symbol syntax](#symbol-syntax)
    * [Quoting expressions](#quoting-expressions)
  * [Tags](#tags)
    * [Sets of tags](#sets-of-tags)
  * [Arrows](#arrows)
    * [Null arrows](#null-arrows)
  * [Sets](#sets)
    * [Set syntax](#set-syntax)
  * [Functions](#functions)
    * [Function syntax](#function-syntax)
    * [Generalized functions](#generalized-functions)
      * [Domain and image sets](#domain-and-image-sets)
    * [Arrow-valued and function-valued functions](#arrow-valued-and-function-valued-functions)
      * [Curried functions](#curried-functions)
      * [Partials of functions](#partials-of-functions)
      * [Operators as arrow-valued functions](#operators-as-arrow-valued-functions)
      * [Sections as multivalued arrows](#sections-as-multivalued-arrows)
  * [Sequences](#sequences)
    * [Sequence syntax](#sequence-syntax)
    * [Range syntax](#range-syntax)
  * [Strings](#strings)
    * [String syntax](#string-syntax)
* [Application](#application)
  * [Application syntax](#application-syntax)
  * [Application semantics](#application-semantics)
  * [Application of and to multiple values](#application-of-and-to-multiple-values)
  * [Application of curried functions](#application-of-curried-functions)
* [Evaluation](#evaluation)
  * [Multiple values](#multiple-values)
    * [Order of multiple values](#order-of-multiple-values)
  * [Bindings](#bindings)
    * [Marking a name as free](#marking-a-name-as-free)
* [Set literal semantics](#set-literal-semantics)
  * [Evaluating function applications](#evaluating-function-applications)
    * [Destructuring expressions](#destructuring-expressions)
  * [Errors](#errors)
* [Operators](#operators)
  * [Using operators as prefix functions](#using-operators-as-prefix-functions)
  * [Operator sections](#operator-sections)
  * [Declaring operators](#declaring-operators)
* [Sequence sections](#sequence-sections)
* [Convenience syntax](#convenience-syntax)
  * [Abbreviated clauses](#abbreviated-clauses)
  * [Comparison operators](#comparison-operators)
    * [Embedded assertions](#embedded-assertions)
    * [Comparison chains](#comparison-chains)
* [Predefined names](Predefined-names)
* [Standard library](Standard-library)

# Timeless source files

Timeless source files, and input and output streams to Timeless programs, have UTF-8 encoding.

A Timeless source file, at top level, consists of one or more nested [guard operations](Predefined-names#guard-operator) without a leftmost expression, e.g. `| a = f b | b ∈ S`. A leftmost expression can be supplied at runtime, resulting in a single top-level expression, consisting of nested guard operations. Running the program is equivalent to evaluating the single top-level expression.

A source file thus consists of alternating guard operators `|` and boolean expressions. These boolean expressions are called _top-level assertions_.

Timeless source files have a `.tl` extension.

Some examples of Timeless code are the [standard library](Standard-library) and [other examples](Examples).

## Limitation on top-level assertions

Currently, the interpreter only accepts top-level assertions that are equality (`=`) or membership (`∈` or `@`) comparisons, and that have either a [name](#names) or the [prefix form of an operator](#using-operators-as-prefix-functions) on the left side of the comparison.

This limitation is for simplicity of the runtime interpreter, so that only the top-level assertions with a given name on the left side of the comparison need be considered to determine the binding of that name in the top-level context. Eventually, this restriction could be relaxed, at the expense of increased runtime complexity.

## Included files

Timeless source files can be included, i.e. imported, with an `#include <filepath>` directive. `#include` must be the first token on a line. Included files can include other files. The `<filepath>` should omit a file extension.

## Comments

Characters following a `#` on a line are comments, except when inside a string literal.

When the first token on a line is a declarator, the line is not a comment. The declarators are: `#include`, `#name`, `#op`, `#opl` and `#opr`.

# Names

All names, including operator names, have the same composition rules, unlike Haskell. Names may be composed of any Unicode characters except whitespace (space, tab, newline), brackets `()[]{}`, and double quotes.

Literal numbers are considered names, which are bound to their own values. Literal strings are not considered names.

_Quote_ `'` and _unquote_ `~` are names, but have special interpretations and are not bound to values. The range indicator `..` and the comma `,` are also names with special interpretations that are treated syntactically like operators, with lower precedence than all operators.

Names are case sensitive. A set that is not a function is called a _non-function set_. By convention, certain names begin with an upper case letter: names of non-function sets, and names of functions whose values (after application) are non-function sets.

By convention, short (one or two character) alphanumeric names are not bound globally, i.e. at the top level, so they're free in clauses. `Fn` (the set of functions) is an exception to this convention.

If a sequence of characters in a Timeless source file could be parsed as two different names, the longer name wins. For example, `-->` is parsed as a single name, rather than `-` followed by `->`.

The predefined names of Timeless are described [here](Predefined-names).

## Whitespace

Whitespace (newline, tab, or space) is only necessary to separate names when the names would be tokenized incorrectly otherwise.

## Name declarations

Literal numbers don't have to be declared. Regular names don't have to be declared. _Regular_ names are composed of ASCII alphanumeric characters and underscore and don't begin with a numeral. Predefined names don't have to be declared.

Declaring a regular name with `#name` has no benefit. In particular, declaring a regular name doesn't avoid the need to separate it with whitespace from a following name when the two names together would be tokenized as a single name.

All non-regular names must be declared with either `#name` or one of [`#op`, `#opl` or `#opr`](#declaring-operators). `#name` or `#op<|l|r>`, must be the first token on a line.

One or more non-operator names may be declared with <code>#name <i>(</i> &lt;<i>name</i>&gt; <i>)</i>+ </code>. The names in the declaration may be separated with either spaces or tabs.

Name declarations apply globally, before and after the declaration.

## Wildcard

The name `_`, called the _wildcard_, is always a [free name](#bindings). Every instance of `_` can be thought of as a unique name, so any assertions about the values of a particular `_` don't restrict the values of other `_`s.

# Data types

The data types in Timeless are: numbers, booleans, symbols, tags, arrows and sets.

Functions are sets of arrows. Sequences are a subset of functions, and strings are tagged sequences of numbers.

## Numbers

Numbers, initially anyway, comprise integers (probably longs or bigints) and floats (probably doubles). For simplicity, a float and an integer with the same numerical value are considered equal in Timeless.

The names `Num` and `Int` are defined to be the set of all numbers and the set of integers. `Int ⊂ Num`.

There is a numeric value `infinity` representing the cardinality of infinite sets. In Timeless all infinite sets are considered to have the same cardinality. E.g. `size Any = infinity`. `infinity` is greater than all other numbers. `infinity` is in the sets `Int` and `Num`.

### Number syntax

Number literals consist of an optional negative sign followed by decimal digits, followed optionally by a decimal point and more decimal digits.

There is no radix specifier; all finite number literals are decimal.

## Booleans

`true` and `false`, distinct from all other objects.

`Bool` is defined to be the set `{true, false}`.

## Symbols

Every name, except literal numbers, has an associated symbol object, distinct from all other objects. Symbols are mostly used as keys in functions, as a lighter-weight alternative to strings.

`Sym` is the set of all symbols.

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

## Tags

A tag, e.g. `t ; v`, is a pair, similar to but distinct from arrows. The left side of a tag, called the _tag type_, must be a symbol. The right side of a tag, called the _tag value_, can be any object.

Two tags are equal if their types and values are equal.

Tags are used to make objects distinct, i.e. unequal, that wouldn't otherwise be.

The `;` operation yields tags, with a symbol-valued expression on the left side (the tag type) and any expression on the right side (the tag value).

`Tag` is the set of all tags.

### Sets of tags

The operator `;=` is useful in defining sets of tags. The left side must be a single name (otherwise a syntax error) and the right side a set-valued expression. The left-side name of a `;=` operation is implicitly [marked as free](#marking-a-name-as-free), in the same way as the `:=` operation.

A `;=` operation defines a set of tags whose tag type is the same as the name on the left side. Thus, an operation `Foo ;= S` is equivalent to `Foo := {'Foo;x | □ x∈S}`.

## Arrows

An arrow is a pair which maps one object to one other object.

Two arrows are equal if both their left and right sides are equal.

The `->` operation yields arrows. The left and right sides can be any expression. If either side of an `->` operation has no values in the current context, the operation has no values.

An `->` operation will often be multivalued, because either or both sides are multivalued.

The arrow `a -> b` applied to `a` is `b`, applied to anything else yields no value.

The domain and image sets of `a -> b` are the sets `{a}` and `{b}`.

`Arr` is the set of all arrows. `Arr` doesn't include tags of arrows.

### Null arrows

An arrow can be written with `null` as its left side, e.g. `null -> a`. This `null` is a syntactic marker, not a name with a value. Such an arrow is called a _null arrow_. When a null arrow is applied to an expression with no values in the current binding context, the result of the application is the value on the right side of the arrow.

Null arrows are useful in defining some operators, including the boolean operators and the ternary conditional.

The domain of `null -> a` is the empty set `{}` and the image is the set `{a}`.

It would have been possible to define `null` as the name of a unique object, so that the domain of `null -> a` would be the set `{null}`, and the object `null` would match an expression with no values. Such a definition was rejected because a `null` object could be easily confused with, and incorrectly used as, a replacement for no values. This confusion could be avoided by defining expressions with no values to instead have the value of `null`, but this would conflict with the semantics of set literals, where clauses without values don't contribute elements to the set.

## Sets

Sets may be predefined or user-defined sets. The predefined name for the set of all objects is `Any`. (This is [naïve set theory](https://en.wikipedia.org/wiki/Naive_set_theory), so we won't worry much about [Russell's paradox](https://en.wikipedia.org/wiki/Russell%27s_paradox)). Other predefined set names include: `Num`, `Int`, `Bool`, `Sym`, `Tag`, `Arr`, `Set`, `Fn`, `Seq`, `Str` and `Char`.

In addition to the predefined sets, some sets and set-producing functions are defined in the [standard library](Standard-library#sets-and-set-producing-functions).

Sets are useful in assertions and, as functions or generalized functions, in applications.

`A = B`, where `A` and `B` are sets (including functions), is `true` if all the elements of `A` and `B` are equal.

`Set` is the set of all sets.

### Set syntax

The literal syntax for sets is <code>{ &lt;<i>clause</i>&gt; <i>(</i>, &lt;<i>clause</i>&gt;<i>)</i>* }</code> or `{}`, where <code>&lt;<i>clause</i>&gt;</code> is any one expression.

If a clause in a set literal has no values in the current context of the set literal, that clause contributes no elements to the set. If all clauses of a set literal have no values, the set is empty, rather than no-valued. A set literal always has a value, if only the empty set. This is unlike the semantics of sequence literals.

Also unlike the semantics of sequence literals, a set literal is never multivalued.

## Functions

Timeless _functions_ are sets of exclusively arrows. The empty set is a function. If anything other than arrows is in a set, including tagged arrows, the set is not a function.

Timeless functions play the roles that in other languages are played by two distinct types: lambdas (first class functions) and dictionaries (associative arrays).

The mathematical definition of a ["function"](https://en.wikipedia.org/wiki/Function_(mathematics)) has only one value in its image for each value in its domain, but a Timeless function can have multiple values in its image for each value in its domain. Timeless functions should properly be called ["multivalued functions"](https://en.wikipedia.org/wiki/Multivalued_function), but that name is impractically long.

Given that a Timeless function can be applied to objects that are not in its domain set, resulting in no values, we could, theoretically, broaden the definition of the domain of a Timeless function to include all objects, and thus consider a Timeless function to be a [binary relation](https://en.wikipedia.org/wiki/Binary_relation) with domain and codomain `Any`.

The predefined _prefix functions_, i.e. functions that are not defined as operators, are [here](Predefined-names#predefined-prefix-functions). Other prefix functions are defined in the [standard library](Standard-library#prefix-functions).

Functions have only one argument. Higher arity functions are represented by functions returning functions (i.e. currying). A curried function is often referred to as a higher arity function, but this is only a shorthand way of saying the function is curried.

Functions in Timeless may be multivalued, i.e. a function may map an object in its domain to more than one object in its image. An example of a multivalued function is: `{ s ++ _ -> s}`.

The domain and image sets of a function are unions of the domain and image sets of its constituate arrows. The domain and image sets of the empty set are the empty set.

`Fn` is the set of all functions.

### Function syntax

A _function literal_ is a set literal that satisfies the Timeless definition of _function_.

## Generalized functions

A _generalized function_ is a broadening of the Timeless definition of _function_ to include sets of functions, tags of functions, and other objects. In fact, in Timeless, every object can be treated as generalized function, with the concept defined by the [semantics of application](#application-semantics), and the definitions of [domain and image sets](#domain-and-image-sets).

Timeless _functions_ can also be called _proper functions_, to emphasize their distinction from _generalized functions_.

The set of all objects, `Any`, can be considered to be the set of generalized functions.

There is a [function](Standard-library#coerce-to-function) defined in the standard library that coerces any object, treated as a generalized function, into a function with the same domain and image sets.

### Domain and image sets

The _domain set_ of a generalized function, i.e. of any object, is defined as follows:

* The domain set of a set `S` is the union of the domain sets of the elements of `S`
* The domain set of an arrow is the singleton set of the left side of the arrow, unless the arrow is a [null arrow](#null-arrows), in which case the domain set is the empty set
* The domain set of a tag is the domain set of the tag value
* The domain set of anything else is the empty set

The _image set_ of a generalized function is defined similarly, except that the image set of an arrow, including a null arrow, is the singleton set of the right side of the arrow.

There are [predefined functions](Predefined-names#domain-and-image-sets) `Dm` and `Im` that yield the domain and image sets of any object.

## Arrow-valued and function-valued functions

_Arrow-valued functions_ are sets of arrows with arrows on their right sides. _Function-valued functions_ are sets of arrows with functions on their right sides. For example, `{a -> b -> c}` is an arrow-valued function, and `{a -> {b -> c}}` is a function-valued function.

### Curried functions

Functions that take multiple arguments are usually implemented with curried functions.

Curried functions can be implemented as either arrow-valued or function-valued functions, although most curried functions are arrow-valued, for the following reasons:
* Arrow-valued function literals are visually simpler
* [Abbreviated clauses](#abbreviated-clauses) are more useful in arrow-valued function literals
* Arrow-valued functions can be [restricted or expanded easily](Predefined-names#function-restriction-and-expansion).

### Partials of functions

Given a curried function `f` that takes `n` arguments, a _partial_ of `f` is `f` applied to fewer than `n` expressions.

A partial of an arrow-valued function is not a function, rather it's an arrow or, more typically, a multivalued arrow. It can be easily converted to a function by wrapping the partial with a set literal.

By contrast, a partial of a function-valued function is a function, rather than arrow values.

An example of a partial of an arrow-valued function is `f a`, where `f` is defined as `{x -> y -> h x y}`. `f a` has the values of `y -> h a y`, for every object `y`. `f a` can be converted to a function by surrounding it with a set literal: `{f a}`.

An example of a partial of a function-valued function is `g a`, where `g` is defined as `{x -> {y -> h x y}}`. In this case, `(g a) = {y -> h a y}` is already a function.

Even though the functions `f` and `g` in the above examples have unequal partials `f a` and `g a`, the effect of applying those partials to a value `b` is the same because of the semantics of [application](#application-semantics) of generalized functions. So, `f a b` has the same values as `g a b`.

### Operators as arrow-valued functions

All operators, including [predefined operators](Predefined-names#predefined-operators) and [user-defined](#declaring-operators) operators, must be defined as arrow-valued curried functions. Therefore, the [prefix function form](#using-operators-as-prefix-functions) of an operator, e.g. `(+)`, is an arrow-valued curried function.

### Sections as multivalued arrows

The right or left [section](#operator-sections) of an operator is an arrow or, more typically, a multivalued arrow.

The left section of an operator is identical to a partial of the prefix function form of the operator. E.g., `(a +) = (+) a`.

The right section of an operator is identical to a partial of the [`flip`](Standard-library#flip) of the prefix function form of the operator. E.g., `(+ a) = flip (+) a`.

In contrast, [sequence sections](#sequence-sections) are functions, not multivalued arrows. If more than one element is missing from a sequence section, the section is an arrow-valued function.

Example: `[,a,]` is equivalent to `{x -> y -> [x, a, y]}`.

## Sequences

A sequence is a function that maps each of the first `n` natural numbers (where `n` could be `infinity`) to one object in its image set.

Sequences can be applied in the same way as other functions.

`Seq` is the set of all sequences. `Seq` doesn't include tags of sequences.

### Sequence syntax

The literal syntax for sequences, other than ranges, is <code>[ &lt;<i>expr</i>&gt; <i>(</i>, &lt;<i>expr</i>&gt;<i>)</i>* ]</code> or `[]`.

If any of the element expressions in a sequence literal have no values in the current context, the sequence literal has no values.

There is no sequence comprehension syntax equivalent to Haskell's list comprehension, but set literals can be used to create sequences in a somewhat similar way. For example, `{i | 0 ≤ i < k -> foo i}` creates a sequence of length `k`.

### Range syntax

Ranges of integers and floats can be written as in Haskell.

Some examples:

- `[0..]` is the sequence of natural numbers
- `[a..b]` is the sequence of numbers from `a` to `b` incrementing by one
- `[2,4..11] = [2,4,6,8,10]`.

## Strings

Strings are tags, where the tag type is the symbol `'Str` and the tag value is a sequence of non-negative integers that are in the set of valid Unicode codepoints.

A string, considered as a generalized function, can be applied to natural numbers in its domain to yield its Unicode codepoints.

`Str` is the set of all strings. `Char` is the set of all valid Unicode codepoints. `Char ⊂ Int`.

### String syntax

A string can be written as a string literal delimited by double quotes, or as a tag literal whose tag type is the symbol `'Str` and tag value is an expression whose value is a sequence of numbers representing Unicode codepoints.

An example of the tagged literal form of a string is `'Str;[65, 66, 67]`.

Any Unicode characters, including whitespace, may be included in a string literal. Within the string literal, double quotes and backslashes are escaped with a preceding backslash.

There is no special syntax for whitespace characters in string literals.

There is no special Unicode escape sequence for string literals because Timeless source files are assumed to have UTF-8 encoding.

There is no literal syntax for individual characters that are not in strings, partly because they are just integers, and partly because there are simple alternatives to such literals and reserving a delimiter for this purpose would make it unavailable for use as an operator name. The character _A_ can be denoted as simply the number 65, or as `"A"0`, since `"A"` is a function with domain `{0}`. The set comprising the characters _A_, _B_, and _C_ can be denoted `{65, 66, 67}` or `Im "ABC"`.

# Application

Any object may be applied to any other object. An application may yield zero, one, or multiple values.

## Application syntax

Application is denoted by adjacency, with intervening [whitespace](#whitespace) if necessary or desired.

Application denoted by adjacency is left-associative. Parentheses around the application argument are allowed, but are only necessary for overriding left-associativity.

Application by adjacency has higher precedence than all operators.

## Application semantics

Any object, treated as a [generalized function](#generalized-functions), may be applied, as follows:

- A set `S` applied to `a` yields all the values of `x a` for every `x ∈ S`.
- An arrow `a -> b` applied to `a` yields `b`, applied to anything else yields no value.
- A null arrow `null -> b` applied to an expression with no values (in the current context) yields `b`, applied to anything else yields no value.
- A tag `t ; x` applied to `a` yields `x a`.
- Anything else, i.e. anything other than a set, arrow or tag, yields no values when applied.

When a generalized function is applied to an element in its domain set, it yields all the corresponding mapped elements in its image set. When a generalized function is applied to an object that is not in its domain set, the application has no values.

The definition of application semantics allows sets to include "anything else" objects (i.e. objects other than sets, arrows or tags), without forcing the application of such sets to be always no-valued. This enables `f a b` to always be equivalent to `{f a} b`, for any generalized function `f`, even when the value of `f a` is an "anything else" object.

Application semantics are defined recursively for sets of sets, for two main reasons:
* First, a curried function may have either arrows or functions as values, so making a function from a [partial](#partials-of-functions) of such a curried function by wrapping the partial with a set literal might result in either a set of arrows or a set of functions. For example, a curried function `{a -> b -> c}` could also be written `{a -> {b -> c}}`, so a set made from its partial could be either `{b -> c}` or `{{b -> c}}`. Either way, a set of the partial, considered as a generalized function, has the same values when applied.
* Second, it's often a programming convenience to apply several functions simultaneously to yield all the application values. For example, `{{"foo", "bar"} 0}` yields the set `{"f"0, "b"0}`.

## Application of and to multiple values

If either or both sides of an application is multivalued, the application has all the values of all the combinations of applications. So, `f x` has all the values of `f_prime x_prime`, for each `f_prime` a single value of `f`, and each `x_prime` a single value of `x`. A particular `f_prime x_prime` could have no values, if `x_prime` is not in the domain set of `f_prime`.

# Evaluation

Initially, there will be many syntactically and semantically valid expressions that the Timeless interpreter can't evaluate. In particular, many `⊂` and `⊃` operations, and applications of the [`Im` function](Predefined-names#domain-and-image-sets), will not be evaluable initially. Over time, the interpreter will be improved, and more valid expressions will be evaluable.

## Multiple values

Expressions have zero or more values.

Expressions propagate all their values to surrounding expressions. For example, if `x` has the two values `1` and `2`, then `x+1` has the two values `2` and `3`.

If `x∈Any` is asserted, then `x` has every object as a value.

If `x∈{}` is asserted, then `x` has no values.

### Order of multiple values

The values of an expression are theoretically unordered, but in practice, when multiple values are produced individually they are produced in a deterministic order. For example, the three values of `{s++_ -> s} "ab"` will always be produced in the order `""`, `"a"`, `"ab"`.

If an outer expression produces multiple values for each value of an inner expression, all the outer values for each inner value are produced before the outer values for the next inner value. E.g., if `x∈{"ab","cd"}`, then the values of `{s++_ -> s} x` will be produced in the order `""`, `"a"`, `"ab"`, `""`, `"c"`, `"cd"`. Note that `""` is produced twice, despite the values theoretically forming a set. In many cases it would be inefficient or prohibitively difficult to avoid producing duplicate values.

## Bindings

The top level of a program is considered to be a single expression, which is composed of nested guard expressions. The leftmost subexpression of the guard expressions is missing at compile time, but will be supplied at runtime.

A _binding context_ is either the top level context or a clause within a set literal, both of which consist of a single expression. When discussing a given binding context, i.e. the _current context_, the term _inner context_ means a clause of a set literal within the current context, and the term _outer context_ means a binding context surrounding the current context.

A _free name_ of the current context is a name that is [marked as free](#marking-a-name-as-free) in the current context rather than an outer or an inner context. A _bound name_ of the current context is a name that is marked as free in an outer context. A name that is marked as free in an outer context can be _overridden_, i.e. re-marked as free in the current context. It is a syntax error for a name to appear in the current context without being marked as free in either the current context or an outer context. 

[Predefined names](Predefined-names) are considered to be marked as free in some outer context and are thus bound names, but may be overridden.

The group of free names in a given context is bound to every combination of values (for each free name) such that the context's expression has one or more values. If there is no combination of values for the free names that makes the context's expression have a value, the expression has no values.

### Marking a name as free

There are several ways of marking a name as free. In a given context, it is recommended that for clarity a name be marked only once as free, but it is not an error to so mark a name multiple times. These are the various ways of marking a name as free:

* If left side of a guard expression is just a name, that name is automatically considered to be marked as free in the current context, regardless of whether it is bound in an outer context. For example, the `x` in `x | x∈Int` is considered to be marked as free. This automatic marking can be prevented by surrounding the name in parentheses, e.g., the `x` in `(x) | x∈Int` is not automatically marked as free.

* The name in an [embedded assertion](#embedded-assertions) is automatically considered to be marked as free. Examples: the `x` in `x∈Int | foo x = y` is considered to be marked as free, as is the `x` in `x∈Int -> foo x`. This automatic marking can be prevented by surrounding the name in parentheses, e.g., the `x` in `(x)∈Int | foo x = y` is not automatically marked as free.

* Any name can be explicitly marked as free by preceding the name with `::` or `□`. These markers are treated syntactically as if they are prefix operators, but they have no semantic meaning apart from indicating that the following name is free in the current context. For example, the `x` in `foo x | □ x∈Int` is marked as free, as are the `x` and the `y` in `[□ x, □ y] = z`.

* The operator `:=` has the same semantics as `=`, except that the left side must be a single name (otherwise a syntax error), and that name is then implicitly marked as free. Thus, `x := foo y` is equivalent to `□ x = foo y`.

* The operator `;=`, which [simplifies defining sets of tags](#sets-of-tags), is similar to `:=` in that it also requires that its left side be a single name, and that name is then implicitly marked as free.

## Set literal semantics

Each clause in a set literal is a separate binding context, so the free names in one clause can be considered different names from the free names in another clause.

A clause is an inner context from the perspective of its outer context, i.e. the binding context surrounding the set literal containing the clause.

A clause's expression has all the values from every combination of values (from `Any`) for its free names. All the values of the expression become elements of the set, along with all the values of the other clauses in the set literal. If a clause has no values for any combination of values of its free names, the clause contributes no elements to the set.

A particular combination of values, one value for each of the free names of a clause, could produce multiple values for the clause's expression.

## Evaluating set applications

Conceptually, applications of set literals, including function literals, can be evaluated by first finding all the elements of the function set, then applying each element of the function set individually, so that the values of the overall application are all the values of the individual applications. In practice, of course, this doesn't work.

Instead, each arrow-valued clause of a set literal is applied by first binding the free names of the _pattern_, i.e. the left side of the arrow operation, then evaluating the right side of the arrow operation with the free names from the pattern bound. There may still be free unbound names on the right side, which are bound to every combination of values that yields values for the right side. The resulting values of the right side, if any, are values of the overall set application, along with any values from similarly applying the other clauses of the set.

Often, set literals will be designed such that only one of several clauses will yield a value when applied.

The clauses of a set literal are conceptually unordered, and can be applied in any order. [Abbreviated clauses](#abbreviated-clauses) rely on the order of the clauses, but this is only a syntactic convenience, and doesn't affect the unordered semantics of function literals.

### Destructuring expressions

In practice, the interpreter won't always know how to bind the free names of some complicated expressions when evaluating an application.

Expressions in the following list are called _destructuring expressions_. The interpreter is guaranteed to successfully bind free names in destructuring expressions.

* free names, including `_`
* `:`, `++`, `->`, `;`, `+`, `-`, `*`, and `/` operations on destructuring expressions
* sequence literals of destructuring expressions
* function literals composed of arrow operations whose left sides are atomic literals and right sides are destructuring expressions
* function literals can include a clause that is just `_`
* unary `-` whose argument is a destructuring expression
* any expression that contains no free names

A `++` destructuring operation can have multiple values.

Operator sections and sequence sections are not destructuring expressions.

Over time, the interpreter may be extended to consider more expressions as destructuring expressions.

## Errors

Normally, an expression that evaluates to no values doesn't imply an error, but if the compiler or interpreter can prove that an expression has no values for any binding of its free names, the compiler or interpreter will generate an error. For example, if the left side of an application is provably never a function, an error is generated, since applying a non-function yields no values.

# Operators

Operators are curried [arrow-valued](#arrow-valued-and-function-valued-functions) functions with infix syntax. The predefined operators are [here](Predefined-names#predefined-operators). Additional operators are defined in the [standard library](Standard-library#operators).

Operations are evaluated as curried function applications.

Operations using any of the predefined operators have no values when either side of the operation is no-valued in the current context. There are operators defined in the standard library that do have values in some cases when one of their arguments is no-valued.

## Using operators as prefix functions

An operator can be surrounded by parentheses for use as a curried prefix function. Such a function, called the "prefix function" form of an operator, is a first-class object which can be applied, to which other functions can be applied, and to which names can be bound. E.g., `a / b` is equivalent to `(/) a b`.

An operator must be surrounded by parentheses to be considered a prefix function, even in situations where parentheses could normally be dropped, such as between commas. This is for clarity and consistency.

There is no mechanism similar to the Haskell `` `foo` `` for using a prefix function name as an operator, because any name can be declared to be an operator.

A name other than an operator may also be surrounded by parentheses, which are ignored.

## Operator sections

As in Haskell, partial application of operators is denoted by left and right sections. E.g., `(a /)` is a left section, and `(/ b)` is a right section, of the operator `/`. `(a /) b` and `(/ b) a` are equivalent to `a / b`.

An operator section must be immediately surrounded by parentheses, even in situations where parentheses could normally be dropped, such as between commas. This is for clarity and consistency, and to disambiguate some right sections from [embedded assertions](#embedded-assertions).

An operator section is an arrow, or more typically, a [multivalued arrow](#sections-as-multivalued-arrows).

There is an exception to the interpretation of <code>(&lt;<i>op</i>&gt; &lt;<i>expr</i>&gt;)</code> as a section: the prefix unary function `-` (numeric negation) can be distinguished from the binary operator `-`, if necessary, by surrounding both the prefix `-` and its argument with parentheses, e.g. `(-x)`. As in Haskell, this is an exception to the section interpretation, so that `(-x)` is not a right section of the operator `-`.

The associativity and precedence rules of operators apply to sections in the same way they do to operations. For example, since the guard operator is left-associative, `(a | b |)` is parsed as the right section `((a | b) |)`, but `(| a | b)` generates a parsing error.

## Declaring operators

Inspired by Haskell, a name can be declared to have operator (infix) syntax with a given associativity and precedence.

One or more names are declared to be non-associative operators with

<code>#op &lt;<i>precedence</i>&gt; <i>(</i> &lt;<i>name</i>&gt; <i>)</i>+ </code>

where <code> &lt;<i>precedence</i>&gt; </code> is an integer or float. The precedence must be greater than one, so as to be greater than the precedence of the [guard operator](Predefined-names#guard-operator).

Similarly, `#opl` and `#opr` declare left- and right-associative infix names.

`#op<|l|r>` must be the first token on a line. It is an error for a predefined name to appear in an `#op<|l|r>` declaration.

The names in the declaration may be separated with either spaces or tabs.

A name declared to be an operator must be surrounded by parentheses where it is defined. E.g. if `%` is declared to be an operator, `%` must be defined with an assertion `(%) = ...`.

It is an error to declare two operators to have equal precedence when they have different associativities.

# Sequence sections

Literal sequences that are missing one or more expressions, before or after commas, are functions called "sequence sections" that produce sequences when applied to values to fill the missing positions.

Sequence sections can't include a range indicator `..`.

Some examples:

- `[,] 3 4 = [,4] 3 = [3,] 4 = [3,4]`
- `[,,] 3 4 5 = [3,4,] 5 = [,4,5] 3 = [,4,] 3 5 = [3,4,5]`

# Convenience syntax

## Abbreviated clauses

As coding convenience, a clause in a set literal that starts with `|` or `->` is not a right section, but rather indicates that some expressions are missing from the left side of the clause and will be implicitly copied from the previous clause. Such a clause is called an _abbreviated clause_.

The part of the previous clause that is implicitly copied is: every expression starting from the left, up to the `|` or `->` that corresponds to the `|` or `->` in the abbreviated clause.

If the abbreviated clause starts with `->`, the corresponding `->` in the previous clause is determined by counting the same number of `->` operators from right to left in both the abbreviated clause and the previous clause. `->` operators that are within brackets `()[]{}` are not counted.

If the abbreviated clause starts with `|`, the corresponding `|` in the previous is determined by first counting the same number of `->` operators from right to left in both the abbreviated clause and the previous clause, and then continuing from that point to count, right to left, the same number of `|` operators in both clauses. `->` and `|` operators within brackets are not counted.

In the following examples, part of the first clause is implicitly copied and prepended to the second clause:

```
| f =
{n | n∈Int | n=0 -> 0,
           | n>0 -> 1}
```

```
| f =
{s∈Str -> t∈Str -> s ++ "." | t = "",
                -> s ++ t   | t ≠ ""}
```

For efficiency, the compiler may not actually copy part of the previous clause, but rather generate code that is shared by both the abbreviated clause and the previous clause.

## Comparison operators

_Comparison operators_ are non-associative operators that produce boolean values.

The predefined comparison operators are  `= ≠ < > ≤ ≥ ⊂ ⊃ ∈ ∉`, or their ASCII equivalents `= != < > <= >= << >> @ !@`.

User-defined operators declared with `#op 10` are also considered comparison operators, and must produce boolean values.

A _comparison operation_ is an operation with a comparison operator that is not an [embedded assertion](#embedded-assertions) or a [comparison chain](#comparison-chains).

### Embedded assertions

An operation using a comparison operator, in certain situations, is called an _embedded assertion_ and is evaluated as if it were a guard operation.

Such an operation is considered an embedded assertion, and is evaluated as a guard operation, in these situations:
* the operation is a clause of a set literal, or an element of a seq literal
* the operation is an argument of an arrow (`->`) operation or an arrow section
* the operation is the left argument of a guard (`|`) operation or a guard left section

An embedded assertion may not be immediately surrounded by parentheses.

The left side of an embedded assertion will often be the [wildcard](#wildcard) name `_`. The left side can also be omitted entirely, in which case `_` is assumed for the left side.

Prohibiting embedded assertions from being immediately surrounded by parentheses avoids ambiguity with [right sections](#operator-sections), and with comparison operations that are surrounded by parentheses.

An embedded assertion of the form `E1 <op> E2` is evaluated as if it were `(E1 | E1 <op> E2)`. If `E1` is `_` or missing, the embedded assertion is evaluated as if a new name for `E1` were generated.

Embedded assertions are just syntactic sugar, because an embedded assertion can always be written as its expansion instead.

Examples of comparison operations that are not embedded assertions:
* The equality operation in `a | a = b` is not an _embedded_ assertion. (But it is an assertion).
* In `(a ∈ S) | foo a`, `(a ∈ S)` is a boolean-valued expression, not an embedded assertion.
* In `(∈ S) | foo a`, `(∈ S)` is a right section, not an embedded assertion.

Examples:

<table>
  <tr>
    <th>expression</th>
    <th>is equivalent to</th>
  </tr>
  <tr>
    <td><code>{∈Int}</code></td>
    <td><code>{x | x∈Int}</code></td>
  </tr>
  <tr>
    <td><code>{_∈Int}</code></td>
    <td><code>{x | x∈Int}</code></td>
  </tr>
  <tr>
    <td><code>{n∈Int -> inc n}</code></td>
    <td><code>{n | n∈Int -> inc n}</code></td>
  </tr>
  <tr>
    <td><code>{n∈Int | n≥0}</code></td>
    <td><code>{n | n∈Int | n≥0}</code></td>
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
    <td><code>[a∈Str, b∈Str]</code></td>
    <td><code>[a | a∈Str, b | b∈Str]</code></td>
  </tr>
  <tr>
    <td><code>(∈Str |)</code></td>
    <td><code>(x | x∈Str |)</code></td>
  </tr>
</table>

### Comparison chains

Despite being non-associative, comparison operators can be chained, as a coding convenience. Such chains are treated by the compiler as equivalent to [conjunctions](Standard-library#boolean-operators). For example, `a ≤ b = c < d` is equivalent to `a ≤ b ∧ b = c ∧ c < d`.

Comparison chains are allowed wherever a comparison operation is allowed, except in situations where a comparison operation would be treated as an [embedded assertion](#embedded-assertions).

A comparison operation or comparison chain surrounded by parentheses is not part of a larger chain. For example, `(a < b) = c` is a comparison of the value of `a < b` with `c`, rather than a comparison chain.

Comparison chains can't omit their leftmost or rightmost expressions to form sections.
