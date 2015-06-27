## On rising/setting methods

Organization: 

* There's a fundamental private method `_calc_riseset()` which calculates previous/next/nearest rise/set of arbitrary targets
* The generic methods `calc_rise()` and `calc_set()` call the private method `_calc_riseset()` after interpreting how to do so, given the previous/next/nearest choice
 * I named these methods `calc_rise()`/`calc_set()` rather than simply `rise()`/`set()` because I wanted a clearly distinguished name from a public method called `set` as is used by many packages as a setter method (rather than a method to "calculate the set time"). Alternative names could be `rise_time()` and `set_time()`, but I think `set_time` is also ambiguous as a method that may "set the time"
* `_calc_riseset()` does three things:
 * Calls `altaz()` which makes an array of times and altitudes over the previous/next 24 hours (the transformation to Alt/Az coords is the most computationally expensive step, so the number of points computed can be chosen to adjust the speed/precision of the calculation)
 * Calls `_horiz_cross()` which finds two times nearest to the horizon crossing (where horizon can be set to non-zero angles)
 * Calls `_two_point_interp()` which does a linear interpolation between the two limiting times found by `_horiz_cross()` to find the time when the target crosses the horizon
