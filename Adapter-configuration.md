## Adapter configuration

### Account

| name | description |
| --- | --- |
| Email | Email address used for your Ecovacs account |
| Password | Passsword used for your Ecovacs account |
| Country code (continent) | Selection of pre-defined country codes (incl. continent) |
| Device number | Selection for the current instance if you use multiple devices |

### Experimental

These functions are either experimental or activating the function for an unsupported model is experimental.

| name | description |
| --- | --- |
| - | Pause function |
| - | Resume function |
| - | Display various cleaninglog values |
| - | Display dustbox status |
| - | Play a sound for locating the device |
| - | Voice report for locating the device |
| - | Manually moving around |

#### Possbile values

| value | description |
| --- | --- |
| pre-selection | the default configuration for the model is used |
| enable | enable the function if it's not the default configuration |
| disable | disable the function if not in use |

### Other ...

| name | description |
| --- | --- |
| - | Polling interval (seconds)
| - | Synchronize spotArea buttons in the "control" channel
| - | Suppress "unknown" value for "map.deebotPositionCurrentSpotAreaID" state
| - | Enable workaround for [weird battery values](https://github.com/mrbungle64/ioBroker.ecovacs-deebot/issues/34) |
| - | Use alternative API call for lastCleaningMapImageURL and lastCleaningTimestamp (Ozmo 920/950) |