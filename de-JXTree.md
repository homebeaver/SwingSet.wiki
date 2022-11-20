<!--- ## JXTree --->

JXTree ist von JTree abgeleitet.

### NEU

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


