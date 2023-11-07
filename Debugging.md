## Debugging the Wasm link step

At build time, we compile our AssemblyScript code into Wasm. At runtime, we have a "link" step, where we combine the prebuilt WebAssembly with code that we generate at runtime. If you suspect a problem with the link step, you can try running `optimize` using only the prebuilt code.

First, create a file named `optimize.js` with something like the following:

```
import { optimize } from "./build/release.js"
optimize(1, 50, 5, 0.1)
```

Before you can run this, you'll need to remove all calls to `getParam`/`setParam`/`evaluateLoss`/`evaluateGradient` in the AssemblyScript code, as those are linked at runtime. Instead, you can hard code or manually compete the gradient/loss values. E.g.:

```
  const x = newStaticArray<f64>(numFreeParams)
  const g = newStaticArray<f64>(numFreeParams)

  let complete = false

  x[0] = 8
  init(x, m, eps)

  g[0] = 20
  complete = apply(160, g);
  
  g[0] = 10
  complete = apply(120, g);
```

Then, you can run your script via `node optimize.js`.