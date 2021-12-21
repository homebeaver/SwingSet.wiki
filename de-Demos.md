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