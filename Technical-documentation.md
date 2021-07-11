## Notice

**This page is outdated**

## Library

This adapter uses the [ecovacs-deebot.js](https://github.com/mrbungle64/ecovacs-deebot.js) library. Follow [this link](https://github.com/mrbungle64/ecovacs-deebot.js/wiki) for further information.

## Controls

| ioBroker | command | [vacBotCommand](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/vacBotCommand) | arguments / value list |
| ------- | ------- | ------- | --------- |
| [[charge]] | charge | Charge | |
| [[clean]] | clean | Clean	| |
| [[customArea]] | customArea | CustomArea | `action`=`start`, area (`x1,y1,x2,y2`), number of cleanings [`1`,`2`] |
| customArea_cleanings | - | - | number of cleanings [`1`,`2`] | 
| [[edge]] | edge | Edge | |
| [[pause]] | pause | Pause | |
| [[playSound]] | playSound | PlaySound | |
| [[spot]] | spot | Spot | |
| [[spotArea]] | spotArea | SpotArea | `action`=`start`, areas (comma separated) |
| spotArea_[`0`-`9`] | spotArea | SpotArea | `action`=`start`, area [`0`-`9`] |
| [[stop]] | stop | Stop | |
| [[waterLevel]] | SetWaterLevel | SetWaterLevel | [`1-4`] |

## Infos

| command | arguments | linked event(s) |
| ------- | --------- | --------- |
| [GetCleanState](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/GetCleanState) | | CleanReport |
| [GetChargeState](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/GetChargeState) | | ChargeState |
| [GetBatteryState](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/GetBatteryState) | | BatteryInfo |
| [GetLifeSpan](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/GetLifeSpan) | [`filter`, `side_brush`, `main_brush`] | LifeSpan_filter, LifeSpan_side_brush, LifeSpan_main_brush |
| [GetWaterLevel](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/GetWaterLevel) | | WaterLevel |
| [GetWaterBoxInfo](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/GetWaterBoxInfo) | | WaterBoxInfo |

## Events

| event | value list/range | type | displayed |
| ------- | --------- | --------- | --------- |
| [CleanReport](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/CleanReport) | [`auto`, `stop`, `pause`, `edge`, `spot`, `spot_area`] | string | same |
| [ChargeState](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/ChargeState) | [`returning`, `charging`, `idle`] | string | same |
| [BatteryInfo](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/BatteryInfo) | [`0-100`] | number | [`0-100`] % |
| LifeSpan_filter | [`0-100`] | number | [`0-100`] % |
| LifeSpan_main_brush | [`0-100`] | number | [`0-100`] % |
| LifeSpan_side_brush | [`0-100`] | number | [`0-100`] % |
| [WaterLevel](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/WaterLevel) | [`1-4`] | number | [`low`,`medium`,`high`,`max`] |
| [WaterBoxInfo](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/WaterBoxInfo) | [`0`,`1`] | boolean | [`true`,`false`] |
| [DustBoxInfo](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/DustBoxInfo) | [`0`,`1`] | boolean | [`true`,`false`] |