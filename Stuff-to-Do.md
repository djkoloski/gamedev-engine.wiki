# Everything
* Pick a unit test framework
 * Heavily considering [Google Test](https://github.com/google/googletest).
* Decide on some way of documenting code
 * Doxygen?
* After a few weeks of work and getting things to compile, reevaluate goals.

# Containers
* Currently getting "Vector" implementation working.

# Math
* Write unit tests (high priority!)
* Write function to generate OpenGL perspective matrix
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