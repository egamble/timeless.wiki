# Table of contents

* [Table of contents](#table-of-contents)
* [Predefined names](#predefined-names)
  * [Predefined sets](#predefined-sets)
  * [Predefined operators](#predefined-operators)
    * [Associativity](#associativity)
    * [Precedence](#precedence)
    * [Guard operator](#guard-operator)
    * [Cons operator](#cons-operator)
    * [Concatenation operator](#concatenation-operator)
    * [Union and intersection operators](#union-and-intersection-operators)
      * [Function restriction](#function-restriction)
    * [Arrow operator](#arrow-operator)
    * [Tag operator](#tag-operator)
    * [Comparison operators](#comparison-operators)
      * [Equality operator](#equality-operator)
      * [Set comparison](#set-comparison)
  * [Predefined prefix functions](#predefined-prefix-functions)
    * [Numeric negation](#numeric-negation)
    * [Domain and image](#domain-and-image)
    * [Cardinality](#cardinality)
* [ASCII and non-ASCII equivalents](#ascii-and-non-ascii-equivalents)

# Predefined names

Predefined names are built in to the Timeless language, i.e. they are not themselves written in Timeless. Some names are predefined for efficiency and some because they can't be defined as Timeless code.

Some predefined functions and operators in Timeless have both [ASCII and non-ASCII names](#ascii-and-non-ascii-equivalents).

Some useful definitions that are not built in to the language are in the [standard library](Standard-library).

## Predefined sets

The predefined set names are: `Any`, `Num`, `Int`, `Sym`, `Tag`, `Arr`, `Set`, `Fn`, `Seq`, `Str` and `Char`.

There is no predefined set of all tuples, as there are no functions that operate on tuples of all arities. However, [tuples of sets](#tuples) are in `Set`.

## Predefined operators

The predefined operators (infix functions), are: `* / + - : ++ ∩ ∪ = ≠ < > ≤ ≥ ⊂ ⊃ ∈ ∉ | ; →`.
The predefined operators can also be written using ASCII characters as: `* / + - : ++ <> >< = != < > <= >= << >> @ !@ | ; ->`.

Operations using any of the predefined operators have no values when either side of the operation is no-valued in the current context. There are operators defined in the [standard library](Standard-library) that do have values in some cases when one of their arguments is no-valued.

### Associativity

The associativity of the predefined operators, and of some operators in the [standard library](Standard-library#operators), is:
* Associative: `* + ++ ∩ ∪ ∧ ∨ =>`
* Non-associative: `= ≠ < > ≤ ≥ ⊂ ⊃ ∈ ∉ ?`
* Left-associative: `/ - | \`
* Right-associative: `: -> ; ∘ --> $`

[Application](language-description#application) can be considered a left-associative operation.

### Precedence

The [relative precedence](Language-description#declaring-operator-precedence) of the predefined operators, and of some operators in the [standard library](Standard-library#operators), is:

* `#pr> ∘ * + =`
* `#pr> ∘ ; : ++ ∩`
* `#pr> ∘ \ => ∩`
* `#pr> ∩ ∪ =`

* `#pr> = ∧ ∨ --> ? $ | ->`
* `#pr= = ≠ < > ≤ ≥ ⊂ ⊃ ∈ ∉ != <= >= << >> @ !@`
* `#pr= * /`
* `#pr= + -`

* `#pr= ∘ .`
* `#pr= ∧ &&`
* `#pr= ∨ ||`
* `#pr= ⟶ -->`
* `#pr= ∩ <>`
* `#pr= ∪ ><`
* `#pr= → ->`

[Application by adjacency](Language-description#application-syntax) has higher precedence than all operators. The range indicator `..` and the comma `,` are treated syntactically [as if they were operators](Language-description#names), with lower precedence than all operators.

### Guard operator

`x | P` is `x` if `P` is true, otherwise has no values. `|` is left-associative.

The right-hand expression in a guard operation is called an _assertion_.

The guard operator has very low precedence, only higher than the arrow operator.

### Cons operator

`:` is cons for sequences and strings. `:` is right-associative, so `[a,b,c]` is equivalent to `a:b:c:[]`.

Only integers in `Char`, i.e. integers that represent valid Unicode codepoints, can be cons'ed onto a string.

### Concatenation operator

`++` is concat for sequences and strings. `++` is right-associative.

A non-string sequence can be concat'ed with a string, producing a string, as long as the non-string sequence contains numbers representing valid Unicode codepoints.

### Union and intersection operators

`∪` and `∩` are _union_ and _intersection_ of sets. They can also be written as `><` and `<>`.

`∪` and `∩` are associative.

#### Function restriction

`∩` can be used to restrict the domain and image of a function. For example, `{n∈Int->foo n}` is equivalent to `{∈Int->∈Any} ∩ {n->foo n}`.

`∩` can also be used to restrict the domains and image of a curried function. For example, `{n ∈Int -> p ∈Bool -> (foo n p) ∈Int}` is equivalent to `{∈Int->∈Bool->∈Int} ∩ {n -> p -> foo n p}`.

### Arrow operator

The value of `a -> b` is the arrow object from `a` to `b`.

`->` is right-associative. The arrow operator can also be written as `→`.

The arrow operator has the lowest precedence of all the predefined operators.

### Tag operator

The value of `a ; b` is the tag object with symbol `a` and value `b`.

`;` is right-associative.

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

The compiler will handle evaluation of `⊂` and `⊃` operations differently for different kinds of sets, e.g. predefined sets, sets with a small number of elements, etc. Initially, many well-formed `⊂` and `⊃` operations will not be evaluable by the compiler. Over time, the compiler will be extended to be able to evaluate more such operations.

## Predefined prefix functions

### Numeric negation

There is a prefix unary function `-` (numeric negation) which can be distinguished from the binary operator `-`, if necessary, by surrounding both the prefix `-` and its argument with parens, e.g. `(-x)`. As in Haskell, this is an exception to the section syntax, so that `(-x)` is not a right section of the operator `-`.

### Domain and image

`Dm` returns the domain set of a function or arrow. `Im` returns the image set of a function or arrow, meaning the image of the domain through the function/arrow. `Dm`/`Im` of a function `f` is the union of the `Dm`/`Im` of the elements of the set `f`.

`Dm`/`Im` can be applied to functions, tagged functions, arrows, and tagged arrows.

`Dm`/`Im` applied to the empty set is the empty set.

`Dm` or `Im` applied to an arrow is a singleton set of the left or right side of the arrow.

`Dm` and `Im` can be applied to sequences, including strings. The image of a sequence is exactly the elements of the sequence.

`Dm` and `Im` applied to anything other than a function (or tagged function) or arrow (or tagged arrow) yields no values.

Some applications of `Dm` and `Im` to functions with complicated definitions won't be evaluable by the compiler.

Examples:

`Im "abc" = {65,66,67}`

`Im {"abc", "def"} = Im "abcdef"`

`Dm (1->2) = {1}`

### Cardinality

`size` applied to a set gives the cardinality of the set as an integer. `size` of a set with infinite cardinality is `infinity`. The compiler will not always be able to determine cardinality.

`size` applied to a tag yields `size` applied to the right-hand value of the tag.

# ASCII and non-ASCII equivalents

Several ASCII names in Timeless, either predefined or defined in the [standard library](Standard-library), have non-ASCII equivalents. The table below lists these equivalent names.

Glyphs for the arrows and inequalities can also be produced from their ASCII equivalents using a font with ligatures, such as Fira Code. The Fira Code ligatures for the arrows and inequalities seem to look better than their non-ASCII equivalents. Fira Code also has nice ligatures for the ASCII names `<<`, `>>`, `||` and `&&`.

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
