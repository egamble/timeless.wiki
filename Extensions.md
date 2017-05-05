Some possible extensions to Timeless. This document is written as if these extensions were part of the language, but they might not be useful enough.

# Table of Contents

* [Table of Contents](#table-of-contents)
* [Optional operations](#optional-operations)

# Optional operations

The predefined comparison operators can be followed by `.`, i.e. `=. ≠. <. >. ≤. ≥. ∈. ∉. ⊂.`, to indicate to the compiler that the operation is optional and can be omitted without changing the semantics of the program. Optional operations can be useful for both debugging and documentation. A compiler option can switch evaluation of such operations on and off.

Optional comparison assertions can be [embedded](Language#embedded-assertions) in patterns. When embedded optional assertions are not evaluated, the compiler treats them as having been replaced by their left sides.

An editor could optionally omit such operations, or highlight them rather than display the `.` suffix.
