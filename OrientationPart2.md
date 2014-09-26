<HTML>
<HEAD>
</HEAD>
<BODY>

# Rotations and Orientation: Part 2

## Axis &amp; Angle

At the end of [Rotations and Orientation: Part 1](OrientationPart1.html), we alluded to the fact that there might be more efficient ways of describing rotations.  Let's start with the rotation of a simple rigid body (in this case a cylinder) as shown in Figure 1.  Here, the cylinder is rotated such that a point on it's surface originally at "A" is rotated to point "B" in space.</p>
<center>

[![](images/rotation0.png)](images/rotation0.png)

Figure 1: Rotation of a rigid body such that a reference point moves from "A" to "B"

</center> 

For this simple case, We've kept the axis of rotation along the vertical axis of the cylinder as shown in Figure 2. But that is not a requirement for the underlying mathematics to work. So long as we have a rigid body, we can always describe the rotation in the manner that follows.

<center>

[![](images/rotation1.png)](images/rotation1.png)

Figure 2: Overlay of Cartesian Coordinates onto System of Figure 1

</center>

Figure 3 deals with the same rotation, but focuses on the fact that we have a rotation plane that is perpendicular with the axis of rotation. The movement of the cylinder is a rotation equal of angle &alpha;, about the axis of rotation, where the point of interest is constrained to lie within the rotation plane.

<center>

[![](images/rotation2.png)](images/rotation2.png)

Figure 3: Looking at Just the Rotation Plane and Axis of Rotation

</center>

The rotation is fully described by the three components of the normalized rotation axis and the rotation angle &alpha;, which may be in radians or degrees, depending upon the system in use. 

## Applicability to Graphics Engines

The OpenGL ES graphics programming library is targeted at portable devices. In OpenGL ES, you build up 3 dimensional objects as a collection of triangles, which can then be offset and/or rotated to change perspective. As an example, our cylinder might be crudely drawn as shown in Figure 4.

<center>

[![](images/cylinder.gif)](images/cylinder.gif)

Figure 4: OpenGL ES Drawing of a Cylinder

</center>

In this case, We've modeled the top and bottom of the cylinder with 6 triangles each, and the other side is modeled using a total of 16 triangles arranged in a strip. OpenGL ES is optimized to draw such structures efficiently, and it is possible to then "render" textures onto the drawn surfaces. What's really neat is that once drawn, we get a reasonable approximation of the cylinder of Figure 1 simply by doing a -30 degrees rotation about the Z axis (presumed to be out of the page) using a single OpenGL ES instruction:

<center>gl.glRotatef(-30.0f, 0.0f, 0.0f, 1.0f);</center>

## <a id="quaternions">Quaternions</a>

### Introduction

At this point, you're probably thinking: "Yeah, that makes sense, but how does it work at the math level?" This is the where we need to introduce the concept of a **quaternion**. 
Conceptually, a quaternion encodes the same axis and angle as above. But for mathematical reasons it deals with 1/2 of the rotation angle as shown below.

<center>

[![](images/rotation3.png)](images/rotation3.png)

Figure 5: System of Figure 4 in Terms of Quaternion Components

</center>

Before overwhelming you with the underlying math, you should know that unless you are planning to implement your own quaternion utility library, you only need to know a few key points:

1.  It takes four numbers to fully describe a quaternion (commonly q0 through q3).
2.  Not all quaternions are rotation quaternions.  Rotation quaternions have unit length. The discussion below will be restricted to rotation quaternions.
3.  These same rotations can be described using Euler angles, rotation matrices, etc. as discussed in the previous posting. It is possible (and common) to translate between formats and use multiple formats.    Rotation matrices have the advantage of always being unique.  Euler angles are subject to gimbal lock, and should not be used for internal calculations (only input/output of results).
4.  You can rotate a vector **V** using a quaternion q using the equation: **W** = q**V**q* (quaternion products and complex conjugates are defined later)
5.  A sequence of rotations represented by quaternions q1 followed by q2 can be collapsed into a single rotation simply by computing the quaternion product q=q2q1 and then appling the rotation operator as above. 

