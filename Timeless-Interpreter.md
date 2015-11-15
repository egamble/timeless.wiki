Initially, Timeless is interpreted rather than compiled. The interpreter runs an S-expression form of Timeless. The interpreter is written in Clojure.

A parser written in Timeless will convert Timeless code to an AST, then output the AST in the first S-expression syntax described below.

To bootstrap the parser, the first version will be written directly in the second S-expression syntax described below. Subsequent versions of the parser will be written in regular Timeless syntax.

The plan is to eventually write one or more compilers in Timeless that compile to fairly efficient languages, e.g. C, Go, Swift, or even x86 assembly language.

# S-expression syntax

There are actually two very similar S-expression syntaxes for Timeless. The first is easier for the parser to produce, the second is easier for the interpreter to run. Clojure code transforms one into the other. Files containing Timeless code in the two S-expression formats have extensions `.tls1` and `.tls2`.

Both S-expression syntaxes are designed to be compatible with the Clojure `read` function, so that the syntaxes match Clojure literal syntax for lists, keywords, symbols, numbers, characters, strings, and booleans.

Clojure symbols can contain non-ASCII characters, so that a name such as `∈` is a valid symbol.

## First S-expression format

The first S-exp format is described here as a list of informal parser rules for converting regular Timeless syntax to equivalent S-expressions. These rules don't work with the [ASCII equivalents](Timeless-Description#ascii-equivalents).

* Function applications `f x` become `(f x)`.
* Repeated funtion applications `f x y z` or `((f x) y) z` become `(f x y z)`.
* Infix operations `x <op> y` become `(<op> x y)`.
* `- x` and `(- x)` become `(:neg x)`.
* Left sections `x <op>` or `(x <op>)` become `(<op> x)`.
* Applied right sections `(<op> y) x` become `(<op> x y)`.
* Other right sections `<op> y` or `(<op> y)` become `(:right <op> y)`.
* `(<expr>)` becomes whatever `<expr>` becomes.
* Empty fns `{}` become `:emptyfn`.
* Fn comprehensions with single patterns: `{a | b ↦ c | ↦ d, e ↦ f}` becomes `(:fn (:clause (a) (:guard b c) (:guard true e)) (:clause (e) (:guard true f)))`.
* Fn comprehensions with multiple patterns: `{a b | c ↦ d | ↦ e, f g ↦ h}` becomes `(:fn (:clause (a b) (:guard c d) (:guard true e)) (:clause (f g) (:guard true h)))`.
* Fn comprehensions with no patterns: `{| a ↦ b | ↦ c}` becomes `(:fn (:clause () (:guard a b) (:guard true c)))`.
* Set comprehensions with single patterns: `{a | b, c}` becomes `(:fn (:clause (a) (:guard b true)) (:clause (c) (:guard true true)))`.
* Set comprehensions with multiple patterns: `{a b | c, d e}` becomes `(:fn (:clause (a b) (:guard c true)) (:clause (d e) (:guard true true)))`.
* Seq literals: `[a, b, c]` becomes `(:seq a b c)`.
* Tuple literals: `(a, b, c)` becomes `(:tup a b c)`.
* `:` becomes `:cons`.
* Most names don't change, they're read as symbols. Some names will need to be escaped with `(:name "<name>")`.
* Most character literals don't change, as they're already in Clojure read syntax, but `\nospace` becomes `:nospace`.
* Single quote-delimited strings become double quote-delimited strings, with appropriate addition/removal of backslashes.
* Number literals don't change, including `∞`. Finite numbers are read as longs or doubles. `∞` is read as a symbol.
* Boolean literals don't change, as they're already in Clojure read syntax.
* Chained numeric and equality operators are expanded. E.g. `a < b = c > d` becomes `(∧ (∧ (< a b) (= b c)) (> c d))`.
* `#use foo` becomes `(:use "foo")`.
* Top level `=` assertions `a = b <newline> c = d` become `(= a b) (= c d)`.

## Second S-expression format

Guards continue to have the format `(:guard <guard> <value>)`, although they will be transformed as described below. A `<guard>` that fails or returns `false` causes the `:guard` expression to fail.

Comprehensions have the new format `(:fn (<name or tuple of names>*) <type> <value>)`. `<type>` can be `nil` if no `:∈` is specified.

