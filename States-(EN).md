## cleaninglog

|ID|description|
|-|-|
|last20Logs||
|lastCleaningMapImageURL||
|lastCleaningTimestamp||
|totalNumber||
|totalSeconds||
|totalSquareMeters||
|totalTime||

## consumable

|ID|description|
|-|-|
|**filter**||
|filter_reset||
|main_brush||
|main_brush_reset||
|**side_brush**||
|side_brush_reset||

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