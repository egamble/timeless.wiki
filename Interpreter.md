Timeless source code is parsed and transformed into an S-expression-based language called TLS, which is closely related to Timeless. TLS code is then executed by an interpreter. The parser, transformer, and interpreter are all written in Clojure.

# TLS

TLS syntax is designed to be compatible with the Clojure `read` function, so that the syntax conforms to Clojure literal syntax for vectors, maps, keywords, numbers, and strings.

## Expressions

A TLS expression is one of:
- a literal number
- a literal string, or
- a Clojure vector of the form <code>[ &lt;<i>keyword</i>&gt; <i>[</i>&lt;<i>metadata</i>&gt;<i>]</i> &lt;<i>expr</i>&gt;* ]</code>.

<code>&lt;<i>keyword</i>&gt;</code> is one of: `:bind`, `:names`, `:name`, `:values`, `:set`, `:seq`, `:missing`, `:apply`, `:flip`, `:guard`, `:arrow`, `:tag`, `:num`, `:str`, `:neg` and `:and`.

<code>&lt;<i>metadata</i>&gt;</code> is an optional Clojure map of the form <code>{:l &lt;<i>line number</i>&gt; :c &lt;<i>column number</i>&gt; }</code>, containing line and column numbers of the place in the original source file corresponding to the TLS expression, for use in debugging and runtime error reporting.

In the descriptions of TLS expressions below, the optional metadata argument is omitted for brevity.

## Predefined names

All the predefined names in Timeless have equivalent values in TLS, including such names as `true`, `false`, `null`, `infinity`, etc.

## Timeless operations

TLS makes no distinction between Timeless prefix functions and infix operations. A predefined or user-defined operator in Timeless is a name in TLS whose value is a curried function.

## Binding context

A `:bind` expression has the form <code>[ :bind [ :names &lt;<i>name</i>&gt;+ ] &lt;<i>expr</i>&gt; ]</code>, where each <code>&lt;<i>name</i>&gt;</code> has the syntax of a literal Clojure string. A `:bind` expression has all the values of its `expr` argument, given that the names listed in the `:names` expression are bound to every combination of values that gives the `expr` argument a value.

Any name that appears in a TLS expression that is not listed in a surrounding `:bind` expression is assumed to be a top-level name. The top-level names have all the combinations of values that make every top-level assertion true.

Unlike Timeless, names can shadow names from an outer context.

## Name

A `:name` expression has the form <code>[ :name &lt;<i>name</i>&gt; ]</code>, where <code>&lt;<i>name</i>&gt;</code> has the syntax of a literal Clojure string. If the name is bound in an outer context, it evaluates to its value(s). Otherwise, it will be bound to all the values that make its surrounding `:bind` expression true, or that make all the top-level assertions true if there's no surrounding `:bind` expression.

## Values

A `:values` expression has the form <code>[ :values &lt;<i>expr</i>&gt; &lt;<i>expr</i>&gt;+ ]</code>. It evaluates to all the values of all its argument expressions combined.

## Set

A `:set` expression has the form <code>[ :set &lt;<i>expr</i>&gt;* ]</code>. It evaluates to a set with all the values of all its argument expressions combined. It is equivalent to <code>[ :set [ :values &lt;<i>expr</i>&gt;* ] ]</code>.

## Sequence

A `:seq` expression has the form <code>[ :seq &lt;<i>expr</i>&gt;* ]</code>. It evaluates to a sequence whose elements have the values of the argument expressions.

