Timeless is a self-hosting language, with three compile phases: parsing, analysis, code generation. The final code generation phase will have two implementations: one will be a custom x86 JIT compiler (written by [Spencer Tipping](https://github.com/spencertipping)), the other will produce JVM byte codes.

Bootstrapping will be accomplished by an interpreter written in Clojure. The bootstrap interpreter will not do type checking or any sort of optimization.
