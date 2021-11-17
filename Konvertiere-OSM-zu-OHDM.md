Übersetzung von: https://github.com/OpenHistoricalDataMap/OHDMConverter/wiki/

***

# Import von OSM-Dateien in die Zwischendatenbank

![Converter OHDM](https://camo.githubusercontent.com/ee0105cf772fdb86c1a3a49a37f72e64ce650702679e9957b46b54a5d1505c54/687474703a2f2f7777772e6f68646d2e6e65742f7075626c696350696374757265732f6f32692e706e67)

```
java -classpath <Ihr-jdbc-Treiber.jar> -jar OHDMConverter.jar -o IhreDatei.osm -i Zwischenparameter
```

Dies ist der erste Schritt zur Integration und Verarbeitung von Daten mit OHDM. Dieser Vorgang wird vom OHDMConverter mit den Parametern -o und -i durchgeführt.

Der Prozess ist einfach:

1. Ein XML-SAX-Parser parst die osm-Datei
2. Für jeden Knoteneintrag in der osm-Datei wird eine Knoten-Tabellenzeile erstellt.
3. Für jeden Way-Eintrag in der Osm-Datei wird eine Way-Tabellenzeile erstellt. Zusätzliche waynode-Zeilen werden entsprechend hinzugefügt.
4. Für jeden Relation-Eintrag in der Osm-Datei wird ein Relationstabelleneintrag erstellt. Dementsprechend werden zusätzliche Relationmember-Zeilen hinzugefügt.

Dieser erste Schritt ist hauptsächlich eine Konvertierung von XML- in SQL-Tabellen. Die einzige Berechnung ist erforderlich, um die classid aus der OHDM-Klassifikationstabelle auf der Grundlage der beschriebenen Kartenmerkmale in den osm-Eintrags-Tags zu finden.

Ein kleiner Film zeigt den Prozess anhand von Beispieldaten.

***

***

***

![OHDM Converter](https://camo.githubusercontent.com/6bcdf2cd8002c9573002089e1499a2558318212d5e805cca4995e08f158e2b5d/687474703a2f2f7777772e6f68646d2e6e65742f7075626c696350696374757265732f6932642e706e67)

```
java -classpath <Ihr-jdbc-Treiber.jar> -jar OHDMConverter.jar -i intermediate_parameter -d ohdm_parameter
```

Eine neue OHDM-Instanz wird normalerweise durch eine OSM-Datei eingerichtet, die in die Zwischendatenbank geparst wurde.

In diesem zweiten Schritt werden Geo-Objekte, Geometrien und ihre Beziehungen aus diesen ursprünglichen OSM-Daten extrahiert. Dieser Prozess besteht aus drei Schritten: Verarbeitung von Knoten, Wegen und Beziehungen.

Ein kleiner Film zeigt den Prozess anhand von Beispieldaten.

# Über Objekte und Geometrien im Fluss der Zeit

Geografische Systeme haben immer mit zwei Dingen zu tun: mit Objekten und Geometrien, auch wenn sie dies nicht explizit tun. Geometrie ist die Form von etwas. Sie lässt sich am besten mit einer Vektorgeometrie beschreiben. Das beschriebene Etwas ist das Objekt, siehe auch n-m-Beziehung zwischen Objekt und Geometrie in jedem GIS

OSM vermischt beide Konzepte - was völlig in Ordnung ist, da OSM nicht mit Zeit arbeitet. Objekte und Geometrien haben die Tendenz, persistent zu sein. Ihre Beziehung ändert sich häufiger. Stellen Sie sich ein Geschäft vor, das von einem Ort A nach B umzieht.

Die Geometrie von A und B wird sich (notwendigerweise) nicht ändern. Auch das Objekt des Ladens ändert sich nicht. Es ist immer noch das gleiche Geschäft, nur an einem anderen Ort. Was sich ändert, ist die Beziehung zwischen Objekt (Geschäft) und Geometrie (A nach B). Ein System, das mit historischen ortsbezogenen Daten arbeitet, muss diese Beziehung explizit beschreiben.

# OSM konvertieren

Beispiele:

```
<node id="xx" ... lat="..." long="..."/>
```

beschreibt eine reine Geometrie. Es sind keine Objektinformationen vorhanden. Dieser Knoten (Punkt) wird nur (!) als Teil eines Weges oder einer Relation verwendet, nicht aber als eigenständiges Objekt.

```
<node id="xx" ... lat=".." long="..">
  <tag k='highway' v='traffic_signals' />
</node>
```

Dieser Knoten beschreibt eine Geometrie (einen Punkt), aber auch ein Objekt: Es handelt sich um ein Verkehrssignal. OHDM betrachtet jede OSM-Entität als ein Objekt, wenn sie entweder einen Namen oder ein Kartenmerkmal hat.

```
<node id="xx" lat=".." long="..">
  <tag k='name' v='hier_ist_ein_name' />
</node>
```

Und warum? Die Benutzer hatten das Bedürfnis, diesem Punkt einen Namen zu geben. Das ist ein Objekt.

In jeder Osm-Entität kann es mehrere Tags geben.

```
<node id='xx' ... lat='52.4413316' lon='13.5936747'>
    <tag k='crossing' v='traffic_signals' />
    <tag k='highway' v='traffic_signals' />
    <tag k='tactile_paving' v='yes' />
    <tag k='traffic_signals:direction' v='backward' />
    <tag k='traffic_signals:sound' v='yes' />
</node>

```

Hier sind die Regeln:

* OSM-Entitäten sind Objekte, wenn sie ein Namens-Tag oder ein Karten-Feature haben
* alle anderen Tags werden zur Beschreibung der Beziehung zwischen Objekt und Geometrie verwendet.

# OSM-zu-OHDM-Konvertierung in Kurzform

Objekte und Geometrien bilden in OHDM eine n-m-Beziehung. Objekte werden in der Objekttabelle der OHDM-Datenbank gespeichert. Geometrien werden in einer von drei Tabellen gespeichert (Punkte, Linien, Polygone). Die Tabelle object_geometry stellt die Beziehung zwischen beiden her. Neben den Fremdschlüsseln zu Objekt und Geometrie enthält sie Zeitstempel (gültig_von, gültig_seit), classid (Nummer, die das Kartenmerkmal (Unterklasse) beschreibt). Sie enthält auch alle anderen Tags (außer name, map feature).

Der Konvertierungsprozess durchläuft alle drei Zwischentabellen (Knoten, Wege, Beziehungen) und erzeugt OHDM-Einträge.

## Knoten (Nodes)

Knoten ohne Namensschild oder mpa-Merkmalsbeschreibung werden in der ersten Runde ignoriert. Knoten mit einem solchen Tag beschreiben ein Objekt. In diesem Fall wird eine neue Eintragspunkte-Tabelle erstellt.

Ein neuer Eintrag in der Objekttabelle wird erstellt, wenn der Knoten ein Namens-Tag hat. Andernfalls wird das Pseudo-Objekt namens OHDM für den folgenden Schritt verwendet.

Es wird ein neuer Eintrag in object_geometry erstellt. Er verweist auf den neu hinzugefügten Punkt und das Objekt. Alle weiteren Tags und classid werden aus der Zwischendatenbank kopiert. Die Spalte valid_since wird auf den in OSM gefundenen Zeitstempel gesetzt. (Es ist stark davon auszugehen, dass dieses Objekt schon existierte, bevor es in OSM beschrieben wurde. Aber welches Datum sollte stattdessen genommen werden? Das ist Teil anderer OHDM-Unterprojekte.)

Valid_unti ist auf jetzt gesetzt, das Datum, an dem die Konvertierung durchgeführt wird. Wir gehen stark davon aus, dass die Welt danach noch existiert. Mit dieser Annahme sind wir allerdings auf der sicheren Seite.

## Wege (Ways)

Jeder Weg wird in einen Linienstrang oder ein Polygon umgewandelt. Dies kann in einer großen Datenbank sehr zeitaufwändig sein, da alle Knoteninformationen aus der Knotentabelle ausgewählt werden müssen (die 2019 mehr als 5 Milliarden Einträge hat), während der Linienzug in der Linientabelle gespeichert wird.

Die Objekterstellung ist identisch mit der Knotenverarbeitung. Die Tabelle Object_geometry wird auf die gleiche Weise befüllt.

## Beziehungen|Relationen (Relations)

Aus Sicht der Datenstruktur können Relationen zwei sehr unterschiedliche Dinge beschreiben: Ein Multipolygon oder eine Assoziation von Objekten.

Relationen werden verwendet, um Polygone mit einem oder mehreren Ganzheiten zu beschreiben. OHDM transformiert solche Geometrien und erstellt einen neuen Eintrag in der Polygontabelle.

Relationen können auch Assoziationen beschreiben. Ein Ding wird durch eine Anzahl anderer Dinge in einer Assoziation gebildet. Außerdem können diese anderen Dinge ihre eigene Identität haben. (Ein Campus ist ein Campus. Eine Universität kann mehr als einen Campus haben. Eine Universität wäre eine Aggregation. Jeder Campus hat immer noch seine eigene Identität.)

In diesem Fall verweist ein Objekt (z. B. Universität) auf andere Objekte (z. B. Campus1, Campus2). Diese Assoziation wird mit der Tabelle objetc_geometry beschrieben. Anstelle einer Geometrie wird ein Objekt (target_object) referenziert. Der Rest ist identisch mit Knoten und Wegen.

**OHDM transformiert OSM-Daten in PostGIS-Geometrien, extrahiert Objektinformationen und die Beziehung zwischen beiden. Das ist die Grundlage für die Erstellung zeitabhängiger Karten.**