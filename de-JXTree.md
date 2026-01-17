<!--- ## JXTree --->

JXTree ist von JTree abgeleitet. Die Daten eines Baums befinden sich in einem Model, welches die Schnittstelle `TreeModel` implementiert. Das notwendige Model ist sehr einfach. Die Daten, die das Model liefert, müssen lediglich die Aussage treffen, ob sie ein Blatt oder eine Wurzel darstellen und wo sie in der Baumverästlung liegen. 

[[image/JXTree.png]]

[[musiccover/My_Name_Is_Albert_Ayler.jpg]]


### `JTree`

Die Klasse JTree dient dazu, Baumstrukturen darzustellen, aus denen der Anwender einen oder mehrere Einträge auswählen kann. Die Werte eines Baumknotens können beliebige Objekte sein, dargestellt wird die `asString()` Repräsentation des Objekts. `JTree` kann mit der Wurzel des Baumes initialisiert werden `public JTree(TreeNode root)`. `TreeNode` ist eine Schnittstelle. Die konkrete Klasse `DefaultMutableTreeNode` ist eine Implementierung dieser Schnittstelle, sie stellt einen Standardbaumknoten dar.

#### Beispiel MusicTree

Das XTreeDemo zeigt einen Baum mit Wurzel "Music", aus dem sich die Knoten "Classical", "Jazz" und "Rock" verzweigen (Music-Catagory). Die weiteren Verzweigungen sind Artist/Komponist, Album und schliesslich als Baumblatt das Musikstück/Song/Composition.

[[image/MusicTreeWithInsets.PNG]]

