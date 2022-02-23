Auch wenn es nicht so aussieht, das JXHyperlink ui-Element ist ein Button.

```java
public class JXHyperlink extends JButton ...
```

Ich beschreibe hier nur zwei Aspekte

## I18N

Für `HyperlinkDemo` habe ich ein paar `HyperlinkDemo_de.properties` erstellt. Sonst gibt es keine [internationalisierte (I18N) props](https://de.wikipedia.org/wiki/Java-Properties-Datei#Internationalisierung) in SwingSet demos. Dabei sind mir einige Punkte aufgefallen:

- in einigen (aktuellen) Java Büchern steht, dass ResourceBundle properties ISO 8859-1 codiert werden müssen. Das galt bis Java 8 - inzwischen ist UTF-8 möglich. In den props habe ich daher ein UTF-emojis eingebaut: 🙂 + 👍
- default Locale/LANG wird beim Start von Java festgelegt, (default bei mir de_DE), wo diese Einstellung auch immer ist.
- aber man kann so starten und dabei die default Einstellung zum Test anpassen:

`>java -Duser.language=pl -jar swingset3-demos-1.6.8-jar-with-dependencies.jar`

- die default Sprache wird im demoMenu nicht angezeigt (TODO)
- Sprache+Land: de_CH soll auch mit de_XX zufrieden sein - das ist per default nicht der Fall. Habe es implementiert.


## bugs

BUG in `JXHyperlink.setURI`, siehe https://github.com/homebeaver/SwingSet/issues/20
```java
	plainBrowse.setURI(new URI("https://swingx.dev.java.net"));
	// default browser action, text defaults to url`
```
- setText(uri) wird nicht gemacht !!! wie beschrieben
- Umgehung implementiert