### Mathematical Details

We will be presenting the mathematical definition first, and without proof. If you really, REALLY want to know the underlying theory, let me suggest that you pick up a copy of Jack Kuiper's excellent text: Quaternions and Rotation Sequences. This appears to be (by far) the most extensive treatment on the topic, even while remaining very readable.

Notice that rotation quaternions deal with **&alpha;/2**, not &alpha;. We can define a rotation quaternion "q" in one of several equivalent fashions

 <table  class="eqn" >
  <tr>
   <td  class="eqn">q = (q0, q1, q2, q3)
   </td>
   <td  class="eqnNum">(Eqn.1)
   </td>
  </tr>
  <tr>
   <td  class="eqn">q = q0 + q, where q = iq1 + jq2 + kq3
   </td>
   <td  class="eqnNum">(Eqn. 2)
   </td>
  </tr>
  <tr>
   <td  class="eqn">q = cos(&alpha;/2) + **u** sin(&alpha;/2), where **u** is the vector axis of rotation
   </td>
   <td  class="eqnNum">(Eqn. 3)
   </td>
  </tr>
 </table> 

In this discussion, use the quaternion form where q0 = cos(&alpha;/2). Some texts will reorder the quaternion components so that the vector portion **q** is contained in q0-2 and q3 = cos(&alpha;/2). Be sure you understand which form your text/software library supports.

Quaternions are a form of hyper-complex number where instead of a single real and single imaginary component, we have one real and THREE imaginary components (i, j &amp; k). Rules for these imaginary components are:

 <table   class="eqn">
  <tr>
   <td  class="eqn">i<sup>2</sup> = j<sup>2</sup> = k<sup>2</sup> = ijk = -1
   </td>
   <td  class="eqnNum">(Eqn. 4)
   </td>
  </tr>
  <tr>
   <td  class="eqn">ij = k = -ji
   </td>
   <td  class="eqnNum">(Eqn. 5)
   </td>
  </tr>
  <tr>
   <td  class="eqn">jk = i = -kj
   </td>
   <td  class="eqnNum">(Eqn. 6)
   </td>
  </tr>
  <tr>
   <td  class="eqn">ki = j = -ik
   </td>
   <td  class="eqnNum">(Eqn. 7)
   </td>
  </tr>
 </table> 

Two quaternions, p and q, are equal to one another only if the individual components are equal. You add two quaternions by adding the individual components. If

 <table   class="eqn">
  <tr>
   <td  class="eqn">p = p0 + ip1 + jp2 + kp3; and
   </td>
   <td  class="eqnNum">(Eqn. 8)
   </td>
  </tr>
  <tr>
   <td  class="eqn">q = q0 + iq1 + jq2 + kq3
   </td>
   <td  class="eqnNum">(Eqn. 9)
   </td>
  </tr>
 </table> 

Then

 <table   class="eqn">
  <tr>
   <td  class="eqn">p + q = (p0 + q0) + i(p1+q1) + j(p2+q2) + k(p3+q3)
   </td>
   <td  class="eqnNum">(Eqn. 10)
   </td>
  </tr>
 </table> 

The addition operation commutes. That is p+q = q+p. Multiplication of a quaternion by a scalar real number is trivial, just multiply each of the four components by the scalar. Multiplication of two quaternions is NOT so trivial:

 <table   class="eqn">
  <tr>
   <td  class="eqn"> 

pq = p0q0 - **p**.**q** + p0**q** + q0**p** + **p** x **q**

   </td>
   <td  class="eqnNum">(Eqn. 11)
   </td>
  </tr>
 </table> 

Multiplying one quaternion by another quaternion results in a third quaternion. Notice that the 1st two components (p0q0 - **p**.**q**) makes up the scalar portion of the result, and the last three (p0**q** + q0**p** + **p** x **q**) comprise the vector portion. The quaternion product operation is not commutative pq&ne;qp. Order matters. Multiplication of two quaternions includes scalar, cross product and dot product terms. Unless you are writing your own quaternion library, you are likely never to use the expression above. Instead, you will use a function that does the quaternion multiplication for you.

