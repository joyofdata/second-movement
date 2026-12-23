Fork of [SensorWatch Pro](https://www.crowdsupply.com/oddly-specific-objects/sensor-watch-pro) framework [second-movement](https://github.com/joeycastillo/second-movement) for the purpose of developing a sun/moon compass watch face complication.

- [sun_moon_compass_face.h](https://github.com/joyofdata/second-movement/blob/main/watch-faces/complication/sun_moon_compass_face.h)
- [sun_moon_compass_face.c](https://github.com/joyofdata/second-movement/blob/main/watch-faces/complication/sun_moon_compass_face.c)

(This watch face complication has been merged into main of the parent project.)

![sun/moon compass watch face complication](photo_2026-11-22_09-04-57.jpg)

- CPS = Compass
- SL = Sol / Luna
- Imagine an analog clock face with minute marks from 0 to 59:
   - 38: Point the 0 at the sun, then North is at minute mark 38.
   - 3: Point the 0 at the moon, then North is at minute mark 3.
   - 46: Number of seconds until next calculation.
 - Correct calculation depends on:
   - Time
   - Timezone
   - Location (Lon/Lat set with Sunrise/Sunset watch face)
