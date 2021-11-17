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
