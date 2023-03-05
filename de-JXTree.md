<!--- ## JXTree --->

JXTree ist von JTree abgeleitet. Die Daten eines Baums befinden sich in einem Model, welches die Schnittstelle `TreeModel` implementiert. Das notwendige Model ist sehr einfach. Die Daten, die das Model liefert, müssen lediglich die Aussage treffen, ob sie ein Blatt oder eine Wurzel darstellen und wo sie in der Baumverästlung liegen. 

[[image/JXTree.png]]

### `JTree`

Die Klasse JTree dient dazu, Baumstrukturen darzustellen, aus denen der Anwender einen oder mehrere Einträge auswählen kann. Die Werte eines Baumknotens können beliebige Objekte sein, dargestellt wird die `asString()` Repräsentation des Objekts. `JTree` kann mit der Wurzel des Baumes initialisiert werden `public JTree(TreeNode root)`. `TreeNode` ist eine Schnittstelle. Die konkrete Klasse `DefaultMutableTreeNode` ist eine Implementierung dieser Schnittstelle, sie stellt einen Standardbaumknoten dar.

#### Beispiel MusicTree

Das XTreeDemo zeigt einen Baum mit Wurzel "Music", aus dem sich die Knoten "Classical", "Jazz" und "Rock" verzweigen (Music-Catagory). Die weiteren Verzweigungen sind Artist/Komponist, Album und schliesslich als Baumblatt das Musikstück/Song/Composition.

[[image/MusicTreeWithInsets.PNG]]

Die Gegenüberstellung zeigt das `Inset`-Attribut der Baumkomponente. Ein anderes Attribut/Property `lineStyle` wird im [uiswing tutorial](https://docs.oracle.com/javase/tutorial/uiswing/components/tree.html) gezeigt. Im Musik-Demo wird das default "Angled" lineStyle verwendet.

### Erweiterungen in `JXTree`

In JTree demo `TreeDemo` wird bereits JXTree verwendet, weil Methoden
- `expandAll()`
- `collapseAll()`
in `JTree` nicht implementiert sind.

-------

Enhanced Tree component with support for SwingX rendering, highlighting, rollover and search functionality.

### SwingX Rendering and Highlighting

As all SwingX collection views, a JXTree is a HighlighterClient (PENDING JW:
formally define and implement, like in AbstractTestHighlighter), 
that is it provides consistent api to add and remove Highlighters which can visually decorate the rendering component.

### Rollover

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


