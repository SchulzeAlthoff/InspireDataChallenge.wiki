## ArcGIS Editor for OSM
Werkzeug herunterladen unter https://github.com/Esri/arcgis-osm-editor (**NICHT MIT ArcGIS Pro NUTZBAR**)
Diese Toolbox für ArcGIS bietet die Möglichkeit OSM daten komfortabel herunterzuladen, einzuladen und weiter zu verarbeiten. Mit dem OSM2Network-Werkzeug kann ein Rasterdataset erstellt werden, über welches einfach navigiert werden kann. Hierfür gibt es eine Eingabemaske mit einigen Einstellmöglichkeiten.
### Probleme
Das gewichtete Routing scheint nur auf vorgegebenen Werten zu funktionieren. Ein externer Zugriff auf die Datenbank ist auch nicht ohne weiteres möglich.

### How to use 
**Schritt 1**: OSM Datei in ArcGIS einladen

* Optional: Anlegen einer File Geodatabase
* Tool: „Load OSM File“* 

  -OSM File: heruntergeladene .osm-Datei

  -Target feature dateset: In der ausgewählten File Geodatabase wird eine neue Datei erstellt. 


**Schritt 2**: Netzwerkfähigen Datensatz erstellen 
Tool: Create OSM Network Dataset

* •	Input OSM Feature Dataset: Den zuvor erstellen OSM-Feature Datensatz auswählen 
* •	Network Configuration File: Die Netzwerkskonfigurationsdatei definiert die Bedingung für das Erstellen des Netzwerkdatensatzes aus den OSM Daten. Die OpenStreetMap-Toolbox enthält zwei vorgefertigte Konfigurationsdateien, diese liegen in im Verzeichnis: "\ArcGIS\Desktop10.1\ArcToolbox\Toolboxes\ND_ConfigFiles". In unserem Fall ist die „CycleGeneric.xml“ Datei geeignet
* •	Output Network Dataset: : Dieses Feld wird nach dem Ausfüllen des ersten Parameters automatisch ausgefüllt

Mit Hilfe des Network Analyst kann jetzt zwischen zwei Punkten eine Route berechnet werden. 

_(wichtig: Die Lizenz für den Network Analyst muss aktiviert sein)_