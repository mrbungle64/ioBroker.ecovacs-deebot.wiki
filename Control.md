## Control

### buttons

* see [[buttons]]

### Area/zone cleaning

#### SpotArea

* spot areas are named with letters in the mobile app
    * in the adapter they are mapped to a number:
        * `A` = `0`
        * `B` = `1`
        * etc.
* `spotArea`: comma-separated list of numbers
    * starting by `0` (e.g. `1,3` = areas `B` and `D`) for areas to be cleaned
* the number of buttons (`spotArea_0-9`) can be configured in the Adapter Configuration

#### CustomArea

* comma-separated list of either 4 or 5 numeric values
  * 4 values:
    * without optional value for number of cleanings
      * `x1,y1,x2,y2` (e.g. `-3975,2280,-1930,4575`)
      * number of cleanings = [[customArea_cleanings]]
  * 5 values:
    * including number of cleanings (has to be 1 or 2)
      * `x1,y1,x2,y2,cleanings` (e.g. `-3975,2280,-1930,4575,2`)
      * [[customArea_cleanings]] is set to number of cleanings
  * a value of `1000` seems to be the distance of approximately 1 meter

#### WaterLevel

* Control and display water level (`low`, `medium`, `high` and `max`)