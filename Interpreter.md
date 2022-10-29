Timeless source code is parsed and transformed into an S-expression-based language called TLS, which is closely related to Timeless. TLS code is executed by an interpreter.

The parser, transformer, and interpreter are all written in Clojure.

# TLS

TLS syntax is designed to be compatible with the Clojure `read` function, so that the syntax conforms to Clojure literal syntax for vectors, maps, keywords, numbers, and strings.

## Expressions

A TLS expression is one of:
- a literal number or string, or
- a Clojure symbol, or
- a Clojure list, representing application, or
- a Clojure vector of the form <code>[ &lt;<i>keyword</i>&gt; <i>[</i>&lt;<i>metadata</i>&gt;<i>]</i> &lt;<i>expr</i>&gt;* ]</code>.

<code>&lt;<i>keyword</i>&gt;</code> is one of: `:include`, `:bind-top`, `:bind`, `:name`, `:vals`, `:vals*`, `:in`, `:set`, `:set*`, `:seq`, `:seq*`, `:missing`, `:range`, `:apply`, `:num`, `:str`, `:neg`, `:and`, `:union`, `:inter`, `:setof`, `:seqof`. `:quote` and `:unquote`.

<code>&lt;<i>metadata</i>&gt;</code> is an optional Clojure map of the form <code>{:l &lt;<i>line number</i>&gt; :c &lt;<i>column number</i>&gt; }</code>, containing the line and column numbers of the place in the original source file corresponding to the TLS expression, for use in debugging and runtime error reporting.

In the descriptions of TLS expressions below, the optional metadata argument is omitted for brevity.

### TLS files

A TLS file consists of `:include` expressions, `:bind-top` expressions, and boolean-valued expressions called _top-level assertions_.

### Included files

TLS files can be included, i.e. imported, with an <code>[:include &lt;<i>filepath</i>&gt;]</code> expression. An `:include` expression must be at the top level of a TLS file. Included files can include other files. The filepath should omit a file extension.

### Predefined names

All the [predefined names](Predefined-names) in Timeless have equivalent values in TLS, including all the predefined operator names, and including such names as `true`, `false`, `null`, `infinity`, `flip`, etc.

### Timeless operations

TLS makes no distinction between Timeless operators and prefix functions. A predefined or user-defined operator in Timeless is a name in TLS whose value is a curried function.

### Binding context

A `:bind-top` expression has the form <code>[:bind-top &lt;<i>name</i>&gt;+]</code>, where each <code>&lt;<i>name</i>&gt;</code> has the syntax of a literal Clojure string. A TLS file may contain multiple `:bind-top` expressions. The collection of names in all the `:bind-top` expressions, including those in included files, constitute the top-level binding context. The top-level names have all the combinations of values that make every top-level assertion true.

A `:bind` expression has the form <code>[:bind [&lt;<i>name</i>&gt;+] &lt;<i>expr</i>&gt;]</code>, where each <code>&lt;<i>name</i>&gt;</code> has the syntax of a literal Clojure string. A `:bind` expression has all the values of its `expr` argument, given that the names listed after the `:bind` keyword are bound to every combination of values that gives the `expr` argument a value.

Every name that appears in a TLS expression must either be listed in a surrounding `:bind` expression, or in a `:bind-top` expression in the current file or an included file, or be predefined.

Unlike Timeless, TLS names can shadow names from an outer context. Predefined names may not be shadowed.

### Name

Timeless names, including operator names, can be written in TLS as Clojure symbols, or in vector form as <code>[:name &lt;<i>name</i>&gt;]</code>, where <code>&lt;<i>name</i>&gt;</code> has the syntax of a literal Clojure string.

The vector form is used when metadata is attached, or when the name begins with a colon (`:`).

If a TLS name, in either symbol or vector form, is bound in an outer context, it evaluates to the value(s) to which it is bound. Otherwise, it will be bound to all the values that make its surrounding `:bind` expression true, or that make all the top-level assertions true if there's no surrounding `:bind` expression.

### Multiple values

A `:vals` expression has the form <code>[:vals &lt;<i>expr</i>&gt;* ]</code>. It evaluates to all the values of all its argument expressions combined.

"No value" is represented as `[:vals]`.

### Multiple values from a set

An `:in` expression has the form <code>[:in &lt;<i>expr</i>&gt;]</code>. It evaluates to all the values in the set which is the value of its argument expression. It has no value if its argument expression does not evaluate to a set, or if the set is empty.

