Initially, Timeless is interpreted rather than compiled. The interpreter runs an S-expression form of Timeless. The interpreter is written in Clojure.

A parser written in Timeless will convert Timeless code to the S-expression syntax. To bootstrap the parser, the first version will be written directly in the S-expression syntax. Subsequent versions of the parser will be written in regular Timeless syntax.

The plan is to eventually write one or more compilers in Timeless that compile to fairly efficient languages, e.g. C, Go, Swift, or even x86 assembly language.

# S-expression syntax

The S-expression syntax is is an alternative syntax for Timeless, designed to be easy for the interpreter to read. The syntax is particularly designed to be compatible with the Clojure `read` function, so that the syntax matches Clojure literal syntax for lists, keywords, symbols, numbers, characters, strings, and booleans.

Clojure symbols can contain non-ASCII characters, so that an operator such as `∈` is a valid symbol.

The S-exp syntax is described here as a list of informal parser rules for converting regular Timeless syntax to equivalent S-expressions. These rules don't work with the [ASCII equivalents](Timeless-Description#ascii-equivalents).

* Function applications `f x` become `(f x)`, including the prefix operations `¬x` and `-x`.
* Infix operations `x <op> y` become `(<op> x y)`. Backtick-delimited names used as infix ops are converted the same way, omitting the backticks.
* [Embedded assertions](Timeless-Description#embedded-assertions) (in patterns) of the form `(<op> <expr>)` become `(<op> _ <expr>)`.
* `(<expr>)` becomes whatever `<expr>` becomes, except when `(<op>)` is in a pattern and `<op>` is a boolean-valued operator other than `∧`, `∨` and `¬`, [in which case](Timeless-Description#embedded-assertions) it becomes `(:noassert <op>)`.
* `<op>` stays `<op>` (read as a symbol) for all operators except `:`, which becomes `:cons`.
* Empty sets `{}` become `:emptyset`, empty fns `nil` become `:emptyfn`.
* Set comprehensions: `{a | b, c}` becomes `(:set (a b) (c true))`.
* Fn comprehensions: `{a ↦ b, c | d ↦ e}` becomes `(:fn (a true b) (c d e))`.
* Seq literals: `[a, b]` becomes `(:seq a b)`.
* Tuple literals: `(a, b)` becomes `(:tup a b)`.
* Names don't change. They're read as symbols.
* Character literals don't change, as they're already in Clojure read syntax.
* Single quote-delimited strings become double quote-delimited strings, with appropriate addition/removal of backslashes.
* Number literals don't change, including `∞`. Finite numbers are read as longs or doubles. `∞` is read as a symbol.
* Boolean literals don't change, as they're already in Clojure read syntax.

Files containing Timeless code in S-expression format have extension `.tls`.

# Transformations

The interpreter performs a number of transformations on the syntax tree before interpreting a program.

## Non-comprehension transformations

Some transformations unrelated to comprehensions are done first.

* Fn applications that are nested on the left are simplified, e.g. `(((f x) y) z)` becomes `(f x y z)`.
* `(+ (+ (+ x y) z) w)` becomes `(+ x y z w)`. Other nested operations with a shared operator are simplified in the same way, including `-`, `--`, `/` and `:` (but nested on the right). For associative operations, expressions that are nested on either the left or right are similarly simplified.
* `(< (> a b) c)` [becomes](https://github.com/egamble/timeless/wiki/Timeless-Description#comparison-operators) `(∧ (> a b) (< b c))`.
* Gensyms replace `_` names.

## Comprehension transformations

Fn and set comprehensions are converted into unions of clauses, where `:_fn` and `:_set` denote clauses. E.g. `(:set (a b) (c true))` becomes a union of `(:_set a b)` and `(:_set c true)`, and `(:fn (a true b) (c d e))` becomes a union of `(:_fn a true b)` and `(:_fn c d e)`.

Definition of *destructuring assertion*:  an `=` expression with unbound names in literal tuples, literal seqs, and fn comprehensions (with literal atomic keys), and `++` and `:` ops. These are the only expressions in a destructuring assertion that can contain unbound names. In particular, set comprehensions can't be used for destructuring.

Several transformations are made on each clause:

* Embedded assertions move from the pattern to the guard. `((:noassert <op>) x y)` [is not](Timeless-Description#embedded-assertions) an embedded assertion.
* After embedded assertions are moved, `(:noassert <op>)` becomes `<op>` in patterns.
* Clauses are normalized.
* Destructuring assertions that have multiple destructures (whether nested or on opposite sides of the `=`) are decomposed into separate assertions.
* Non-destructuring expressions are moved out of destructures into separate `=` assertions and replaced with single bound names.
* Names are generated so that destructuring assertions have only a name on the right side, e.g. `(= (:tup a b) (f x))` changes to `(∧ (= gen1 (f x)) (= (:tup a b) gen1))`. This is so backtracking can happen separately for failures in the left and right sides.
* Assertions in guards are re-ordered, and `=` assertions flipped if necessary, so that unbound names (in a binding position, not deeper) are only on the left side. An exception is thrown if this is not possible.
* Assertions are re-ordered so those with no unbound names are as far to the left as possible, so they aren't checked multiple times unnecessarily. This isn't strictly necessary if it proves to be too difficult.
* Binding assertions are changed from `=` to `:=`.

For efficiency, clauses whose patterns are constant (in their context) aren't transformed.

Transformation of comprehensions can be done the first time the comprehension is encountered at runtime, so the current binding context is available to help determine what names are unbound; future use of the comprehension won't have to repeat the transformation. When a name is bound to the value of a comprehension, the name can be associated in a context map with the transformed comprehension.

# Runtime evaluation

Evaluation of a fn comprehension applied to a value produces one of three results: a _fail_ message, a return value, or a lazy sequence of multiple return values. Evaluation proceeds as follows.

For each clause, evaluate each assertion in turn. Bindings can be multi-valued. If an assertion fails, backtrack to the closest multi-valued assertion (if any, otherwise the clause fails) and move to the next value. If a multi-valued assertion runs out of values, it fails. If all assertions succeed, the output name value is the first (or only) of the multiple values of the clause (and of the fn). If a clause has any values, no other clause is checked. If a clause completely fails (has no values), the next clause is checked. If no clause has any values, the fn application fails.

Evaluation of a membership assertion with a set comprehension on the right is similar to evaluation of a fn comprehension. If all assertions in a clause succeed, for any set of bindings, the set membership is true. If all clauses fail, the set membership is false.

Note that when a name `foo` is bound to a value, such as a comprehension, that itself contains names, `foo` is actually bound to a closure, which contains both the value and its context, which is essentially a hashmap of bindings.

# Limitations

The interpreter is intended to be simple, and has several limitations with respect to a future compiler. In particular, there are expressions that should eventually be understandable by a compiler that the interpreter can't cope with.

Some limitations of the interpreter:

* Top-level assertions other than `<name> = <expr>` are ignored.
* Guards must be re-orderable so that unbound names (in bindable position, not deeper) are always on the left side of `=` assertions.
* Unbound names can only occur in certain expressions, namely those listed above in the definition of *destructuring assertion*.
