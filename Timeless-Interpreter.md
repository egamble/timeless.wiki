Initially, Timeless is interpreted rather than compiled. The interpreter runs an S-expression form of Timeless. The interpreter is written in Clojure.

A parser written in Timeless will convert Timeless code to the S-expression syntax. To bootstrap the parser, the first version will be written directly in the S-expression syntax. Subsequent versions of the parser will be written in regular Timeless syntax.

The interpreter is intended to be simple, and has several limitations with respect to a future compiler. In particular, there are expressions that should eventually be understandable by a compiler that the interpreter can't cope with.

The plan is to eventually write one or more compilers in Timeless that compile to fairly efficient languages, e.g. C, Go, Swift, or even x86 assembly language.
