## Demos

``swingx-demos`` dient zur Veranschaulichung der SwingSet-3 Features. Demo ist eine Anwendung, die ursprünglich als [Webstart](https://de.wikipedia.org/wiki/Java_Web_Start) auf einem SwingLabs Server laufen sollte. Die Features (content) werden in Kategorien zusammengefasst. **Data**, **Containers**, **Controls**, ... Beispiel: in **Decorators** gibt es das Painter Demo:

[[image/PainterDemo.PNG]]

## ``swingx-demos`` subproject

besteht aus zwei Unterprojekten

- ``swingx-demos-swingxset`` : liefert die Steurerung der demo Applikation
- ``swingx-demos-content`` : die eigentlichen Beispiele

Beide Projekte sind nicht maven, obwohl es eine POM gibt. Daher überlege ich, diese Projekte aus [SwingSet3](https://github.com/homebeaver/SwingSet3)-repo auszuglidern. Etwa so:

- repo [SwingSet3-demos](https://github.com/homebeaver/SwingSet3-demos) beinhaltet ``swingxset`` und ``content`` und liefert eine demo-jar
- die jeweilige Version des repo benötigt die jars, die im entsprechenden SwingSet3 repo erstellt wurden
- ausserdem andere libs, wie in ... [[dependences|Maven-projects-and-dependences#demos]] beschrieben
- SwingSet3-demos könnte dann den build per maven machen, dazu wäre ein weiteres subproject notwendig, das die beiden artifacte zusammenfügt, wie in ``swingx-all``

## Aufbau einer Demo Klasse

am Beispiel von ``AutoCompleteDemo.java``. Eine Demo Klasse sollte von ``DefaultDemoPanel`` abgeleitet sein. Dies ist nicht immer der Fall. Manche Demos leiten von ``JXPanel`` bzw. ``JPanel`` ab. Die Kategorie wird als property festgelegt:

```java
package org.jdesktop.swingx.demos.autocomplete;

import ...
@DemoProperties(
    value = "AutoComplete Demo",
    category = "Functionality",
    description = "Demonstrates AutoComplete, a decorator that automatically completes selections",
    sourceFiles = { ...
    }
)
public class AutoCompleteDemo extends DefaultDemoPanel {
...

    /**
     * main method allows us to run as a standalone demo.
     */
    public static void main(String[] args) { ...
```

### BUG: main

Fast alle main Methoden funktionieren in eclipse IDE nicht [#17](../issues/16):

```
Exception in thread "AWT-EventQueue-0" java.lang.IllegalStateException: Application is not launched.
	at org.jdesktop.application.Application.checkApplicationLaunched(Application.java:692)
	at org.jdesktop.application.Application.getInstance(Application.java:686)
	at org.jdesktop.swingxset.DefaultDemoPanel.injectResources(DefaultDemoPanel.java:125)
	at org.jdesktop.swingx.demos.autocomplete.AutoCompleteDemo.injectResources(AutoCompleteDemo.java:233)
	at org.jdesktop.swingxset.DefaultDemoPanel.<init>(DefaultDemoPanel.java:59)
	at org.jdesktop.swingx.demos.autocomplete.AutoCompleteDemo.<init>(AutoCompleteDemo.java:98)
	at org.jdesktop.swingx.demos.autocomplete.AutoCompleteDemo$1.run(AutoCompleteDemo.java:88)
```

## MultiSplitPaneDemo

...
