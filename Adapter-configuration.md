## Adapter configuration

### Account

| name | description |
| --- | --- |
| Email | Email address used for your Ecovacs account |
| Password | Passsword used for your Ecovacs account |
| Country code (continent) | Selection of pre-defined country codes (incl. continent) |
| Device number | Selection for the current instance if you use multiple devices |

### Standard functions

| name | description |
| --- | --- |
| Pause function (control.pause) | Enable/disable pause function |
| Resume function (control.resume) | Enable/disable pause function |
| Play a sound for locating the device (control.playSound) | Enable/disable function for playing a sound |
| Voice report for locating the device (control.playIamHere) | Enable/disable 'I am here' function |

### Experimental

| name | description |
| --- | --- |
| Display various cleaninglog values (cleaninglog) | - |
| Display dustbox status (info.dustbox) | - |
| Manually moving around (control.move) | - |
| Number of spot area cleanings (control.spotArea_cleanings) | - |
| Some further experimental features in the "control" channel | - |
| Create states for virtual boundaries | - |
| Synchronize spotArea buttons in the "control" channel | - |
| language for spot area names (OZMO 920/950/T8) | - |
| Area size for "pauseBeforeDockingChargingStation" | - |

#### Possbile values

| value | description |
| --- | --- |
| pre-selection | the default configuration for the model is used |
| enable | enable the function if it's not the default configuration |
| disable | disable the function if not in use |

### Other ...

| name | description |
| --- | --- |
| Polling interval (seconds) | - |
| Suppress "unknown" value for "map.deebotPositionCurrentSpotAreaID" state | - |
| Enable workaround for [weird battery values](https://github.com/mrbungle64/ioBroker.ecovacs-deebot/issues/34) (e.g. on Deebot 900/901) | - |
| Use alternative API call for lastCleaningMapImageURL and lastCleaningTimestamp (Ozmo 920/950) | - |