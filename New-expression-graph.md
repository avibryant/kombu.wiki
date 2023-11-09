Question: can we get equivalent symbolic simplifications using a more conventional binary/unary op expression graph, plus rewrite rules?

Notation: 
* capital letters represent operation nodes or parameter nodes.
* lowercase letters represent constants
* the `id()` function returns an opaque ordinal id that is used in normalization
* `(LHS) => RHS` means that whenever an expression with the LHS form is constructed, it is immediately normalized to the RHS
* these rules are applied recursively until a fixed point

Rules:

```
A + B => B + A iff id(B) < id(A)
```

