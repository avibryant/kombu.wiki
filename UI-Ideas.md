Assuming some kind of code representation of a drawing (LOGO etc): UI similar to ShaderToy & co: codepane on one side, canvas on the other, hit "play" to update the canvas from the code.

### Canvas interactions

* You should be able to drag a point and have the drawing change to match, by adding a new loss function for the distance between that point and your cursor. (The "stickiness" of this can be tuned, in terms of how this gets weighted vs existing constraints).
* You should be able to click on any two points and see the length of the line between them, both as a current value and also as an equation based on named parameters.
* Similarly with the angle between any two line segments.
* As with the ability to drag a point, you should be able to type in specific lengths/angles and have it try to satisfy these.
* You should be able to show/hide hidden construction lines (eg "pen up" lines).

### Animations

It should be possible go into several non-interactive animation modes:

* Traditional turtle animation of it slowing moving through its path
* Slo-mo optimization from initial parameters to best-fit parameters
* Slow/smooth interpolation between different drawings in the sample space (with the ability to pause at any of them)

### Scatter plots

It would be interesting to experiment with drawing a scatter plot of the vertices of, say, 100 different sampled drawings (not drawing any lines because it would be too cluttered). Then you can progressively filter them by drawing selection boxes around clusters of points. ie, if I select a cluster of dots for vertex A, I am filtering down to the samples that had those locations for A, and then I only show dots anywhere else that are taken from those samples.