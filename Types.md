# Types

## Type checking

Type checking is dynamic (runtime) in Timeless. Explicit type checking is done when evaluating embedded assertions and guard assertions, and implicit type checking is done by checking that values are in the domain sets of functions applied to them, potentially yielding no values. Explicit and implicit type checks in Timeless correspond to the control flow statements of other languages.

Explicit and implicit type checking are treated the same with regard to control flow, because they are equally valid ways of indicating type. Types that would be inferred in a statically-checked language like Haskell are detected in Timeless through domain checks.

Type failures, i.e. assertion failures and domain failures, are a part of normal control flow in Timeless and do not necessarily represent coding errors. A top-level expression with no values, though, represents a coding error. Tracing facilities can help find the reason for an expression having no values.

In general, type checking in Timeless is necessarily dynamic because assertions and domain checks can involve objects that are computed, rather than predefined. For example, set membership involving a computed set could be difficult or impossible to check at compile time.

In some cases, Timeless can do static type checking, either to improve efficiency of control flow, or to help find type errors. Type errors may be found if the compiler can prove that an assertion will always fail, or that an expression will always have no values. This will usually only work for the predefined operators.

## Type policy

There is a trade-off in Timeless, as in other dynamically-typed languages, between three approaches to typing a function definition:

1. Broadly asserting simple (non-dependent) types that cover all cases.
2. Using type assertions only for the cases that aren't implicitly typed, but with an overall simple type for the function.
3. Omitting type assertions, meaning some cases are implicitly typed while other cases are untyped.

The first approach yields a simple contract which can make programming easier ("safer") and also can sometimes allow static type checking. The second approach can have the advantages of the first approach while potentially being more efficient for some cases.

The third approach, omitting type assertions, means the code can be more efficient for all cases, but can also change the the type of the function to a [dependent type](https://en.wikipedia.org/wiki/Dependent_type), making static type checking difficult. Untyped cases can be especially efficient when the value of an argument isn't used, so a lazy value doesn't have to be forced just to check its type.

Functions described in this document generally follow either the first or second approach. The three approaches are illustrated in the definition of [`zip`](Library#zip).
