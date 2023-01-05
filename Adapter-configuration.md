## Adapter configuration

### Main page

| name | description |
| --- | --- |
| Email or Ecovacs-ID | Email address or ID used for your Ecovacs/yeedi account |
| Password | Password used for your Ecovacs account |
| Country | Selection of the country you registered your Ecovacs/yeedi account |
| Device number | Selection for the current instance if you use multiple devices |
| Login | Besides Ecovacs you can also choose a yeedi login |
| Polling interval (seconds) | Polling interval for some commands to synchronize values when changed by the mobile app |

### Extended

| name | description |
| --- | --- |
| Show dust box status (info.dustbox) | Enable/disable dust box status (not available on many devices) |
| Auto-boost suction ("control.extended.autoBoostSuction") | Enable auto-boost suction state |
| Function to load a static map ("map.[mapID].loadMapImage") | Function to create a static map as a base64 encoded image (not a live map) |
| Create states for virtual boundaries and no mop zones | Enable/disable handling virtual boundaries |
| Keep modified names ("spotAreaName") of the "spotAreas" channels | Keep modified names and do not synchronize again with the labels of the mobile app |
| Language for spot area labels (only if labels are supported by the model) | Set language for spot area names |
| Synchronize spot area buttons in the "control" channel and also the labels | Enable/disable synchronization of spot area buttons |
| Some functions for the auto empty station | Some functions for the auto empty station (e.g. empty dust bin) |

### Experimental

| name | description |
| --- | --- |
| Option to control clean speed separately for each spot area | |
| Option to control water level separately for each spot area | |
| Delete, save and recreate saved virtual boundaries and no mop zones | |
| Some further experimental features in the "control" channel | Enable/disable "control.extended" channel |
| Use V2 Clean command for newer models (e.g. T8 and T9 series) | |
| Use native "goToPosition" function (e.g. T8 and T9 series) | |
| Area size for "pauseBeforeDockingChargingStation" | Adjust area size for e.g. "pauseBeforeDockingChargingStation" function |
| Send "pause" or "stop" ("control.extended.pauseBeforeDocking[...]") | |
| Threshold for last time presence feature (seconds) | |
| Manually moving around (control.move) | Enable/disable "control.move" channel |
| Automatic download of the last cleaning image | |

### Possbile values

| value | description |
| --- | --- |
| pre-selection | the default configuration for the model is used |
| enable | enable the function if it's not the default configuration |
| disable | disable the function if not in use |