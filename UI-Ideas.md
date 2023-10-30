Assuming some kind of code representation of a drawing (LOGO etc): UI similar to ShaderToy & co: codepane on one side, canvas on the other, hit "play" to update the canvas from the code.

### Labels
* You should be able to place a label at a point made up of any number of `string` and `Num` elements
* ideally we would have a center for the label that is constrained by distance to the point, but by trying not to intersect any visible lines within a certain radius circle

### Scale and zoom
* Points should resist being placed beyond the edge of the screen
* The origin should be a parameter that can respond accordingly
* There can be a scaling factor that applies to everything if needed to keep things within the screen

### Stickiness
* Except when being dragged, points should prefer to stay where they are
* This stickiness should be able to be increased/decreased interactively

### Gestures
* If you seem to be dragging along a visible line, prefer to keep the point on that line

### Canvas interaction ideas

* You should be able to drag a point and have the drawing change to match, by adding a new loss function for the distance between that point and your cursor. (The "stickiness" of this can be tuned, in terms of how this gets weighted vs existing constraints).
* You should be able to click on any two points and see the length of the line between them, both as a current value and also as an equation based on named parameters.
* With those two points selected, you should be able to use left/right arrows to move them closer or further away.
* Similarly: with any 3 points, you can see an angle, and use left/right to increase/decrease it.
* In the code, you should be able to "bind" a parameter to a pair of keys to increase/decrease it interactively.
* You should be able to show/hide hidden construction lines (eg "pen up" lines).

### Animations

It should be possible go into several non-interactive animation modes:

* Traditional turtle animation of it slowing moving through its path
* Slo-mo optimization from initial parameters to best-fit parameters
* Slow/smooth interpolation between different drawings in the sample space (with the ability to pause at any of them)

### Scatter plots

It would be interesting to experiment with drawing a scatter plot of the vertices of, say, 100 different sampled drawings (not drawing any lines because it would be too cluttered). Then you can progressively filter them by drawing selection boxes around clusters of points. ie, if I select a cluster of dots for vertex A, I am filtering down to the samples that had those locations for A, and then I only show dots anywhere else that are taken from those samples.