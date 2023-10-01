<!--- ## JXComboBox --->

Zur `javax.swing.JComboBox<E>` : vielfach wird die einfache, nicht editierbare JComboBox als **Dropdown**- oder **Klappliste** bezeichnet. Im zugeklappten Zustand wird das augewählte Feld mit einem Auswahlknopf angezeigt. Das spart Platz am Bildschirm. Beim Klick auf den Button erscheint die Auswahlliste mit den möglichen Eingaben.

Die editierbare JComboBox erlaubt ein ausgewähltes Feld zu überschreiben. In [dieser Form](#editor) ist es eine Kombination aus Textfeld und Drop-down Liste. Beispiel dazu siehe [swing tutorial](https://docs.oracle.com/javase/tutorial/uiswing/components/combobox.html).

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

In den Implementierungen findet man für E meist String, denn die Präsentation (rendering) als JLabel ist einfach. Siehe swing tutorial Beispiele.

#### Renderer

Wo findet man den default renderer für JComboBox? Notfalls per Debugger.

```java
// in JComboBox ctor wird via init() die UI angepasst:
    private void init() {
        installAncestorListener();
        setUIProperty("opaque",true);
        updateUI(); // <============
    }
    
    public void updateUI() {
    ...
            try {
                setUI((ComboBoxUI)UIManager.getUI(this));  // getUI liefert je nach Einstellung
                // MetalComboBoxUI für Metal bzw. SynthComboBoxUI für Nimbus
    ...
    }

    public void setUI(ComboBoxUI ui) {
        super.setUI(ui);  // <============ JComponent.setUI
    }
```

In JComponent.setUI geht es weiter je nach Umgebung (hier Metal UI):

```java
    protected void setUI(ComponentUI newUI) {
        ...
        ui = newUI;
        if (ui != null) {
            ui.installUI(this);  // <== this=javax.swing.plaf.metal.MetalComboBoxUI
            // MetalComboBoxUI hat installUI von BasicComboBoxUI nicht überschrieben ...
        }
        ...
    }

    // also weiter in BasicComboBoxUI.installUI
    public void installUI( JComponent c ) {
        ...
        if ( comboBox.getRenderer() == null || comboBox.getRenderer() instanceof UIResource ) {
            comboBox.setRenderer( createRenderer() );  // <============ 
        }
        ...
    }

    protected ListCellRenderer<Object> createRenderer() {
        return new BasicComboBoxRenderer.UIResource(); // !!! gefunden
    }

```

In Nimbus UI ist es anders:

```java
    protected void setUI(ComponentUI newUI) {
        ...
        ui = newUI;
        if (ui != null) {
            ui.installUI(this);  // <== this=javax.swing.plaf.synth.SynthComboBoxUI
        }
        ...
    }
    
    // SynthComboBoxUI.installUI :
    public void installUI(JComponent c) {
        buttonHandler = new ButtonHandler();
        super.installUI(c);
    }

    // und superclass BasicComboBoxUI.installUI
    public void installUI( JComponent c ) {
        ...
        if ( comboBox.getRenderer() == null || comboBox.getRenderer() instanceof UIResource ) {
            comboBox.setRenderer( createRenderer() );  // <============ 
        }
        ...
    }

    protected ListCellRenderer<Object> createRenderer() {
        return new SynthComboBoxRenderer();  // !!! gefunden
    }

```

Der Renderer ist also je nach UI implementiert
- in inner `private class SynthComboBoxUI.SynthComboBoxRenderer extends JLabel` für Nimbus bzw.
- in inner `public static class BasicComboBoxRenderer.UIResource` für Metal. Dort ist aber nichts implementiert:

```java
    public static class UIResource extends BasicComboBoxRenderer 
                                   implements javax.swing.plaf.UIResource {
        public UIResource() {}
    }
```

Also ist `javax.swing.plaf.basic.BasicComboBoxRenderer` die default Implementierung für Metal. Und die ist nichts anderes als ein JLabel mit etwas Gedöns drumrum:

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


### `JXComboBox<E>`

JXComboBox ist von JComboBox abgeleitet.
Was kann JXComboBox mehr?

#### Highlighter

An enhanced JComboBox that provides the following additional functionality: 

Auto-starts edits correctly for AutoCompletion when inside a JTable.A normal JComboBox fails to recognize the first key stroke when it has been decorated. <<< das stimmt nicht! Mit `swingset.TableDemo` funktioniert es!!!

Adds highlighting support.
