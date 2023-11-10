# Question
Can we get equivalent symbolic simplifications to Rainier's representation, using a more conventional binary/unary op expression graph, plus rewrite rules?

# Observations
* this is really only about the binary operations. The unary operations have their own identities but they are pretty self contained, and the binary ops can safely treat eg `log(x)` as a black box.
* most of the simplifications we're interested in can be seen as generalized constant folding, ie, "coefficient folding" and "exponent folding". So we have to have special rules for expressions that involve constants.
* it's easy to do constant folding if the terms come in just the right order. So really this is a _reordering_ problem. We need to reorder the operations so that the constants that need to be combined are right beside each other.
* you can only safely reorder commutative operations, but the non-commutative arithmetic operations can be transformed into commutative operations by introducing constants, which can then be safely reordered and folded away.

Here's a crack at it.

# Notation
* capital letters represent operation nodes or parameter nodes.
* lowercase letters represent constants
* `<` here represents a comparison by some quickly computable total ordering of nodes
* `LHS => RHS` means that whenever an expression with the LHS form is constructed, it is immediately normalized to the RHS
* these rules are applied recursively until a fixed point

# Rules

* Reorder commutative operations to be in canonical order

```
A + B => B + A iff B < A
A * B => B * A iff B < A
```

* Normalize non-commutative operations to be commutative
```
A - B => A + -1*B
A / B => A * B^-1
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

* Identical bare nodes combine and introduce constants

```
A + A => 2*A
A * A => A^2
```

* Operations with constants sort with their bare nodes, like operations sort together
```
A < xA < yA < A^x < A^y < B < xB ...
```

* Bare constants sort to the start
```
x < A
```

# Total ordering

These rewrite rules rely on being able to quickly (ideally O(1)) run a comparator between two nodes, including being able to identify nodes that are (structurally) equal. We'd like to do this without some global hash-cons table, which has been a performance bottleneck in previous versions.

Here are some comparator rules:

* constants sort before non-constants. Two constants are compared by numeric value.
* parameters sort before operation nodes. Two parameters are compared by an auto-incremented id.
* binary ops `(A op B)` sort first by `B`, then by `op`, then by `A`

These rules would be enough to provide a total ordering, but not to do it quickly in the case of comparing two large DAGs that are similar or equal.

As an optimization, binary ops where neither side is constant can be tested for equality by identity. This can be achieved by having the `A` node keep a cache for each op from `B -> (A op B)`. This required having a hash map that can use this same comparator.

Something similar can be done for unary ops.

