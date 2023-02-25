Eine Karte mit jeweils aktuellen Daten lässt sich über den Datenpunkt "map.[mapID].loadMapImage" erstellen. Diese wird im Datenpunkt "map.[mapID].map64" als "Base64 encoded image" abgelegt.

Seit Version 1.4.9 wird dies nun aber auch autom. im Dateisystem unter dem Namen "currentCleaningMapImage_[mapID].png" abgelegt (mapID ist anhängig von der jeweiligen Map).

Diese Karte wird (im Gegensatz zur Karte der letzten Reinigung) vom Adapter erstellt und kann leider weiterhin nicht als Live-Map benutzt werden.

Möchte man die Karte im Intervall erzeugen wollen sollte man bedenken, dass dies vergleichsweise Rechen-intensiv ist und Raspberry Pis und andere Computer mit überschaubaren Hardware-Ressourcen schnell überfordern kann, wenn das Intervall zu kurz ist. Das müsste man jeweils individuell herausfinden, aber ich empfehle grundsätzlich kein kürzeres Intervall als 30 Sekunden.

Falls die o.g. Datenpunkte nicht vorhanden sind kann man diese über die folgende Einstellung aktivieren:
"Funktion zum Laden einer statischen Map ("map.[mapID].loadMapImage")"