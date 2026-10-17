# What's That Way

Point your phone somewhere and see the nearest city in that direction, however far away it is.

- Uses GPS (`watchPosition`) for where you are and the compass (`deviceorientation`) for where you point. Without a compass, drag around the dial.
- "In that direction" means the initial great-circle bearing to the city is within ±N° of where you point (adjustable cone). The closest such city wins; the rest of the line is listed below it.
- The radar is an azimuthal plot with log-scaled distance: 1 km in the middle, the antipode at the rim.
- Cities: GeoNames `cities15000` (every place over 15 000 people, ~34k), baked into `cities.js` by `build_cities.py`.

Geolocation and the compass need HTTPS. Serve the folder from anything static.
On iOS, tap "Use compass" to get the motion permission prompt.
