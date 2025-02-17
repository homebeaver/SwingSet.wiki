<!--- ## JXList --->

JXList ist von JList abgeleitet.

### `JList`

Die Klasse JList dient dazu, Listen von Werten darzustellen, aus denen der Anwender einen oder mehrere Einträge auswählen kann. Die Werte können beliebige Objekte sein, dargestellt wird die `asString()` Repräsentation des Objekts. Die Objekte werden in einem Modell `ListModel<E>` abgelegt. Die Darstellung der Listenelemente auf dem Bildschirm kann vertical oder horizontal mit Umbruch gestaltet werden.

#### Listenmodell

Um den Inhalt der Liste zu definieren, kann im Konstruktor ein Array oder Vector übergeben werden. Alternativ kann `DefaultListModel<E>` oder ein eigenes Listenmodell definiert werden. Ein Beispiel gibt es im [oracle swing tutorial](https://docs.oracle.com/javase/tutorial/uiswing/components/list.html).

```java
    private DefaultListModel<String> listModel;
...
        listModel = new DefaultListModel<String>();
        listModel.addElement("Jane Doe");
        listModel.addElement("John Smith");
        listModel.addElement("Kathy Green");
        ...
```

`ListModel<E>` und `DefaultListModel<E>` bilden ein [Interface/Implementation-Pair](https://klst.gitbook.io/adempiere/dev/patterns#interface-implementation-pair).

Werden Elemente zum Listenmodell hinzugefügt oder aus diesem entfernt, so sorgt das Observer-Pattern dafür, dass die Darstellung entsprechend akualisiert wird.

[[image/ListObserver-Pattern.PNG]]

#### `ListUI` Implementierung

Eine ListUI-Implementierung, z.B. `BasicListUI` ist für die Darstellung (Rendering) der Liste zuständig, nicht aber für das Rendering eines Eintrags(Cell), diese Aufgabe wird an einen `ListCellRenderer` delegiert.

##### ListCellRenderer

```java
// aus JList
    private ListCellRenderer<? super E> cellRenderer;
...
    public ListCellRenderer<? super E> getCellRenderer() {
        return cellRenderer;
    }
    public void setCellRenderer(ListCellRenderer<? super E> cellRenderer) { ...

```

Die `DefaultListCellRenderer` Klasse ist eine [[UIResource]].

##### ListCellEditor
Es gibt keinen!

#### Selektieren von Elementen

Die meisten Methoden der Klasse JList haben mit der Selektion der Listenelemente zu tun. Eine Liste kann sowohl Einzel- als auch Mehrfachselektion unterstützen:

```java
public interface ListSelectionModel {
    int SINGLE_SELECTION = 0;
    int SINGLE_INTERVAL_SELECTION = 1;
    int MULTIPLE_INTERVAL_SELECTION = 2;
...
}

public int getSelectionMode() {
    return getSelectionModel().getSelectionMode();
}

public void setSelectionMode(int selectionMode) ...
```

#### Darstellung LayoutOrientation

- typischerweise werden Listen vertikal in einer Spalte angeordnet: `list.setLayoutOrientation(JList.VERTICAL)`
- man kann die Listenelemente auch in mehreren Spalten anordnen. Bei `JList.HORIZONTAL_WRAP` werden die Elemente von links nach rechts angeordnet und dann in die nächste Zeile umbrochen. 
- bei `JList.VERTICAL_WRAP` wird zuerst die erste Spalte von oben bis unten befüllt bevor der Umbruch in die zweite Spalte stattfindet.

[[image/ListLayoutOrientation.PNG]]

Die Listelemente werden von einem weissen Hintergrund, ohne Zellumrandung dargestellt, was bei mehreren Spalten recht unübersichtlich wirkt. Das läßt sich verbessern, wie man im `ListDemo` sieht: 

[[image/ListDemo.PNG]]

#### Schwächen von `JList`

- Duplikate: zwei Elemente mit gleichem `asString()` Ergebnis, werden an den Positionen angezeigt, an denen Sie im Modell stehen. Der Nutzer muss Duplikate selber vermeiden
- fehlende Sortierung: das [oracle swing tutorial](https://docs.oracle.com/javase/tutorial/uiswing/components/list.html)-Beispiel suggeriert eine Sortierung. In `JList` werden die Einträge unsortiert nach der Reihenfolge im Listenmodell dargestellt
- die `getNextMatch("J", 0, Position.Bias.Forward)` täuscht nicht darüber hinweg, dass es keine echte Suchfunktion gibt.


### `JXList`

Die Erweiterung von `JList` behebt die bekannten Schwächen und bietet weitere Erweiterungen, beispielsweise einen Renderer mit Icons (siehe Flaggen im Screenshot).

#### Implementierung `JYList` vs `JXList`

Nach Review habe ich entschieden, die Implementierung in zwei Schichten zu realisieren:

```
JList aus package javax.swing
  ^
  |
  |
JYList in org.jdesktop.swingx : passt "List.background" und Rand an, 
  ^                             fügt keine neue Funktionalität hinzu
  |
  |
JXList in org.jdesktop.swingx : new features (sorting/filtering)
```

Auch in JXList gibt es keinen [[Editor|de-JXList#editor]].

#### Sortierung

Mit `JXList` können die Elemente sortiert angezeigt werden. Schon im Konstruktor kann man angeben, ob eine Sortierung gewünscht ist, `boolean` Parameter `autoCreateRowSorter`:

ctor ohne Sortierung               | ctor mit Sortierung
---------------------------------- | ---------------------- 
`new JXList<Contributor>();` | `new JXList<Contributor>(true);`

Die Sortierung setzt voraus, dass die Modellelemente verglichen werden können. Die Klasse `Contributor` muss daher `Comparable` implementieren:

```java
public class Contributor implements Comparable<Contributor> { ...

    @Override // implements Comparable<Contributor> interface
    public int compareTo(Contributor o) {
        if (!(o instanceof Contributor)) return -1;
        return lastName.compareTo(((Contributor) o).lastName);
    }
```

Die JXList-API bietet folgende Methoden zur Sortierung:

```java
 list.setAutoCreateRowSorter(true);
 list.setComparator(DefaultSortController.COMPARABLE_COMPARATOR);
 list.setSortOrder(SortOrder.DESCENDING);
 list.toggleSortOder();
 list.resetSortOrder();
```
#### Editor
Warum gibt es keinen Editor?

Ein Editor müsste
- das Element `<E>` editieren - ist eine generische Implenentierung für Typ E möglich?
- Änderungen an der Liste ermöglichen (generische Implementierung möglich, siehe swing `TransferHandler` und `package java.awt.`[[datatransfer]])
  - Änderung der Position in der Liste
  - Löschen und Einfügen von Elementen

Das `SimpleSplitPane` Beispiel zeigt eine Liste mit verschiedenen Maßeinheiten (Länge, Masse, Zeit, ...). Der `Default ListCell Renderer` zeigt nur einen Teil der Information, die in einem Cell Objekt abgelegt ist. Durch Doppelklick auf eine Listzelle wird eine geeignete Wikipedia Seite im Browser geöfnet. 

[[image/SimpleSplitPaneEditor.PNG]]

Auf der rechten Seite ist ein weiterer ListCellRenderer implementiert, in dem weitere Informationen der Listzelle angezeigt werden (description - die Wikipedia url und id). Dieser Renderer wird zu einem `Editor`, wenn die CheckBox "Edit selected UoM" markiert wird. Die Felder `JXTextField`s verändern die selektierte Listzelle.

[[image/SimpleSplitPane.PNG]]

Außerdem kann eine Zelle, z.B. "Maßeinheit" per [[DnD (Drag and Drop)|datatransfer]] innerhalb der Liste verschoben oder kopiert werden. Die "Drop" Position wird gelb angezeigt. Auch das Löschen eines Elements ist implementiert.

#### Demodaten `Contributor`

Die Demodaten sind Elemente der bereits erwähnten Klasse `Contributor` mit Attributen

```java
    private String firstName;
    private String lastName;
    private String userID;
    private URI devnetMail; // URI("mailto:" + userID + "@dev.java.net")
    private int merits; // random
    private Date since; // random
```

Nur die Namen und `merits` werden angezeigt. Aus `merits` wird ein Flaggenicon generiert. Sortierungen sind nach Namen und auch nach merits definiert. Dazu muss nur ein Comparator implementiert werden:

```java
// custom comparator
Comparator<Contributor> meritComparator = new Comparator<Contributor>() {
    @Override
    public int compare(Contributor o1, Contributor o2) {
        return o1.getMerits() - o2.getMerits();
    }
};
```
Im Screenshot sieht man die merit Sortierung und den merit Rollover Highlighter:

[[image/XListDemo.PNG]]

#### Rendering and Highlighting

Wie in allen **collection views** können `Highlighter` und Observer `PropertyChangeListener` in JXList hinzugefügt und entfernt werden. Dazu muss das folgende interface implementiert werden.

```java
    public static interface HighlighterClient {
        void setHighlighters(Highlighter... highlighters);
        Highlighter[] getHighlighters();
        void addHighlighter(Highlighter highlighter);
        void removeHighlighter(Highlighter highlighter);
        void updateUI();
        void addPropertyChangeListener(PropertyChangeListener l);
        void removePropertyChangeListener(PropertyChangeListener l);
```

#### Rollover (Cell Decorator)

In `XListDemo` sind zwei einfache Rollover ColorHighlighter pro Zelle definiert, "Background Color" und "Foreground Color"

- new ColorHighlighter(HighlightPredicate.ROLLOVER_ROW, Color.MAGENTA, null)
- new ColorHighlighter(HighlightPredicate.ROLLOVER_ROW, null, Color.MAGENTA)

#### Merit Cell Decorator

Ausserdem gibt es einen komplexen merit Rollover Decorator. Alle Zellen mit ähnlichen `merits` werden gelb markiert. Ist XList nach merits sortiert (Screenshot), so liegen die Zellen nebeneinander.

```java
private Highlighter createExtendedRolloverDecoration() {
    Color color = PaintUtils.setAlpha(Color.YELLOW, 100);
    // setHighlightPredicate to NEVER bevor setting MeritRangeHighlightPredicate
    final PainterHighlighter hl = new PainterHighlighter(HighlightPredicate.NEVER, new MattePainter(color));
    // listen to changes of cell-rollover and set a Highlighter accordingly
    list.addPropertyChangeListener(RolloverProducer.ROLLOVER_KEY, pce -> {
    	Point location = (Point)pce.getNewValue();
        int row = -1;
        if (location != null) {
            row = location.y;
        }
        hl.setHighlightPredicate(new MeritRangeHighlightPredicate(row < 0 ? null : list.getElementAt(row))); 
    });
    return hl;
}

public static class MeritRangeHighlightPredicate implements HighlightPredicate {

    private Contributor compare;

    public MeritRangeHighlightPredicate(Object object) {
        this.compare = object instanceof Contributor ? (Contributor) object : null;
    }

    @Override
    // custom HighlightPredicate which compare the current value
    // against a fixed value and returns true if "near" (+-5)
    public boolean isHighlighted(Component renderer, ComponentAdapter adapter) {
        if (compare == null) return false;
        if (!(adapter.getValue() instanceof Contributor)) return false;
        Contributor contributor = (Contributor) adapter.getValue();
        return contributor.getMerits() >= compare.getMerits() - 5 && 
            contributor.getMerits() <= compare.getMerits() + 5;
    }
}
```

#### Search

As all SwingX collection views, a JXTree is searchable. 
A search action is registered in its ActionMap under the key "find". 
The default behaviour is to ask the SearchFactory to open a search component on this component. 
The default keybinding is retrieved from the SearchFactory, typically ctrl-f (or cmd-f for Mac). 
Client code can register custom actions and/or bindings as appropriate.

### Demos

- (SwingSet2) List Demo
- XList Demo
- Search Demo (für JXList, JXTree, JXTable, JXTreeTable)
- Highlighter Demo (für JXList, JXTree, JXTable, JXTreeTable, JXComboBox)
- Highlighter-Ext Demo (für JXList, JXTable)
