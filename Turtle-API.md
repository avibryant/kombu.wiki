Listing a bunch of operations. How do we best express these in an API or DSL?

### Movement

* forward by a known amount
* forward by an approximate amount (normal dist)
* forward by an approximate amount (log normal dist)
* forward by a completely unknown amount

* jump to a specific point

### Turn

* turn by a known amount
* turn completely randomly (360 uniform)
* turn left/right (between 0 and 180 degrees, centered on 90)
* slight left/right (between 0 and 90 degrees, centered on 45)
* sharp left/right (between 90 and 180 degrees centered on 135)
* slight turn (between 90 degrees left and 90 degrees right, centered on straight ahead)
* turn to a specific angle

### Constraint

* currently on a point
* currently on a line
* currently pointing a specific angle

or equivalently, constraints for:
* distance(point,point)
* distance(point,line)
* distance(angle,angle)

### Point construction

Useful to be able to construct points from lines without involving the turtle
* midpoint of line
* point somewhere on line
* intersection of two lines

### Circles

Circles and circular arcs are an obvious and useful extension. Ops maybe like:

* circle with (known or unknown) radius centered on turtle/pt
* constraint: point on circle
* constraint: line tangent to circle

However, maybe these can all be done with the turtle & point ops? Would prefer to defer to an SDF API for rendering.

### Time

There should be some kind of (-1,1) wave oscillator available as a parameter that can be used to animate things over time.