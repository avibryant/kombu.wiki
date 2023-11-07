## Wasm

Unfortunately, we don't have useful source maps for the Wasm code, since some of it is generated at runtime.

It can be helpful to look at build/release.wat, which retains some symbols from AssemblyScript. This generally aligns pretty closely with the disassembly that you'll see in the Chrome dev tools, so it can help you find your way.

## Tests

Use `npm run test:debug`, then go to [chrome://inspect/](chrome://inspect/) and click the "inspect" link under "Remote Target":

![CleanShot 2023-11-07 at 12 59 19@2x](https://github.com/avibryant/kombu/assets/17293/35f54379-d3cf-4fca-9d88-ebbaf8290679)

## LBFGS

If you suspect that the AssemblyScript version of LBFGS is not correct, you can compare it's behaviour to LBFGS.java. Just uncomment the tracing code in assembly/util.ts. E.g.:

```
@inline
export function getParam(i: u32): f64 {
  return traceParam(i, load<f64>(i * sizeof<f64>()))
  // return load<f64>(i * sizeof<f64>())
}
```

Then, when you run optimization, you'll see some output like this:

```
// param 0 8
// loss 160
// grad  0 20
// param 0 7
// loss 140
complete = lb.apply(160, new double[]{ 20 });
// grad  0 20
// param 0 3
// loss 60
complete = lb.apply(140, new double[]{ 20 });
// grad  0 20
// param 0 -13
// loss 260
```

The output is Java code that you can use with [Rainier's LBFGS.java](https://github.com/stripe/rainier/blob/develop/rainier-sampler/src/main/scala/com/stripe/rainier/optimizer/LBFGS.java).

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

To debug with source maps (which lets you step through the original AssemblyScript code), create a file named `optimize.html` with contents like this:

```html
<!DOCTYPE html><html><head><script type="module" src="optimize.js"></script></head><body></body></html>
```

Then, install the [serve](https://www.npmjs.com/package/serve) package from npm and serve the contents of the kombu root by running `npx serve`. You should be able to set a breakpoint in optimize.js and step into the AssemblyScript from there.