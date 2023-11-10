Question: can we get equivalent symbolic simplifications to Rainier's representation, using a more conventional binary/unary op expression graph, plus rewrite rules?

Notation: 
* capital letters represent operation nodes or parameter nodes.
* lowercase letters represent constants
* `<` here represents a comparison by some O(1) computable total ordering of nodes
* `LHS => RHS` means that whenever an expression with the LHS form is constructed, it is immediately normalized to the RHS
* these rules are applied recursively until a fixed point

Rules:

* Reorder commutative operations to be in canonical order

```
A + B => B + A iff B < A
A * B => B * A iff B < A
```

* Look inside chained operations of the same type to enforce canonical order
NOTE: ok here's where it gets tricky..... need to think more about this.
```
A + (B + C) => B + (A + C) iff B < A
A * (B * C) => B * (A * C) iff B < A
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
A^x * A*y => A^(xy)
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

* Unary ops have their own identities, these don't interact much with the binary op system so aren't listed in full here.
```
log(exp(A)) => A
...
```

A small worked example:

```
(A + 0) * ((B * (A / 3)) / B) 
A * ((B * (A / 3)) / B)
A * ((B * (A * 1/3)) * B^-1)
A * A * (B * 1/3) / B
A^2 * (B * 1/3) * B^-1
A^2 * (B 
```
