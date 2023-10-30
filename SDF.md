We should explore an SDF rendering library that uses `Num`. That is, we want to be able to create and compose functions of type `(pt: Vec2) => Num` where the return value represents the signed distance to the border of a 2D shape.

See https://iquilezles.org/articles/distfunctions2d/ for some 2D basic creation functions, and https://iquilezles.org/articles/distfunctions/ for some compositions (in 3D but some of them generalize).

Then we want a way to annotate it with style information, and compile a set of these into a WebGL shader that takes the Param values as data.

I'm imagining that you'd start out by using the turtle API to define and constrain the backbone of your shape, and then use SDF to create richer visuals on top of it.