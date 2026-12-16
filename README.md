# Flight Nav

Offline GPS readout for a window seat: moving map, ground speed, track, altitude, and distance, bearing and arrival time to a chosen airport (Incheon by default).

Open the page once while online, allow location, then add it to the Home Screen. After that it opens with no connection. Everything is in `index.html`; `sw.js` keeps it cached.

Flat map and 3D globe views. Helsinki to Seoul has Finnair's two usual routings around Russian airspace built in (south via Central Asia, north over the Pole) as approximate waypoints; the app follows whichever one the flight is on. Other city pairs use the straight great-circle line.

A journey of several flights can be tracked end to end: the app works out which leg you are on, whether you are parked at an airport or flying, how much connection time is left, and where you will be at a chosen clock time.

Not for real navigation.

## Data and libraries bundled in the page

- Airports: [OurAirports](https://ourairports.com/data/) (public domain); time zones from [OpenFlights](https://openflights.org/data.php) (Open Database License)
- Map: [Natural Earth](https://www.naturalearthdata.com/) via [world-atlas](https://github.com/topojson/world-atlas)
- [d3-geo](https://github.com/d3/d3-geo) and [topojson-client](https://github.com/topojson/topojson-client) (ISC)
- [B612](https://b612-font.com/) typeface (SIL Open Font License)
