<HTML>
<HEAD>
	<LINK REL=StyleSheet HREF="style.css" TYPE="text/css" MEDIA=screen>
<TITLE>Rotations and Orientation: Part 1</TITLE>
</HEAD>
<BODY>

# Rotations and Orientation: Part 1

## Overview

Our portable devices are getting more and more fun to use, due in part to new generations of augmented and virtual reality applications. If you look at the software source code at the heart of these AR &amp; VR apps, you&#8217;ll discover a common component: a mathematical model relating the position and orientation of your portable device within an earth frame of reference. Perhaps the three most common are Euler angles, rotation matrices and quaternions. This discussion will focus on the Euler angles and rotation matrices. We&#8217;ll follow up with quaternions in Part 2.

## Rotation Basics: Rotation Matrices and Euler Angles

[![](images/image001.jpg)](images/image001.jpg)

Figure 1: Local earth versus the body frame

Let&#8217;s arbitrarily choose the phone screen X,Y coordinate system as our rotating frame of reference for this discussion. You can intuitively see that any X,Y point (Z assumed zero) on the phone screen will map to some X, Y, Z point in the earth frame of reference. It is also clear that the Cartesian axes in the phone (or body) frame of reference will only rarely align themselves with the local earth frame axes. Since the position offset, R, doesn&#8217;t affect orientation, we can collapse the figure down to:

[![](images/image002.jpg)](images/image002.jpg)

Figure 2: Using a common origin for both earth and body frames

 Now let&#8217;s remove the phone from the picture and focus just on points in the X-Y plane. The figure below shows the earth frame rotated into the body frame by an angle Psi (&#968;).

[![](images/image003.jpg)](images/image003.jpg)

Figure 3: The X-Y plane illustrates rotation from earth into body frame about the Z axis

 You probably first saw a figure like this in your high school geometry or trig course. It allows us to map any point &#8220;A&#8221; in any standard X,Y Cartesian system to any other X,Y Cartesian system, which is rotated from it by some angle Psi (&#968;), with a simple linear transformation. To see how, let&#8217;s deconstruct that figure using a number of right triangles.

[![](images/image004.jpg)](images/image004.jpg)

Figure 4: Physical justification for terms in the rotation matrix

 If you study Figure 4, you can see that the rotation angle, &#968;, is present in each of the 4 right triangles we added. Additionally, the hypotenuse of each triangle is either x<sub>b</sub> or y<sub>b</sub>. Given that information, we can see how to compute x<sub>e</sub> and y<sub>e</sub> from x<sub>b</sub> and y<sub>b</sub>:

 <table class="eqn">
  <tr>
   <td class="eqn"> 

x<sub>e</sub> = x<sub>b</sub> cos(Y) - y<sub>b</sub> sin(Y)

   </td>
   <td class="eqnNum"> 

(Eqn. 1)

   </td>
  </tr>
  <tr>
   <td class="eqn"> 

**y<sub>e</sub> = x<sub>b</sub> sin(Y) + y<sub>b</sub> cos(Y) **

   </td>
   <td class="eqnNum"> 

(Eqn. 2)

   </td>
  </tr>
  </table>

In matrix form:

    <table class="eqn">
  <tr>
   <td class="eqn"> 

