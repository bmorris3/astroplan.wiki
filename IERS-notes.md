My [blog post on UT1-UTC basics](http://bmmorris.blogspot.com/2015/06/ut1-utc-and-astropy.html)

Issue on [leap seconds](https://github.com/astropy/astropy/issues/350)

Issue on [downloading/caching necessary IERS tables](https://github.com/astropy/astropy/issues/1162)

The [interpolation](https://github.com/astropy/astropy/blob/master/astropy/utils/iers/iers.py#L224) on/off the table actually occurs in [astropy/astropy/utils/iers/iers.py](https://github.com/astropy/astropy/blob/master/astropy/utils/iers/iers.py)

Some error handling off of the end of table is done in [astropy/coordinates/builtin_frames/utils.py](https://github.com/astropy/astropy/blob/master/astropy/coordinates/builtin_frames/utils.py#L82)
