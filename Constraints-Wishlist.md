When planning observations of your favorite targets, what constraints do you consider?

Constraints request list: 
* Altitude constraints (i.e. imposed by telescope)
  * i.e.: above 10 deg and below 85 deg altitude
* Nighttime constraints
  * i.e.: between civil/nautical/astronomical (-6/-12/-18 deg) twilights
* Airmass constraints
  * i.e.: observable between airmass of 1 and 2
* Moon separation
  * i.e.: Moon must be separated from target by >30 deg 
* Moon illumination fraction
  * i.e.: Moon illumination fraction must be <0.5
* (Solar system) moon-planet separation
  * Use jplephem to get coordinates for moons and planets at particular times (use case: observe Titan).
* Standard star availability
  * Given a catalog?
* Generalized periodic events
  * Inputs: epoch (`t0`), period, event duration. (can be useful for eclipsing binaries, transiting exoplanets, variable stars...)
  * Ability to specify constraint in terms of *phase*