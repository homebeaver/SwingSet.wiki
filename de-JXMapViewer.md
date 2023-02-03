<!--- ## JXMapViewer --->

`JXMapViewer` ist eine Klasse im package `org.jxmapviewer`.

A tile oriented map component that can easily be used with tile sources on the web like Google and Yahoo maps, satellite data such as NASA imagery, and also with file based sources like pre-processed NASA images.
Note, the `JXMapViewer` has three center point properties. 
- The `addressLocation` property represents an abstract center of the map. This would usually be something like the first item in a search result. It is a `GeoPosition`. 
- The `centerPosition` property represents the current center point of the map. If the user pans the map then the centerPosition point will change but the addressLocation will not. Calling `recenterToAddressLocation()` will move the map back to that center address. 
- The `center` property represents the same point as the centerPosition property, but as a `java.awt.geom.Point2D` in pixel space instead of a `GeoPosition` in lat/long space. Note that the center property is a Point2D in the entire world bitmap, not in the portion of the map currently visible. You can use the `getViewportBounds()` method to find the portion of the map currently visible and adjust your calculations accordingly. Changing the center property will change the centerPositionproperty and vice versa. All three properties are bound.

```java
public class org.jxmapviewer.JXMapViewer extends JPanel implements DesignMode ...
```

### GPX

GPX [GPS Exchange Format](https://de.wikipedia.org/wiki/GPS_Exchange_Format) ist ein XML-Datenformat mit Geo-Ortspunkten, -Routen und -Tracks.

#### Geo-Ortspunkt

Ein Geo-Ortspunkt, oder Wegpunkt, abgekürzt WP (engl. waypoint), ist eine Positionsangabe auf der Erde. Im mapviewer gibt es die Klasse `GeoPosition`, die einen Ortspunkt mit seinen Koordinaten beschreibt. `Waypoint` ist ein interface. 

```java
public class org.jxmapviewer.viewer.GeoPosition implements Serializable {

    private double latitude;
    private double longitude;
...

public interface org.jxmapviewer.viewer.Waypoint {

    public GeoPosition getPosition();
}

```

In GPX ist der Begriff `Waypoint` weitergehend. Zu den Koordinaten können optional weitere Attribute hinzukommen, z.B. `elevation`. Ein gpxparser würde dann so aussehen:

```java
public class Waypoint extends Extension {

	private double latitude;
	private double longitude;

	private double elevation;
	// weitere Attribute
```


#### Route vs und Track

Was ist der Unterschied zwischen Routen und Tracks?

Eine Route/Track besteht aus einer Abfolge von Ortspunkten. Oft durch eine Linie verbunden. Nach dieser Definition gibt es keinen Unterschied. Der (historische) Unterschied liegt in der Verwendung.

- Eine Route beschreibt einen geplanten Kurs zum Ziel
- Ein Track ist eine Aufzeichnung eines in der Vergangenheit zurückgelegten Weges. [-](https://www.oruxmaps.com/oruxmapsmanual_de.pdf)

Man kann also Tracks als Routen verwenden.