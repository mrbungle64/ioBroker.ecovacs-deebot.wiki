## Datenpunkte

### Koordinaten

- "map.currentUsedCustomAreaValues":
Die Koordinaten der aktuell durchgeführte Benutzerdefinierten Reinigung
*Hinweis: wird bei abgeschlossener Reinigung geleert*
- "map.lastUsedCustomAreaValues":
Die Koordinaten der zuletzt durchgeführten Benutzerdefinierten Reinigung

### Funktionen

- "map.lastUsedCustomAreaValues_rerun":
Button zum erneuten Ausführen der zuletzt durchgeführten Benutzerdefinierten Reinigung
- "map.lastUsedCustomAreaValues_save"
Button zum Speichern der Koordinaten der zuletzt durchgeführten Reinigung

### Gespeicherte Bereiche/Koordinaten

- "map.savedCustomAreas"
Der Kanal in welchem die Werte gespeichert werden
- "map.savedCustomAreas.customArea_1652337535"
Beispiel für einen gespeicherten Bereich
Der Datenpunkt ist als Button angelegt, so dass der gespeicherte Bereich direkt ausgeführt werden kann

## Erstellen der Bereiche

Für das Erstellen wird noch die Ecovacs Mobile App benötigt. Dort muss jede Benutzerdefinierte Reinigung einmalig ausgeführt werden, wenn man diese auf der Karte einzeichnen möchte. Natürlich kann man z.B. auch unter "control.customArea" manuell Koordinaten eintragen und diese reinigen lassen - aber das geht halt in der App komfortabler.

Den jeweiligen Bereich kann man nun mit ""map.lastUsedCustomAreaValues_save"" speichern, wenn der Wert unter "map.lastUsedCustomAreaValues" aktualisiert wurde.

Den Bereichen kann man anschließend einen sprechenden Namen geben ("Objekt bearbeiten" => "Common" => "Name"), wie z.B. "Unter dem Esstisch".
Per Button kann der Bereich direkt wiederverwendet werden.