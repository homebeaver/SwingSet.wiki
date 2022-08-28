<!--- ## JXFormattedTextField --->

With integrated support for prompts and buddies.

### Class Hierarchy

[[image/JXFormattedTextField_ClassHierarchy.png]]

<!--- 
javax.swing.JComponent
                  ^
javax.swing.text.JTextComponent  <-------------------+
             ^                                       |
javax.swing.JTextField (see How to Use Text Fields)  |
             ^                                       |
javax.swing.JFormattedTextField              javax.swing.JTextArea
 ^                                            ^
JXFormattedTextField                         JXTextArea
 --->

### de

`JXFormattedTextField` ist wie `JXTextArea` von `JTextComponent` abgeleitet. 
Zu `JTextField` in dieser Hierarchie gibt es ein <em>Java Tutorial</em> [How to Use Text Fields](https://docs.oracle.com/javase/tutorial/uiswing/components/textfield.html).

Zum Verständnis der Erweitrungen ist das Tutorial [How to Use Formatted Text Fields](https://docs.oracle.com/javase/tutorial/uiswing/components/formattedtextfield.html) nützlich.
Dort werden Textfelder für Beträge (Währungsbeträge) und Prozente verwendet.

```java
    //Formats to format and parse numbers
    private NumberFormat amountFormat;
    private NumberFormat percentFormat;
    private NumberFormat paymentFormat;
...
    private void setUpFormats() {
        amountFormat = NumberFormat.getNumberInstance();

        percentFormat = NumberFormat.getNumberInstance();
        percentFormat.setMinimumFractionDigits(3);

        paymentFormat = NumberFormat.getCurrencyInstance();
    }
```

`javax.swing.JFormattedTextField` kennt noch andere Formate. 

```java
//ctor 
JFormattedTextField(Object type) ...
	type instanceof DateFormat ...
	type instanceof NumberFormat ...  // Beispiel FormattedTextDemo
	type instanceof Format ...  // Tutorial
	type instanceof Date ... // Beispiel FormattedTextDemo
	type instanceof Number ...
```

Die Erweiterungen sind in den Klassen `PromptSupport` und `BuddySupport` implementert.