A new construct `(:val <value>+)`. Values are tried in turn until one of them returns one or more values instead of failing.

Comprehensions with single patterns, all of which are constant expressions, become `(:map <kv>+)` where `<kv>` is `<key> <value>`.

There is a binding construct `(:let (<binding>+) <value>)` where `<binding>` is `<name or tuple of names> <binding value>`. All the bindings are in scope for all the bindings, allowing mutual recursion.

# Transforming from first to second S-expression format

The first format is transformed to the second in the following ways.

## Miscellaneous transformations

1. Escaped names such as `(:name "..")` are read using the Clojure `symbol` function.
2. Gensyms replace `_` names.

## Comprehension transformations

Definition of *destructuring assertion*:  an `=` expression with unbound names in literal tuples, literal seqs, and `++` and `:` ops. These are currently the only expressions in a destructuring assertion that can contain unbound names. Eventually this definition may be extended to allow destructuring of fns with literal atomic keys.

Several transformations are made on each clause:

1. Operations and right sections that can be interpreted as [embedded assertions](Timeless-Description#embedded-assertions) are moved from the pattern to the guard.
2. Fns with single patterns and only constant expressions become `(:map <kv>+)`.
3. In all other fns, clauses are normalized, meaning patterns must be free names. If a pattern is anything else it's moved to an equality assertion in the guard.
4. Destructuring assertions that have multiple destructures (whether nested or on opposite sides of the `=`) are decomposed into separate assertions. Non-destructuring expressions are moved out of both sides of destructuring assertions into separate `=` assertions. E.g. `(= (:tup a b) (f x))` changes to `(∧ (= gen1 (f x)) (= (:tup a b) gen1))` and `(= (:tup a (f x)) b)` changes to `(∧ (= gen2 (f x)) (= (:tup a gen2) b))`. This is so backtracking can happen separately for failures in the destructuring and non-destructuring parts of the assertion.
5. Assertions in guards are re-ordered, and binding `=` assertions flipped if necessary, so that names to be bound are only on the left side. Binding assertions are changed from `(= a b)` to `(:= a b)`, and made . Assertions are re-ordered so that, left-to-right, free names are satisfied as early as possible, for efficiency in backtracking. Reordering takes into account mutual recursion.
6. Multiple `<guard>`s are wrapped in a `:val`, with a `:let` around that if pattern bindings are necessary.
7. `:=` assertions are replaced with nested `:let`s and `:guard`s, with multiple bindings in each `:let` if possible.
8. New `:fn`s are generated, except for fns with no patterns. The `<type>` comes from `:∈`, if present.
9. All top level assertions are combined into a single `:let`, the first value of which is `stdout`.

# Runtime evaluation

TODO: Update this section to work with the new second S-exp format. In particular, backtracking happens only for multi-valued `:let` bindings.

Evaluation of a fn comprehension applied to a value produces one of three results: a _fail_ message (represented by `nil` currently, but eventually, optionally, as a map with line/col and other info), a return value, or a lazy sequence of multiple return values. Evaluation proceeds as follows.

For each clause, evaluate each assertion in turn. Bindings can be multi-valued. If an assertion fails, backtrack to the closest multi-valued assertion (if any, otherwise the clause fails) and move to the next value. If a multi-valued assertion runs out of values, it fails. If all assertions succeed, the output name value is the first (or only) of the multiple values of the clause (and of the fn). If a clause has any values, no other clause is checked. If a clause completely fails (has no values), the next clause is checked. If no clause has any values, the fn application fails.

Evaluation of a membership assertion with a set comprehension on the right is similar to evaluation of a fn comprehension. If all assertions in a clause succeed, for any set of bindings, the set membership is true. If all clauses fail, the set membership is false.

# Errors

In most cases a failure in evaluation produces a _fail_ message rather than throwing an error, because the failure represents a domain mismatch that could be semantically meaningful. There are two situations, however, where an error is thrown. The first is when the interpreter or compiler can prove that the evaluation could never succeed, such as when there is an attempt to evaluate an unbound name. The second is when the interpreter doesn't yet know how to evaluate an expression.

# TODO

Implement `:use`. Assume that checking for duplicate names, and renaming to avoid capture, has already been done.

Modify the interpreter to use Haskell-style thunks for all fn applications, and use atoms in context maps to cache values.
