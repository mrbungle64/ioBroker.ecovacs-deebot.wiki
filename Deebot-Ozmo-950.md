## Known issues

* After putting the bot to another floor and directly starting a spotArea/customArea cleaning, the bot does an auto clean instead. Workaround: If the map.relocationState is "required" start a relocate from the adapter, wait for the relocationState to change to "ok", then start the cleaning (feature for queueing to handle this automatically is open)