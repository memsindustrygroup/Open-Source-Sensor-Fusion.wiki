<HTML>
<HEAD>
</HEAD>
<BODY>
<center>

# Air Mouse

</center>

This page was extracted from the in-app documentation for [Freescale's Sensor Fusion Toolbox for Android](https://play.google.com/store/apps/details?id=com.freescale.sensors.sfusion&feature=search_result#?t=W10).  It shows how you can implement basic air-mouse  functionality utilizing a standard sensor fusion quaternion output.

## Introduction

<P>If you have a wireless sensor board, the **Canvas** view can be used to demonstrate wireless pointer operation.  Tap the screen to center the cursor, then experiment with tilting your sensor board up and down and from left to right.  You can also experiment with all the remote sensing options supported by your board.  The underlying algorithm rotates two virtual vectors based upon the quaternion values transmitted by the board to compute an X,Y pointer location.
<P>This chapter of the documentation describes how both absolute and relative pointers behave, and provides details of how they may be implemented based upon [orientation quaternions](OrientationPart2.html#quaternions) computed on a sensor development board.

## Details

<p><center>
	![](images/wireless_pointer.png)
</center>
<p class="center">Figure 1: The Canvas view

Figure 1 shows the Canvas view, which is very simple.  A cursor is drawn as a white square.  The location of that cursor in an origin-centered X/Y plane is shown with the displayed X and Y coordinates.  The major controls for this mode are the **Source/Algorithm** spinner and **Absolute** checkbox.  The **Source/Algorithm** spinner selects the source for the quaternion to be used in the pointer calculations.  The virtual pointer has two possible modes of operation.  In "relative" or "air mouse" mode, each X,Y pair computed by the pointer is with respect to the previous value.  When the **Absolute** checkbox is checked,  each X,Y pair is computed against a previously defined orientation which virtually aligns with the center of the screen.   You will be in the absolute pointer mode if the **Absolute** checkbox is checked.  You will be in air mouse mode otherwise.  When in air mouse mode, the canvas controls integrate the pointer X,Y values over time.  In absolute mode, they simply use what is supplied.  In both cases, X,Y coordinates are limited to the physical screen size.
<P>You must have a sensor board to use the Canvas features.  Only "Remote" and "WiGo" options are supported.
<P>The "Share" function does not support the Canvas view (which is not that interesting anyway).
<p>![](images/pointer_direction.png)
<p class="center">Figure 2: Point with the Bluetooth end of the board

Figure 2 shows the board axis that should be used as a virtual pointer.  Once you have selected your Board/Algorithm option via the **Source/Algorithm** spinner, you should point your board towards the center of a "screen of interest" and simultaneously tap the display on the Canvas.  This will "align" the pointer to the center of your "screen".  The **pointer.center()** routine to baseline the pointer works as follows:


1. compute a 3D vector px = [1,0,0] rotated by the current quaternion returned from the board
1. compute a 3D vector pz = [0,0,1] rotated by the same quaternion returned from the board
1. baseline heading = ATAN2(px.y, px.x)
1. save the sin and cosine of "-heading" = hSin and hCos. These will be used during pointer operations
1. baselineInclination = ASIN(pz.y)
1. X=Y=0
1. A separate drawCursor() function is responsible for translating the X,Y coordinates to Android Canvas coordinates. 

<p>The same sequence works for both absolute and relative modes of the pointer.  The difference is that absolute mode performs this function only once when you instruct the application to align the cursor with the center of the screen.  In relative mode, it is performed at every sample interval.  So in the first case, you always get an absolute difference from a known baseline, in the second, you get the change since the previous interval.
<p>![](images/pointer_xy.png)
<p class="center">Figure 3: Pointer "X" is determined via rotations in the XY plane

Figure 3 shows that to change the "X" coordinate of your pointer, you should rotate the board about its Z-axis. 
<p>![](images/pointer_inclination.png)
<p class="center">Figure 4: Pointer "Y" is determined via rotations in the YZ plane

<P>Figure 4 shows that to change the "Y" coordinate of your pointer, you should rotate the board about its X-axis. 
<P>The **pointer.update()** routine to compute X,Y relative to the baseline defined above is as follows:

    compute a 3D vector px = [1,0,0] rotated by the current quaternion returned from the board
    compute a 3D vector pz = [0,0,1] rotated by the same quaternion returned from the board

    de-rotate px by an amount equal to the baseline heading. This is done using a simple 2D rotation matrix
        xeff = hCos x px.x - hSin x px.y
        yeff = hSin x px.x + hCos x px.y 

    headingDelta = ATAN2(yeff, xeff)

    currentInclination = ASIN(pz.y)

    yEst = sensitivity x TAN(currentInclination - baselineInclination)

    IF (mouseMode) {
        rebaseline using new quaternion 
    } else {
        Limit headingDelta to a predefined "window". We use +/-30 degrees 
    }

    xEst = sensitivity x TAN(headingDelta)

    IF (mouseMode) {
        x = xEst
        y = yEst 
    } else {
        x = round((xEst + x)/2) // simple filter plus rounding operation
        y = round((yEst + y)/2) // simple filter plus rounding operation
        limit x to +/- maxX
        limit y to +/- maxY 
    } 

<P>You may be asking "why do I need TWO different reference vectors ([1,0,0] and [0,0,1])?  You need two in order to ensure your pointer does not have "blind spots".  This would result if you rotated your board about an axis defined by your one reference vector.  That is, [1,0,0] rotated about the X-axis is still [1,0,0].  By adding a second reference vector to the mix, you ensure that you always have the data you need to determine a valid direction.
<P>The following is a listing of the actual code called each time the canvas gets updated:<PRE>
	protected void onDraw(Canvas canvas) {
		super.onDraw(canvas);
		boolean mouseMode = !demo.absoluteModeRequired(); // is the demo configured for relative or absolute pointer?
		compute_scale();  // get screen dimensions and compute pointer sensitivity
		A_FSL_Sensor_Demo.self.dataSelector.getQuaternion(q); // update q with the current orientation quaternion
		pointer.update(q, mouseMode); // compute our new pointer values
		if (mouseMode) {
			// integrate in mouse mode
			x += pointer.x;
			y += pointer.y;			
		} else {
			// use as-is in absolute mode
			x = pointer.x;
			y = pointer.y;
		}
		x = MyUtils.limitI(x, halfWidth);  // limit X to +/- the width of the screen
		y = MyUtils.limitI(y, halfHeight); // limit Y to +/- the width of the screen
		drawLabel(canvas); // writes X & Y values to screen
		updateCursor(canvas); // draws the cursor
		demo.makeConsolesStale();  // renders screen consoles stale - not mouse related
	}
</PRE>

## Limitations

* The screen that you are pointing to is assumed to be "wall-mounted".  That is, oriented vertically; not on the floor, not on the ceiling.
* The current implementation assumes a +/-30 degree pointer variation for the largest dimension of the canvas
* Inverting the board will give incorrect results
* Selecting accelerometer only or magnetometer only options will result in a pointer with dead zones.  This is a fundamental limitation of the physics, and not a flaw in the algorithm.

## Additional Materials

Added 19 Feb 2015: The following two figures illustrate the geometric reasoning behind calculations for baseline heading and inclination for the air mouse design.
![](images/airMouseBaselineHeading.jpg)
![](images/airMouseBaselineInclination.jpg)
<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">Air Mouse</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://www.freescale.com" property="cc:attributionName" rel="cc:attributionURL">Freescale Semiconductor</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a>.
</BODY>
</HTML>