Für die meisten Modelle sind die Namen von Bereichen auf eine begrenzte Vorauswahl eingeschränkt (z.B. OZMO 950, T8 Serie) oder können erst gar nicht  mit Namen versehen werden (z.B. OZMO 930, Deebot 900/901).

Standardmäßig werden die Namen (bzw. Labels) der über die Mobile App zugewiesenen Bereiche beim Start des Adapters jeweils in die Datenpunkte der SpotAreas übernommen ("map.[mapID].spotAreas.[spotAreaID].spotAreaName").

Wenn der Wunsch besteht einzelne (oder alle) Bereiche mit einer individuellen Namen zu versehen, muss man dafür in den Adapter-Einstellungen unter "Erweitert" Anpassungen vornehmen:

* Abgeänderte Namen ("spotAreaName") in den "spotAreas" channels beibehalten: "aktivieren"

Empfehlenswert ist in diesem Zuge noch zusätzlich einzustellen, dass die Namen synchronisiert werden.

* spotArea" Buttons im "control" Kanal und die Beschriftung der Bereiche synchronisieren: "voll synchronisieren"

Ist dies eingestellt werden zusätzlich noch Datenpunkte für die SpotAreas im "control" Kanal erstellt und im Feld "Name" entsprechend benannt.

Das Ändern der Namen der Bereiche geschieht über den Datenpunkt "spotAreaName" über den o.g. Pfad.