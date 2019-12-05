# pgRouting

pgRouting ist eine Erweiterung für PostgreSQL, um mithilfe einer Datenbank navigieren zu können.

## Dokumentation
[pgrouting Dokumentation 2.6](https://docs.pgrouting.org/pdf/en/pgRoutingDocumentation-2.6.0.pdf)

## Installation

Für pgRouting werden lediglich PostgreSQL und die Erweiterung PostGIS benötigt. PgRouting ist in PostGIS integriert.
PostGreSQL kann [hier](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads) heruntergeladen werden. Mit Version 9.6 funktioniert die Erweiterung ohne größere Probleme.
Nach der Installation von PostGreSQL kann mithilfe der Anwendung bStack Builder PostGIS installiert werden. Nach der Installation kann mit pgRouting gearbeitet werden.

## Erste Schritte mit pgRouting

### Einbinden von OSM-Daten

Die OSM-Daten eines bestimmten Gebiets können im Netz (bspw. bei [geofabrik](https://download.geofabrik.de/)) heruntergeladen werden.
Da pgRouting nur .osm - Dateien in eine Datenbank einlesen kann, müssen die heruntergeladenen Daten noch mit dem Tool [osmconvert](https://wiki.openstreetmap.org/wiki/Osmconvert#Download) konvertiert werden. Das Tool kann Bereiche über Eingabe der Bounding Box einschränken (z.B. einen Finnland-Datensatz auf Helsinki einschränken).
Nun können mittels Kommandozeile die OSM-Daten in eine Datenbank eingebunden werden. Dazu sind folgende Arbeitsschritte zu absolvieren
1. Anlegen der Datenbank
2. Erstellen der Extensions CREATE EXTENSION postgis; CREATE EXTENSION pgrouting;
3. Kommandozeile öffnen und ins bin-Verzeichnis von Postgres wechseln (z.B. F:\Program Files\PostgreSQL\9.6\bin)
4. Eingabe des folgenden Befehls:
osm2pgrouting -f "E:\GI-Projekt\Helsinki.osm" -c "F:\Program Files\PostgreSQL\9.6\bin\mapconfig.xml" -d pgRoutingHelsinki -U postgres --password db --clean
-f		Verweis auf einzubindende OSM-Datei
-c		Speicherort der mapconfig.xml
-d		Name der Datenbank
-U		Nutzername
--password	Passwort

(5. Zum Testen können die eingelesenen Daten in QGIS angezeigt hinzugefügt werden)

### Erstes Routing

Das Routing kann sowohl über eine Erweiterung in QGIS als auch über pgAdmin erfolgen.
Da das gewichtete Routing in QGIS ist allerdings nicht unproblematisch, wird im Folgenden nur das Vorgehen mit pgAdmin beschrieben.
1. pgAdmin starten und das Query-Tool in der angelegten Datenbank aufrufen.
2. SQL-Anweisung übergeben
Beispielcode für Navigation in Bochum mit Dijkstra

<code>
SELECT * FROM pgr_dijkstra(

	-- Unterabfrage (enthält notwendige Spalten id, source, target, cost und die Tabelle mit dem Verkehrsnetz)

    'SELECT gid AS id,

         source_osm AS source,

         target_osm AS target,

         length_m AS cost

        FROM ways',

	-- Start- und Endknoten

    25268746,25268747,

	-- gerichteter/ungerichteter Graph

    directed := true);
</code>
Zum Visualisieren in QGIS kann über den Reiter Datenbank -> DB-Verwaltung ein SQL-Fenster aufgerufen werden. Dabei ist allerdings eine weitere Spalte zur Angabe des Geometrietypen erforderlich.
Durch eine Überabfrage ist dies jedoch einfach realisierbar. Die Abfrage sollte dann wie folgt aussehen:


<code>SELECT * FROM ways WHERE gid in(
SELECT edge FROM pgr_dijkstra(

	-- Unterabfrage (enthält notwendige Spalten id, source, target, cost und die Tabelle mit dem Verkehrsnetz)

    'SELECT gid AS id,

         source_osm AS source,

         target_osm AS target,

         length_m AS cost

         length_m AS reverse_cost

        FROM ways',

	-- Start- und Endknoten

    25268746,25268747,

	-- gerichteter/ungerichteter Graph

    directed := true);
</code>

Umgehen von oneways durch Hinzufügen der reverse costs unmittelbar nach den "normalen" costs:
<code>length_m AS reverse_cost</code>

Es können auch mehrere Start- bzw. Endknoten gewählt werden. Dazu muss der Start- und/oder Endknoten nur als Array formuliert werden.
Beispielcode:
<code> ARRAY[482549840, 482513759], 2472828589,</code>

Beispiel für eine Gewichtung nach der Zeit (Strecke[m]/Geschwindigkeit[m/s]
<code> length_m / (maxspeed_forward/3.6) AS cost</code>