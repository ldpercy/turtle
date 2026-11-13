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




Cartesian or polar coords?
--------------------------

A quadratic bezier curve needs two two coordinates, both relative to the turtle, that could reasonably be specified either as cartesian or polar coords.

For instance these two specify (approximately) the same point:

	cartesian		250,433
	polar			30deg,500

So could you enable bezier commands to use either point type?
Or other commands for that matter?

At the moment I have commands like left, right, bear and move that imply coord types, but these could all be made into a single command (in theory) by flexibly accepting coordinate types.
You'd need to make it easy to parse though, say for instance:

	c250,443		c(250,443)
	p30,500			p(30,500)

Unfortunately `p` could be useful for either polar coords or position triples though.
(And the location part of position triples themselves could be specified in either cartesian or polar coords.)

A different way to do it could be to add units to the angles, which could be enough to properly disambiguate the point type.
Eg
	250,443			- no units, assumed to be lengths
	30deg,500		- includes angle, is polar coords

You could do neato things like this too anywhere an angle is specified:

	30°
	0.5236rad
	1.5pi, 1.5π
	.75tau, .75τ

### Where this is leading...

* I'll need to change the way that the commands are parsed and constructed to centralise angle parsing & construction
* Lengths will remain unitless (for now)
* I'll probably have to compose some command regexes dynamically from substrings for things like angles
* And (some) commands that accept points might need to be able to accept either cartesian or polar
* It's tempting to move some bits of the parsing it to PlanarSpace, but will *not* do that just yet
* A bare `number,number` pair can't be reliably identified as being either polar or cartesian, so I'll probably have to assume cartesian for now
* So for anything that could accept either, the presence of angle units will identify polars

These sorts of considerations also play back into the 'new commands' thinking that's been on the back burner for a while.

Pause
-----
I think I need to hit pause here for a bit so i can finish off the other branch first, then return here properly.