Die Gegenüberstellung zeigt das `Inset`-Attribut der Baumkomponente. Ein anderes Attribut/Property `lineStyle` wird im [uiswing tutorial](https://docs.oracle.com/javase/tutorial/uiswing/components/tree.html) gezeigt. Im Musik-Demo wird das default "Angled" lineStyle verwendet.

### Erweiterungen in `JXTree`

In `JTree` fehlen diese Methoden

- `expandAll()`
- `collapseAll()`


#### Renderer

Der JTree Renderer wird in JXTree überschrieben, damit [[Rollover|de-JXTree#rollover]] und [[Highlighting|de-JXTree#highlighter]] möglich wird. Ausserdem kann man festlegen, was in der Baum-Zelle angezeigt wird, also den Titel des Musikstücks, das Albums, ... 

```java
public TreeCellRenderer getCellRenderer() {
	StringValue sv = (Object value) -> {
        if(value instanceof MusicTreeModel.MusicEntry
        || value instanceof MusicTreeModel.Album
        || value instanceof MusicTreeModel.Song
        ) {
        	return StringValues.TO_STRING.getString(value);
        }
        String simpleName = value.getClass().getSimpleName();
        return simpleName + "(" + value + ")";
	};
    return new JXTree.DelegatingRenderer(sv);
}
```

[[image/XTree-Demo.PNG]]

##### TreeCellRenderer

Ist `protected transient TreeCellRenderer cellRenderer` aus `JTree` eine [[UIResource]]?

`tree.getCellRenderer()` liefert keine UIResource (`DefaultTreeCellRenderer`ist nicht als solche markiert). Im Gegensatz zum [[ListCellRenderer|de-JXList#listcellrenderer]]. Das haben die SwingLabs-Entwickler als Fehler gesehen, siehe [#601-swingx](/homebeaver/SwingSet/issues/64). Es wurde aber weder in `JTree` noch in `JXTree` geändert.

#### Highlighter

Im Demo gibt es zwei Icon Highlighter für Albums und Musikstücke:

```java
/*
 * use small disc icon for records/Albums
 */
Highlighter discIcon = new IconHighlighter(new HighlightPredicate.DepthHighlightPredicate(3), 
		FeatheRdisc.of(SizingConstants.SMALL_ICON, SizingConstants.SMALL_ICON));
addHighlighter(discIcon);

/*
 * use very small XS music icon instead the default Tree.leafIcon (file/sheet/fileview)
 */
Highlighter musicIcon = new IconHighlighter(HighlightPredicate.IS_LEAF, 
		FeatheRmusic.of(SizingConstants.XS, SizingConstants.XS));
addHighlighter(musicIcon);
```

Der erste Parameter eines Highlighters bestimmt, wann der Highlighter aktiviert wird (methode `doHighlight`).

#### Rollover

Auch für Cursor-Rollover (blauer Cursor im Screenshot) werden Highlighter definiert:

```java
Highlighter redText = new ColorHighlighter(HighlightPredicate.ROLLOVER_CELL, null, Color.RED);
addHighlighter(redText);

addHighlighter(new RolloverIconHighlighter(HighlightPredicate.ROLLOVER_ROW, null));
```

Der `RolloverIconHighlighter` ändert das Icon. Es wurden die Farben invertiert, aus Schwarz wird Weiss. Der `ColorHighlighter` zeigt den Text in Rot.

Bei Cursor-Rollover über eine Album Zeile wird ein "live" `ToolTip` definiert, falls in den Daten eine url hinterlegt wurde, z.B. das [Albert Ayler Cover](https://upload.wikimedia.org/wikipedia/en/a/ac/My_Name_Is_Albert_Ayler.jpg). Dies wird nicht über einen Highlighter, sondern per `PropertyChangeListener` implementiert.

```java
/*
 * define a ToolTip for Cursor-Rollover event.
 * - for Albums : show the Album cover from wikipedia
 * 
 * addPropertyChangeListener is defined and implemented in java.awt.Component
 * PropertyChangeListener is a SAM-interface (Single Abstract Method) 
 * with method void propertyChange(PropertyChangeEvent evt). So I can define this method
 * as Lambda-Expression.
 *  
 * @see #addPropertyChangeListener(java.lang.String, java.beans.PropertyChangeListener)
 */
tree.addPropertyChangeListener(RolloverProducer.ROLLOVER_KEY, propertyChangeEvent -> {
	JXTree source = (JXTree)propertyChangeEvent.getSource(); // source where event occurred
	source.setToolTipText(null);
	Point newPoint = (Point)propertyChangeEvent.getNewValue();
	if(newPoint!=null && newPoint.y>-1) {
		TreePath treePath = source.getPathForRow(newPoint.y);
		if(treePath.getPathCount()==4) { // Album / Record / Style 
			Object o = treePath.getLastPathComponent();
			// show https://en.wikipedia.org/wiki/File:My_Name_Is_Albert_Ayler.jpg
			if(o instanceof MusicTreeModel.Album album) {
				source.setToolTipText(album.getHtmlSrc());
			}
		} ...
```

-------

Enhanced Tree component with support for SwingX rendering, highlighting, rollover and search functionality.

### SwingX Rendering and Highlighting

As all SwingX collection views, a JXTree is a HighlighterClient, 
that is it provides consistent api to add and remove Highlighters which can visually decorate the rendering component.

### Rendering vs Editing

TODO

### Rollover (en)

As all SwingX collection views, a JXTree supports per-cell rollover. 
If enabled, the component fires rollover events on enter/exit of a cell which by
default is promoted to the renderer if it implements RolloverRenderer, that is simulates live behaviour. 
The rollover events can be used by client code as well, f.i. to decorate the rollover row using a Highlighter.

### Search

As all SwingX collection views, a JXTree is searchable. 
A search action is registered in its ActionMap under the key "find". 
The default behaviour is to ask the SearchFactory to open a search component on this component. 
The default keybinding is retrieved from the SearchFactory, typically ctrl-f (or cmd-f for Mac). 
Client code can register custom actions and/or bindings as appropriate.

### Demos

- XTree Demo
- Search Demo (für JXList, JXTree, JXTable, JXTreeTable)
- Highlighter Demo (für JXList, JXTree, JXTable, JXTreeTable, JXComboBox)
