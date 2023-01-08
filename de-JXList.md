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

Werden Element zum Listenmodell hinzugefügt oder aus diesem entfernt, so sorgt das Observer-Pattern dafür, dass die Darstellung entsprechend akualisiert wird.

#### `ListUI` Implementierung

Eine ListUI-Implementierung, z.B. `BasicListUI` ist für die Darstellung (Rendering) der Liste zuständig, nicht aber für das Rendering eines Eintrags(Cell), diese Aufgabe wird an einen `ListCellRenderer` delegiert.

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

- Duplikate: zwei Elemente mit gleichem `asString()` Ergebnis, werden an den Positionen anzegeigt, an denen Sie im Modell stehen. Der Nutzer muss Duplikate selber vermeiden
- fehlende Sortierung: das [oracle swing tutorial](https://docs.oracle.com/javase/tutorial/uiswing/components/list.html)-Beispiel suggeriert eine Sortierung. In `JList` werden die Einträge unsortiert nach der Reihenfolge im Listenmodell dargestellt
- die `getNextMatch("J", 0, Position.Bias.Forward)` täuscht nicht darüber hinweg, dass es keine echte Suchfunktion gibt.

### `JXList`

Die Erweiterung von `JList` behebt die bekannten Schwächen und bietet weitere Erweiterungen.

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

Nur der Name und `merits` werden angezeigt. Aus `merits` wird ein Flaggenicons generiert. Sorrtierungen sind nach Namen und auch nach merits möglich. Dazu muss nur ein Comparator implementiert werden:

```java
// custom comparator
Comparator<Contributor> meritComparator = new Comparator<Contributor>() {
    @Override
    public int compare(Contributor o1, Contributor o2) {
        return o1.getMerits() - o2.getMerits();
    }
};
```

[[image/XListDemo.PNG]]

JXList supports sorting and filtering. Changed to use core support. Usage is very similar to J/X/Table. It provides api to apply a specific sort order, to toggle the sort order and to reset a sort. Sort sequence can be configured by setting a custom comparator.  
 list.setAutoCreateRowSorter(true);
 list.setComparator(myComparator);
 list.setSortOrder(SortOrder.DESCENDING);
 list.toggleSortOder();
 list.resetSortOrder();

JXList provides api to access items of the underlying model in view coordinates and to convert from/to model coordinates. 
Note: JXList needs a specific ui-delegate - BasicXListUI and subclasses - which is aware of model vs. view coordiate systems and which controls the synchronization of selection/dataModel and sorter state. SwingX comes with a subclass for Synth. 

#### Rendering and Highlighting

As all SwingX collection views, a JXList is a HighlighterClient (PENDING JW: formally define and implement, like in AbstractTestHighlighter), that is it provides consistent api to add and remove Highlighters which can visually decorate the rendering component. 

#### Rollover

As all SwingX collection views, a JXTree supports per-cell rollover. 
If enabled, the component fires rollover events on enter/exit of a cell which by
default is promoted to the renderer if it implements RolloverRenderer, that is simulates live behaviour. 
The rollover events can be used by client code as well, f.i. to decorate the rollover row using a Highlighter.

#### Search

As all SwingX collection views, a JXTree is searchable. 
A search action is registered in its ActionMap under the key "find". 
The default behaviour is to ask the SearchFactory to open a search component on this component. 
The default keybinding is retrieved from the SearchFactory, typically ctrl-f (or cmd-f for Mac). 
Client code can register custom actions and/or bindings as appropriate.


