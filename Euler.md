The calculation of Euler angles from quaternions can be accomplished in multiple equivalent ways.
Since rowan attempts to support a very broad range of different Euler (and Tait-Bryan) angle conventions, the algorithm it employs is the conversion of a quaternion to a matrix, followed by a suitable manipulation of the matrix entries.
This logic in the rowan/to\_euler method requires handling each convention correctly.
[This Mathematica notebook](files/Euler.nb) contains the necessary equations to see how each matrix entry relates to the Euler angles in a given convention.
