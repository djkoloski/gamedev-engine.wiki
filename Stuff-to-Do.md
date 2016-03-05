# Math

* Oh jesus I never wrote a Matrix4 multiplication function
 * Damn
* Templated Vector/Matrix/Quaternion class
 * Typedefs too
* Different Matrix4 inverse function
* Move quaternion "w" value (or "q0") to be allocated after x, y, z
 * ...because that's standard outside of academics
 * Matrix2Quat depends on it being first, so think about that too
* Shove everything into the GE::Math namespace
* Add functions to translate/rotate/scale with matrices
* General cleanup (like, unrolling loops)
* Write unit tests