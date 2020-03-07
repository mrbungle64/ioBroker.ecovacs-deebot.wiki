comma-separated list of either 4 or 5 numeric values:
* 4 values:
  * without optional value for number of cleanings
    * `x1,y1,x2,y2` (e.g. `-3975,2280,-1930,4575`)
    * number of cleanings = [[customArea_cleanings]]
* 5 values:
  * including number of cleanings
    * `x1,y1,x2,y2,cleanings` (e.g. `-3975,2280,-1930,4575,2`)
    * number of cleanings has to be `1` or `2`
    * [[customArea_cleanings]] is set to number of cleanings
* a value of `1000` seems to be the distance of approximately 1 meter