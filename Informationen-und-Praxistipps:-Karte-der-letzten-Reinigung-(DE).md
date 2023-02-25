Ein paar kurze Infos:

* Die verlinkte Karte unter "cleaninglog.lastCleaningMapImageURL" ist die aktuellste Karte aus dem Reinigungsprotokoll ("cleaninglog.last20Logs").
* Im JSON vom Reinigungsprotokoll gibt es jeweils das Property "imageURL", wo noch mal für jede Reinigung eine individuelle Karte verlinkt ist.
* Diese Karten entsprechen den Karten aus dem Reinigungsprotokoll der Ecovacs Home App (sind also nicht vom Adapter erstellt) und werden erst nach Abschluss der Reinigung erstellt.
* Ältere Modelle können diese Funktion nicht nutzen, da diese Karten gar nicht von Ecovacs gespeichert werden. Das kann man prüfen, indem man schaut ob im Reinigungsprotokoll der Ecovacs Home App Karten zu sehen sind.
* Bei aktuellen Modellen (ab dem T9) ist die Karte über die URL nicht mehr so einfach erreichbar, denn man muss dafür nun authentifiziert sein.
* Wegen dem letztgenannten Punkt gibt es nun folgendes Feature:

Das Bild der letzten Reinigung kann nun automatisch heruntergeladen geladen werden.
Pfad und Dateiname werden im Datenpunkt "cleaninglog.lastCleaningMapImageFile" eingetragen.

In den Adapter-Einstellungen gibt es unter dem Punkt "Automatisches Herunterladen vom Image der letzten Reinigung" verschiedene Optionen:

* Vorauswahl verwenden
* aktivieren und alle Karten als Datei behalten
* aktivieren und die aktuellste Karte als Datei behalten
* deaktivieren

Diese Funktion kann auch bei Geräten genutzt werden, wo die "lastCleaningMapImageURL" auch direkt erreichbar ist (z.B. OZMO 950, Deebot T8).