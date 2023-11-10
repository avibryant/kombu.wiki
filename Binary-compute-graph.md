# Question: can we get equivalent symbolic simplifications to Rainier's representation, using a more conventional binary/unary op expression graph, plus rewrite rules?

# Observations: 
* this is really only about the binary operations. The unary operations have their own identities but they are pretty self contained, and the binary ops can safely treat eg `log(x)` as a black box.
* the trick to simplification is really _reordering_. It's easy to recognize when two terms can be combined if they are right beside each other in the operation tree.
* you can only safely reorder commutative operations, so preferencing commutative ops is helpful.

Here's a crack at it.

# Notation: 
* capital letters represent operation nodes or parameter nodes.
* lowercase letters represent constants
* `<` here represents a comparison by some quickly computable total ordering of nodes
* `LHS => RHS` means that whenever an expression with the LHS form is constructed, it is immediately normalized to the RHS
* these rules are applied recursively until a fixed point

# Rules:

* Reorder commutative operations to be in canonical order

```
A + B => B + A iff B < A
A * B => B * A iff B < A
```

* Look inside chained operations of the same type to enforce canonical order
```
A + (B + C) => B + (A + C) iff B < A
A * (B * C) => B * (A * C) iff B < A
```

* Normalize chained operations of the same type to be "cons lists".
```
(A + B) + C => A + (B + C)
(A * B) * C => A * (B * C)
```

* Normalize non-commutative operations to be commutative
```
A - B => A + -1*B
A / B => A * B^-1
```

* Operations with constants distribute
```
x(A + B) => xA + xB
(A * B)^x => A^x * B^x
```

* Operations with zero and one get simplified
```
A + 0 => A
A * 0 => 0
A * 1 => A
A ^ 0 => 1
A ^ 1 => A
```

* Operations with constants combine with each other
```
xA + yA => (x+y)A
A^x * A^y => A^(xy)
```

* Operations with constants combine into chained operations
```
xA + (yA + B) => (x+y)A + B
A^x * (A^y * B) => A^(xy) * B
```

* Operations with constants combine with bare nodes
```
A + xA => (x+1)A
A * A^x => A^(x+1)
```

* Operations with constants sort with their bare nodes
```
A < xA < yA < A^x < A^y < B < xB ...
```

* Bare constants sort at the end
```
A < x
```

# Total ordering
