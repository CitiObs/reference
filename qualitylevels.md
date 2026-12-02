

- **With a `quality_level` property:** the observation has been processed with
  the FILTER method, and the value (A, B or C) is the result.
- **Without a `quality_level` property:** it is not known whether any quality
  control has been applied to the observation.

## Quality level A (basic)

Quality level A is the starting level. Every hourly PM2.5 observation that is
processed by FILTER gets quality level A.

- **Hourly mean:** the sensor readings are averaged to hourly means.
  `phenomenonTime` is the start of the hour, in UTC.
- **Not corrected:** no correction for humidity, no calibration against
  reference instruments and no correction factor has been applied.

Observations that fail one of the FILTER checks, or that cannot be checked
(for example because there are too few nearby sensors or too little data),
**keep quality level A**.

## Quality level B (FILTER)

Every hour, FILTER checks the last 30 days of hourly PM2.5 data from each sensor.
An observation gets **quality level B** when it passes all of these checks:

1. **Range check:** the value is between 0 and 1000 µg/m³.
2. **Constant value check:** the sensor is not stuck. Over an 8-hour window the
   values vary by more than 0.1 µg/m³.
3. **Temporal outlier check:** the value is not an outlier compared with the
   sensor's own data from the previous 7 days (168 h).
4. **Spatial outlier check:** the value is consistent with nearby sensors
   (at least 1 within 3 km, or at least 2 within 30 km).
5. **Spatial correlation check:** over the last 30 days the sensor correlates
   with its nearby sensors at least as well as expected for that distance and
   season (the expected correlation is relaxed by 25 %). This needs more than
   90 overlapping hourly values, and either 1 such neighbour within 3 km or
   2 within 30 km.

Observations that fail a check, or cannot be checked (for example too few
neighbours or too little data), keep **quality level A**.

## Quality level C (spatial similarity)

Quality level C is given when an observation has quality level B and also
passes the spatial similarity test: its absolute level agrees with nearby
reference instruments within 30 km over the last 7 days.

Level C is currently not assigned, because no reference instruments are
available for this test.

## Reference

Hassani, A., Salamalikis, V., Schneider, P., Stebel, K., Castell, N., 2025.
A scalable framework for harmonizing, standardization, and correcting
crowd-sourced low-cost sensor PM2.5 data across Europe.
*Journal of Environmental Management* 380, 125100.
https://doi.org/10.1016/j.jenvman.2025.125100
