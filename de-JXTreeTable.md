<!--- ## JXTreeTable --->

JXTreeTable ist eine besondere Form von JXTable und damit ein Zwitter zwischen JXTree und JXTable.

Der [[Musik-Baum|de-JXTree#renderer]] läßt sich auch als Spalte von JXTreeTable darstellen. Diese Spalte wird **hierarchical Column** genannt.

[[image/JXTreeTable.PNG]]

Das Bild zeigt den Musik-Baum in einer Spalte. Die anderen Spaltendaten werden bei der JXTree-Darstelung nicht angezeigt, sind aber notwendig, damit der Baum, dargestellt (gerendert) werden kann. Beispiel: die Cursor-Rollover Funktion benötigt die Daten der url Spalte.

### hierarchical Column

Diese Spalte beinhaltet nicht nur die Information für den Namen der Baumentität, also Name der Music-Catagory: "Classical", "Jazz" oder "Rock", Name des Komponisten/Interpreten, des Albums, des Musikstücks, sondern auch Informationen über die Struktur des Baumes.  

TODO 
- Einschränkungen der JXTable Funktionalität: ...
### Beispiel MusicTreeTable

Das XTreeDemo zeigt einen Baum mit Wurzel "Music", aus dem sich die Knoten "Classical", "Jazz" und "Rock" verzweigen (Music-Catagory). Die weiteren Verzweigungen sind Artist/Komponist, Album und schliesslich als Baumblatt das Musikstück/Song/Composition.
### Demos

- XTree Demo
- Search Demo (für JXList, JXTree, JXTable, JXTreeTable)
- Highlighter Demo (für JXList, JXTree, JXTable, JXTreeTable, JXComboBox)
