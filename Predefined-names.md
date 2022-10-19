# Table of contents

* [Table of contents](#table-of-contents)
* [Predefined names](#predefined-names)
  * [Predefined sets](#predefined-sets)
  * [Predefined operators](#predefined-operators)
    * [Precedence and associativity](#precedence-and-associativity)
    * [Guard operator](#guard-operator)
    * [Cons operator](#cons-operator)
    * [Concatenation operator](#concatenation-operator)
    * [Union and intersection operators](#union-and-intersection-operators)
      * [Function restriction](#function-restriction)
      * [Function expansion](#function-expansion)
    * [Arrow operator](#arrow-operator)
    * [Tag operator](#tag-operator)
    * [Comparison operators](#comparison-operators)
      * [Equality operator](#equality-operator)
      * [Set comparison](#set-comparison)
  * [Predefined prefix functions](#predefined-prefix-functions)
    * [Numeric negation](#numeric-negation)
    * [Domain and image sets](#domain-and-image-sets)
    * [Cardinality](#cardinality)
    * [Flip](#flip)
* [ASCII and non-ASCII equivalents](#ascii-and-non-ascii-equivalents)

# Predefined names

Predefined names are built in to the Timeless language, i.e. they are not themselves written in Timeless. Some names are predefined for efficiency and some because they can't be defined as Timeless code.

Some predefined functions and operators in Timeless have both [ASCII and non-ASCII names](#ascii-and-non-ascii-equivalents).

Some useful definitions that are not built in to the language are in the [standard library](Standard-library).

## Predefined sets

The predefined set names are: `Any`, `Num`, `Int`, `Bool`, `Sym`, `Tag`, `Arr`, `Set`, `Fn`, `Seq`, `Str` and `Char`.

## Predefined operators

The predefined operators (infix functions), are: `* / + - : ++ ∩ ∪ = ≠ := ;= < > ≤ ≥ ⊂ ⊃ ∈ ∉ | ; →`.
The predefined operators can also be written using ASCII characters as: `* / + - : ++ <> >< = != := ;= < > <= >= << >> @ !@ | ; ->`.

Operations using any of the predefined operators have no values when either side of the operation is no-valued in the current context. There are operators defined in the [standard library](Standard-library) that do have values in some cases when one of their arguments is no-valued.

### Precedence and associativity

The relative [precedence and associativity](Language-description#declaring-operators) of the predefined operators, and of some operators in the [standard library](Standard-library#operators), is:

<table>
  <tr>
    <th>precedence</th>
    <th>associativity</th>
    <th>operators</th>
  </tr>
  <tr>
    <td>19</td>
    <td>right</td>
    <td><code>∘ .</code></td>
  </tr>
  <tr>
    <td>18</td>
    <td>left</td>
    <td><code>* /</code></td>
  </tr>
  <tr>
    <td>17</td>
    <td>left</td>
    <td><code>+ -</code></td>
  </tr>
  <tr>
    <td>16</td>
    <td>right</td>
    <td><code>;</code></td>
  </tr>
  <tr>
    <td>15</td>
    <td>right</td>
    <td><code>: ++</code></td>
  </tr>
  <tr>
    <td>14</td>
    <td>left</td>
    <td><code>\</code></td>
  </tr>
  <tr>
    <td>13</td>
    <td>left</td>
    <td><code>=&gt; ⇒</code></td>
  </tr>
  <tr>
    <td>12</td>
    <td>left</td>
    <td><code>∩ &lt;&gt;</code></td>
  </tr>
  <tr>
    <td>11</td>
    <td>left</td>
    <td><code>∪ &gt;&lt;</code></td>
  </tr>
  <tr>
    <td>10</td>
    <td>non</td>
    <td><code>= ≠ := ;= &lt; &gt; ≤ ≥ ⊂ ⊃ ∈ ∉ != &lt;= &gt;= &lt;&lt; &gt;&gt; @ !@</code></td>
  </tr>
  <tr>
    <td>6</td>
    <td>left</td>
    <td><code>∧ &amp;&amp;</code></td>
  </tr>
  <tr>
    <td>5</td>
    <td>left</td>
    <td><code>∨ ||</code></td>
  </tr>
  <tr>
    <td>4</td>
    <td>right</td>
    <td><code>--&gt; ⟶</code></td>
  </tr>
  <tr>
    <td>3</td>
    <td>non</td>
    <td><code>?</code></td>
  </tr>
  <tr>
    <td>2</td>
    <td>right</td>
    <td><code>$</code></td>
  </tr>
  <tr>
    <td>1</td>
    <td>left</td>
    <td><code>|</code></td>
  </tr>
  <tr>
    <td>0</td>
    <td>right</td>
    <td><code>-&gt; →</code></td>
  </tr>
</table>

[Application by adjacency](Language-description#application-syntax) can be considered a left-associative operation with higher precedence than all operators.

The range indicator `..` and the comma `,` are treated syntactically [as if they were operators](Language-description#names), with lower precedence than all operators.

### Guard operator

`#opl 1 |`

`x | P` is `x` if `P` is true, otherwise has no values.

The right-hand expression in a guard operation is called an _assertion_.

### Cons operator

`#opr 15 :`

`:` is cons for sequences and strings. `[a,b,c]` is equivalent to `a:b:c:[]`.

Only integers in `Char`, i.e. integers that represent valid Unicode codepoints, can be cons'ed onto a string.

### Concatenation operator

`#opr 15 ++`

`++` is concat for sequences and strings.

A non-string sequence can be concat'ed with a string, producing a string, as long as the non-string sequence contains numbers representing valid Unicode codepoints.

### Union and intersection operators

`#opl 12 ∩ <>`
<br>
`#opl 11 ∪ ><`

`∪` and `∩` are _union_ and _intersection_ of sets. They can also be written as `><` and `<>`.

#### Function restriction

`∩` can be used to restrict the domain and image sets of a function. As an example of restricting a domain set, `{∈Int->∈Any} ∩ {n->foo n}` is equivalent to `{n∈Int->foo n}`.

When the domain set of a function is explicitly restricted, the image set might be implicitly restricted, and vice versa.

`∩` can also be used to restrict a multi-argument, curried function. For example, `{n ∈Int -> p ∈Bool -> (foo n p) ∈Int}` is equivalent to `{∈Int->∈Bool->∈Int} ∩ {n -> p -> foo n p}`.

#### Function expansion

`∪` can be used to expand a function. For example, `reciprocal`, where `reciprocal = {n≠0 -> 1/n}` could be expanded to include zero in its domain set with `reciprocal ∪ {n=0 -> infinity}`.

A union of set literals is exactly equivalent to a single set literal with the clauses of all the set literals in the union. The order of the clauses is irrelevant. For example, `{n≠0 -> 1/n} ∪ {n=0 -> infinity}` is exactly equivalent to `{n≠0 -> 1/n, n=0 -> infinity}` and to `{n=0 -> infinity, n≠0 -> 1/n}`

### Arrow operator

`#opr 0 -> →`

The value of `a -> b` is the arrow object from `a` to `b`.

The arrow operator can also be written as `→`.

### Tag operator

`#opr 16 ;`

The value of `t ; v` is the tag object with tag type `t` (which must be a symbol) and tag value `v`.

### Comparison operators

`#op 10 = ≠ := ;= < > ≤ ≥ ⊂ ⊃ ∈ ∉ != <= >= << >> @ !@`

Note that the predefined comparison operators `= ≠ := ;= < > ≤ ≥ ⊂ ⊃ ∈ ∉` are formally non-associative, but [can be chained](Language-description#comparison-chains) nonetheless.

The comparison operators can also be written as `= != < > <= >= << >> @ !@`.

#### Equality operator

An equality operation `a = b` is `true` if `a` and `b` are:

- sets and all their elements are equal,
- arrows or tags, and both their left and right sides are equal
- equal booleans, numbers or symbols

`a ≠ b` has the opposite truth value to `a = b`.

#### Set comparison

`∈`, `∉`, `⊂` and `⊃` are _member of_, _not member of_, _subset of_ and _superset of_. They can also be written as `@`, `!@`, `<<` and `>>`.

The right side of `∈` and `∉`, and each side of `⊂` and `⊃`, must be a set.

The compiler will handle evaluation of `⊂` and `⊃` operations differently for different kinds of sets, e.g. predefined sets, sets with a small number of elements, etc. Initially, many well-formed `⊂` and `⊃` operations will not be evaluable by the compiler. Over time, the compiler will be extended to be able to evaluate more such operations.

## Predefined prefix functions

### Numeric negation

There is a prefix unary function `-` (numeric negation) which is distinguished from the binary operator `-` by surrounding both the prefix `-` and its argument with parens, e.g. `(-x)`. As in Haskell, this is an exception to the section syntax, so that `(-x)` is not a right section of the operator `-`.

### Domain and image sets

`Dm` returns the domain set of a [generalized function](Language-description#generalized-functions). `Im` returns the image set of a generalized function, meaning the image of the domain through the function.

Examples:

`Im "abc" = {65,66,67}`

`Im {"abc", "def"} = Im "abcdef"`

`Dm (1->2) = {1}`

Some applications of `Dm` and `Im` to objects with complicated definitions won't be evaluable by the compiler.

### Cardinality

`size` applied to a set gives the cardinality of the set as an integer. `size` of a set with infinite cardinality is `infinity`. The compiler will not always be able to determine cardinality.

`size` applied to a tag yields `size` applied to the right-hand value of the tag.

### Flip

`flip f a b` is equivalent to `f b a`, where `f` is a generalized function.

`flip f` produces an [arrow-valued](Language-description#arrow-valued-and-function-valued-functions) function.

`flip` is predefined, but could have been defined as:

```
| flip = {f -> {a -> b -> f b a}}
```

# ASCII and non-ASCII equivalents

Several ASCII names in Timeless, either predefined or defined in the [standard library](Standard-library), have non-ASCII equivalents. The table below lists these equivalent names.

Glyphs for the arrows and inequalities can also be produced from their ASCII equivalents using a font with ligatures, such as Fira Code. The Fira Code ligatures for the arrows and inequalities seem to look better than their non-ASCII equivalents. Fira Code also has nice ligatures for the ASCII names `<<`, `>>`, `||`, `&&` and `::`.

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
    <td><code>::</code></td>
    <td><code>□</code></td>
    <td>U+25A1</td>
  </tr>
   <tr>
    <td><code>infinity</code></td>
    <td><code>∞</code></td>
    <td>U+221E</td>
  </tr>
</table>
