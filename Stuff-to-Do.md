# Math

* Write unit tests (high priority!)
* Templated Vector/Matrix/Quaternion class
 * Typedefs too
* Use a different Matrix4 inverse function
 * Current code is something we didn't write
* Consider moving quaternion "w" value (or "q0") to be located after x, y, z
 * ...because that's standard outside of academics
 * Why does this matter? Using a C++11 initializer list is one reason.
 * Matrix2Quat depends on it being first, so think about that too
 * This doesn't necessarily need to be done and can be discussed
* Add functions to translate/rotate/scale with matrices