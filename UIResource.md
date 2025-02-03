Diese Schnittstelle hat keine Implementierung und wird ausschließlich zum Markieren von Ressourcenobjekten verwendet.

Beispiele findet man in `package javax.swing.plaf`:
```java
public class InsetsUIResource extends Insets implements UIResource ...
public class FontUIResource extends Font implements UIResource ...
public class IconUIResource implements Icon, UIResource, Serializable {
    private Icon delegate;
    ...
public class BorderUIResource implements Border, UIResource, Serializable ...
public class ColorUIResource extends Color implements UIResource ...
```
Sie sind Subklassen des Objekts, das die Resource bereitstellt `InsetsUIResource extends Insets` oder sie delegieren als Wrapper-Klassen (`IconUIResource`). Diese Klassen werden zum Zuweisen von Ressourcen verwendet, die freigegeben werden, wenn der UI-Delegierte einer Komponente geändert wird. 
Mit anderen Worten: Wenn wir einer Instanz von `JLabel` einen Hintergrund von `Color.Yellow` zuweisen würden, bliebe diese Hintergrundeinstellung auch bei einer Änderung des UI-Delegierten bestehen. Wenn wir diesem `JLabel` jedoch einen Hintergrund von `new ColorUIResource(Color.Yellow)` zuweisen, bleibt der Hintergrund nur so lange bestehen, bis ein anderer UI-Delegierter installiert wird. Wenn der nächste UI-Delegierte installiert wird, erhält das Label einen neuen Label-Hintergrund basierend auf L&F, zu dem der neue UI-Delegierte gehört.

Neben den "einfachen" Resource-Klassen aus `package javax.swing.plaf` gibt es auch komplexere, oft als inner-Klassen versteckt:
```java
// inner class javax.swing.DefaultListCellRenderer.UIResource 
    public static class UIResource extends DefaultListCellRenderer implements UIResource {
        public UIResource() {}
    }
---
// inner class javax.swing.plaf.basic.BasicComboBoxEditor.UIResource 
    public static class UIResource extends BasicComboBoxEditor implements UIResource {
        public UIResource() {}
    }
```
