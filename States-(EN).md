## cleaninglog

* If the channel "cleaninglog" is not available, it can be activated via the setting "Display various cleaninglog values (cleaninglog)"
* The "lastCleaning..." states are only available on models with laser and camera navigation

|ID|description|
|-|-|
|last20Logs|The data of the last 20 cleanings in JSON format|
|lastCleaningMapImageURL|URL to the map of the last cleaning|
|lastCleaningTimestamp|Unix timestamp of the last cleaning|
|totalNumber|Total number of cleanings|
|totalSeconds|Duration of cleaning in seconds|
|totalSquareMeters|Cleaned area (m2)|
|totalTime|Duration of cleaning (hh:mm:ss)|

## consumable

|ID|description|
|-|-|
|**filter**|Remaining duration for the filter (%)|
|filter_reset|Reset filter|
|main_brush|Remaining duration for the main brush (%)|
|main_brush_reset|Reset main brush|
|**side_brush**|Remaining duration for the side brush (%)|
|side_brush_reset|Reset side brush|

## control

|ID|description|
|-|-|
|**charge**||
|**clean**||
|cleanSpeed||
|customArea||
|customArea_cleanings||
|edge||
|pause||
|playIamHere||
|playSound||
|relocate||
|resume||
|spot||
|spotArea||
|*spotArea_[spotAreaID]*||
|spotArea_cleanings||
|**stop**||
|waterLevel||

### control.extended

|ID|description|
|-|-|
|continuousCleaning||
|doNotDisturb||
|goToPosition||
|pauseBeforeDockingChargingStation||
|pauseBeforeDockingIfWaterboxInstalled||
|pauseWhenEnteringSpotArea||
|pauseWhenLeavingSpotArea||

### control.move

|ID|description|
|-|-|
|backward|Rückwärts|
|forward|Vorwärts|
|left|Links|
|right|Rechts|
|stop|Stop|

## history

|ID|description|
|-|-|
|**dateOfLastStartCharging**||
|**dateOfLastStartCleaning**||
|**dateOfLastStateChange**||
|**timestampOfLastStartCharging**||
|**timestampOfLastStartCleaning**||
|**timestampOfLastStateChange**||

## info

|ID|description|
|-|-|
|**battery**||
|**canvasModuleIsInstalled** *||
|**chargestatus**||
|**cleanstatus**||
|**communicationProtocol** *||
|**connection**||
|**debugMessage** *||
|**deviceClass** *||
|**deviceImageURL** *||
|**deviceIs950type** *||
|**deviceModel**||
|**deviceName**||
|**deviceStatus** *||
|**error**||
|**errorCode**||
|ip *||
|mac *||
|sleepStatus||
|**version**||
|waterbox||
|wifiSSID *||
|wifiSignal *||

## map

|ID|description|
|-|-|
|chargePosition||
|currentMapIndex||
|currentMapMID||
|currentMapName||
|deebotDistanceToChargePosition||
|deebotPosition||
|deebotPositionCurrentSpotAreaID||
|deebotPositionCurrentSpotAreaName||
|deebotPositionIsInvalid||
|deebotPosition_angle||
|deebotPosition_x||
|deebotPosition_y||
|lastUsedCustomAreaValues||
|lastUsedCustomAreaValues_rerun||
|lastUsedCustomAreaValues_save||
|relocationState||

### map.savedCustomAreas
|ID|description|
|-|-|
|*customArea_[timestamp]*||

### map.[MapMID].spotAreas.[spotAreaID]
|ID|description|
|-|-|
|_cleanSpotArea_||
|_spotAreaBoundaries_||
|_spotAreaDeactivationTimestamp_||
|_spotAreaID_||
|_spotAreaIsAvailable_||
|_spotAreaName_||

### map.[MapMID].virtualBoundaries.[virtualBoundaryID]
|ID|description|
|-|-|
|_virtualBoundaryCoordinates_||
|_virtualBoundaryID_||
|_virtualBoundaryType_||