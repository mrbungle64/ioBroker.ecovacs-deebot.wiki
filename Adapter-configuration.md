## Adapter configuration

### Account

| name | description |
| --- | --- |
| Email or Ecovacs-ID | Email address or Ecovacs-ID used for your Ecovacs account |
| Password | Password used for your Ecovacs account |
| Country code (continent) | Selection of pre-defined country codes (incl. continent) |
| Device number | Selection for the current instance if you use multiple devices |
| Login | Besides Ecovacs you can also choose a yeedi login |
| Polling interval (seconds) | Polling interval for some commands to synchronize values when changed using the mobile app |

### Standard functions

| name | description |
| --- | --- |
| Pause function (control.pause) | Enable/disable pause function |
| Resume function (control.resume) | Enable/disable pause function |
| Play a sound for locating the device (control.playSound) | Enable/disable function for playing a sound |
| Voice report for locating the device (control.playIamHere) | Enable/disable "I am here" function |

### Experimental

| name | description |
| --- | --- |
| Display various cleaninglog values (cleaninglog) | Enable/disable "cleaninglog" channel |
| Display dustbox status (info.dustbox) | Enable/disable dustbox status (not available on many devices) |
| Manually moving around (control.move) | Enable/disable "control.move" channel |
| Number of spot area cleanings (control.spotArea_cleanings) | Enable/disable state for number of spot area cleanings |
| Some further experimental features in the "control" channel | Enable/disable "control.exntended" channel |
| Create states for virtual boundaries | Enable/disable virtual boundaries (currently read only) |
| Synchronize spotArea buttons in the "control" channel | Enable/disable synchronization of spotArea buttons |
| Language for spot area names (OZMO 920/950/T8) | Set language for spot area names (OZMO 920/950/T8 only) |
| Area size for "pauseBeforeDockingChargingStation" | Adjust area size for e.g. "pauseBeforeDockingChargingStation" function |

#### Possbile values

| value | description |
| --- | --- |
| pre-selection | the default configuration for the model is used |
| enable | enable the function if it's not the default configuration |
| disable | disable the function if not in use |

### Other ...

| name | description |
| --- | --- |
| Suppress "unknown" value for "map.deebotPositionCurrentSpotAreaID" state | - |
| Enable workaround for [weird battery values](https://github.com/mrbungle64/ioBroker.ecovacs-deebot/issues/34) (e.g. on Deebot 900/901) | - |
| Use alternative API call for lastCleaningMapImageURL and lastCleaningTimestamp (Ozmo 920/950) | - |