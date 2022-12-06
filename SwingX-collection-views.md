<!--- ## SwingX-collection-views --->

**collection views** dienen zur Darstellung von Daten (collections), die als Listen, Bäume oder Tabellen vorliegen. Im Vergleich zu Swing gibt es Erweiterungen in den Punkten **sorting/filtering**, **rendering**, **highlighting**, **rollover** und **search**.
`JXTreeTable` ist eine neue Komponente, die die Eigenschaften von `JXTree` und `JXTable` vereinigt.

Zu den SwingX collection views gehören 

### [[JXList|de-JXList]], 
[[JXTree|de-JXTree]], [[JXTable|de-JXTable]] und [[JXTreeTable|de-JXTreeTable]]

Die Komponente `JList` dient der Anzeige einer Liste von Objekten und der Auswahl einzelner darin befindlicher Elemente.

Mit `JXList` können die Elemente sortiert angezeigt werden.

#### rollover

class ListRolloverController<T extends JList> extends RolloverController<T> 
 * listens to rollover properties. Repaints effected component regions.
 * Updates link cursor.
 
Observer pattern:

ListRolloverController<T extends JList> ist der konkreter Beobachter 
RolloverController<T>                   ist der Beobachter 
  - RolloverController<T extends JComponent> implements PropertyChangeListener
  - mit public void propertyChange(PropertyChangeEvent evt)
  
  
A component that displays a list of objects and allows the user to selectone or more items. A separate model, ListModel, maintains thecontents of the list. 

with support for general SwingX sorting/filtering,
 * rendering, highlighting, rollover and search func
Highlighter provide a mechanism to modify visual attributes of cell rendering components. The mechanism is uniform across both rendered and rendering component types: it is the same for SwingX collection views (JXTable, JXList, JXTree/Table) and independent of the concrete component type used for rendering the cell. The view cell state is factored into a ComponentAdapter. 

JXTree ist von JTree abgeleitet.

### [[JXTree|de-JXTree]] erweitert `JTree`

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


