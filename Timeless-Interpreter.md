Initially, Timeless is interpreted rather than compiled. The interpreter runs an S-expression form of Timeless. The interpreter is written in Clojure.

A parser written in Timeless will convert Timeless code to an AST, then output the AST in the S-expression syntax.

To bootstrap the parser, the first version will be written directly in the S-expression syntax. Subsequent versions of the parser will be written in regular Timeless syntax.

The plan is to eventually write one or more compilers in Timeless that compile to fairly efficient languages, e.g. C, Go, Swift, or even x86 assembly language.

# S-expression syntax

The S-expression syntax is is an alternative syntax for Timeless, designed to be easy for the interpreter to read. The syntax is particularly designed to be compatible with the Clojure `read` function, so that the syntax matches Clojure literal syntax for lists, keywords, symbols, numbers, characters, strings, and booleans.

Clojure symbols can contain non-ASCII characters, so that a name such as `∈` is a valid symbol.

The S-exp syntax is described here as a list of informal parser rules for converting regular Timeless syntax to equivalent S-expressions. These rules don't work with the [ASCII equivalents](Timeless-Description#ascii-equivalents).

* Function applications `f x` become `(f x)`.
* Infix operations `x <op> y` become `(<op> x y)`.
* `- x` and `(- x)` become `(:neg x)`.
* Left sections `x <op>` or `(x <op>)` become `(<op> x)`.
* Applied right sections `(<op> y) x` become `(<op> x y)`.
* Other right sections `<op> y` or `(<op> y)` become `(:right <op> y)`.
* `(<expr>)` becomes whatever `<expr>` becomes.
* Empty sets `{}` become `:emptyset` and empty fns `nil` become `:emptyfn`.
* Set comprehensions: `{a | b, c}` becomes `(∪ (:set a b) (:set c))`. Singleton clauses are not wrapped in unions.
* Fn comprehension clauses with multiple guards: `{a | b ↦ c | ↦ d}` becomes `{a ↦ {_ | b ↦ c, _ ↦ d} nil}`.
* Parenthesized cases: `{a | b (| c ↦ d | ↦ e)}` becomes `{a | b ↦ {_ | c ↦ d, _ ↦ e} nil}`.
* Fn comprehensions: `{a ↦ b, c | d ↦ e}` becomes `(∪ (:fn a b) (:fn c e d))`. Singleton clauses are not wrapped in unions.
* Seq literals: `[a, b]` becomes `(:seq a b)`.
* Tuple literals: `(a, b)` becomes `(:tup a b)`.
* `:` becomes `:cons`.
* Most names don't change, they're read as symbols. Some names will need to be escaped with `(:name "<name>")`.
* Most character literals don't change, as they're already in Clojure read syntax, but `\nospace` becomes `:nospace`.
* Single quote-delimited strings become double quote-delimited strings, with appropriate addition/removal of backslashes.
* Number literals don't change, including `∞`. Finite numbers are read as longs or doubles. `∞` is read as a symbol.
* Boolean literals don't change, as they're already in Clojure read syntax.
* `#use foo` becomes `(:use "foo")`.

Files containing Timeless code in S-expression format have extension `.tls`.

# Transformations

After reading code in S-expression format, the interpreter performs a number of transformations on the syntax tree before interpreting the program. Eventually, these transformations will be done in Timeless code as post-processing on the AST before outputting in the S-expression format.

## Miscellaneous transformations

Various transformations are done on every expression in a file before anything is evaluated.

1. Escaped names such as `(:name "..")` are read using the Clojure `symbol` function.
2. Gensyms replace `_` names.
3. Nested predefined operator expressions are collapsed. Left-associative ops nested on the left, right-associative ops nested on the right, and associative ops nested on either side are collapsed. Non-associative ops are not collapsed. E.g. `(- (- (- x y) z) w)` becomes `(- x y z w)` and `(++ (++ a b) (++ c d))` becomes `(++ a b c d)`. Doesn't apply to left sections.
4. Chained numeric and equality operators are expanded. E.g. `(< (> a b) c)` becomes `(∧ (> a b) (< b c))`.