The complex conjugate of

 <table   class="eqn">
  <tr>
   <td  class="eqn">q = q0 + iq1 + jq2 + kq3 is q* = q0 - iq1 - jq2 - kq3
   </td>
   <td  class="eqnNum">(Eqn. 12)
   </td>
  </tr>
 </table> 

Related to this, we have

 <table  class="eqn">
  <tr>
   <td  class="eqn">(pq)* = q*p*
   </td>
   <td  class="eqnNum">(Eqn. 13)
   </td>
  </tr>
  <tr>
   <td  class="eqn">q+q* = 2q0
   </td>
   <td  class="eqnNum">(Eqn. 14)
   </td>
  </tr>
  <tr>
   <td  class="eqn">q<sup>-1</sup> = q* for any unit quaternion
   </td>
   <td  class="eqnNum">(Eqn. 15)
   </td>
  </tr>
 </table> 

Eqn. 15 is interesting. If you think of a quaternion as a rotation operator, it says you can reverse the sense of rotation by inverting the axis of rotation. Given our usual standard of using the Right Hand Rule to describe the polarity of rotations, this makes perfect sense. Reversing the direction of the axis is equivalent to reversing the direction of rotation.

Another interesting take on the above is that rotation quaternions are not unique:

 <table  class="eqn">
  <tr>
   <td  class="eqn">q = -q
   </td>
   <td  class="eqnNum">(Eqn. 16)
   </td>
  </tr>
 </table> 

Any rotation quaternion can be multiplied by -1 and still result in the same rotation! That's because we reversed both the angle AND the axis of rotation (which then cancel each other). 
It is conventional therefore to remove the ambiguity by negating a rotation quaternion if its scalar component is negative.

## Why do we care?

At this point, you are surely wondering why in the world you might, or might not, choose to use quaternions instead of rotation matrices. Here's a brief summary of the pros and cons:

 <table>
	 <thead>
  <tr>
   <th>**Topic**
   </th>
   <th>**Quaternion**
   </th>
   <th>**Rotation Matrix**
   </th>
  </tr>
  </thead>
  <tr>
   <td>Storage
   </td>
   <td>Requires **16 bytes** of storage in single precision floating point (4 elements at 4 bytes each)
   </td>
   <td>Requires **36 bytes** of storage (9 elements at 4 bytes each)
   </td>
  </tr>
  <tr>
   <td>Computation (for 2 sequential rotations)
   </td>
   <td>4 elements each requiring 4 multiplies and 3 additions =** 28 operations**
   </td>
   <td>9 elements, each requiring 3 multiplies and 2 additions = **45 operations**
   </td>
  </tr>
  <tr>
   <td>Vector rotation
   </td>
   <td>Rotating a vector by pre- and post-multiplication of quaternion requires **52 operations**
   </td>
   <td>Rotating a vector via rotation matrix requires **15 operations** (3 elements each requiring 3 multiplies and 2 additions)
   </td>
  </tr>
  <tr>
   <td>Discontinuities
   </td>
   <td>Generally, we force the scalar part of the quaternion to be positive, which can cause a discontinuity in the rotation axis (it flips).
   </td>
   <td>None
   </td>
  </tr>
  <tr>
   <td>Ease of Understanding
   </td>
   <td>Generally takes a lot of study to understand the details
   </td>
   <td>Easily understood by most engineers
   </td>
  </tr>
  <tr>
   <td>Conversion
   </td>
   <td>From rotation matrix =
 <table>
  <tr>
   <td>m11
   </td>
   <td>m12
   </td>
   <td>m13
   </td>
  </tr>
  <tr>
   <td>m21
   </td>
   <td>m22
   </td>
   <td>m23
   </td>
  </tr>
  <tr>
   <td>m31
   </td>
   <td>m32
   </td>
   <td>m33
   </td>
  </tr>
 </table> 
    we have:

