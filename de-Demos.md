## Demos

``swingx-demos`` dient nur Veranschaulichung der SwingSet-3 Features. Demo ist eine Anwendung, die ursprünglich als Webstart auf dem SwingLabs Server laufen sollte. Die Features (content) werden in Kategorien zusammengefasst. Data, Containers, Controls, ... Beispiel: in Decorators gibt es das Painter Demo:


[[image/PainterDemo.PNG]]

## ``swingx-demos`` subproject

besteht aus zwei Unterprojekten

- ``swingx-demos-swingxset`` : liefert die Steurerung der Applikation
- ``swingx-demos-content`` : die eigentlichen Beispieldemos

Beide Prokete sind nicht maven, obwohl es eine POM gibt. Daher überlege ich, diese Projekte aus SwingSet3-repo auszuglidern. Etwa so:

- repo SwingSet3-demos beinhaltet ``swingxset`` und ``content`` und liefert eine demo-jar
- die jeweilige Version des repo benötigt die jars, die im entsprechenden SwingSet3 repo erstellt wurden
- ausserdem andere libs, wie in ... demos#dependences beschrieben