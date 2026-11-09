Bezier Curves
=============

Add bezier curve commands

```
2026-11-09		↶↷		new task
```

This could get a bit involved, probably best to start simple and build it up.



Quadratic bezier curves
-----------------------

Quadratic beziers are simpler, only three points, and the turtle's position counts as the first.

So need to specify two points in the turtles frame of reference, something like:

	bq	control-point	end-point
	bq	x,y				x,y


The frame-relative control and endpoints will get converted into page absolute coordinates and drawn something like:

	<path d="M ${currentX},${currentY} Q ${controlX},${controlY} ${endX},${endY}">

And the turtle's resulting direction will be the angle of the line from the control point to the end point, which is tangential to the curve.

You *could* argue in favour of using the straight line angle instead, but think this will produce nicer results initially.



### variable point bezier?

You could perhaps instead do some like this

	bezier	control-point	[control-point]		end-point
	bezier	x,y				[x,y]				x,y

Where the parser treats the bezier as a cubic if there are *three* coordinate pairs specified.
Might be better in some ways. Will consider.


