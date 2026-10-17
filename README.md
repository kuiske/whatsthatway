# What's That Way

Point your phone somewhere and see the nearest city in that direction, however far away it is.

- Uses GPS (`watchPosition`) for where you are and the compass (`deviceorientation`) for where you point. Without a compass, drag around the dial.
- "In that direction" means the initial great-circle bearing to the city is within ±N° of where you point (adjustable cone). The closest such city wins; the rest of the line is listed below it.
- Find mode: search for a place (accents optional; "paris, us" narrows by country) to get its distance and bearing, how far to turn, a marked line to it on the radar, and the biggest place in each stretch of the way there. "Face it" swings the dial round to it.
- The radar is an azimuthal plot with log-scaled distance: 1 km in the middle, the antipode at the rim.
- Cities: GeoNames `cities500` (~236k places over 500 people). `cities.js` holds the 34k over 15 000 and loads first; `cities-small.js` (7.6 MB) holds the rest and loads in the background. Pick a minimum population to hide small places.

Geolocation and the compass need HTTPS;
to deploy elsewhere, upload `index.html`, `cities.js` and `cities-small.js` to any static host.
On iOS, tap "Use compass" to get the motion permission prompt.
