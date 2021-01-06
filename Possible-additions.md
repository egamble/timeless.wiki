## Tuples

Tuples are an alternative to sequences for containing multiple objects in a given order. Tuples may have any finite arity greater than or equal to two. There are no singleton or empty tuples.

Tuples of sets are considered Cartesian products of sets, which enables assertions such as `(n,s) ∈ (Int,Str)`.

The set `Set` includes tuples of sets, which are equal to products of sets, i.e. sets of tuples. E.g., `({1,2}, {3,4}) = {(1,3), (1,4), (2,3), (2,4)}`.

There is no predefined set of all tuples, as there are no functions that operate on tuples of all arities.

Tuple sections have similar syntax and semantics to sequence sections.

### Tuple syntax

The literal syntax for tuples is <code>( &lt;<i>expr</i>&gt; <i>(</i>, &lt;<i>expr</i>&gt;<i>)</i>&#x207a; )</code>. There are no singleton or empty tuples, thus <code>( &lt;<i>expr</i>&gt; )</code> is not a tuple and `()` is not legal syntax.

If any of the element expressions in a tuple literal have no values in the current context, the tuple literal has no values.

### Tuple sections

Literal tuples that are missing one or more expressions, before or after commas, are functions called "tuple sections" that produce tuples when applied to values to fill the missing positions.

### Why tuples are not in the language

Sequences already provide the functionality of tuples, except for products of sets.

Also, overloading parentheses for both grouping and tuples can be visually confusing.

If sequences used in place of tuples need to be distinguished from sequences used for other purposes, they can be made unique by wrapping them with a tag object.
