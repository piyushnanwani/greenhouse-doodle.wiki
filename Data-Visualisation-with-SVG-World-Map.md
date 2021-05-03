## Map

* [World map SVG](https://github.com/piyushnanwani/greenhouse-doodle/blob/main/src/assets/svg/world.svg) was downloaded from the internet. And its [equivalent](https://github.com/piyushnanwani/greenhouse-doodle/blob/main/src/components/map/world-map.js) React Component was made.

## What type of visualization shown on this map?
User inputs a year and particular greenhouse gas. And based on these two parameters data is filtered and emission values of all countries are computed. And based on these emission values, maps or countries are colored.

* Coloring is set [here](https://github.com/piyushnanwani/greenhouse-doodle/blob/main/src/config/default.js)
* [Function](https://github.com/piyushnanwani/greenhouse-doodle/blob/main/src/utils/get-coloring-data.js) to compute color of countries
* Map [source code](https://github.com/piyushnanwani/greenhouse-doodle/blob/main/src/components/map/map.js)