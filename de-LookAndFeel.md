<!--- ## LookAndFeel--->

Class `javax.swing.LookAndFeel`

`LookAndFeel` kapselt Aussehen- und Bedienelemente (Verhalten), das "Look-and-Feel" (L&F) von Java Komponenten (z.B. einer Combobox). Abgesehen von der Installation eines Look-and-Feel müssen die meisten Entwickler nie direkt mit der Klasse `LookAndFeel` interagieren. Nur Entwickler, die ein benutzerdefiniertes Look-and-Feel erstellen, müssen sich mit dieser Klasse befassen.

[[image/ComponentUI-1.png]]

Swing basiert darauf, dass jede `JComponent`-Unterklasse eine Implementierung einer spezifischen ComponentUI besitzt. Die ComponentUI wird oft als „UI“, „Komponenten-UI“ oder „Look-and-Feel Delegate“ bezeichnet. Die UI ist für die Bereitstellung der Look-and-Feel-spezifischen Funktionalität der Komponente verantwortlich. Beispielsweise benötigt [[JComboBox|de-JXComboBox#jcomboboxe]] eine Implementierung der abstrakten Klasse `ComboBoxUI`. Die Implementierung der spezifischen UI wird durch `LookAndFeel` bereitgestellt. Jede JComponent-Unterklasse identifiziert die benötigte UI über die JComponent-Methode `getUIClassID`. `JComboBox#getUIClassID` liefert also den String "ComboBoxUI".

Jede LookAndFeel-Implementierung muss eine Implementierung der entsprechenden UI bereitstellen, indem für jede Swing-UI-Klassen-ID im von getDefaults zurückgegebenen UIDefaults-Objekt ein Wert angegeben wird. Beispielsweise verwendet Metal-LookAndFeel `MetalComboBoxUI` als konkrete Implementierung für `ComboBoxUI`. Dies wird dadurch erreicht, dass Metal-LookAndFeel das Schlüssel-Wert-Paar „ComboBoxUI“ – „javax.swing.plaf.metal.MetalComboBoxUI“ in den von `getDefaults` zurückgegebenen UIDefaults bereitstellt. Für Synth-Nimbus L&F ist das Werte-Paar „ComboBoxUI“ – „javax.swing.plaf.synth.SynthComboBoxUI“. Weitere Informationen zur Implementierung der ComponentUI-Unterklasse finden sich unter `UIDefaults.getUI(JComponent)`.

Bei der Installation eines Look-and-Feel prüft der `UIManager` nicht, ob für alle UI-Klassen-IDs ein Eintrag vorhanden ist. Daher treten Exceptions, wenn das aktuelle Look-and-Feel keinen Wert für eine bestimmte UI-Klassen-ID bereitstellt und eine Instanz der JComponent-Unterklasse erstellt wird.

Die nachfolgende Abbildung zeigt das plattformübergreifende Metal L&F mit den Themen OCEAN und STEEL und andere javax-L&Fs. Die Windows L&Fs stehen nur unter dieser Plattform zur Verfügung, das gilt auch für *nix Plattformen und das CDE/Motif L&F.

[[image/LookAndFeel-swingx.PNG]]

### package  `javax.swing.plaf`

Das Paket bietet eine abstrakte Schicht für die UI von Swing Komponenten (UI-Delegates). Die tatsächlichen Implementierungen für verschiedene Looks and Feels befinden sich in Unterpaketen (`basic` oder `metal`, `synth` aka Nimbus).

Für jede Swing-Komponente (z.B. `JButton`, `JTable`, `JMenuBar` usw.) gibt es eine entsprechende **abstrakte** UI-Delegate-Klasse oder -Schnittstelle in diesem Paket. Beispiele hierfür sind `ButtonUI`, `TableUI`, `MenuBarUI` und andere. Diese Klassen definieren die API, über die eine bestimmte Look-and-Feel-Implementierung die Komponente rendert und auf Benutzer,aktionen reagiert. `ComponentUI` ist die Basisklasse für alle UI-Delegate-Objekte in der Swing-PLAF-Architektur.

### package  `javax.swing.plaf.basic`
Plattformunabhängige Look-and-Feel-Implementierung, die als gemeinsame Basis für alle Look and Feels dient. Falls man ein eigenes L&F implementieren will, ist das die geeignete Oberklasse.

### package  `javax.swing.plaf.metal`
Dies ist eine plattformübergreifende Look-and-Feel-Implementierung, die auf allen Systemen gleich aussieht.
Es war historisch gesehen das Java-Standard UI, bevor Nimbus eingeführt wurde.

### Steel + Ocean
Zwei Varianten (auch Themen genannt) des Metal L&F. Ocean theme war das Java-Standard-Look-and-Feel auf Windows-Systemen.

### package  `javax.swing.plaf.nimbus`
Eine andere plattformübergreifende UI-Implementierung als Alternative zu  metal.

Für jede Swing Komponente (z.B. Combobox) sind in Nimbus [Painter](https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/javax/swing/Painter.html) implementiert, jeweils andere für _foreground_ und _background_. Aber auch für verschiedene Zustände der Komponente kann es andere Painter geben.

### package `com.sun.java.swing.plaf.motif`
package nicht public (wird nur in java intern genutzt) und seit Java 9 nicht importierbar

### package `com.sun.java.swing.plaf.windows`
nicht public (wie motif)