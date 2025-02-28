<!--- ## JXComboBox --->

JXComboBox ist von JComboBox abgeleitet.

Vielfach wird die einfache, nicht editierbare ComboBox als **Dropdown**- oder **Klappliste** bezeichnet. Im zugeklappten Zustand wird das augewählte Feld mit einem Auswahlknopf angezeigt. Das spart Platz am Bildschirm. Beim Klick auf den Button erscheint die [[Auswahliste|de-JXList]] mit den möglichen Elementen.

### `JComboBox<E>`

Die editierbare JComboBox erlaubt, ein ausgewähltes Feld zu überschreiben. In [dieser Form](#editor) ist es eine Kombination aus änderbaren Textfeld und Dropdown Liste. Beispiel dazu siehe [swing tutorial](https://docs.oracle.com/javase/tutorial/uiswing/components/combobox.html).

**Klappliste** Nimbus         | **Klappliste** Metal            | editierbare JComboBox
---------------------------- |---------------------------- | ------------------------ 
[[image/UneditableComboMenu2Nimbus.png]] | [[image/UneditableComboMenu2Metal.png]] | [[image/EditableComboBoxMenuMetal2.png]]

Man erkennt, dass es für die Darstellung verschiedene Renderer geben muss. Mit einem eigenem Renderer kann man die Klappliste [anpassen](https://github.com/homebeaver/SwingSet3-demos/commit/8a9572fb0db96b7cc1cbd105b6c69e8d71ee423a#commitcomment-128856674). 

#### Datenmodell 

Der JComboBox Komponente liegt ein Datenmodell `ComboBoxModel<E>` zugrunde. Es ist ein Interface, das  ListModel<E> erweitert, und zwar um die Methoden

```java
void setSelectedItem(Object anItem);
Object getSelectedItem();
```

Das Interface ist generisch, Methoden sind aber nicht für den generischen Typ E, sondern allgemein für `Object` definiert.

Es gibt ein weiteres Modell Interface, das `MutableComboBoxModel<E>` welches ComboBoxModel erweitert. Hier werden die Methoden teilweise generisch definiert:

```java
/**
 * A mutable version of <code>ComboBoxModel</code>.
 */
public interface MutableComboBoxModel<E> extends ComboBoxModel<E> {
  public void addElement( E item );
  public void removeElement( Object obj );
  public void insertElementAt( E item, int index );
  public void removeElementAt( int index );
}
```

Schliesslich gibt es die Klasse `DefaultComboBoxModel<E>`.

In den Implementierungen findet man für E meist String, denn die Präsentation (rendering) als JLabel ist einfach. Siehe swing tutorial Beispiele. Im Tutorial wird eine sortierte Liste suggeriert. JComboBox stellt die Elemente der Auswahlliste unsortiert dar, wie sie im Konstruktor übergeben werden:

```java
    public JComboBox(ComboBoxModel<E> aModel) { ...
    public JComboBox(E[] items) { ...
    public JComboBox(Vector<E> items) { ...
}
```


#### UI

Renderer und Editor sind von der UI abhängig, z.B. in `javax.swing.plaf.metal.MetalComboBoxUI`, das `BasicComboBoxUI` erweitert. Ein Unterschied ist am `arrowButton` sichtbar (links Metal):

[[image/ComboButton-MetalVsBasic.PNG]]

[[Wie findet man den default renderer für JComboBox?|de-JComboBox-Renderer]]

#### Renderer

Der Renderer ist je nach UI implementiert
- in inner `private class SynthComboBoxUI.SynthComboBoxRenderer extends JLabel` für Nimbus
- die default Implementierung für Metal ist effektiv in `javax.swing.plaf.basic.BasicComboBoxRenderer`. Und die ist nichts anderes als ein JLabel mit etwas Gedöns drumrum.

```java
public class BasicComboBoxRenderer extends JLabel ... {
    protected static Border noFocusBorder = new EmptyBorder(1, 1, 1, 1);
    public BasicComboBoxRenderer() {
        super();
        setOpaque(true);
        setBorder(getNoFocusBorder());
    }
    ...
```

#### Editor

Bei editierbaren Combos wird die `JLabel` Komponente (Renderer) durch `JTextField` ersetzt. Der Editor ist jedoch nur brauchbar, wenn die Elemente von Typ String sind, was bei den Tutorialdemos der Fall ist.

```java
// aus javax.swing.plaf.basic.BasicComboBoxEditor
    public BasicComboBoxEditor() {
        editor = createEditorComponent();
    }
...
    protected JTextField createEditorComponent() {
        JTextField editor = new BorderlessTextField("",9);
        editor.setBorder(null);
        return editor;
    }
```


### `JXComboBox<E>`

JXComboBox erweitert JComboBox.
Was kann JXComboBox mehr?

#### Auswahlliste sortiert

Die API von JXComboBox beinhaltet einen `autoCreateRowSorter`. Bei `true` wird die Klappliste sortiert angezeigt.

#### ButtonIcon

Im JComboBox heißt der Auswahlknopf `arrowButton` nach der Form des Icon in diesem Button. In JXComboBox ist das Icon frei wählbar:

```java
JXComboBox<String> persons ...
JXIcon personIcon = FeatheRuser.of(SizingConstants.SMALL_ICON, SizingConstants.SMALL_ICON);      
persons.setComboBoxIcon(personIcon);
```

[[image/ComboButton-customized.PNG]]

Im ausgeklappten Zustand kann ein anderes Icon angezeigt werden, beispielsweise mit Pfeil nach oben. Diese Funktionalität ist auch mit `BasicArrowButton` implementierbar (direction of the arrow). Nicht jedoch ohne Weiteres in `MetalComboBoxUI`, weil in `MetalComboBoxIcon` nur ein v-Icon implementiert ist.

#### Highlighter

An enhanced JComboBox that provides the following additional functionality: 

Auto-starts edits correctly for AutoCompletion when inside a JTable.A normal JComboBox fails to recognize the first key stroke when it has been decorated. <<< das stimmt nicht! Mit `swingset.TableDemo` funktioniert es!!!

Adds highlighting support.

### JXComboBox vs JXList

Der wesentliche Unterschied der **Klappliste** zur "normalen" **[[Liste|de-JXList]]** ist die platzsparende, kompake Darstellung. Im ausgeklappten Zustand können die ComboBox Auswahlelemente nur vertikal in einer Spalte dargestellt werden. Das schränkt die Anzahl der Elemente ergonomisch ein. JXList kann in mehreren Spalten mehr Elemente auf gleicher Fläche darstellen. In beiden Fällen ist die Sortierung hilfreich. Der zweite Unterschied ist die Anzahl der selektierten Elemente, siehe [[SELECTION_MODE|de-JXList#selektieren-von-elementen]]. Die ComboBox erlaubt nur die Auswahl eines Objekts (`SINGLE_SELECTION`), in Listen können mehrere Elemente gewählt werden: `SINGLE_INTERVAL_SELECTION` bzw. `MULTIPLE_INTERVAL_SELECTION`.

### Demos

- (SwingSet2) ComboBox, in SwingSet3 erweitert zeigt JXComboBoxen
- XComboBoxDemo vergleicht JComboBox mit JXComboBox
- Highlighter Demo (für JXList, JXTree, JXTable, JXTreeTable, JXComboBox)

[[image/ComboBoxDemo.png]]   | [[image/JXComboBoxVsJComboBox.PNG]] |
---------------------------- | ------------------
**ComboBox Demo** mit mehreren JXComboBoxen | Vergleich JComboBox mit JXComboBox

Es gibt noch ein weiteres Demo mit Maßeinheiten, das einen Editor für Elemente (Maßeinheiten) zeigt:
- die JXComboBox hat individuelle Auswahlknöpfe, Pfeile nach oben oder nach unten, je nachdem ob die Box ausgeklappt ist oder nicht
- für Listenelemente der Klappbox sind Highlighter definiert, einige Elementen sind mit Icons versehen (Länge, Volumen, Masse, ...)
- das ausgewähle Element kann direkt editiert werden (name, description, id, ...) - im Renderer werden nur `uomSymbol` und `name` gezeigt

[[image/UomComboBox.png]]

