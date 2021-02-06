# cleaninglog (Reinigungsprotokoll)
|ID|Beschreibung|
|-|-|
|last20Logs|Die Daten der letzten 20 Reinigungen im JSON-Format|
|lastCleaningMapImageURL|URL zur Karte der letzten Reinigung|
|lastCleaningTimestamp|Unix Timestamp der letzten Reinigung|
|totalNumber|Anzahl der Reinigungen gesamt|
|totalSeconds|Dauer der Reinigungen in Sekunden|
|totalSquareMeters|Gereinigter Bereich in m2|
|totalTime|Dauer der Reinigungen in hh:mm:ss|

# consumable (Zubehörnutzung)
|ID|Beschreibung|
|-|-|
|filter|Filter|
|filter_reset|Reset der Filter|
|main_brush|Hauptbürste|
|main_brush_reset|Reset der Hauptbürste|
|side_brush|Seitenbürste|
|side_brush_reset|Reset der Seitenbürste|

# control (Steuerung)
|ID|Beschreibung|
|-|-|
|charge|Zur Ladestation fahren|
|clean|Automatikreinigung starten|
|cleanSpeed|Saugkraft ändern|
|customArea|Benutzerdefinierte Reinigung starten|
|customArea_cleanings|Anzahl der Durchgänge bei Benutzerdef. Reinigung|
|pause|Pause|
|playIamHere|"Ich bin hier" abspielen|
|playSound|Sound abspielen|
|relocate|Den Standort ändern|
|resume|Fortsetzen (wenn pausiert)|
|spotArea|Bereichsreinigung starten|
|spotArea_cleanings|Anzahl der Durchgänge bei Bereichsreinigung|
|stop|Reinigung stoppen|
|waterLevel|Wasserdurchflussrate ändern|

# Info
|ID|Beschreibung|
|-|-|
|battery|Akkustand in %|
|canvasModuleIsInstalled|Zeigt an, ob mit der Library das Canvas Modul installiert wurde|
|chargestatus|Von Ecovacs gemeldeter Ladestatus|
|cleanstatus|Von Ecovacs gemeldeter Reinigungsstatus|
|communicationProtocol|MQTT oder XMPP|
|connection|Verbindungsstatus vom Adapter|
|debugMessage|Vorgesehen für Meldungen aus der Library|
|deviceClass|Von Ecovacs vergebenes Kürzel für Modell|
|deviceImageURL|URL zu einem Bild des Modells bei Ecovacs|
|deviceIs950type|Zeigt an, ob das Modell ein 950er Typ ist|
|deviceModel|Modellbezeichnung von Ecovacs|
|deviceName|In der Mobile App vergebener Name für das Gerät|
|deviceStatus|Vom Adapter erzeugter Betriebsstatus|
|error|Ausgeschriebener Error Code|
|errorCode|Numerischer Error Code|
|ip|IP-Adresse vom Gerät|
|mac|MAC-Adresse vom Gerät|
|sleepStatus|Zeigt an, ob das Gerät im Standby/Sleep-Modus ist|
|version|Version des Adapters und der Library|
|waterbox|Zeigt an, ob der Wasserbehälter angebracht ist|
|wifiSSID|Name des verbundenen WLAN-Netzwerks|
|wifiSignal|Signalstärke (RSSI-Pegel)|