If any argument expression has the form <code>[ :missing ]</code>, the `:seq` expression is a [sequence section](Language-description#sequence-sections).

## Application

An `:apply` expression has the form <code>[ :apply &lt;<i>expr</i>&gt; &lt;<i>expr</i>&gt;+ ]</code>. It evaluates to the value(s) of applying the value(s) of the first expression to the value(s) of the second, then those value(s) to the value(s) of the third expression, etc.

## Sections

A [left section](Language-description#sections-as-multivalued-arrows) in Timeless is just an application in TLS of the operator name to the left-hand expression. So, `[:apply [:name "+"] [:num 1]]` is the TLS equivalent to the Timeless expression `(1 +)`.

A right section in Timeless is written in TLS in the form <code>[ :apply [ :flip [ :name &lt;<i>operator name</i>&gt; ] ] &lt;<i>right-expr</i>&gt; ]</code>. A `:flip` expression is equivalent to the `flip` function defined in the [standard library](Standard-library#flip).

## Guards

A `:guard` expression has the form <code>[ :guard &lt;<i>expr</i>&gt; &lt;<i>assertion</i>&gt; ]</code>. It evaluates to the value(s) of &lt;<i>expr</i>&gt; as long as &lt;<i>guard</i>&gt; evaluates to `true`, otherwise the `:guard` expression has no value.

Nested Timeless guard operations become a single guard expression in TLS, with an &lt;<i>assertion</i>&gt; that is an `:and` expression combining all the nested assertions.

## Arrows and tags

An `:arrow` or `:tag` expression has the form <code>[ <i>(</i>:arrow<i>|</i>:tag<i>)</i> &lt;<i>left-expr</i>&gt; &lt;<i>right-expr</i>&gt; ]</code. It evaluate to the [arrow](Language-description#arrows) or [tag](Language-description#tags) with the given left- and right-hand values.

The left-hand expression of an `:arrow` expression can be `[:name "null"]`, in which case the values are [null arrows](Language-description#null-arrows).

## Number and string literals

A `:num` or `:str` expression has the form <code>[ <i>(</i>:num<i>|</i>:str<i>)</i> &lt;<i>value</i>&gt; ]</code>, where the argument has the syntax of a literal Clojure number or string. It evaluates to the number or string.

## Negation

A `:neg` expression has the form <code>[ :neg &lt;<i>expr</i>&gt; ]</code>. It evaluates to the numeric negation of the value of its argument.

## Conjunction

An `:and` expression has the form <code>[ :and &lt;<i>expr</i>&gt; &lt;<i>expr</i>&gt;+ ]</code>. It is equivalent to one, or several nested, `&&` operations as defined in the [standard library](Standard-library#boolean-operators).

It is part of the TLS language, despite being in the standard library, in order to simplify guard expressions, and to allow [comparison chains](#comparison-chains) to be transformed into conjunctions of comparison expressions.











## Multiple values

Multiple values are returned in a `(:values ...)` lazy Clojure seq. The interpreter is careful to not reduce or count the list.

A function application can produce zero or more values for each of multiple argument values, in which case `mapcat` is used to join all the values together, which keeps the final `:values` structure lazy. After concatenation, the evaluator can check whether there are zero or one values (without counting, so laziness is preserved) and return _fail_ or the single value if so.

## Context maps

The interpreter keeps the current bindings in a context map, which is a Clojure hashmap from names (symbols or keywords) to Clojure atoms containing TLS values.

All expressions returned by the evaluator, except atomic literals, have a metatag `:context` whose value is a context map. The evaluator will tag the result expression with the current context map if the expression is not already tagged. This is so any non-predefined names in the expression will have their original values, even when the expression is used outside the original binding context.

The values in the atoms of a context map also have `:context` tags, unless they are atomic literals. Context maps wrap TLS values in atoms so the values can be tagged with the current context map after it has been created.

## Lazy evaluation

Evaluating a `:cons`, `++`, `:seq`, `:map`, `:set`, `:fn`, `:alt`, or `:values` expression simply returns the expression unevaluated.

All other expressions are fully evaluated.

Unevaluated expressions are evaluated as much as necessary when matched to patterns.

The value of the top-level expression is a TLS string that can be represented by a literal string or a `:seq`, `:cons`, or `++` expression. The top-level value is sent to stdout character by character, by expanding the sequence non-recursively (or using TCO) and without holding on to the head of the sequence. This allows arbitrarily long output strings.

If the top-level expression is multivalued, the first value is used.

## Errors

In most cases a failure in TLS evaluation produces a _fail_ message (represented internally by `nil`) rather than throwing an error, because the failure represents a domain mismatch that could be semantically meaningful. There are some situations, however, where an error is thrown, e.g.:

1. There is an attempt to evaluate an unbound name.
2. The interpreter doesn't yet know how to evaluate an expression.