<code>[:in [:set &lt;<i>expr</i>&gt;* ]]</code> is equivalent to  <code>[:vals &lt;<i>expr</i>&gt;* ]</code>.

### Set

A `:set` expression has the form <code>[:set &lt;<i>expr</i>&gt;* ]</code>. It evaluates to a set with all the values of all its argument expressions combined. It is equivalent to <code>[:set [:vals &lt;<i>expr</i>&gt;* ]]</code>.

### Sequence

A `:seq` expression has the form <code>[:seq &lt;<i>expr</i>&gt;* ]</code>. It evaluates to a sequence whose elements have the values of the argument expressions.

If any argument expression is <code>[:missing]</code>, the `:seq` expression is a [sequence section](Language-description#sequence-sections).

If the second or third argument expression is <code>[:range]</code>, the `:seq` expression is a [range](Language-description#range-syntax).

### Application

Application in Timeless can be written in two forms in TLS: in vector form as <code>[:apply &lt;<i>expr</i>&gt; &lt;<i>expr</i>&gt;+ ]</code> or in list form as <code>( &lt;<i>expr</i>&gt; &lt;<i>expr</i>&gt;+ )</code>.

Both forms evaluate to the value(s) of applying the value(s) of the first expression to the value(s) of the second, then those value(s) to the value(s) of the third expression, etc.
 
The vector form is used when metadata is attached.

### Sections

A [left section](Language-description#sections-as-multivalued-arrows) in Timeless is just an application in TLS of the operator name to the left-hand expression. So, `[:apply [:name "+"] [:num 1] ]` is the TLS equivalent to the Timeless expression `(1 +)`.

A right section in Timeless can be written in TLS in the form <code>[:apply [:name "flip"] [:name &lt;<i>operator name</i>&gt;] &lt;<i>right-expr</i>&gt; ]</code>.

### Number and string literals

Timeless literal numbers or strings can be written in TLS as Clojure literal numbers or strings, or can be written in vector form as <code>[:num<i>|</i>:str &lt;<i>value</i>&gt;]</code>, where the argument has the syntax of a literal Clojure number or string.

The vector form is used when metadata is attached.

### Negation

The expression `[:neg]` represents the unary numeric negation function.

### Conjunction

An `:and` expression has the form <code>[:and &lt;<i>expr</i>&gt;+ ]</code>. It is equivalent to one, or several nested, `&&` operations as defined in the [standard library](Standard-library#boolean-operators).

`:and` is part of the TLS language, despite being in the standard library, in order to simplify guard expressions, and to allow [comparison chains](Language-description#comparison-chains) to be transformed into conjunctions of comparison expressions.

### Union and intersection

A union or intersection expression has the form <code>[:union<i>|</i>:inter &lt;<i>expr</i>&gt;+ ]</code>. It is equivalent to one, or several nested, `<>` or `><` operations as described [here](Predefined-names#union-and-intersection-operators).

### Set of and seq of

`:setof` and `:seqof` expressions have the form <code>[:setof<i>|</i>:seqof &lt;<i>expr</i>&gt;]</code>. They are equivalent to the functions `SetOf` and `SeqOf` defined in the [standard library](Standard-library#sets-and-set-producing-functions).

`:setof` and `:seqof` are part of the TLS language, despite being in the standard library, so the interpreter can use them to keep track of the types of objects.

### Quoting

[Quoting and unquoting](Language-description#quoting-expressions) have the form <code>[:quote<i>|</i>:unquote &lt;<i>value</i>&gt;]</code>.

### Expressions containing Clojure collections

`:vals*`, `:set*` and `:seq*` expressions are used internally in the interpreter. Rather than having a variable number of argument expressions, they have a single argument that is a Clojure collection containing the element expressions. The Clojure collection can be a lazy sequence for `:vals*`, `:set*` and `:seq*`, or a Clojure set or map for `:vals*` and `:set*`. A Clojure map represents a set of arrows.

## REPL

When TL or TLS expressions are evaluated and printed in a REPL, the values are printed by default without metadata and in their simpler TLS forms:

* An application is printed as a Clojure list, i.e. <code>( &lt;<i>expr</i>&gt; &lt;<i>expr</i>&gt;+ )</code>.
* A name that doesn't begin with a colon is printed as a Clojure symbol.
* A literal number or string is printed as a Clojure literal number or string.
* All other expressions are printed in the vector forms described above.
