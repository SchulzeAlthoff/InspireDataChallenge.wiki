# Dokumentation - Routingnetzwerk

## Ziel: Routingfähiges Netz auf Basis OSM mit definierbarer und nachvollziehbarer Gewichtung
Ziel ist die Erstellung eines Routingfähigen Netzes auf Basis OSM Daten, in welchem unterschiedliche Routingalgorithmen mit unterschiedlichen Gewichtungen durchgeführt werden können. dazu muss sehr klar sein, wie ein Netz importiert wird und es müssen Felder, die ggf. für das Routing eine Rolle spielen (z.B. Fahrbahnbelag) ebenfalls übernommen werden.

## Stand: Import der OSM Daten mit OSM2PGRouting
Die Importprozeduren [OSM2PGRouting](https://github.com/pgRouting/osm2pgrouting) sind nicht ganz klar. Speziell die Verwendung der Konfigurationsdatei und die Ergebnisse in Form der Kantentabelle mit unbekannten Gewichten.   
-> es wird daher ein **schrittweiser Import** versucht.

## Arbeitsschritte
### 1. Erzeugen einer neuen Datenbank   
Eine neue Datenbank für Nutzer bochum   
`CREATE DATABASE helsinki_osm OWNER=bochum;`   
Anmelden in der DB als Owner 'bochum'   
`CREATE EXTENSION postgis;`   
`CREATE EXTENSION pgrouting;`    
`CREATE EXTENSION hstore;`  

### 2. Importieren der OSM Export Daten mit Hilfe [OSM2PGSQL](https://github.com/openstreetmap/osm2pgsql)
Der Import wird mit dem Standardwerkzeug OSM2PGSQL durchgeführt, welches die Datenstruktur in eine einfache Tabellenstruktur mit osm_polygon, osm_line und osm_point überführt (siehe [Tabelleninfos](https://wiki.openstreetmap.org/wiki/Osm2pgsql/schema). Beim Import sollen erst einmal alle Tags erhalten bleiben (HStore, also Key-Value) - gleichzeitig sollen aber auch die 'potentiell routingrelevanten Tags' in echte Tabellenspalten überführt werden.   
Dazu muss die eineigener Import Style definiert werden (der Standardstil ist für das Rendern als Karte optimiert). Ein erster Vorschlag liegt unter: [https://github.com/SchulzeAlthoff/InspireDataChallenge/blob/master/myStyle.def](https://github.com/SchulzeAlthoff/InspireDataChallenge/blob/master/myStyle.def)  
`osm2pgsql -c -S myStyle.def --hstore-all --slim -E 3067 -d helsinki_osm -U bochum -W -H localhost -P 5432 finland-latest.osm.pbf` 

### 3. Erzeugen der Tabellenstruktur für das Routing-Netz (Kanten)
Lt. Definition von OSM, werden alle Strassen, Wege und Pfade als 'Highway' getagged (siehe [OSM Tag Dokumentation -> Highway](https://wiki.openstreetmap.org/wiki/Key:highway)). In der Praxis sind offensichtlich einige Wege - speziell Rad und Fusswege - nur als path oder bicyle, ... getagged ohne einen zusätzlichen 'Highway'. Auch werden so weder Fähren noch Radwege auf aufgelassenen Bahngleisen berücksichtigt. Für einen ersten Netzwurf werden aber nur 'Highways' verwendet.   
Erzeugen der Tabelle und initiale Befüllung:   
`create table highways as select * from planet_osm_line where highway is not null`   
Ergänzen einer eindeutigen ID (die OSM-ID ist z.T. doppelt belegt)      
`ALTER TABLE highways ADD COLUMN id SERIAL PRIMARY KEY;`    
Räumlicher Index:   
`create index highways_geom ON highways using gist(way)`   
Felder für Quell und Zielknoten:   
`alter table highways add column source integer;`   
`create index highways_src_idx on highways(source);`     
`alter table highways add column target integer;`   
`create index highways_trgt_idx on highways(target);` 
       
Bei kleineren Datensätzen kann die Topologie wie folgt erzeugt werden:   
`select pgr_createTopology('highways', 0.001, 'ways', 'osm_id')`   
Bei grossen Datensätzen muss stückweise (z.B. 10000 Records auf einmal) gearbeitet werden. In Anlehnung an den [Post](https://gis.stackexchange.com/questions/270780/pgr-createtopology-with-large-datasets) zum Thema findet sich ein entsprechendes Python Skript unter:[https://github.com/SchulzeAlthoff/InspireDataChallenge/blob/master/topology.py](https://github.com/SchulzeAlthoff/InspireDataChallenge/blob/master/topology.py)   
`python3 topology.py --host localhost --user bochum --password bochum --dbname helsinki_osm --port 5432`  

### 4. Zwischenstand
Es wurde mit dem Skript die folgenden Tabellen aufgefüllt:   
highways (alle Kanten mit Start und Endknoten):   
* osm_id bigint NOT NULL,
* highway text,
* junction text,
* motorcar text,
* foot text,
* bicycle text,
* paved text,
* surface text,
* tracktype text,
* barrier text,
* bridge text,
* tunnel text,
* construction text,
* oneway text,
* service text,
* access text,
* toll text,
* tourism text,
* name text,
* route text,
* z_order integer,
* way_area real,
* tags hstore,
* way geometry(LineString,3067),
* source integer,
* target integer,
* id integer PRIMARY KEY (id)  

highways_vertices_pgr (neu gebildete Knoten als Start und Endpunkte der Kanten)   
* id bigint PRIMARY KEY (id),
* cnt integer,
* chk integer,
* ein integer,
* eout integer,
* the_geom geometry(Point,3067)
)

### 5. Hinzufügen der Längeninformation
Damit die Berechnung schneller geht:    
`ALTER TABLE public.highways ADD COLUMN length double precision;`   
`update highways SET length = ST_Length(way)`    
Test mit einfachen Statements:   
`SELECT * FROM pgr_dijkstra('SELECT id AS id, source AS source, target AS target, length AS cost FROM highways',54727,54728,directed := true);` 