Note that there is no transformation to collapse nested applications. E.g. `((∪ + *) 4 5)` should not collapse to `(∪ + * 4 5)`.

## Comprehension transformations

Definition of *destructuring assertion*:  an `=` expression with unbound names in literal tuples, literal seqs, and `++` and `:` ops. These are currently the only expressions in a destructuring assertion that can contain unbound names. Eventually this definition may be extended to allow destructuring of fns with literal atomic keys.

Several transformations are made on each clause:

1. Operations and right sections that can be interpreted as [embedded assertions](Timeless-Description#embedded-assertions) are moved from the pattern to the guard.
2. Clauses are normalized, meaning a pattern must be either a free name or a constant expression w.r.t. the context. If a pattern is anything else it's moved to an equality assertion in the guard. A constant pattern gets a metadata tag :const.
3. Destructuring assertions that have multiple destructures (whether nested or on opposite sides of the `=`) are decomposed into separate assertions. Non-destructuring expressions are moved out of both sides of destructuring assertions into separate `=` assertions. E.g. `(= (:tup a b) (f x))` changes to `(∧ (= gen1 (f x)) (= (:tup a b) gen1))` and `(= (:tup a (f x)) b)` changes to `(∧ (= gen2 (f x)) (= (:tup a gen2) b))`. This is so backtracking can happen separately for failures in the destructuring and non-destructuring parts of the assertion.
4. Assertions in guards are re-ordered, and binding `=` assertions flipped if necessary, so that names to be bound are only on the left side. Binding assertions are changed from `=` to `:=`. Assertions are re-ordered so that, left-to-right, free names are satisfied as early as possible, for efficiency in backtracking. Currently, reordering of recursive binding assertions is only done for simple recursion, not mutual recursion. An exception is thrown if reordering is not possible with the current algorithm.

# Runtime evaluation

Evaluation of a fn comprehension applied to a value produces one of three results: a _fail_ message (represented by `nil`), a return value, or a lazy sequence of multiple return values. Evaluation proceeds as follows.

For each clause, evaluate each assertion in turn. Bindings can be multi-valued. If an assertion fails, backtrack to the closest multi-valued assertion (if any, otherwise the clause fails) and move to the next value. If a multi-valued assertion runs out of values, it fails. If all assertions succeed, the output name value is the first (or only) of the multiple values of the clause (and of the fn). If a clause has any values, no other clause is checked. If a clause completely fails (has no values), the next clause is checked. If no clause has any values, the fn application fails.

Evaluation of a membership assertion with a set comprehension on the right is similar to evaluation of a fn comprehension. If all assertions in a clause succeed, for any set of bindings, the set membership is true. If all clauses fail, the set membership is false.

# Errors

In most cases a failure in evaluation produces a _fail_ message rather than throwing an error, because the failure represents a domain mismatch that could be semantically meaningful. There are two situations, however, where an error is thrown. The first is when the interpreter or compiler can prove that the evaluation could never succeed, such as when there is an attempt to evaluate an unbound name. The second is when the interpreter doesn't yet know how to evaluate an expression. For example, the interpreter can't yet evaluate `f ∈ A ⇸ B`.

# Evaluation context

There is no shadowing in Timeless, but nonetheless the interpreter must remember which names within a comprehension are free in the original context of the comprehension, so those names can remain free regardless of the evaluation context.

# Limitations

The interpreter is intended to be simple, and has several limitations with respect to a future compiler. In particular, there are expressions that should eventually be understandable by a compiler that the interpreter, at least for now, can't cope with.

Some limitations of the interpreter:

* Top-level assertions other than `<name> = <expr>` are ignored.
* Guards must be re-orderable so that unbound names (in bindable position, not deeper) are always on the left side of `=` assertions.
* Unbound names can only occur in certain expressions, namely those listed above in the definition of *destructuring assertion*.

# TODO

Implement `:use`. Assume that checking for duplicate names, and renaming to avoid capture, has already been done.

Modify the interpreter to use Haskell-style thunks for all fn applications, and use atoms in context maps to cache values.
