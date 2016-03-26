# Containers
* Currently getting "Vector" implementation working.

# Math

* Write unit tests (high priority!)
 * Heavily considering [Google Test](https://github.com/google/googletest).
* Templated Vector/Matrix/Quaternion class
 * Typedefs too
* Use a different Matrix4 inverse function (as well as Matrix4 determinant)
 * Current code is something we didn't write
* Consider moving quaternion "w" value (or "q0") to be located after x, y, z
 * ...because that's standard outside of academics
 * Matrix2Quat depends on it being first, so think about that too
 * This doesn't necessarily need to be done and can be discussed later.
* Add functions to translate/rotate/scale with matrices.
* Add function to generate a perspective matrix for OpenGL.