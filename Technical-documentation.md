## Library

This adapter uses the [ecovacs-deebot.js](https://github.com/mrbungle64/ecovacs-deebot.js) library. Follow [this link](https://github.com/mrbungle64/ecovacs-deebot.js/wiki) for further information.

## Controls

| ioBroker | command | vacBotCommand | arguments / value list |
| ------- | ------- | ------- | --------- |
| charge | charge | Charge | |
| clean | clean | Clean	| |
| customArea | customArea | CustomArea | `action`=`start`, area (`x1,y1,x2,y2`), number of cleanings [`1`,`2`] |
| customArea_cleanings | | - | number of cleanings [`1`,`2`] | 
| edge | edge | Edge | |
| pause | pause | Pause | |
| playSound | playSound | PlaySound | |
| spot | spot | Spot | |
| spotArea | spotArea | SpotArea | `action`=`start`, areas (comma separated) |
| spotArea_`0`-`9` | spotArea | SpotArea | `action`=`start`, area [`0`-`9`] |
| stop | stop | Stop | |
| waterLevel | SetWaterLevel | SetWaterLevel | [`1-4`] |

## Infos

| command | arguments | linked event(s) |
| ------- | --------- | --------- |
| GetCleanState | | CleanReport |
| GetChargeState | | ChargeState |
| GetBatteryState | | BatteryInfo |
| GetLifeSpan | [`filter`, `side_brush`, `main_brush`] | LifeSpan_filter, LifeSpan_side_brush, LifeSpan_main_brush |
| GetWaterLevel | | WaterLevel |
| GetWaterBoxInfo | | WaterBoxInfo |

## Events

| event | data type | value list/range | displayed |
| ------- | --------- | --------- | --------- |
| CleanReport | string | [`auto`, `stop`, `pause`, `edge`, `spot`, `spot_area`] | same |
| ChargeState | string | [`returning`, `charging`, `idle`] | same |
| BatteryInfo | number | [`0-100`] | [`0-100`] % |
| LifeSpan_filter | number | [`0-100`] | [`0-100`] % |
| LifeSpan_main_brush | number | [`0-100`] | [`0-100`] % |
| LifeSpan_side_brush | number | [`0-100`] | [`0-100`] % |
| WaterLevel | number | [`1-4`] | [`low`,`medium`,`high`,`max`] |
| WaterBoxInfo | boolean | [`0`,`1`] | [`true`,`false`] |