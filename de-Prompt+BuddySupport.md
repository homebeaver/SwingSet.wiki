<!--- ## Prompt- und BuddySupport --->

Die Klassen `PromptSupport` und `BuddySupport` erweitern Textfelder. Das SwingSet3-demo `PromptSupportDemo` zeigt die UI Erweiterung:

[[image/PromptSupport.PNG]]

Auf der linken Seite sieht man das Beispiel aus Tutorial [How to Use Formatted Text Fields](https://docs.oracle.com/javase/tutorial/uiswing/components/formattedtextfield.html).
Dort werden Textfelder für Beträge (Währungsbeträge) und Prozente verwendet.

Rechts is das gleiche Beispiel mit `PromptSupport` Erweiterungen. Ist der Inhalt eines Feldes leer, so wird ein Prompttext angezeigt, der Text erscheint ausserdem als ToolTip, wenn das Textfeld fokusiert wird. 

Mit `BuddySupport` kann rechts oder links vom Textfeld ein Element eingeblendet werden, z.B.:

```java
  rateXField.addBuddy(new JLabel("%"), Position.RIGHT);
```

### Class Hierarchy

[[image/Prompt+BuddySupportClasses.png]]






