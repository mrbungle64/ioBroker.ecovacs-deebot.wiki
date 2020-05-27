|Request|Short description|Priotity (1-10)|Quick win|Status|
|-|-|-|-|-|
|Management for clean logs|save more than the delivered last 20 logs, download map images to disk|8 / 7|||
|Autom. reconnect|Automatically reconnect if connection lost|9|||
|bot offline status|detect if bot is offline and retrieve last known position image & timestamp|7 / 8|||
|Compact mode|Compact mode support|8|||
|Area specific values|Implement opportunity to set different cleaning power and water level for areas|6|||
|Deactivate/reactivate zones|Implement deactivation/reactivation of virtual walls, no mopping zones (setting map elements)|8|||
|Save areas|Implement opportunity to save the last used area values|8|x||
|Save zones|Implement opportunity to save virtual walls, no mopping zones|8|x||
|Live map|Implement live map incl. the position of bot and charger|6|||
|Display schedules|Prepare schedules (e.g. to display in VIS)|5|||
|Edit Schedules|Implement opportunity to edit schedules|4|||
|Command queue|Implement a command queue, e.g. relocate, then clean spotArea A & B, then setCleanSpeed to max+, then clean customArea (x1,y1,x2,y2), then stop (because no charging station reachable)|7|||
|Sound configuration|implement get/setVoice (language) and get/setVolume (for true silent mode)|5|x||
|additional commands|carpetPressure, AdvancedMode, Block (do not disturb times), dusterRemind|5|x||
|Debugging|send raw command, retrieve raw response|8|||
|Automated testing|Extend and improve automated tests|7|||

## Already implemented
|Request|Short description|Priotity|Status|
|-|-|-|-|
|Display area values|Display custom area values when triggered from App||implemented|
|Move commands|Implement move commands||implemented|
|Display clean logs|Prepare clean logs (e.g. to display in VIS)||implemented / experimental|