**A<sub>earth</sub>**** = C(-&#968;) A<sub>body</sub>**

   </td>
   <td class="eqnNum"> 

(Eqn. 3)

   </td>
  </tr>
  </table>

The inverse of which is:

    <table class="eqn">
  <tr>
   <td class="eqn">**A<sub>body</sub>**** = C(&#968;) A<sub>earth</sub>**</td>
   <td class=eqnNum>(Eqn. 4)</td>
  </tr>
 </table> 

where A<sub>earth</sub> and A<sub>body</sub> are of the form [x y]<sup>T</sup> and:

 <table class="eqn">
  <tr>
   <td class="eqn">[![](images/image005.jpg)](images/image005.jpg)</td>
   <td class="eqnNum">(Eqn. 5)</td>
  </tr>
  <tr>
   <td class="eqn">[![](images/image007.jpg)](images/image007.jpg)</td>
   <td class="eqnNum">(Eqn. 6)</td>
  </tr>
 </table> 

All other relationships included in this discussion can be similarly mapped to a diagram of the rotation. The analysis also extends naturally to three dimensions. If A<sub>earth</sub> and A<sub>body</sub> are of the form [x y z]<sup>T</sup>, then:

 <table class="eqn">
  <tr>
   <td class="eqn"> 

[![](images/image009.jpg)](images/image009.jpg)

   </td>
   <td class="eqnNum"> 

(Eqn. 7)

   </td>
  </tr>
  <tr>
   <td class="eqn"> 

[![](images/image011.jpg)](images/image011.jpg)

   </td>
   <td class="eqnNum"> 

(Eqn. 8)

   </td>
  </tr>
 </table> 

We will use the three dimensional form in the remainder of this discussion. In both two and three dimensional cases, C(&#968;) and C(-&#968;) are known as _rotation matrices._

 Notice that C(&#968;) is the transpose of C(-&#968;), and vice-versa: C(&#968;)<sup>T</sup> = C(-&#968;). This is a special property of all rotation matrices. You can reverse the sense of rotation simply by taking the transpose of the original matrix.

 <table class="eqn">
  <tr>
   <td class="eqn"> 

**C(&#968;) C(-&#968;) = I<sub>3x3</sub>**

   </td>
   <td class="eqnNum"> 

(Eqn. 9)

   </td>
  </tr>
 </table> 

 Where I<sub>3x3</sub> is simply the identity matrix:

 <table class="eqn">
  <tr>
   <td class="eqn"> 

[![](images/image013.jpg)
   <td class="eqnNum"> 

(Eqn. 10)

   </td>
  </tr>
 </table> 

This also implies that the inverse of a rotation matrix is simply its own transpose:

 <table class="eqn">
  <tr>
   <td class="eqn"> 

**C(&#968;)<sup>-1</sup> = C(&#968;)<sup>T</sup>**

   </td>
   <td class="eqnNum"> 

(Eqn. 11)

   </td>
  </tr>
 </table> 

Similar relationships hold for rotations in the X-Z (about the Y axis) plane:

[![](images/image014.jpg)](images/image014.jpg)

Figure 5: The X-Z plane illustrates rotation about the Y axis

 <table class="eqn">
  <tr>
   <td class="eqn"> 

**x<sub>e</sub>**** = x<sub>b</sub> cos(&#952;) + z<sub>b</sub> sin(&#952;)**

   </td>
   <td class="eqnNum"> 

(Eqn. 12)

   </td>
  </tr>
  <tr>
   <td class="eqn"> 

**z<sub>e</sub>**** = - x<sub>b</sub> sin(&#952;) + z<sub>b</sub> cos(&#952;)**

   </td>
   <td class="eqnNum"> 

(Eqn. 13)

   </td>
  </tr>
  <tr>
   <td class="eqn"> 

**A<sub>earth</sub>**** = C(-&#952;) A<sub>body</sub>**

   </td>
   <td class="eqnNum"> 

(Eqn. 14)

   </td>
  </tr>
  <tr>
   <td class="eqn"> 

**A<sub>body</sub>**** = C(&#952;) A<sub>earth</sub>**<sup> </sup>

   </td>
   <td class="eqnNum"> 

(Eqn. 15)

   </td>
  </tr>
  <tr>
   <td class="eqn"> 

[![](images/image016.jpg)](images/image016.jpg)

   </td>
   <td class="eqnNum"> 

(Eqn. 16)

   </td>
  </tr>
  <tr>
   <td class="eqn"> 

[![](images/image018.jpg)](images/image018.jpg)

   </td>
   <td class="eqnNum"> 

(Eqn. 17)

   </td>
  </tr>
 </table> 

and for rotations in the Z-Y (about the X axis) plane:

[![](images/image019.jpg)](images/image019.jpg)

Figure 6: The Y-Z plane illustrates rotation about the X axis

 <table class="eqn">
  <tr>
   <td class="eqn"> 

**y<sub>e</sub> = y<sub>b</sub> cos(&#934;) - z<sub>b</sub> sin(&#934;)**

   </td>
   <td class="eqnNum"> 

(Eqn. 18)

   </td>
  </tr>
  <tr>
   <td class="eqn"> 

**z<sub>e</sub>**** = y<sub>b</sub> sin(&#934;) + z<sub>b</sub> cos(&#934;)**

   </td>
   <td class="eqnNum"> 

(Eqn. 19)

   </td>
  </tr>
  <tr>
   <td class="eqn"> 

**A<sub>earth</sub>**** = C(-&#934;) A<sub>body</sub>**

   </td>
   <td class="eqnNum"> 

(Eqn. 20)

   </td>
  </tr>
  <tr>
   <td class="eqn"> 

**A<sub>body</sub>**** = C(&#934;) A<sub>earth</sub>**

   </td>
   <td class="eqnNum"> 

(Eqn. 21)

   </td>
  </tr>
  <tr>
   <td class="eqn"> 

[![](images/image021.jpg)
   <td class="eqnNum"> 

(Eqn. 22)

   </td>
  </tr>
  <tr>
   <td class="eqn"> 

[![](images/image023.jpg)](images/image023.jpg)

   </td>
   <td class="eqnNum"> 

(Eqn. 23)

   </td>
  </tr>
 </table> 

Phi, Theta and Psi (&#934;, &#952; and &#968;) rotations <u>in sequence</u> can map a point in any right-hand-rule (RHR) 3-dimensional space into any other RHR 3-dimensional space.

A rotation from earth by body frame about Z, then Y then X axes (the &#8220;aerospace&#8221; sequence) is represented by:

 <table class="eqn">
  <tr>
   <td class="eqn"> 

[![](images/image025.jpg)](images/image025.jpg)

   </td>
   <td class="eqnNum"> 

(Eqn. 24)

   </td>
  </tr>
 </table> 

The composite rotation matrix is computed simply by multiplying the three individual matrices in the specified order. Consistent with the discussion above, the inverse of this expression is:

 <table class="eqn">
  <tr>
   <td class="eqn"> 

[![](images/image027.jpg)<a.

   </td>
   <td class="eqnNum"> 

(Eqn. 25)

   </td>
  </tr>
 </table> 

 Collectively, &#934;, &#952; and &#968; are known as **_Euler angles_**. You may also see &#934;, &#952; and &#968; referred to as &#8220;roll&#8221;, &#8220;pitch&#8221; and &#8220;yaw&#8221; respectively. The subscript &#8220;RPY&#8221; in the expression above refers to roll-pitch-yaw, and &#8220;YPR&#8221; refers to yaw-pitch-roll.

## Variants on Euler Angles

Euler angles are sometimes sub-divided into &#8220;Tait-Bryan&#8221; angles (in which rotations occur about all three axes) and &#8220;Proper&#8221; Euler angles (in which the first and third axes of rotation are the same). Regardless of which type you use, it is important to specify the order of the rotations &#8211; which IS significant. In the table below, the right-most rotation is performed first, consistent with the matrix operations that will be required to implement the rotation. Possible variants are:

 <table border="1" cellspacing="0" cellpadding="0">
  <tr>
   <td width="108" valign="top"> 

**Alpha**

   </td>
   <td width="108" valign="top"> 

**Angles**

   </td>
   <td width="216" colspan="2" valign="top"> 

**Comments**

   </td>
  </tr>
  <tr>
   <td width="108" valign="top"> 

YRP

   </td>
   <td width="108" valign="top"> 

&#968;-&#934;-&#952;

   </td>
   <td width="108" rowspan="6" valign="top"> 

Tait-Bryan angles

(AKA Nautical or Cardan angles)

   </td>
   <td width="108" rowspan="12" valign="top"> 

All of these are sometimes referred to simply as &#8220;Euler Angles&#8221;

   </td>
  </tr>
  <tr>
   <td width="108" valign="top"> 

YPR

   </td>
   <td width="108" valign="top"> 

&#968;-&#952;-&#934;

   </td>
  </tr>
  <tr>
   <td width="108" valign="top"> 

PYR

   </td>
   <td width="108" valign="top"> 

&#952;-&#968;-&#934;

   </td>
  </tr>
  <tr>
   <td width="108" valign="top"> 

PRY

   </td>
   <td width="108" valign="top"> 

&#952;-&#934;-&#968;

   </td>
  </tr>
  <tr>
   <td width="108" valign="top"> 

RYP

   </td>
   <td width="108" valign="top"> 

&#934;-&#968;-&#952;

   </td>
  </tr>
  <tr>
   <td width="108" valign="top"> 

RPY

   </td>
   <td width="108" valign="top"> 

&#934;-&#952;-&#968;

   </td>
  </tr>
  <tr>
   <td width="108" valign="top"> 

RYR

   </td>
   <td width="108" valign="top"> 

&#934;-&#968;-&#934;

   </td>
   <td width="108" rowspan="6" valign="top"> 

Proper Euler Angles

   </td>
  </tr>
  <tr>
   <td width="108" valign="top"> 

RPR

   </td>
   <td width="108" valign="top"> 

&#934;-&#952;-&#934;

   </td>
  </tr>
  <tr>
   <td width="108" valign="top"> 

PYP

   </td>
   <td width="108" valign="top"> 

&#952;-&#968;-&#952;

   </td>
  </tr>
  <tr>
   <td width="108" valign="top"> 

PRP

   </td>
   <td width="108" valign="top"> 

&#952;-&#934;-&#952;

   </td>
  </tr>
  <tr>
   <td width="108" valign="top"> 

YRY

   </td>
   <td width="108" valign="top"> 

&#968;-&#934;-&#968;

   </td>
  </tr>
  <tr>
   <td width="108" valign="top"> 

YPY

   </td>
   <td width="108" valign="top"> 

&#968;-&#952;-&#968;

   </td>
  </tr>
 </table> 

A full discussion of Euler angles is beyond the scope of this article. But some key points you need to take away are:

*   Again, order of rotation matters!
*   There almost as many notations for Euler angles as the references in which they appear. Be specific in _you_r notation.
*   There may be multiple Euler angle combinations which map to the same physical rotation. They are not unique.
*   There are typically limits on the range of Euler rotation for each axis (+/- &#960; or +/- &#960;/2). These affect how the total rotation is spread across the three angles. They also tend to introduce discontinuities when Euler angles are computed over time.
*   Each Euler triad will map to 3x3 rotation matrix (which IS unique) in a manner similar to that shown in Equations 24 and 25 above. 

## Summary

If you define a &#8220;reference orientation&#8221; for any object, then you can define its current orientation as some rotation relative to that reference. Tracking orientation over time is then equivalent to tracking rotation from that reference over time. Because Euler angles are relatively easy to visualize, they enjoyed early popularity in a number of fields. 

Rotation matrices don&#8217;t require a master&#8217;s degree to be able to use them. Anyone with a college freshman geometry class under their belt can figure them out. They don&#8217;t have the ambiguities associated with Euler angles, and can be found at the heart of many algorithms. But you need 9 numbers for each rotation in this form. That can chew up a lot of storage. A better representation is the &#8220;quaternion&#8221;, which is explored in <a href="OrientationPart2.html">Representing Orientation: Part 2](images/image027.jpg).

## References:

1.  Quaternions and Rotation Sequences, Jack B. Kuipers, Princeton University Press, 1999
2.  [Euler Angles](http://demonstrations.wolfram.com/EulerAngles/) from the [Wolfram Demonstrations Project](http://demonstrations.wolfram.com/) by Frederick W. Strauch
3.  Diversified Redundancy in the Measurement of Euler Angles Using Accelerometers and Magnetometers, Chirag Jagadish and Bor-Chin Chang, Proceedings of the 46<sup>th</sup> IEEE Conference on Decision and Control, Dec. 2007
4.  [Euler Angles at Wikipedia](http://en.wikipedia.org/wiki/Euler_angles)
<p>Continue to [**Rotations and Orientation: Part 2**](OrientationPart2.html).
<p>
</body></html>

