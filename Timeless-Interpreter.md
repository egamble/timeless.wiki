Currently, Timeless is interpreted rather than compiled. The interpreter runs code in an S-expression-based language called TLS, which is closely related to Timeless. The interpreter is written in Clojure.

A parser written in Timeless converts Timeless code to an AST, then outputs the AST in an intermediate S-expression format. Clojure code then transforms the AST into TLS. Eventually, the transformation code will be written in Timeless rather than Clojure, so that no intermediate output format is necessary.

To bootstrap the parser, the first version will be written in TLS rather than Timeless. After the interpreter is working well, the parser will be re-written in Timeless.

# TLS

TLS syntax is designed to be compatible with the Clojure `read` function, so that the syntax matches Clojure literal syntax for lists, keywords, symbols, numbers, characters, strings, and booleans.

The [ASCII equivalents](Timeless-Description#ascii-equivalents) are not part of the TLS language, but could be used in a TLS-specific editor mode.

## Names

TLS names are read as Clojure symbols or keywords. Clojure symbols can contain non-ASCII characters, so a name such as `∈` is a valid symbol.

All of the predefined names in Timeless, including names of sets, prefix fns, and infix operators, are valid names in TLS, with one exception: The name `:` in Timeless is written as `:cons` in TLS, because the Clojure reader can't read the name `:`.

The numeric negation unary function is written `:neg`, whereas the binary subtraction function is written `-`.

The predefined names in Timeless have the same definitions in TLS, except that they are all prefix fns in TLS.

Any name that is valid in Timeless but not readable as a Clojure symbol or keyword can be used in TLS with the expression `(:name <name string>)`, for example the library operator `..` in Timeless becomes `(:name "..")` in TLS.

The name `_` can be used in TLS, but it doesn't have special semantics, unlike in Timeless.

## Atomic literals

Literal numbers, characters, double quote-delimited strings, and booleans are the same as in Timeless, as they already have Clojure read syntax.

Single quote-delimited strings are not allowed, so they have to be converted, with appropriate addition/removal of backslashes, when TLS code is generated from Timeless code.

`∞` is a valid name in TLS, with the same value as in Timeless.

## Seq and tuple

Literal seqs and tuples have the syntax `(:seq <expr>*)` and `(:tup <expr> <expr>+)`.

## Map literal

Fn comprehensions with single patterns that are constant expressions, i.e. where all names are bound, can be written in the form `(:map <clause>*)`, where `<clause>` is `<pattern> <expr>`. `:map` expressions with patterns that are atomic literals can be used as destructuring expressions.

## Set literal

Set comprehensions with single patterns that are constant expressions, i.e. where all names are bound, can be written in the form `(:set <pattern>*)`.

## Fn comprehensions

Fn comprehensions other than `:map` constructs are written as `(:fn <pattern> <body>)`.

Patterns in `:fn` constructs are [destructuring expressions](Timeless-Description#unification). Unlike Timeless patterns, TLS patterns must be pure in the sense that bound names and constant expressions are not allowed, except for the atomic literals in map keys, and the numeric literals in arithmetic sections.

When a fn comprehension is applied to a value, the names in the pattern are bound, making a new context in which the `<body>` is evaluated. If the eval of `<body>` fails, the application fails.

A comprehension may return multiple values for a single argument value, either because the pattern contains a `++` expression, or the body is multivalued.

Unlike in Timeless, TLS fn comprehensions may shadow outer names.

Fn comprehensions are often surrounded by a `:∈` operation, as in Timeless.

## Set comprehensions

Set comprehensions other than `:set` constructs have the same syntax as fn comprehensions, where `<expr>` either evaluates to `true` or fails.

## Empty fn

The empty fn can be written `:empty`. Other equivalent ways of writing the empty fn are `""`, `(:seq)`, `(:map)`, and `(:set)`.

## Fn applications

Function application is written `(<fn> <expr>)`, where `<fn>` is an expression that evaluates to a function (which could be a set).

If either `<fn>` or `<expr>` fails, the application fails.

A function applied to multiple values returns zero more values for each of the argument values. Failing on one argument value, but succeeding on others is allowed, and simply means zero values are returned for some argument values. If the application fails on all argument values, the application fails.

Nested applications may be collapsed into a single list, e.g. `(f x y z)` is equivalent to `(((f x) y) z)`.

## Let

In addition to fn comprehensions, names can be bound with `(:let (<binding>+) <body>)`, where `<binding>` is `<name> <expr>`.

If any binding value expression fails, or if the eval of `<body>` fails, the let fails.

All the names in the binding list are in scope for all the binding value expressions, allowing both self-recursion and mutual recursion.

Unlike in Timeless, names bound in a let may shadow outer names. A shadowed outer name is inaccessible in binding expressions.

Let bindings and the let body can have multiple values.

## Guard

The guard expression `(:guard <guard> <body>)` fails if `<guard>` either fails or evaluates to `false`, or if `<body>` fails.

The guard body can produce multiple values.

## Alt

The alt expression `(:alt <expr>+)` evaluates each `<expr` in order until one of them doesn't fail. The successful expression can return multiple values. None of the expressions following the successful one are evaluated. If all the expressions fail, the alt expression fails.

## Right sections

A right section in Timeless, such as `(/ 3)` is written in TLS as `(:fn x (/ x 3))`.

## Multiple values

Multiple values are returned in a `(:values ...)` lazy Clojure seq. The interpreter is careful to not reduce or count the list.

A function application can produce zero or more values for each of multiple argument values, in which case `mapcat` is used to join all the values together, which keeps the final `:values` structure lazy. After concatenation, the evaluator can check whether there are zero or one values (without counting, so laziness is preserved) and return _fail_ or the single value if so.

## Context maps

The interpreter keeps the current bindings in a context map, which is a Clojure hashmap from names (symbols or keywords) to Clojure atoms containing TLS values.

All expressions returned by the evaluator, except atomic literals, have a metatag `:context` whose value is a context map. The evaluator will tag the result expression with the current context map if the expression is not already tagged. This is so any non-predefined names in the expression will have their original values, even when the expression is used outside the original binding context.

The values in the atoms of a context map also have `:context` tags, unless they are atomic literals. Context maps wrap TLS values in atoms so the values can be tagged with the current context map after it has been created.

## Lazy evaluation

Evaluating a `:cons`, `++`, `:seq`, or `:map` expression simply returns the expression unevaluated.

A `++` expression is partially evaluated when matched to a `:cons` pattern.

The keys of a `:map` expression are evaluated when matched to a `:map` pattern.

The value of the top-level expression is a TLS string that can be represented by a literal string or a `:seq`, `:cons`, or `++` expression. The top-level value is sent to stdout character by character, by expanding the sequence non-recursively (or using TCO) and without holding on to the head of the sequence. This allows arbitrarily long output strings.

If the top-level expression is multivalued, the first value is used.

Evaluating a character-, boolean-, or number-valued predefined function application or operation simply returns the expression unevaluated. Such expressions remain unevaluated until they are used as an argument in an evaluated expression.

## Errors

In most cases a failure in TLS evaluation produces a _fail_ message (represented internally by `nil`) rather than throwing an error, because the failure represents a domain mismatch that could be semantically meaningful. There are some situations, however, where an error is thrown, e.g.:

1. There is an attempt to evaluate an unbound name.
2. The interpreter doesn't yet know how to evaluate an expression.

## Source files

A TLS source file contains a single expression, the first value of which is the `stdout` string. The interpreter evaluates the expression, obtaining the first value, then the first element and the remainder thunk. Then it gets the first element of the remainder thunk, etc.

TLS source files have UTF-8 encoding. The file extension is typically `.tls`.

## Importing

For simplicity, it is assumed that `#use` statements in Timeless have already been executed before TLS is generated.

# Transforming Timeless code into TLS

## AST format

The parser generates an AST and outputs the AST in an intermediate S-expression format described below as a list of informal parser rules.

* Function applications `f x` become `(f x)`.
* Repeated funtion applications `f x y z` or `((f x) y) z` become `(f x y z)`.
* Infix operations `x <op> y` become `(<op> x y)`.
* `- x` and `(- x)` become `(:neg x)`.
* Left sections `x <op>` or `(x <op>)` become `(<op> x)`.
* Applied right sections `(<op> y) x` become `(<op> x y)`.
* Other right sections `<op> y` or `(<op> y)` become `(:right <op> y)` temporarily.
* `(<expr>)` becomes whatever `<expr>` becomes.
* Empty fns `{}` become `:empty`.
* Seq literals: `[a, b, c]` becomes `(:seq a b c)`.
* Tuple literals: `(a, b, c)` becomes `(:tup a b c)`.
* `:` becomes `:cons`.
* Most names don't change, they're read as symbols. Some names will need to be escaped with `(:name "<name>")`.
* Character literals don't change, as they're already in Clojure read syntax.
* Single quote-delimited strings become double quote-delimited strings, with appropriate addition/removal of backslashes.
* Number literals don't change, including `∞`. Finite numbers are read as longs or doubles. `∞` is read as a symbol.
* Boolean literals don't change, as they're already in Clojure read syntax.
* Chained numeric and equality operators are expanded. E.g. `a < b = c > d` becomes `(∧ (∧ (< a b) (= b c)) (> c d))`.
* Top level `=` assertions `a = b <newline> c = d` become `(∧ (= a b) (= c d))`.
* Fn comprehensions with single patterns: `{a | b ↦ c | ↦ d, e ↦ f}` becomes `(:fns (a) (:alt (:guard b c) e) (e) f)`.
* Fn comprehensions with multiple patterns: `{a b | c ↦ d | ↦ e, f g ↦ h}` becomes `(:fns (a b) (:alt (:guard c d) e) (f g) h)`.
* Fn comprehensions with no patterns: `{| a ↦ b | ↦ c}` becomes `(:fns () (:alt (:guard a b) c))`.
* Set comprehensions with single patterns: `{a | b, c}` becomes `(:fns (a) (:guard b true) (c) true)`.
* Set comprehensions with multiple patterns: `{a b | c, d e}` becomes `(:sets (a b) (:guard c true) (:clause (d e) true))`.

## Transforming an AST into TLS

The intermediate AST is read using Clojure `read`. The AST is transformed into TLS with these transformations:

1. `_` names are replaced by gensyms.
2. `:fns` comprehensions with single patterns, all of which are constant expressions, are replaced with `(:map ...)` expressions. This includes destructuring comprehensions.
2. `:sets` comprehensions with single patterns, all of which are constant expressions, are replaced with `(:set ...)` expressions.
3. Comprehensions with no patterns are given single patterns with a gensymed name, and applied to `:empty`.
4. Guards of the form `(:guard true a)` are replaced by `a`.
5. Operations and right sections that can be interpreted as [embedded assertions](Timeless-Description#embedded-assertions) are moved from the patterns to the guard.
6. All remaining right sections of the form `(:right <op> y)` are replaced with `(:fn gen (<op> gen y))`.
7. Clauses are normalized, meaning patterns must be free names. If a pattern is anything else it's moved to an equality assertion in the guard.
8. Names are substituted so that all clauses use the same argument names.
9. `(:fns <clause>+)` and `(:sets <clause>+)`, where `<clause>` is `<args> <expr>`, is replaced with `(:fn <arg> (:fn <arg> (:alt <expr>+)))`, with as many nested `:fn`s as there are arguments.
10. [Destructuring assertions](Timeless-Description#unification) that have multiple destructures (whether nested or on opposite sides of the `=`) are decomposed into separate assertions.
11. Non-destructuring expressions are moved out of both sides of destructuring assertions into separate `=` assertions. E.g. `(= (:tup a b) (f x))` changes to `(∧ (= gen1 (f x)) (= (:tup a b) gen1))` and `(= (:tup a (f x)) b)` changes to `(∧ (= gen2 (f x)) (= (:tup a gen2) b))`.
12. Assertions in guards are re-ordered, and `=` assertions flipped if necessary, so that names to be bound are only on the left side. Assertions are reordered so that, left-to-right, free names are satisfied as early as possible, for efficiency in backtracking. Reordering takes into account mutual recursion.
13. The left-most `=` assertion for each free name is changed to `:=`.
14. Each `(^ (:= <pattern> <expr>) <assertions>)` is moved out of a guard expression into the body of the `:guard` as either `(:let (<name> <expr>) (:guard <assertions> <body>))` or `(:fn <pattern> (:guard <assertions> <body>)) <expr>`. `:let` is chosen if the binding is recursive, `:fn` is chosen otherwise. More than one `:=` can be moved into the same `:let`, necessarily so if the binding expression are mutually recursive. The interpreter can't (currently) handle destructuring recursive bindings.
15. Any immediately nested `:alt`s are collapsed, e.g. `(:alt (:alt <expr1> <expr2>) <expr3>)` becomes `(:alt <expr1> <expr2> <expr3>)`. This must be done after transforming `:=`s.
16. The top level assertions are combined into a single `:let`, where the bindings are all the names and definitions. The body of the `:let` is just the name `stdout`.

Eventually these transformations may be altered in various ways to produce more efficient TLS code. The hand-transformed example programs set a goal for automatic transformation.
