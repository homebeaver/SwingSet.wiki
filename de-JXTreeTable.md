<!--- ## JXTreeTable --->

JXTreeTable ist eine besondere Form von JXTable und damit ein Zwitter zwischen JXTree und JXTable.

Der [[Musik-Baum|de-JXTree#highlighter]] läßt sich in einer Spalte von JXTreeTable darstellen. Diese Spalte wird **hierarchical Column** genannt.

[[image/JXTreeTable.PNG]]

Das Bild zeigt den Musik-Baum in der Spalte "name". Die anderen Spaltendaten "id" und "url" werden bei der JXTree-Darstelung nicht angezeigt, sind aber notwendig, damit der Baum, dargestellt (gerendert) werden kann. Beispiel: die Cursor-Rollover Funktion benötigt die Daten der "url" Spalte.

### hierarchical Column

Diese Spalte beinhaltet nicht nur die Information für den Namen der Baumentität, also den Namen der Music-Catagory: "Classical", "Jazz" oder "Rock", den Namen des Komponisten/Interpreten, des Albums, des Musikstücks, sondern auch Informationen über die Struktur des Baumes. 

- es kann nur eine hierarchical Column geben
- man muss Trennen zwischen Informationen, die den Baum beschreiben und den Informationen die den Knoten beschreiben (Namen) 
- da hierarchical Column die Baumstruktur und somit die Reihenfolge der Zeilen festlegt, ist eine JXTreeTable nicht ohne weiteres sortierbar
- expand/collapse wirkt sich wie ein Filter die Zeilen aus

TODO 
- Einschränkungen der JXTable Funktionalität: 
-- nicht sortierbar
-- Spaltenfilter.
### Beispiel MusicTreeTable

Das XTreeDemo zeigt einen Baum mit Wurzel "Music", aus dem sich die Knoten "Classical", "Jazz" und "Rock" verzweigen (Music-Catagory). Die weiteren Verzweigungen sind Artist/Komponist, Album und schliesslich als Baumblatt das Musikstück/Song/Composition.
### Demos

- XTree Demo
- Search Demo (für JXList, JXTree, JXTable, JXTreeTable)
- Highlighter Demo (für JXList, JXTree, JXTable, JXTreeTable, JXComboBox)
