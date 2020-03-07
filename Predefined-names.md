# Table of contents

* [Table of contents](#table-of-contents)
* [Predefined names](#predefined-names)
  * [Predefined sets](#predefined-sets)
  * [Predefined operators](#predefined-operators)
    * [Guard operator](#guard-operator)
    * [Cons operator](#cons-operator)
    * [Concatenation operator](#concatenation-operator)
    * [Union and intersection operators](#union-and-intersection-operators)
      * [Function restriction](#function-restriction)
    * [Arrow operator](#arrow-operator)
    * [Tag operator](#tag-operator)
    * [Boolean operators](#boolean-operators)
    * [Comparison operators](#comparison-operators)
      * [Equality operator](#equality-operator)
      * [Set comparison](#set-comparison)
  * [Predefined prefix functions](#predefined-prefix-functions)
    * [Numeric negation](#numeric-negation)
    * [Domain and image](#domain-and-image)
    * [Cardinality](#cardinality)
* [Precedence and associativity table](#precedence-and-associativity-table)
* [ASCII and non-ASCII equivalents](#ascii-and-non-ascii-equivalents)

# Predefined names

Predefined names are built in to the Timeless language, i.e. they are not themselves written in Timeless. Some names are predefined for efficiency and some because they can't be defined as Timeless code.

Some predefined functions and operators in Timeless have both [ASCII and non-ASCII names](#ascii-and-non-ascii-equivalents).

Some useful definitions that are not built in to the language are in the [standard library](Standard-library).

## Predefined sets

The predefined set names are: `Any`, `Num`, `Int`, `Sym`, `Tag`, `Arr`, `Set`, `Fn`, `Seq` and `Str`.

There is no predefined set of all tuples, as there are no functions that operate on tuples of all arities. However, [tuples of sets](#tuples) are in `Set`.

## Predefined operators

The predefined operators (infix functions), are: `* / + - : ++ ∩ ∪ = ≠ < > ≤ >= ∈ ∉ ⊂ ⊃ ∧ ∨ | → ⟶ ;`.
The predefined operators can also be written as: `* / + - : ++ <> >< = != < > <= >= @ !@ << >> && || | -> --> ;`.

### Guard operator

`x | P` is `x` if `P` is true, otherwise has no values. `|` is left-associative.

The right-hand expression in a guard operation is called an _assertion_.

`|` is predefined, but could be defined as:

```
#opl 0 |
(|) = {x -> true -> x}
```

### Cons operator

`:` is cons for sequences and strings. `:` is right-associative, so `[a,b,c]` is equivalent to `a:b:c:[]`.

Only integers that represent valid Unicode codepoints can be cons'ed onto a string.

### Concatenation operator

`++` is concat for sequences and strings. `++` is right-associative.

A non-string sequence can be concat'ed with a string, producing a string, as long as the non-string sequence contains numbers representing valid Unicode codepoints.

### Union and intersection operators

`∪` and `∩` are _union_ and _intersection_. They can also be written as `><` and `<>`.

`∪` and `∩` are associative.

The arguments of `∪` and `∩` must be sets.

#### Function restriction

`∩` can be used to restrict the domain and image of a function. For example, `{n∈Int->foo n}` is equivalent to `{∈Int->∈Any} ∩ {n->foo n}`.

`∩` can also be used to restrict the domains and image of a curried function. For example, `{n ∈Int -> p ∈Bool -> (foo n p) ∈Int}` is equivalent to `{∈Int->∈Bool->∈Int} ∩ {n -> p -> foo n p}`.

### Arrow operator

The value of `a -> b` is the arrow object from `a` to `b`.

`->` is right-associative. The arrow operator can also be written as `-->`.

### Tag operator

The value of `a ; b` is the tag object with symbol `a` and value `b`.

`;` is right-associative.

### Boolean operators

`∧` (conjunction) and `∨` (disjunction) operations apply only to booleans, otherwise have no values. `∧` and `∨` are associative.

`∧` and `∨` can also be written as `&&` and `||`.

### Comparison operators

Note that the predefined comparison operators `= ≠ < > ≤ ≥ ⊂ ⊃ ∈ ∉` are formally non-associative, but [can be chained](Language-description#comparison-chains) nonetheless.

#### Equality operator

An equality operation `a = b` is `true` if `a` and `b` are:

- sets and all their elements are equal,
- arrows or tags, and both their left and right sides are equal
- tuples and all corresponding elements are equal
- equal booleans, numbers or symbols

Functions with identical domains and images and mappings are not necessarily equal, unless they've been flattened and so they contain only arrows, and the arrows are untagged.

`a ≠ b` has the opposite truth value to `a = b`.

#### Set comparison

`∈`, `∉`, `⊂` and `⊃` are _member of_, _not member of_, _subset of_ and _superset of_. They can also be written as `@`, `!@`, `<<` and `>>`.

The right side of `∈` and `∉`, and each side of `⊂` and `⊃`, must be a set. Tuples of sets are considered Cartesian products of sets, which enables assertions such as `(n,s) ∈ (Int,Str)`.

Evaluation of `⊂` and `⊃` operations is handled differently for different kinds of sets, e.g. predefined sets, set literals, etc.

## Predefined prefix functions

### Numeric negation

There is a prefix unary function `-` (numeric negation) which can be distinguished from the binary operator `-`, if necessary, by surrounding both the prefix `-` and its argument with parens, e.g. `(-x)`. As in Haskell, this is an exception to the section syntax, so that `(-x)` is not a right section of the operator `-`.

### Domain and image

`Dm` returns the domain set of a function or arrow. `Im` returns the image set of a function or arrow, meaning the image of the domain through the function/arrow. `Dm`/`Im` of a function `f` is the union of the `Dm`/`Im` of the elements of the set `f`.

Some well-formed expressions involving `Dm` and `Im` won't be understandable to the compiler.

`Dm`/`Im` can be applied to functions, tagged functions, arrows, and tagged arrows.

`Dm` or `Im` applied to an arrow is a singleton set of the left or right side of the arrow.

`Dm` and `Im` can be applied to sequences, including strings. The image of a sequence is exactly the elements of the sequence.

`Dm` and `Im` applied to anything other than a function (or tagged function) or arrow (or tagged arrow) yields no values.

Examples:

`Im "abc" = {65,66,67}`

`Im {"abc", "def"} = Im "abcdef"`

`Dm (1->2) = {1}`

### Cardinality

`size` applied to a set gives the cardinality of the set as an integer. `size` of a set with infinite cardinality is `infinity`. The compiler will not always be able to determine cardinality.

`size` applied to a tag yields `size` applied to the right-hand value of the tag.

## Precedence and associativity table

These are the precedence levels and associativity of the predefined operators and some operators in the [standard library](Standard-library#operators):

<table>
  <tr>
    <th>operators</th>
    <th>precedence level</th>
    <th>associativity</th>
  </tr>
  <tr>
    <td><code><i>application</i></code></td>
    <td>infinity</td>
    <td>left</td>
  </tr>
  <tr>
    <td><code>.</code></td>
    <td>12</td>
    <td>right</td>
  </tr>
  <tr>
    <td><code>*</code></td>
    <td>11</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>/</code></td>
    <td>11</td>
    <td>left</td>
  </tr>
  <tr>
    <td><code>+</code></td>
    <td>10</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>-</code></td>
    <td>10</td>
    <td>left</td>
  </tr>
  <tr>
    <td><code>;</code></td>
    <td>10</td>
    <td>right</td>
  </tr>
  <tr>
    <td><code>:</code></td>
    <td>9</td>
    <td>right</td>
  </tr>
  <tr>
    <td><code>++</code></td>
    <td>9</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>\</code></td>
    <td>8</td>
    <td>left</td>
  </tr>
  <tr>
    <td><code>∩</code></td>
    <td>8</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>∪</code></td>
    <td>7</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>=></code></td>
    <td>6</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>= ≠ &lt; &gt; ≤ ≥ ∈ ∉ ⊂ ⊃</code></td>
    <td>5</td>
    <td>non</td>
  </tr>
  <tr>
    <td><code>∧</code></td>
    <td>4</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>∨</code></td>
    <td>3</td>
    <td>assoc</td>
  </tr>
  <tr>
    <td><code>-></code></td>
    <td>2</td>
    <td>right</td>
  </tr>
  <tr>
    <td><code>$</code></td>
    <td>1</td>
    <td>right</td>
  </tr>
  <tr>
    <td><code>|</code></td>
    <td>0</td>
    <td>left</td>
  </tr>
</table>

# ASCII and non-ASCII equivalents

Several ASCII names in Timeless, either predefined or defined in the standard library, have predefined non-ASCII equivalents. The table below lists these equivalent names.

Glyphs for the arrows and inequalities can also be produced from their ASCII equivalents using a font with ligatures, such as Fira Code. The Fira Code ligatures for the arrows seem to look better than their non-ASCII equivalents.

<table>
  <tr>
    <th>ASCII name</th>
    <th>Non-ASCII name</th>
    <th>Codepoint</th>
  </tr>
  <tr>
    <td><code>.</code></td>
    <td><code>∘</code></td>
    <td>U+2218</td>
  </tr>
  <tr>
    <td><code>&lt;&gt;</code></td>
    <td><code>∩</code></td>
    <td>U+2229</td>
  </tr>
  <tr>
    <td><code>&gt;&lt;</code></td>
    <td><code>∪</code></td>
    <td>U+222A</td>
  </tr>
  <tr>
    <td><code>&amp;&amp;</code></td>
    <td><code>∧</code></td>
    <td>U+2227</td>
  </tr>
  <tr>
    <td><code>||</code></td>
    <td><code>∨</code></td>
    <td>U+2228</td>
  </tr>
  <tr>
    <td><code>!</code></td>
    <td><code>¬</code></td>
    <td>U+00AC</td>
  </tr>
  <tr>
    <td><code>!=</code></td>
    <td><code>≠</code></td>
    <td>U+2260</td>
  </tr>
  <tr>
    <td><code>&lt;=</code></td>
    <td><code>≤</code></td>
    <td>U+2264</td>
  </tr>
  <tr>
    <td><code>&gt;=</code></td>
    <td><code>≥</code></td>
    <td>U+2265</td>
  </tr>
  <tr>
    <td><code>@</code></td>
    <td><code>∈</code></td>
    <td>U+2208</td>
  </tr>
  <tr>
    <td><code>!@</code></td>
    <td><code>∉</code></td>
    <td>U+2209</td>
  </tr>
  <tr>
    <td><code>&lt;&lt;</code></td>
    <td><code>⊂</code></td>
    <td>U+2282</td>
  </tr>
  <tr>
    <td><code>&gt;&gt;</code></td>
    <td><code>⊃</code></td>
    <td>U+2283</td>
  </tr>
  <tr>
    <td><code>-&gt;</code></td>
    <td><code>→</code></td>
    <td>U+2192</td>
  </tr>
  <tr>
    <td><code>=&gt;</code></td>
    <td><code>⇒</code></td>
    <td>U+21D2</td>
  </tr>
  <tr>
    <td><code>--&gt;</code></td>
    <td><code>⟶</code></td>
    <td>U+27F6</td>
  </tr>
  <tr>
    <td><code>infinity</code></td>
    <td><code>∞</code></td>
    <td>U+221E</td>
  </tr>
</table>
