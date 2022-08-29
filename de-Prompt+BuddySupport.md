<!--- ## Prompt- und BuddySupport --->

Die Klassen `PromptSupport` und `BuddySupport` erweitern Textkomponenten. Das SwingSet3 `PromptSupportDemo` zeigt die UI Erweiterung:

[[image/PromptSupport.PNG]]

Auf der linken Seite sieht man das Beispiel aus Tutorial [How to Use Formatted Text Fields](https://docs.oracle.com/javase/tutorial/uiswing/components/formattedtextfield.html).
Dort werden Textfelder für Beträge (Währungsbeträge) und Prozente verwendet.

Rechts is das gleiche Beispiel mit `PromptSupport` Erweiterungen. Ist der Inhalt eines Feldes leer, so wird ein Prompttext angezeigt. Der Text erscheint ausserdem als ToolTip, wenn das Textfeld fokusiert wird.

`PromptSupport` ist als Klasse mit statischen Methoden implementiert und kann daher auf alle Textfelder angewendet werden, die von `JTextComponent` abgeleitet sind, also auch `JTextField` und `JTextArea`. Siehe dazu das Klassendiagramm unten. Das Fokusverhalten und die anderen Eigenschaften können konfiguriert werden:

```java
	/**
	 * Determines how the {@link JTextComponent} is rendered 
	 * when focused and no text is present.
	 */
	public static enum FocusBehavior {
		SHOW_PROMPT, // Keep the prompt text visible.
		HIGHLIGHT_PROMPT, // Highlight the prompt text as it would be selected.
		HIDE_PROMPT // Hide the prompt text.
	};
```

Statt Farben mit `setPromptForeground` bzw. `setPromptBackground` zu konfigurieren, ist es alternativ möglich, einen Patnter zu definieren.

Mit `BuddySupport` kann rechts oder links vom Textfeld ein Element eingeblendet werden, z.B.:

```java
  rateXField.addBuddy(new JLabel("%"), Position.RIGHT);
```

### Class Hierarchy

[[image/Prompt+BuddySupportClasses.png]]