q0 = 0.5 sqrt(m11 + m22 + m33 + 1)

q1 = (m32 - m23) / (4q0)

q2 = (m13 - m31) / (4q0)

q3 = (m21 - m12) / (4q0) (Eqn. 17)
   </td>
   <td>RM =
 <table>
  <tr>
   <td>2q0<sup>2</sup> - 1 + 2q1<sup>2</sup>
   </td>
   <td>2q1q2 - 2q0q3
   </td>
   <td>2q1q3 +2q0q2
   </td>
  </tr>
  <tr>
   <td>2q1q2 + 2q0q3
   </td>
   <td>2q0<sup>2</sup> - 1 + 2q2<sup>2</sup>
   </td>
   <td>2q2q3 - 2q0q1
   </td>
  </tr>
  <tr>
   <td>2q1q3 - 2q0q2
   </td>
   <td>2q2q3 + 2q0q1
   </td>
   <td>2q0<sup>2</sup> -1 + 2q3<sup>2</sup>
   </td>
  </tr>
 </table> 

(Eqn. 18)

   </td>
  </tr>
 </table> 

Equations 17 and 18 are consistent with regards to direction of rotation.  If instead of rotating a vector in a fixed frame of reference, you rotate the frame of reference itself, then need to use the transpose of Eqn. 18 and invert q1, q2 and q3 in Eqn. 17.
 <p>Returning to the quaternion rotation operator **W** = q**V**q*, note that **V** needs to be expressed as a quaternion of the form [0, vx, vy, vz], and the multiplications are quaternion multiplies as defined in Eqn. 11. q* is the complex conjugate defined in Eqn. 12.

If you do a lot of graphics or sensor fusion work, you will probably find yourself constantly switching between the various representations we've considered. You'll find it useful to remember a couple of identities from your high school geometry course:

 <table>
  <tr>
   <td>The Dot Product
   </td>
   <td> 

**u** . **v** = | **u** | |** v** | cos &alpha; (Eqn. 19)

If both **u** and **v** are unit vectors, then:

**u** . **v** = cos &alpha; (Eqn. 20)

   </td>
   <td>![](images/dot_product.png)
   </td>
  </tr>
  <tr>
   <td>The Cross Product
   </td>
   <td> 

**u** x** v** = | **u** | |** v** | sin &alpha;** n** (Eqn. 21)

where n is a unit vector perpendicular to the plane containing **u** and** v** (the polarity of **n** follows the right hand rule).

If both **u** and **v** are unit vectors, then:

**n** = **u** x **v** / (sin &alpha;) (Eqn. 22)

   </td>
   <td>![](images/cross_product.png)
   </td>
  </tr>
 </table> 

If you've been paying attention, you will see that &alpha; is the rotation of **u** into **v** about the axis of rotation defined by **u** x **v. **See! It's simple! Axis and angle!

## References:

1.  Quaternions and Rotation Sequences, Jack B. Kuipers, Princeton University Press, 1999
2.  [Euler Angles](http://demonstrations.wolfram.com/EulerAngles/) from the [Wolfram Demonstrations Project](http://demonstrations.wolfram.com/) by Frederick W. Strauch
3.  Diversified Redundancy in the Measurement of Euler Angles Using Accelerometers and Magnetometers, Chirag Jagadish and Bor-Chin Chang, Proceedings of the 46<sup>th</sup> IEEE Conference on Decision and Control, Dec. 2007
4.  [Euler Angles at Wikipedia](http://en.wikipedia.org/wiki/Euler_angles)
5.  [Orientation Representations: Part 1](OrientationPart1)
<p>Continue to [**Simple Algorithms**](simple_algorithms).
<p>

<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br /><span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">Rotations and Orientation: Part 2</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="https://community.freescale.com/community/the-embedded-beat/blog/2013/01/22/orientation-representations-part-2" property="cc:attributionName" rel="cc:attributionURL">Freescale Semiconductor</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a>.
</body></html>

