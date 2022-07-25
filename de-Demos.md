## Demos

``swingx-demos`` dient zur Veranschaulichung der SwingSet-3 Features. Demo ist eine Anwendung, die ursprünglich als [Webstart](https://de.wikipedia.org/wiki/Java_Web_Start) auf einem SwingLabs Server laufen sollte. Die Features (content) werden in Kategorien zusammengefasst. **Data**, **Containers**, **Controls**, ... Beispiel: in **Decorators** gibt es das Painter Demo:

[[image/PainterDemo.PNG]]

## ``swingx-demos`` subproject

besteht aus zwei Unterprojekten

- ``swingx-demos-swingxset`` : liefert die Steurerung der demo Applikation
- ``swingx-demos-content`` : die eigentlichen Beispiele

Beide Projekte sind nicht maven, obwohl es eine POM gibt. Daher überlege ich, diese Projekte aus [SwingSet3](https://github.com/homebeaver/SwingSet3)-repo auszugliedern. Etwa so:

- repo [SwingSet3-demos](https://github.com/homebeaver/SwingSet3-demos) beinhaltet ``swingxset`` und ``content`` und liefert eine demo-jar
- die jeweilige Version des repo benötigt die jars, die im entsprechenden SwingSet3 repo erstellt wurden
- ausserdem andere libs, wie in [[dependences|Maven-projects-and-dependences#demos]] beschrieben
- SwingSet3-demos könnte dann den build per maven machen, dazu wäre ein weiteres subproject notwendig, das die beiden artifacte zusammenfügt, wie in ``swingx-all``

## Aufbau einer Demo Klasse

am Beispiel des SwingSet3-demos ``AutoCompleteDemo.java``. Eine SwingSet3-Demo Klasse sollte von ``DefaultDemoPanel`` abgeleitet sein. Dies ist nicht immer der Fall. Manche Demos leiten von ``JXPanel`` bzw. ``JPanel`` ab, siehe [[hier|de-Demos#MultiSplitPaneDemo]]. Die Kategorie wird als property festgelegt:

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

Fast alle main Methoden funktionieren in eclipse IDE nicht [#17](../issues/17):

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

Dieses einfache Demoprogramm zeigt die Nutzung von JXMultiSplitPane. Der ``JXMultiSplitPane`` Container verwendet das ``MultiSplitLayout``. Zum Verständnis hier ein Dokuauszug:

*``JXMultiSplitPane`` is a container that can be split into multiple resizeable areas. The layout is configured using MultiSplitLayout layout manager.*

*The ``MultiSplitLayout`` layout manager recursively arranges its components in row and column groups called "Splits".* 
*The overall layout is defined with a simple tree model. Named Leaf nodes of the tree represent the space allocated to a component that was added with a constraint that matches the Leaf's name. Extra space is distributed among row/column siblings according to their 0.0 to 1.0 weight. If no weights are specified then the last sibling always gets all of the extra space, or space reduction.*

Im Demo wird ein Fenster/Pane als Spalte/COLUMN betrachtet und vertikal in Zeilen geteilt. Die obere Zeile/ROW nimmt 80% des Fensters ein. Die untere Komponente/LEAF bekommt den Namen "bottom". Später fügen wir in diese Komponente einen ``JButton``:

```java
(COLUMN 
	(ROW weight=0.8 ... ) 
	(LEAF name=bottom weight=0.2)
)

      msp.add( new JButton( "Bottom" ), "bottom" );
```

 weitere Schritte: | Das Ergebnisfester sieht so aus:
------------ | -------------
Die obere Zeile wird horizontal geteilt, Verhältnis: 25% : 75%. Die rechte Spalte nennen wir "editor". Abschliessend wird die linke Spalte im gleichen Verhätnis (50% : 50%) geteilt und benannt. | [[image/MultiSplitPaneDemo.PNG]]

Ursprünglich war ``MultiSplitPaneDemo`` Subklasse von ``JPanel``. Mit [commit](https://github.com/homebeaver/SwingSet3/commit/a87cf0ed4f551b1e0274d59243912d8155834346) ist die Oberklasse ``DefaultDemoPanel``. Mit [commit 09051ae](https://github.com/homebeaver/SwingSet3/commit/09051aefae1571e14947d370a94db360136d1dfd) kann das Demo in eclipse direkt als Applikation aufgerufen werden (BUG: main für diese Klasse gelöst).
