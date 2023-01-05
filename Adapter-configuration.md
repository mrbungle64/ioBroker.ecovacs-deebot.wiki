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
| Create state for the dust box status ("info.dustbox") | Enable/disable dust box status (not available on many devices) |
| Create state for auto-boost suction ("control.extended.autoBoostSuction") | Enable auto-boost suction state |
| Function to load a static map ("map.[mapID].loadMapImage") | Function to create a static map as a base64 encoded image (not a live map) |
| Create states for virtual boundaries and no mop zones | Enable/disable handling virtual boundaries |
| Keep modified names ("spotAreaName") of the "spotAreas" channels | Keep modified names and do not synchronize again with the labels of the mobile app |
| Language for spot area labels (only if labels are supported by the model) | Set language for spot area names |
| Synchronize spot area buttons in the "control" channel and also the labels | Enable/disable synchronization of spot area buttons |
| Some functions for the auto empty station | Some functions for the auto empty station (e.g. empty dust bin) |

### Experimental

| name | description |
| --- | --- |
| Option to control clean speed separately for each spot area | Enable/disable states in each spot area channel to control the clean speed (vacuum power) |
| Option to control water level separately for each spot area | Enable/disable states in each spot area channel to control the water level |
| Delete, save and recreate saved virtual boundaries and no mop zones | Enable/disable functions for virtual boundaries and no mop zones |
| Some further experimental features in the "control" channel | Enable/disable "control.extended" channel with various functions |
| Use V2 clean commands for newer models (e.g. T8/T9/N8/X1 series) | Starting with the T8 series the newer models use a V2 variant for various command |
| Use native "goToPosition" function (e.g. T8/T9/N8/X1 series) | Enable/disable the native "goToPosition" function instead of a simulated one that is necessary for older models (V2 clean commands have to be also enabled) |
| Area size for "pauseBeforeDockingChargingStation" | Adjust area size for e.g. "pauseBeforeDockingChargingStation" function |
| Send "pause" or "stop" ("control.extended.pauseBeforeDocking[...]") | There are models that do not respond to pause when returning to the charging station |
| Threshold for last time presence feature (seconds) | Number of seconds that a device has to be in a room or area to recognized as present |
| Manually moving around (control.move) | Enable/disable "control.move" channel |
| Automatic download of the last cleaning image | Automatically download the image of the last cleaning process from the server (if available) |

---

### Options

For most settings the following options are available

| value | description |
| --- | --- |
| pre-selection | the default configuration for the model is used |
| enable | enable the function (if it's not already the default configuration) |
| disable | explicitly disable the function if it is not used |