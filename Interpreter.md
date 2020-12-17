Timeless source code is parsed and transformed into an S-expression-based language called TLS, which is closely related to Timeless. TLS code is executed by an interpreter.

The parser, transformer, and interpreter are all written in Clojure.

# TLS

TLS syntax is designed to be compatible with the Clojure `read` function, so that the syntax conforms to Clojure literal syntax for vectors, maps, keywords, numbers, and strings.

## Expressions

A TLS expression is one of:
- a literal number
- a literal string, or
- a Clojure vector of the form <code>[ &lt;<i>keyword</i>&gt; <i>[</i>&lt;<i>metadata</i>&gt;<i>]</i> &lt;<i>expr</i>&gt;* ]</code>.

<code>&lt;<i>keyword</i>&gt;</code> is one of: `:bind`, `:names`, `:name`, `:values`, `:set`, `:seq`, `:missing`, `:range`, `:apply`, `:flip`, `:guard`, `:arrow`, `:tag`, `:num`, `:str`, `:neg` and `:and`.

<code>&lt;<i>metadata</i>&gt;</code> is an optional Clojure map of the form <code>{:l &lt;<i>line number</i>&gt; :c &lt;<i>column number</i>&gt; }</code>, containing the line and column numbers of the place in the original source file corresponding to the TLS expression, for use in debugging and runtime error reporting.

In the descriptions of TLS expressions below, the optional metadata argument is omitted for brevity.

## Predefined names

All the predefined names in Timeless have equivalent values in TLS, including such names as `true`, `false`, `null`, `infinity`, etc.

## Timeless operations

TLS makes no distinction between Timeless operators and prefix functions. A predefined or user-defined operator in Timeless is a name in TLS whose value is a curried function.

## Binding context

A `:bind` expression has the form <code>[:bind [:names &lt;<i>name</i>&gt;+] &lt;<i>expr</i>&gt;]</code>, where each <code>&lt;<i>name</i>&gt;</code> has the syntax of a literal Clojure string. A `:bind` expression has all the values of its `expr` argument, given that the names listed in the `:names` expression are bound to every combination of values that gives the `expr` argument a value.

Any name that appears in a TLS expression that is not listed in a surrounding `:bind` expression is assumed to be a top-level name. The top-level names have all the combinations of values that make every top-level assertion true.

Unlike Timeless, names in TLS can shadow names from an outer context.

## Name

A `:name` expression has the form <code>[:name &lt;<i>name</i>&gt;]</code>, where <code>&lt;<i>name</i>&gt;</code> has the syntax of a literal Clojure string. If the name is bound in an outer context, it evaluates to the value(s) to which it is bound. Otherwise, it will be bound to all the values that make its surrounding `:bind` expression true, or that make all the top-level assertions true if there's no surrounding `:bind` expression.

## Values

A `:values` expression has the form <code>[:values &lt;<i>expr</i>&gt; &lt;<i>expr</i>&gt;+]</code>. It evaluates to all the values of all its argument expressions combined.

## Set

A `:set` expression has the form <code>[:set &lt;<i>expr</i>&gt;*]</code>. It evaluates to a set with all the values of all its argument expressions combined. It is equivalent to <code>[:set [:values &lt;<i>expr</i>&gt;*]]</code>.

## Sequence

A `:seq` expression has the form <code>[:seq &lt;<i>expr</i>&gt;*]</code>. It evaluates to a sequence whose elements have the values of the argument expressions.

If any argument expression has the form <code>[:missing]</code>, the `:seq` expression is a [sequence section](Language-description#sequence-sections).

If the second or third argument expression has the form <code>[:range]</code>, the `:seq` expression is a [range](Language-description#range-syntax).

## Application

An `:apply` expression has the form <code>[:apply &lt;<i>expr</i>&gt; &lt;<i>expr</i>&gt;+]</code>. It evaluates to the value(s) of applying the value(s) of the first expression to the value(s) of the second, then those value(s) to the value(s) of the third expression, etc.

## Sections

A [left section](Language-description#sections-as-multivalued-arrows) in Timeless is just an application in TLS of the operator name to the left-hand expression. So, `[:apply [:name "+"] [:num 1]]` is the TLS equivalent to the Timeless expression `(1 +)`.

A right section in Timeless is written in TLS in the form <code>[:apply [:flip [:name &lt;<i>operator name</i>&gt;]] &lt;<i>right-expr</i>&gt;]</code>. A `:flip` expression is equivalent to the `flip` function defined in the [standard library](Standard-library#flip).

## Guards

A `:guard` expression has the form <code>[:guard &lt;<i>expr</i>&gt; &lt;<i>assertion</i>&gt;]</code>. It evaluates to the value(s) of &lt;<i>expr</i>&gt; for all bindings of its names such that <code>&lt;<i>assertion</i>&gt;</code> evaluates to `true`, otherwise the `:guard` expression has no value.

Nested Timeless guard operations become a single guard expression in TLS, with an &lt;<i>assertion</i>&gt; that is an `:and` expression combining all the nested assertions.

## Arrows and tags

An `:arrow` or `:tag` expression has the form <code>[<i>(</i>:arrow<i>|</i>:tag<i>)</i> &lt;<i>left-expr</i>&gt; &lt;<i>right-expr</i>&gt;]</code>. It evaluates to the [arrow](Language-description#arrows) or [tag](Language-description#tags) with the given left- and right-hand values.

The left-hand expression of an `:arrow` expression can be `[:name "null"]`, in which case the values are [null arrows](Language-description#null-arrows).

## Number and string literals

A `:num` or `:str` expression has the form <code>[<i>(</i>:num<i>|</i>:str<i>)</i> &lt;<i>value</i>&gt;]</code>, where the argument has the syntax of a literal Clojure number or string. It evaluates to the number or string.

## Negation

A `:neg` expression has the form <code>[:neg &lt;<i>expr</i>&gt;]</code>. It evaluates to the numeric negation of the value of its argument.

## Conjunction

An `:and` expression has the form <code>[:and &lt;<i>expr</i>&gt; &lt;<i>expr</i>&gt;+]</code>. It is equivalent to one, or several nested, `&&` operations as defined in the [standard library](Standard-library#boolean-operators).

`:and` is part of the TLS language, despite being in the standard library, in order to simplify guard expressions, and to allow [comparison chains](#comparison-chains) to be transformed into conjunctions of comparison expressions.
