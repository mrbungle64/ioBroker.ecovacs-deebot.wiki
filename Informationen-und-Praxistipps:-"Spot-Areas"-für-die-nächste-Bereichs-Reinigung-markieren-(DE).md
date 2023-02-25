Es gibt seit der Version 1.4.10 die Möglichkeit Bereiche ("Spot Areas") für die nächste Reinigung zu markieren. Dies kann z.B. für eine VIS nützlich sein, wenn man per Button die Bereiche an- und ausschalten möchte.

Die Datenpunkte dazu befinden sich im jeweiligen "Spot Area" Kanal:
"map.[mapID].spotAreas.[spotAreaID].markForNextSpotAreaCleaning"

Gestartet wird die Reinigung dann über den Datenpunkt "control.extended.cleanMarkedSpotAreas".