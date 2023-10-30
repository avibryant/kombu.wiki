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

