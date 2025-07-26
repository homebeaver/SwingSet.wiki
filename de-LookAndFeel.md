<!--- ## LookAndFeel--->

Class `javax.swing.LookAndFeel`

`LookAndFeel` kapselt Aussehen- und Bedienelemente (Verhalten), das "Look-and-Feel" (L&F) von Java Komponenten (z.B. einer Combobox). Abgesehen von der Installation eines Look-and-Feel müssen die meisten Entwickler nie direkt mit der Klasse `LookAndFeel` interagieren. Nur Entwickler, die ein benutzerdefiniertes Look-and-Feel erstellen, müssen sich mit dieser Klasse befassen.

Swing basiert darauf, dass jede `JComponent`-Unterklasse eine Implementierung einer spezifischen ComponentUI besitzt. Die ComponentUI wird oft als „UI“, „Komponenten-UI“ oder „Look-and-Feel Delegates“ bezeichnet. Die UI ist für die Bereitstellung der Look-and-Feel-spezifischen Funktionalität der Komponente verantwortlich. Beispielsweise benötigt `JTree` eine Implementierung von `TreeUI`. Die Implementierung der spezifischen UI wird durch `LookAndFeel` bereitgestellt. Jede JComponent-Unterklasse identifiziert die benötigte UI über die JComponent-Methode `getUIClassID`.

Jede LookAndFeel-Implementierung muss eine Implementierung der entsprechenden UI bereitstellen, indem für jede Swing-UI-Klassen-ID im von getDefaults zurückgegebenen UIDefaults-Objekt ein Wert angegeben wird. Beispielsweise verwendet BasicLookAndFeel `BasicTreeUI` als konkrete Implementierung für `TreeUI`. Dies wird dadurch erreicht, dass BasicLookAndFeel das Schlüssel-Wert-Paar „TreeUI“ – „javax.swing.plaf.basic.BasicTreeUI“ in den von getDefaults zurückgegebenen UIDefaults bereitstellt. Weitere Informationen zur Implementierung der ComponentUI-Unterklasse finden Sie unter `UIDefaults.getUI(JComponent)`.

Bei der Installation eines Look-and-Feel prüft der `UIManager` nicht, ob für alle UI-Klassen-IDs ein Eintrag vorhanden ist. Daher treten Exceptions, wenn das aktuelle Look-and-Feel keinen Wert für eine bestimmte UI-Klassen-ID bereitstellt und eine Instanz der JComponent-Unterklasse erstellt wird.

Die nachfolgende Abbildung zeigt das plattformübergreifende Metal L&F mit den Themen OCEAN und STEEL und andere javax-L&Fs. Die Windows L&Fs stehen nur unter dieser Plattform zur Verfügung, das gilt auch für *nix Plattformen und das CDE/Motif L&F.

[[image/LookAndFeel-swingx.PNG]]

### package  `javax.swing.plaf`

Das Paket bietet eine abstrakte Schicht für die UI von Swing Komponenten (UI-Delegates). Die tatsächlichen Implementierungen für verschiedene Looks and Feels befinden sich in Unterpaketen (`basic` oder `metal`).

Für jede Swing-Komponente (z.B. `JButton`, `JTable`, `JMenuBar` usw.) gibt es eine entsprechende **abstrakte** UI-Delegate-Klasse oder -Schnittstelle in diesem Paket. Beispiele hierfür sind `ButtonUI`, `TableUI`, `MenuBarUI` und andere. Diese Klassen definieren die API, über die eine bestimmte Look-and-Feel-Implementierung die Komponente rendert und auf Benutzerinteraktionen reagiert. `ComponentUI` ist die Basisklasse für alle UI-Delegate-Objekte in der Swing-PLAF-Architektur.

### package  `javax.swing.plaf.basic`
Provides user interface objects built according to the Basic look and feel. The Basic look and feel provides default behavior used by many look and feel packages. It contains components, layout managers, events, event listeners, and adapters. You can subclass the classes in this package to create your own customized look and feel.

### package  `javax.swing.plaf.metal`
Provides user interface objects built according to the Java look and feel (once codenamed Metal), which is the default look and feel.

### Steel + Ocean

### package  `javax.swing.plaf.nimbus`
Provides user interface objects built according to the cross-platform Nimbus look and feel.

Nimbus uses instances of the [Painter](https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/javax/swing/Painter.html) interface to paint components. With each Swing component it associates a foreground and a background Painter, and there may be several painters for different component states.