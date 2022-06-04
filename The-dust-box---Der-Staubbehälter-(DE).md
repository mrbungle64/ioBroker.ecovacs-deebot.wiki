**Der Staubbehälter**

**Datenpunkte**

(Stand Ende Mai 2022):
- "info.dustbox": 
Zeigt an, ob der Staubbehälter eingesetzt ist
- "history.dateOfLastTimeDustboxRemoved": 
Datum und Uhrzeit der letzten Entleerung. 
Nützlich um dies in einer Visualisierung darzustellen.
- "history.timestampOfLastTimeDustboxRemoved": 
Unix Timestamp der letzten Entleerung.
Nützlich für Skripte.

In Kürze werden voraussichtlich noch folgende dazu kommen:
- "history.cleaningTimeSinceLastDustboxRemoved": 
Anzahl Sekunden seit der letzten Entleerung. 
Nützlich für Skripte.
- "history.cleaningTimeSinceLastDustboxRemovedString": 
Zeitraum seit der letzten Entleerung (hh:mm:ss). 
Nützlich um dies in einer Visualisierung darzustellen.
- "history.squareMetersSinceLastDustboxRemoved": 
Anzahl gereinigter Fläche in qm seit der letzten Entleerung. 
Nützlich für Skripte und für die Visualisierung.

**Modelle und Aktivierung**

Für den Fall, dass diese Datenpunkte fehlen, kann dies in den Adapter Einstellungen unter "Zeige an, ob die Staubbox eingesetzt ist (info.dustbox)" aktiviert werden.

Bei Auswahl "Vorauswahl verwenden" ist die Funktion nur für folgende Modelle freigeschaltet:
- Deebot 710/711
- Deebot OZMO 930

Demnächst wird da zumindest noch die OZMO T8 AIVI dazu kommen - und ggf. weitere Modelle.

Bei sämtlichen Modellen muss es allerdings "aktiviert" werden.
Beim Deebot 900/901 (und evtl. auch anderen Modellen) funktioniert die Funktion allerdings trotz Aktivierung nicht.

**Wenn der Adapter das Einsetzen und Entnehmen des Staubbehälter nicht erkennt**

Wenn sich der Wert von "info.dustbox" beim Einsetzen und Entnehmen des Staubbehälter nicht (oder nur verzögert) ändert:

Bei sämtlichen Modellen, z.B. beim OZMO 920:
   - Staubbehälter entfernen
   - Ein-/Ausschalter betätigen (ggf. 2x wenn der Roboter im Schlafmodus ist)
   - Roboter meldet per Sprachausgabe, dass der Staubbehälter eingesetzt werden muss
   - Staubbehälter wieder einsetzen

Bei aktuelleren Modellen ab der T8 Serie:
   - entweder schauen, ob Tipp 1 weiterhilft 
(z.B. wenn man die aktuelle Version 1.4.0 aus dem Stable Repo benutzt)
   - oder schauen, ob man mind. Version 1.4.2 vom Adapter installiert hat 
(wenn man das Latest/Beta Repo benutzt)